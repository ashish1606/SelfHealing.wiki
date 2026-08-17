using Expleo.Playwright.AI.SelfHealing.LLM;
using Microsoft.Playwright;

namespace Expleo.Playwright.AI.SelfHealing.Extensions
{
    /// <summary>
    /// Extension methods for Microsoft.Playwright.IPage and Task&lt;ILocator&gt; that provide AI-powered self-healing capabilities.
    /// These extensions enable automatic locator healing when elements cannot be found with their original selectors,
    /// using AI/LLM to analyze the page and suggest alternative working selectors.
    /// 
    /// Key Features:
    /// - AiFindElementAsync: Main extension method for finding elements with self-healing
    /// - Task&lt;ILocator&gt; extensions: Convenience methods to directly await and interact with locators
    /// - Seamless integration: Works with standard Playwright API patterns
    /// </summary>
    public static class PlaywrightExtensions
    {
        /// <summary>
        /// Finds a web element using AI-powered self-healing strategies when the primary selector fails.
        /// This is the main entry point for self-healing locator functionality in Page Object Models.
        /// 
        /// Usage in Page Objects:
        /// private Task&lt;ILocator&gt; myElement => page.AiFindElementAsync("//div[@id='example']", "description of element");
        /// 
        /// The method automatically:
        /// 1. Tries the original selector first
        /// 2. Checks cache for previously healed selectors
        /// 3. Attempts alternative selector strategies
        /// 4. Uses AI/LLM to analyze page and find element
        /// 5. Caches successful selectors for future use
        /// </summary>
        /// <param name="page">The Playwright IPage instance to search within.</param>
        /// <param name="selector">The primary selector to use (XPath, CSS, text, etc.).</param>
        /// <param name="semanticContext">Optional human-readable description of the element to help AI identify it when healing is needed. 
        /// Example: "submit button on checkout page", "username input field", "product price label".</param>
        /// <returns>A Task that resolves to an ILocator for the found element.</returns>
        /// <exception cref="PlaywrightException">Thrown when the element cannot be found after all healing attempts.</exception>
        /// <example>
        /// <code>
        /// // In a Page Object Model
        /// private Task&lt;ILocator&gt; loginButton => page.AiFindElementAsync(
        ///     "//button[@id='login-btn']",
        ///     "login submit button"
        /// );
        /// 
        /// // Using in an action method
        /// public async Task ClickLogin()
        /// {
        ///     await loginButton.ClickAsync();
        /// }
        /// </code>
        /// </example>
        public static async Task<ILocator> AiFindElementAsync(this IPage page, string selector, string? semanticContext = null)
        {
            SelfHealingLocators selfHealingLocators = new SelfHealingLocators(page, selector);
            return await selfHealingLocators.FindElementAsync(semanticContext: semanticContext);
        }

        /// <summary>
        /// Extension method to click an element represented by a Task&lt;ILocator&gt;.
        /// Automatically awaits the locator task before performing the click action.
        /// </summary>
        /// <param name="locator">The Task&lt;ILocator&gt; to click.</param>
        /// <returns>A Task representing the asynchronous click operation.</returns>
        /// <example>
        /// <code>
        /// private Task&lt;ILocator&gt; submitButton => page.AiFindElementAsync("//button[@type='submit']", "submit button");
        /// 
        /// public async Task SubmitForm()
        /// {
        ///     await submitButton.ClickAsync(); // Direct click without manual await
        /// }
        /// </code>
        /// </example>
        public static async Task ClickAsync(this Task<ILocator> locator)
        {
            var element = await locator;
            await element.ClickAsync();
        }

        /// <summary>
        /// Extension method to fill text into an input element represented by a Task&lt;ILocator&gt;.
        /// Automatically awaits the locator task before performing the fill action.
        /// </summary>
        /// <param name="locator">The Task&lt;ILocator&gt; representing the input element.</param>
        /// <param name="text">The text to fill into the input element.</param>
        /// <returns>A Task representing the asynchronous fill operation.</returns>
        /// <example>
        /// <code>
        /// private Task&lt;ILocator&gt; usernameInput => page.AiFindElementAsync("//input[@id='username']", "username field");
        /// 
        /// public async Task EnterUsername(string username)
        /// {
        ///     await usernameInput.FillAsync(username);
        /// }
        /// </code>
        /// </example>
        public static async Task FillAsync(this Task<ILocator> locator, string text)
        {
            var element = await locator;
            await element.FillAsync(text);
        }

        /// <summary>
        /// Extension method to get the inner text of an element represented by a Task&lt;ILocator&gt;.
        /// Automatically awaits the locator task before retrieving the text.
        /// </summary>
        /// <param name="locator">The Task&lt;ILocator&gt; representing the element to get text from.</param>
        /// <returns>A Task that resolves to the inner text content of the element.</returns>
        /// <example>
        /// <code>
        /// private Task&lt;ILocator&gt; priceLabel => page.AiFindElementAsync("//span[@class='price']", "product price");
        /// 
        /// public async Task&lt;string&gt; GetProductPrice()
        /// {
        ///     return await priceLabel.GetTextAsync();
        /// }
        /// </code>
        /// </example>
        public static async Task<string> GetTextAsync(this Task<ILocator> locator)
        {
            var element = await locator;
            string value = await element.InnerTextAsync();
            return value;
        }
    }
}
