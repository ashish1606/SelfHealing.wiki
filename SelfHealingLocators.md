using Microsoft.Playwright;

namespace Expleo.Playwright.AI.SelfHealing.LLM
{
    /// <summary>
    /// Provides self-healing capabilities for Playwright locators by automatically finding alternative selectors
    /// when the primary selector fails, using AI-powered strategies and caching mechanisms.
    /// 
    /// The healing process follows this hierarchy:
    /// 1. Try the current selector strategy (usually the original)
    /// 2. Check if a healed selector exists in cache (from previous runs)
    /// 3. Try alternative strategies that were previously discovered
    /// 4. Use AI to analyze the page and suggest new selectors
    /// 5. Throw exception if all attempts fail
    /// </summary>
    public class SelfHealingLocators
    {
        // Core dependencies
        private readonly IPage _page;                                  // Playwright Page instance for DOM interaction
        private readonly LocatorCache _cache;                          // Persistent cache for healed locators

        // Locator management
        private string _currentStrategy;                               // Currently active selector string
        private readonly Dictionary<string, string> _locatorStrategies;// Collection of all known alternative selectors
        private readonly string _originalLocatorString;                // Original selector for cache key and logging

        // Constants for better maintainability
        private const string PrimaryStrategyKey = "primary";
        private const int DefaultRetryAttempts = 2;
        private const int DefaultTimeoutMs = 3000;
        private const int AlternativeStrategyTimeoutMs = 2000;


        /// <summary>
        /// Initializes a new instance of the SelfHealingLocators class with the specified Playwright Page and primary selector.
        /// </summary>
        /// <param name="page">The Playwright Page instance to use for finding elements.</param>
        /// <param name="primaryLocator">The primary selector string to use initially (CSS, XPath, text, etc.).</param>
        public SelfHealingLocators(IPage page, string primaryLocator)
        {
            // Step 1: Store the Page instance for element finding operations
            _page = page;

            // Step 2: Set the primary selector as the current active strategy
            _currentStrategy = primaryLocator;

            // Step 3: Initialize the strategies dictionary with the primary selector
            // This allows us to track and reuse discovered alternative strategies
            _locatorStrategies = new Dictionary<string, string>
        {
            { PrimaryStrategyKey, primaryLocator }
        };

            // Step 4: Store the original selector string for cache lookups and logging
            _originalLocatorString = primaryLocator;

            // Step 5: Initialize the cache to store/retrieve healed locators across test sessions
            _cache = new LocatorCache();
        }

        /// <summary>
        /// Finds a web element using self-healing strategies for Playwright locators.
        /// This is the main entry point for the self-healing locator system.
        /// </summary>
        /// <param name="retryAttempts">The number of AI-based healing attempts to make if other strategies fail. Default is 2.</param>
        /// <param name="semanticContext">Optional semantic description of the element to help AI identify it during healing.</param>
        /// <returns>A task that returns the found Playwright ILocator.</returns>
        /// <exception cref="PlaywrightException">Thrown when the element cannot be found after all healing attempts.</exception>
        public async Task<ILocator> FindElementAsync(int retryAttempts = DefaultRetryAttempts, string? semanticContext = null)
        {
            // HEALING STRATEGY 1: Try the current/primary selector first
            // This is the fastest path - if the original selector works, we return immediately
            var element = await TryFindWithCurrentStrategyAsync();
            if (element != null)
            {
                Console.WriteLine($"✓ Element found using current strategy: {_currentStrategy}");
                return element;
            }

            // HEALING STRATEGY 2: Check if we have a cached healed selector from previous test runs
            // This avoids repeated AI calls for the same broken selector
            element = await TryFindWithCachedLocatorAsync();
            if (element != null)
            {
                Console.WriteLine($"✓ Element found using cached healed locator");
                return element;
            }

            // HEALING STRATEGY 3: Try any alternative strategies we've discovered in this session
            // These are selectors suggested by AI earlier in the current test run
            element = await TryAlternativeStrategiesAsync();
            if (element != null)
            {
                Console.WriteLine($"✓ Element found using alternative strategy");
                return element;
            }

            // HEALING STRATEGY 4: Use AI to analyze the page and suggest new selectors
            // This is the most expensive operation, so it's our last resort
            if (retryAttempts > 0)
            {
                Console.WriteLine($"→ Attempting AI-based healing (attempts remaining: {retryAttempts})");

                // Call AI to analyze page source and suggest new selectors
                await HealUsingAIAsync(semanticContext);

                // Recursively try finding the element again with newly discovered strategies
                // Decrement retry attempts to prevent infinite loops
                return await FindElementAsync(retryAttempts - 1, semanticContext);
            }

            // FAILURE: All healing strategies have been exhausted
            // Throw a descriptive exception with the original selector information
            var errorMessage = $"Failed to locate element after all healing attempts. " +
                              $"Original selector: {_originalLocatorString}, " +
                              $"Strategies tried: {_locatorStrategies.Count}";

            throw new PlaywrightException(errorMessage);
        }


        /// <summary>
        /// Attempts to find the element using the current selector strategy.
        /// Uses Playwright's WaitForAsync to ensure the element is attached to the DOM.
        /// </summary>
        /// <returns>The Playwright ILocator if found; otherwise, null.</returns>
        private async Task<ILocator?> TryFindWithCurrentStrategyAsync()
        {
            try
            {
                // Step 1: Create a locator using the current strategy
                var locator = _page.Locator(_currentStrategy);

                // Step 2: Wait for the element to be attached to the DOM
                // This ensures the element exists before we try to interact with it
                await locator.WaitForAsync(new LocatorWaitForOptions
                {
                    State = WaitForSelectorState.Attached,
                    Timeout = DefaultTimeoutMs
                });

                // Step 3: Return the locator if successful
                return locator;
            }
            catch (TimeoutException)
            {
                // Step 4: Element not found with current strategy - return null
                // This allows the healing process to continue with other strategies
                return null;
            }
        }


        /// <summary>
        /// Attempts to find the element using a previously cached healed locator from a previous test run.
        /// This is checked early in the healing process to avoid unnecessary AI calls.
        /// </summary>
        /// <returns>The Playwright ILocator if found with the cached locator; otherwise, null.</returns>
        private async Task<ILocator?> TryFindWithCachedLocatorAsync()
        {
            // Step 1: Try to retrieve a healed locator from the cache
            // The cache is keyed by the original selector string
            if (_cache.TryGetHealedLocator(_originalLocatorString, out var healedLocator) && healedLocator != null)
            {
                try
                {
                    // Step 2: Convert the cached locator information back to a Playwright selector
                    // The cache stores type and value separately for flexibility
                    var playwrightSelector = CreatePlaywrightSelector(
                        healedLocator.WorkingLocatorType,
                        healedLocator.WorkingLocatorValue);

                    // Step 3: Check if the selector was successfully created
                    if (!string.IsNullOrEmpty(playwrightSelector))
                    {
                        // Step 4: Create a locator and wait for the element
                        var locator = _page.Locator(playwrightSelector);

                        await locator.WaitForAsync(new LocatorWaitForOptions
                        {
                            State = WaitForSelectorState.Attached,
                            Timeout = DefaultTimeoutMs
                        });

                        // Step 5: Success! Update the current strategy to use this cached selector
                        // This makes it the first choice for future attempts in this session
                        _currentStrategy = playwrightSelector;

                        Console.WriteLine($"✓ Using cached healed locator: {healedLocator.WorkingLocatorType} = '{healedLocator.WorkingLocatorValue}'");
                        Console.WriteLine($"  (Originally healed on: {healedLocator.HealedAt:yyyy-MM-dd HH:mm:ss})");

                        // Step 6: Return the successfully found locator
                        return locator;
                    }
                }
                catch (TimeoutException)
                {
                    // Step 7: The cached locator no longer works (page may have changed)
                    // Log this information and continue with other healing strategies
                    Console.WriteLine($"⚠ Cached healed locator no longer works: {healedLocator.WorkingLocatorType} = '{healedLocator.WorkingLocatorValue}'");
                    Console.WriteLine($"  Continuing with other healing strategies...");
                }
            }

            // Step 8: No cached locator found or cached locator didn't work
            return null;
        }

        /// <summary>
        /// Attempts to find the element using alternative selector strategies stored in the dictionary.
        /// If successful, updates the current strategy and saves it to cache for future use.
        /// </summary>
        /// <returns>The Playwright ILocator if found with an alternative strategy; otherwise, null.</returns>
        private async Task<ILocator?> TryAlternativeStrategiesAsync()
        {
            // Step 1: Check if we have any alternative strategies to try
            // If count is 1 or less, we only have the primary strategy (or none), so skip this
            if (_locatorStrategies.Count <= 1)
            {
                Console.WriteLine("No new Startegy present. It got only one strategy which is of POM, Call AI to add new one in the Alternative Strategy");
                return null;
            }

            // Step 2: Iterate through all alternative selector strategies
            foreach (var (strategyName, strategy) in _locatorStrategies)
            {
                // Step 3: Skip the current strategy since we already tried it
                // This prevents redundant attempts and ensures we only try alternatives
                if (strategy.Equals(_currentStrategy))
                {
                    continue;
                }

                try
                {
                    // Step 4: Attempt to find the element using this alternative strategy
                    Console.WriteLine("Trying locator value found using AI. Current Value of locator is : " + strategy);
                    var locator = _page.Locator(strategy);

                    // Step 5: Wait for the element with a slightly shorter timeout
                    // We want to try multiple strategies quickly
                    await locator.WaitForAsync(new LocatorWaitForOptions
                    {
                        State = WaitForSelectorState.Attached,
                        Timeout = AlternativeStrategyTimeoutMs
                    });

                    // Step 6: Success! This selector works, so save it to cache
                    // This allows future test runs to use this working selector immediately
                    SaveSuccessfulLocatorToCache(strategyName, strategy);

                    // Step 7: Update the current strategy to this successful one
                    // Future attempts will try this selector first
                    _currentStrategy = strategy;

                    Console.WriteLine($"✓ Alternative strategy '{strategyName}' successful: {strategy}");

                    // Step 8: Return the successfully found locator
                    return locator;
                }
                catch (TimeoutException)
                {
                    // Step 9: This alternative strategy didn't work either
                    // Continue to the next strategy without logging (expected behavior)
                    // The empty catch block is intentional - we want to try all strategies
                }
            }

            // Step 10: None of the alternative strategies worked
            return null;
        }

        /// <summary>
        /// Saves a successful selector strategy to the cache for future use across test sessions.
        /// Stores the selector string directly since Playwright uses string-based selectors.
        /// </summary>
        /// <param name="locatorType">The type of locator (e.g., id, xpath, css).</param>
        /// <param name="locatorStrategy">The Playwright selector string that successfully found the element.</param>
        public void SaveSuccessfulLocatorToCache(string locatorType, string locatorStrategy)
        {
            // Step 1: For Playwright, the selector is already a string, so we use it directly
            // Unlike Selenium, we don't need to parse a By object
            var (parsedType, rawValue) = ParseLocatorStrategy(locatorStrategy);

            var valueToCache = string.IsNullOrEmpty(rawValue) ? locatorStrategy : rawValue;
            // Step 2: Save to the persistent cache with the original selector as the key
            // This allows future test runs to retrieve this working selector immediately
            _cache.SaveHealedLocator(_originalLocatorString, locatorType, valueToCache);

            Console.WriteLine($"→ Saved healed locator to cache: {locatorType} = '{valueToCache}' from selector '{locatorStrategy}");
        }

        /// <summary>
        /// Uses AI (LLM) to analyze the page source and generate alternative selector suggestions for the failed selector.
        /// This is the most expensive operation in the healing process but provides the most intelligent suggestions.
        /// </summary>
        /// <param name="semanticContext">Optional semantic description of the element to help AI understand what to find.</param>
        /// <returns>A task representing the asynchronous healing operation.</returns>
        private async Task HealUsingAIAsync(string? semanticContext = null)
        {
            try
            {
                // Step 1: Parse the current selector to extract type and value
                var (locatorType, locatorValue) = ParseLocatorStrategy(_currentStrategy);

                // Step 2: Get the current page HTML content for AI analysis
                // This provides context for the AI to understand the page structure
                var pageSource = await _page.ContentAsync();

                Console.WriteLine($"→ Calling AI to analyze page and suggest selectors for: {locatorType} = '{locatorValue}'");
                if (!string.IsNullOrEmpty(semanticContext))
                {
                    Console.WriteLine($"  Semantic context provided: '{semanticContext}'");
                }

                // Step 3: Call the LLM to analyze the page and suggest alternative selectors
                // The AI examines the page source and suggests multiple selector strategies
                LLMClient client = new LLMClient();
                var suggestedLocators = await GetLocatorsFromLLMs.GetHealedLocator(
                    client,
                    pageSource,
                    locatorType,
                    locatorValue,
                    semanticContext);

                // Step 4: Try to create and store each suggested selector strategy
                // Keep track of how many valid suggestions we received
                int addedCount = 0;

                // Try each selector type that the AI suggested
                // Standard web attributes
                addedCount += TryCreateLocatorStrategy("id", suggestedLocators.id);
                addedCount += TryCreateLocatorStrategy("name", suggestedLocators.name);
                addedCount += TryCreateLocatorStrategy("class", suggestedLocators.className);
                addedCount += TryCreateLocatorStrategy("title", suggestedLocators.title);

                // Selector languages
                addedCount += TryCreateLocatorStrategy("xpath", suggestedLocators.xpath);
                addedCount += TryCreateLocatorStrategy("css", suggestedLocators.cssSelector);

                // Text-based selectors
                addedCount += TryCreateLocatorStrategy("linkText", suggestedLocators.linkText);
                addedCount += TryCreateLocatorStrategy("text", suggestedLocators.text);

                // Playwright-specific selectors
                addedCount += TryCreateLocatorStrategy("role", suggestedLocators.role);
                addedCount += TryCreateLocatorStrategy("testid", suggestedLocators.testId);

                // Input-specific attributes
                addedCount += TryCreateLocatorStrategy("placeholder", suggestedLocators.placeholder);

                // Step 5: Log the results of the AI healing attempt
                Console.WriteLine($"✓ AI healing completed. Added {addedCount} alternative selector(s) to try.");

                // Print all the added Value
                foreach (var kvp in _locatorStrategies)
                {
                    Console.WriteLine($"Locatory Type is : {kvp.Key}, Locator Value is {kvp.Value}");
                }

            }
            catch (Exception ex)
            {
                // Step 6: Handle any errors during AI healing gracefully
                // We don't want AI failures to crash the entire test
                Console.WriteLine($"✗ AI healing failed: {ex.Message}");
                Console.WriteLine($"  Continuing with other healing strategies...");
            }
        }


        /// <summary>
        /// Attempts to create and store a Playwright selector strategy from the given type and value.
        /// Only adds valid, non-empty selector values to the strategies dictionary.
        /// This method delegates to CreatePlaywrightSelector for the actual selector creation.
        /// </summary>
        /// <param name="locatorType">The type of locator (e.g., id, xpath, css).</param>
        /// <param name="locatorValue">The value for the locator.</param>
        /// <returns>1 if the selector was successfully created and added; otherwise, 0.</returns>
        private int TryCreateLocatorStrategy(string locatorType, string locatorValue)
        {
            try
            {
                // Step 1: Use the shared CreatePlaywrightSelector method to convert type and value
                // This eliminates code duplication and ensures consistency
                string? playwrightSelector = CreatePlaywrightSelector(locatorType, locatorValue);

                // Step 2: If a valid selector was created, add it to the strategies dictionary
                if (!string.IsNullOrEmpty(playwrightSelector))
                {
                    _locatorStrategies[locatorType] = playwrightSelector;
                    return 1;  // Indicate success
                }

                // Step 3: Invalid selector - return 0 to indicate failure
                return 0;
            }
            catch (Exception ex)
            {
                // Step 4: Handle any exceptions during selector creation
                Console.WriteLine($"⚠ Failed to create Playwright selector: {locatorType} = '{locatorValue}' - {ex.Message}");
                return 0;
            }
        }


        /// <summary>
        /// Creates a Playwright selector string from a locator type and value.
        /// This is the single source of truth for selector conversion logic.
        /// Used by both TryCreateLocatorStrategy and TryFindWithCachedLocatorAsync.
        /// </summary>
        /// <param name="locatorType">The type of locator (e.g., id, xpath, css, name, className).</param>
        /// <param name="locatorValue">The value for the locator.</param>
        /// <returns>A Playwright selector string, or null if invalid.</returns>
        private string? CreatePlaywrightSelector(string locatorType, string locatorValue)
        {
            // Step 1: Validate input - reject null, empty, or whitespace values
            if (string.IsNullOrWhiteSpace(locatorValue))
            {
                return null;
            }

            // Step 2: Convert type and value to Playwright selector syntax
            // This is the centralized mapping logic used throughout the class
            return locatorType.ToLowerInvariant() switch
            {
                // ID selector: #elementId
                "id" => $"#{locatorValue}",

                // Name attribute: [name='value']
                "name" => $"[name='{locatorValue}']",

                // Class selector: .className (use first class if multiple)
                "class" or "classname" => $".{locatorValue.Split(' ')[0]}",

                // CSS selector: use as-is
                "css" or "cssselector" => locatorValue,

                // XPath: use as-is
                "xpath" => locatorValue,

                // Text content: text=value
                "text" or "linktext" => $"text={locatorValue}",

                // Role-based: role=button
                "role" => $"role={locatorValue}",

                // Data test ID: [data-testid='value']
                "testid" or "data-testid" => $"[data-testid='{locatorValue}']",

                // Placeholder: [placeholder='value']
                "placeholder" => $"[placeholder='{locatorValue}']",

                // Title: [title='value']
                "title" => $"[title='{locatorValue}']",

                // Unknown or unsupported locator type
                _ => null
            };
        }

        /// <summary>
        /// Parses a Playwright selector string to extract its type and value.
        /// This helps identify what kind of selector strategy is being used.
        /// </summary>
        /// <param name="selector">The Playwright selector string to parse.</param>
        /// <returns>A tuple containing the locator type and value.</returns>
        private (string type, string value) ParseLocatorStrategy(string selector)
        {
            // Step 1: Try to identify the selector type based on Playwright syntax patterns

            // ID selector: #elementId
            if (selector.StartsWith("#"))
                return ("id", selector.Substring(1));

            // Class selector: .className
            if (selector.StartsWith("."))
                return ("class", selector.Substring(1));

            // XPath: //tagname or /html/...
            if (selector.StartsWith("//") || selector.StartsWith("/html"))
                return ("xpath", selector);

            // Text content: text=Click me
            if (selector.StartsWith("text="))
                return ("text", selector.Substring(5));

            // Role-based: role=button
            if (selector.StartsWith("role="))
                return ("role", selector.Substring(5));

            // Data test ID: [data-testid='value']
            if (selector.Contains("[data-testid="))
                return ("testid", ExtractAttributeValue(selector, "data-testid"));

            // Placeholder: [placeholder='value']
            if (selector.Contains("[placeholder"))
                return ("placeholder", ExtractAttributeValue(selector, "placeholder"));

            // Name attribute: [name='value']
            if (selector.Contains("[name"))
                return ("name", ExtractAttributeValue(selector, "name"));

            // Step 2: Default to CSS selector if no specific pattern matched
            return ("css", selector);
        }

        /// <summary>
        /// Extracts the value of an attribute from a Playwright attribute selector.
        /// Example: "[data-testid='login-button']" -> "login-button"
        /// </summary>
        /// <param name="selector">The selector containing the attribute.</param>
        /// <param name="attribute">The attribute name to extract.</param>
        /// <returns>The extracted attribute value, or the original selector if extraction fails.</returns>
        private string ExtractAttributeValue(string selector, string attribute)
        {
            // Step 1: Find the attribute in the selector string
            var startIndex = selector.IndexOf($"{attribute}=");
            if (startIndex == -1)
            {
                return selector;
            }

            // Step 2: Skip past the attribute name, equals sign, and opening quote
            startIndex += attribute.Length + 2; // Skip "attribute='"

            // Step 3: Find the closing quote
            var quote = selector[startIndex - 1];  // Get the quote character used (' or ")
            var endIndex = selector.IndexOf(quote, startIndex);

            // Step 4: Extract the value between the quotes
            return endIndex > startIndex
                ? selector.Substring(startIndex, endIndex - startIndex)
                : selector;
        }
    }
}
