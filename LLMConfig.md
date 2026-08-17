namespace Expleo.Playwright.AI.SelfHealing.Modals
{
    /// <summary>
    /// Configuration settings for Language Learning Model (LLM) client connections.
    /// This class contains all necessary settings to connect to either local or cloud-based LLM providers.
    /// </summary>
    public class LLMConfig
    {
        /// <summary>
        /// Gets or sets the LLM provider name (e.g., "OpenAI" for OpenAI API or "Local" for local models like Ollama).
        /// </summary>
        public string Provider { get; set; } = "OpenAI";

        /// <summary>
        /// Gets or sets the API key for authentication with the LLM provider.
        /// Required for OpenAI, not needed for local providers./// 
        /// </summary>
        public string ApiKey { get; set; } = string.Empty;

        /// <summary>
        /// Gets or sets the base URL for the LLM API endpoint.
        /// Default: "http://localhost:11434" for local Ollama, or "https://api.openai.com" for OpenAI.
        /// </summary>
        public string BaseUrl { get; set; } = "https://api.openai.com";

        /// <summary>
        /// Gets or sets the name of the LLM model to use.
        /// Examples: "llama3.2" for local Ollama, "gpt-4o-mini" for OpenAI.
        /// </summary>
        public string Model { get; set; } = "gpt-4o-mini";

        /// <summary>
        /// Gets or sets the temperature parameter for controlling response randomness (0.0 to 1.0).
        /// Lower values (e.g., 0.1) make responses more focused and deterministic.
        /// Higher values (e.g., 0.9) make responses more creative and varied.
        /// </summary>
        public double Temperature { get; set; } = 0.1;

        /// <summary>
        /// Gets or sets the maximum number of tokens in the LLM response.
        /// Limits the length of generated text. Default: 1000 tokens.
        /// </summary>
        public int MaxTokens { get; set; } = 1000;
    }
}
