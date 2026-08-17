namespace Expleo.Playwright.AI.SelfHealing.Modals
{
    /// <summary>
    /// Represents a healed web element locator with information about the original failed locator and the working alternative.
    /// This model is used to persist successful locator healing results to cache for future test runs.
    /// </summary>
    public class HealedLocator
    {

        /// <summary>
        /// Gets or sets the original locator string that failed to find the element.
        /// </summary>
        public string OriginalLocator { get; set; } = string.Empty;


        /// <summary>
        /// Gets or sets the type of the working locator (e.g., id, xpath, css).
        /// </summary>
        public string WorkingLocatorType { get; set; } = string.Empty;


        /// <summary>
        /// Gets or sets the value of the working locator that successfully found the element.
        /// </summary>
        public string WorkingLocatorValue { get; set; } = string.Empty;


        /// <summary>
        /// Gets or sets the date and time when the locator was healed.
        /// </summary>
        public DateTime HealedAt { get; set; } = DateTime.Now;

    }
}

