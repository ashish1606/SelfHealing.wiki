using Expleo.Playwright.AI.SelfHealing.Modals;
using System.Text.Encodings.Web;
using System.Text.Json;

namespace Expleo.Playwright.AI.SelfHealing.LLM
{
    /// <summary>
    /// Manages a cache of healed locators, storing and retrieving successful alternative locators for web elements.
    /// The cache persists to a JSON file for reuse across test sessions.
    /// This class implements a simple caching mechanism to avoid repeated AI healing attempts for the same failed locators.
    /// </summary>
    public class LocatorCache
    {
        // Cache file configuration
        private readonly string _cacheFilePath;

        // In-memory cache storage for quick lookups
        private List<HealedLocator> _cache;

        // Constants for better maintainability
        private const string CacheFileName = "healed-locator.json";

        /// <summary>
        /// Initializes a new instance of the LocatorCache class and loads existing cached locators from file.
        /// </summary>
        public LocatorCache()
        {
            // Step 1: Determine the cache file path in the application's base directory
            // This ensures the cache persists across test runs
            _cacheFilePath = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, CacheFileName);

            // Step 2: Load any previously saved healed locators from the JSON file
            // If the file doesn't exist or is invalid, an empty cache is initialized
            _cache = LoadCacheFromFile();
        }

        /// <summary>/// Attempts to retrieve a healed locator from the cache for the specified original locator./// 
        /// </summary>
        /// <param name="originalLocator">
        ///The original locator string to search for in the cache.</param>
        /// <param name="healedLocator">When this method returns, contains the healed locator if found; otherwise, null.
        /// </param>
        /// <returns>True if a healed locator was found in the cache; otherwise, false.</returns>
        public bool TryGetHealedLocator(string originalLocator, out HealedLocator? healedLocator)
        {
            // Step 1: Search the in-memory cache for a matching healed locator
            // This uses LINQ to find the first locator that matches the original locator string
            healedLocator = _cache.FirstOrDefault(locator => locator.OriginalLocator == originalLocator);

            // Step 2: Return true if a match was found, false otherwise
            // The out parameter 'healedLocator' will contain the found locator or null
            return healedLocator != null;
        }

        /// <summary>
        /// Saves or updates a healed locator in the cache and persists it to the JSON file.
        /// If the original locator already exists, it updates the working locator; otherwise, it adds a new entry.
        /// </summary>
        /// <param name="originalLocator">The original locator that failed.</param>
        /// <param name="workingLocatorType">The type of the working locator (e.g., id, xpath, css).</param>
        /// <param name="workingLocatorValue">The value of the working locator that successfully found the element.</param>
        public void SaveHealedLocator(string originalLocator, string workingLocatorType, string workingLocatorValue)
        {
            //Step 1: Check if this original locator already exists in the cache
            // This prevents duplicate entries and allows us to update existing ones
            var existingLocator = _cache.FirstOrDefault(locator => locator.OriginalLocator == originalLocator);

            // Step 2: Determine if we need to update or insert
            if (existingLocator != null)
            {
                // UPDATE PATH: The original locator already exists in cache
                // Update the working locator information with the new successful locator
                existingLocator.WorkingLocatorType = workingLocatorType;
                existingLocator.WorkingLocatorValue = workingLocatorValue;

                // Update the timestamp to track when this locator was last healed
                existingLocator.HealedAt = DateTime.Now;
            }
            else
            {
                // INSERT PATH: This is a new healed locator
                // Create a new HealedLocator object and add it to the cache
                var newHealedLocator = new HealedLocator
                {
                    OriginalLocator = originalLocator,
                    WorkingLocatorType = workingLocatorType,
                    WorkingLocatorValue = workingLocatorValue,
                    HealedAt = DateTime.Now
                };

                // Add the new locator to the in-memory cache
                _cache.Add(newHealedLocator);
            }

            // Step 3: Persist the updated cache to the JSON file
            // This ensures the cache survives across test session
            SaveCacheToFile();
        }

        /// <summary>
        /// Serializes and saves the current cache to a JSON file./// 
        ///</summary>
        private void SaveCacheToFile()
        {
            try
            {
                // Step 1: Serialize the in-memory cache to JSON format
                // WriteIndented = true makes the JSON file human-readable for debugging
                // UnsafeRelaxedJsonEscaping prevents unnecessary escaping of characters like single quotes
                var jsonContent = JsonSerializer.Serialize(_cache, new JsonSerializerOptions
                {
                    WriteIndented = true,  // Pretty-print the JSON for readability
                    Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping  // Don't escape single quotes and other safe characters

                });


                // Step 2: Write the JSON content to the cache file
                // This overwrites any existing file content
                File.WriteAllText(_cacheFilePath, jsonContent);

                // Step 3: Log success message for debugging/monitoring purposes
                Console.WriteLine($"Cache successfully saved to: {_cacheFilePath}");
            }
            catch (Exception ex)
            {
                // Step 4: Handle any file I/O errors gracefully// Log the error but don't throw - failing to save cache shouldn't break testsConsole.WriteLine($"Failed to save cache to file: {ex.Message}");
                Console.WriteLine($"Stack trace: {ex.StackTrace}");
            }
        }

        ///<summary>
        ///Loads and deserializes the cache from the JSON file. 
        ///Returns an empty list if the file doesn't exist or loading fails.
        ///</summary>
        ///<returns>A list of healed locators loaded from the file, or an empty list if loading fails.</returns>
        private List<HealedLocator> LoadCacheFromFile()
        {
            try
            {
                // Step 1: Check if the cache file exists
                // If it doesn't exist (first run), we'll return an empty cache
                if (File.Exists(_cacheFilePath))
                {
                    // Step 2: Read the JSON content from the file
                    var jsonContent = File.ReadAllText(_cacheFilePath);

                    // Step 3: Deserialize the JSON content back to a list of HealedLocator objects
                    var deserializedCache = JsonSerializer.Deserialize<List<HealedLocator>>(jsonContent);

                    // Step 4: Return the deserialized cache, or empty list if deserialization returned null
                    // The null-coalescing operator (??) ensures we always return a valid list
                    return deserializedCache ?? new List<HealedLocator>();
                }

                // Step 5: File doesn't exist - return empty cache for first-time initialization
                Console.WriteLine($"Cache file not found at: {_cacheFilePath}. Starting with empty cache.");
            }
            catch (Exception ex)
            {
                // Step 6: Handle any file I/O or deserialization errors// Log the error but continue with an empty cache rather than crashingConsole.WriteLine($"Failed to load cache from file: {ex.Message}");
                Console.WriteLine($"Stack trace: {ex.StackTrace}");
                Console.WriteLine("Starting with empty cache.");
            }

            // Step 7: Return empty cache as fallback
            // This is reached when file doesn't exist or an error occurred
            return new List<HealedLocator>();
        }
    }
}
