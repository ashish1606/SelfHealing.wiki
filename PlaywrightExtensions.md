using System;
using System.Collections.Generic;
using System.Text;

namespace Expleo.Playwright.AI.SelfHealing.Extensions
{
    public static class PlaywrightExtensions
    {
        public static async Task<ILocator> AiFindElementAsync(this IPage page, string selector, string? semanticContext = null)
        {
            SelfHealingLocators selfHealingLocators = new SelfHealingLocators(page, selector);
            return await selfHealingLocators.FindElementAsync(semanticContext: semanticContext);
        }

        public static async Task ClickAsync(this Task<ILocator> locator)
        {
            var element = await locator;
            await element.ClickAsync();
        }

        public static async Task FillAsync(this Task<ILocator> locator, string text)
        {
            var element = await locator;
            await element.FillAsync(text);
        }

        public static async Task<string> GetTextAsync(this Task<ILocator> locator)
        {
            var element = await locator;
            string value = await element.InnerTextAsync();
            return value;
        }
    }
}
