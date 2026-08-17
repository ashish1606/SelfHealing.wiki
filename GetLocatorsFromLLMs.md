using Expleo.Playwright.AI.SelfHealing.Modals;
using System;
using System.Collections.Generic;
using System.Text;
using System.Text.Json;

namespace Expleo.Playwright.AI.SelfHealing.LLM
{
    /// <summary>
    /// Provides methods to get healed locators from Language Learning Models (LLMs) for Playwright selectors.
    /// </summary>
    public static class GetLocatorsFromLLMs
    {
        /// <summary>
        /// Uses an LLM to analyze the page source and suggest alternative selectors for a web element that cannot be found with its original selector.
        /// </summary>
        /// /// <param name="client">The LLM client used to communicate with the language model.</param>
        /// <param name="pageSource">The HTML source code of the web page.</param>
        /// <param name="locatorType">The type of the original locator (e.g., id, xpath, css).</param>
        /// <param name="originalLocator">The original locator value that failed to find the element.</param>
        /// <param name="semanticContext">Optional semantic description of the element to help the LLM understand what element to find.</param>
        /// <returns>A task that returns a LocatorSuggestions object containing alternative locator strategies, or null if no suggestions could be generated.
        /// </returns>
        public static async Task<LocatorSuggestions?> GetHealedLocator(
        LLMClient client,
                string pageSource,
                string locatorType,
                string originalLocator,
                string? semanticContext = null)
        {
            // Step 1: Build the element description based on whether semantic context is provided
            // If semantic context is available, use it as the primary description
            // Otherwise, fall back to the technical locator type and value
            var elementDescription = string.IsNullOrWhiteSpace(semanticContext)
                ? $"element with locatorType: {locatorType} and locator: {originalLocator}" : $"'{semanticContext}' (Original locator: {locatorType}={originalLocator})";

            // Step 2: Construct the prompt for the LLM
            // This prompt asks the AI to analyze the page and suggest alternative selectors
            // The prompt is carefully crafted to:
            // - Explain the problem (element not found)
            // - Provide context (original locator and semantic meaning)
            // - Request specific output format (JSON with all selector types)
            // - Emphasize robust selector strategies (role, testId over className)
            var prompt = $@"
            You are helping to locate a web element in a Playwright test that cannot be found with its original selector.

            Element you are looking for: {elementDescription}
            The original selector is no longer working. This could be because:
            -The selector value has changed (e.g., ID renamed, class modified)
            -The element structure has changed
            - The element has been moved in the DOM

            Your task: Analyze the page source below and find the element that matches the purpose described above.
            Then suggest alternative Playwright-compatible selectors that would work to find this element.

            CRITICAL INSTRUCTIONS:
            1.Use the friendly name/description to understand WHAT element you're looking for
            2. Look for elements that serve the same purpose, even if IDs/classes are completely different
            3. Return ONLY a valid JSON object with these keys:
               -id: The id attribute value (if available)
               - name: The name attribute value (if available)
               - xpath: XPath expression to locate the element
               - cssSelector: CSS selector to locate the element
               - className: The class attribute value(if available)
               -linkText: The exact link text or visible text content (if it's a link or button)
               - role: ARIA role attribute (Playwright role selector, e.g., 'button', 'textbox', 'link')
               - testId: data - testid or data-test attribute value (if available)
               - placeholder: placeholder attribute value (for input fields)
               - text: Visible text content of the element
               - title: title attribute value (if available)
            4. Each key should contain a working locator value, or an empty string if not applicable
            5. Prefer robust selectors (role, testId, id, name, xpath, cssSelector) over fragile ones (className)
            6. Do not include any text before or after the JSON object
            7. Do not include explanations, comments, or markdown code blocks

            Expected JSON format:
           {{
              ""id"": ""value or empty string"",
              ""name"": ""value or empty string"",
              ""xpath"": ""value or empty string"",
              ""cssSelector"": ""value or empty string"",
              ""className"": ""value or empty string"",
              ""linkText"": ""value or empty string"",
              ""role"": ""value or empty string"",
              ""testId"": ""value or empty string"",
              ""placeholder"": ""value or empty string"",
              ""text"": ""value or empty string"",
              ""title"": ""value or empty string""
           }}
           
        Page source(truncated): {pageSource}
          ";

            // Step 3: Send the prompt to the LLM and get the response
            // The LLM will analyze the page source and return suggested selectors
            var response = await client.GetCompletionAsync(prompt);
            Console.WriteLine("Response From LLM is :" + response);
            // Step 4: Deserialize the JSON response into a LocatorSuggestions object
            // If deserialization fails, return null to indicate no valid suggestions
            return JsonSerializer.Deserialize<LocatorSuggestions>(response) ?? null;
        }
    }
}
