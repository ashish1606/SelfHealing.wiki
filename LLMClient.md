using Expleo.Playwright.AI.SelfHealing.Modals;
using System;
using System.Collections.Generic;
using System.Text;
using System.Text.Json;

namespace Expleo.Playwright.AI.SelfHealing.LLM
{
    /// <summary>
    /// Client for interacting with Language Learning Model (LLM) providers like OpenAI and local models.
    /// Supports multiple configuration methods: JSON file, code-based, and environment variables.
    /// </summary>
    public class LLMClient
    {
        private readonly HttpClient _httpClient;
        private readonly LLMConfig _llmConfig;

        /// <summary>
        /// Initializes a new instance of LLMClient by reading configuration from appsetting.json file.
        /// This is the default constructor for backward compatibility.
        /// </summary>
        /// <exception cref="FileNotFoundException">Thrown when appsetting.json is not found.</exception>
        /// <exception cref="InvalidOperationException">Thrown when configuration is invalid.</exception>
        public LLMClient()
        {
            _httpClient = new HttpClient();
            _llmConfig = ReadJsonFile();
            ValidateConfig();
        }

        /// <summary>
        /// Initializes a new instance of LLMClient with a provided configuration object.
        /// This constructor is recommended for NuGet package users who want to configure via code.
        /// </summary>
        /// <param name="config">The LLM configuration to use.</param>
        /// <exception cref="ArgumentNullException">Thrown when config is null.</exception>
        /// <exception cref="InvalidOperationException">Thrown when configuration is invalid.</exception>
        /// <example>
        /// <code>
        /// var config = new LLMConfig 
        /// { 
        ///     Provider = "OpenAI",
        ///     ApiKey = "your-api-key",
        ///     Model = "gpt-4o-mini"
        /// };
        /// var client = new LLMClient(config);
        /// </code>
        /// </example>
        public LLMClient(LLMConfig config)
        {
            _httpClient = new HttpClient();
            _llmConfig = config ?? throw new ArgumentNullException(nameof(config), "LLM configuration cannot be null");
            ValidateConfig();
        }

        /// <summary>
        /// Initializes a new instance of LLMClient by reading configuration from a custom file path.
        /// </summary>
        /// <param name="configFilePath">The path to the JSON configuration file.</param>
        /// <exception cref="ArgumentException">Thrown when configFilePath is null or empty.</exception>
        /// <exception cref="FileNotFoundException">Thrown when the configuration file is not found.</exception>
        /// <exception cref="InvalidOperationException">Thrown when configuration is invalid.</exception>
        public LLMClient(string configFilePath)
        {
            if (string.IsNullOrWhiteSpace(configFilePath))
                throw new ArgumentException("Configuration file path cannot be null or empty", nameof(configFilePath));

            _httpClient = new HttpClient();
            _llmConfig = ReadJsonFile(configFilePath);
            ValidateConfig();
        }

        /// <summary>
        /// Creates an LLMClient instance configured from environment variables.
        /// This is the recommended approach for CI/CD pipelines and production environments.
        /// </summary>
        /// <returns>A new LLMClient instance configured from environment variables.</returns>
        /// <exception cref="InvalidOperationException">Thrown when required environment variables are not set.</exception>
        /// <remarks>
        /// Required environment variables:
        /// - OPENAI_API_KEY or LLM_API_KEY: The API key for the LLM provider
        /// 
        /// Optional environment variables:
        /// - LLM_PROVIDER: Provider name (default: "OpenAI")
        /// - LLM_BASE_URL: Base URL for the API (default: "https://api.openai.com")
        /// - LLM_MODEL: Model name (default: "gpt-4o-mini")
        /// - LLM_TEMPERATURE: Temperature setting (default: 0.1)
        /// - LLM_MAX_TOKENS: Maximum tokens (default: 1000)
        /// </remarks>
        /// <example>
        /// <code>
        /// // Set environment variable: $env:OPENAI_API_KEY="sk-..."
        /// var client = LLMClient.FromEnvironment();
        /// </code>
        /// </example>
        public static LLMClient FromEnvironment()
        {
            var apiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY")
                      ?? Environment.GetEnvironmentVariable("LLM_API_KEY");

            if (string.IsNullOrWhiteSpace(apiKey))
            {
                throw new InvalidOperationException(
                    "API key not found in environment variables. " +
                    "Please set either OPENAI_API_KEY or LLM_API_KEY environment variable."
                );
            }

            var config = new LLMConfig
            {
                Provider = Environment.GetEnvironmentVariable("LLM_PROVIDER") ?? "OpenAI",
                ApiKey = apiKey,
                BaseUrl = Environment.GetEnvironmentVariable("LLM_BASE_URL") ?? "https://api.openai.com",
                Model = Environment.GetEnvironmentVariable("LLM_MODEL") ?? "gpt-4o-mini",
                Temperature = ParseDouble(Environment.GetEnvironmentVariable("LLM_TEMPERATURE"), 0.1),
                MaxTokens = ParseInt(Environment.GetEnvironmentVariable("LLM_MAX_TOKENS"), 1000)
            };

            return new LLMClient(config);
        }

        /// <summary>
        /// Validates the LLM configuration to ensure all required fields are set.
        /// </summary>
        /// <exception cref="InvalidOperationException">Thrown when configuration is invalid.</exception>
        private void ValidateConfig()
        {
            if (string.IsNullOrWhiteSpace(_llmConfig.Provider))
                throw new InvalidOperationException("LLM Provider must be specified");

            if (string.IsNullOrWhiteSpace(_llmConfig.Model))
                throw new InvalidOperationException("LLM Model must be specified");

            if (string.IsNullOrWhiteSpace(_llmConfig.BaseUrl))
                throw new InvalidOperationException("LLM BaseUrl must be specified");

            // API key is required for OpenAI
            if (_llmConfig.Provider.Equals("OpenAI", StringComparison.OrdinalIgnoreCase))
            {
                if (string.IsNullOrWhiteSpace(_llmConfig.ApiKey))
                {
                    throw new InvalidOperationException(
                        "API Key is required for OpenAI provider. " +
                        "Please provide the API key in your configuration or set the OPENAI_API_KEY environment variable."
                    );
                }
            }

            // Validate temperature range
            if (_llmConfig.Temperature < 0 || _llmConfig.Temperature > 2)
                throw new InvalidOperationException("Temperature must be between 0 and 2");

            // Validate max tokens
            if (_llmConfig.MaxTokens < 1)
                throw new InvalidOperationException("MaxTokens must be greater than 0");
        }

        private static double ParseDouble(string? value, double defaultValue)
        {
            return double.TryParse(value, out var result) ? result : defaultValue;
        }

        private static int ParseInt(string? value, int defaultValue)
        {
            return int.TryParse(value, out var result) ? result : defaultValue;
        }

        public async Task<string> CallLocalLLMAsync(string prompt)
        {
            var requestBody = new
            {
                model = _llmConfig.Model,
                prompt = prompt,
                stream = false,
                options = new { temperature = _llmConfig.Temperature }
            };

            var json = JsonSerializer.Serialize(requestBody);
            var content = new StringContent(json, Encoding.UTF8, "application/json");

            var response = await _httpClient.PostAsync($"{_llmConfig.BaseUrl}/api/generate", content);

            response.EnsureSuccessStatusCode();

            var responseText = await response.Content.ReadAsStringAsync();
            var jsonResponse = JsonSerializer.Deserialize<JsonElement>(responseText);

            return jsonResponse.GetProperty("response").GetString() ?? string.Empty;

        }

        public async Task<string> CallOpenAIAsync(string prompt)
        {
            var requestBody = new
            {
                model = _llmConfig.Model,
                messages = new[] { new { role = "user", content = prompt } },
                temperature = _llmConfig.Temperature,
                max_tokens = _llmConfig.MaxTokens
            };

            var json = JsonSerializer.Serialize(requestBody);
            var content = new StringContent(json, Encoding.UTF8, "application/json");

            //Add the authorization header with the openai API Key
            _httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {_llmConfig.ApiKey}");

            var response = await _httpClient.PostAsync($"{_llmConfig.BaseUrl}/v1/chat/completions", content);

            response.EnsureSuccessStatusCode();

            var responseText = await response.Content.ReadAsStringAsync();
            var jsonResponse = JsonSerializer.Deserialize<JsonElement>(responseText);

            return jsonResponse.GetProperty("choices")
                .EnumerateArray()
                .First()
                .GetProperty("message")
                .GetProperty("content")
                .GetString() ?? string.Empty;

        }

        public async Task<string> GetCompletionAsync(string prompt)
        {
            return _llmConfig.Provider.ToLower() switch
            {
                "openai" => await CallOpenAIAsync(prompt),
                "local" => await CallLocalLLMAsync(prompt),
                _ => throw new NotSupportedException($"Provider {_llmConfig.Provider} is not supported")
            };
        }


        /// <summary>
        /// Reads and deserializes LLM configuration from a JSON file.
        /// </summary>
        /// <param name="filePath">Optional custom file path. If null, uses default appsetting.json location.</param>
        /// <returns>The deserialized LLMConfig object.</returns>
        /// <exception cref="FileNotFoundException">Thrown when the configuration file is not found.</exception>
        /// <exception cref="InvalidOperationException">Thrown when JSON deserialization fails.</exception>
        public LLMConfig ReadJsonFile(string? filePath = null)
        {
            try
            {
                filePath ??= Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "appsetting.json");

                if (!File.Exists(filePath))
                {
                    throw new FileNotFoundException(
                        $"LLM configuration file not found at: {filePath}\n\n" +
                        $"To fix this:\n" +
                        $"1. Create appsetting.json in your output directory\n" +
                        $"2. Use LLMClient(LLMConfig) constructor with code-based configuration\n" +
                        $"3. Use LLMClient.FromEnvironment() with environment variables\n" +
                        $"4. Copy appsetting.template.json to appsetting.json and fill in your API key",
                        filePath
                    );
                }

                string jsonData = File.ReadAllText(filePath);

                if (string.IsNullOrWhiteSpace(jsonData))
                    throw new InvalidOperationException($"Configuration file is empty: {filePath}");

                var config = JsonSerializer.Deserialize<LLMConfig>(jsonData);

                if (config == null)
                    throw new InvalidOperationException("Failed to deserialize LLM configuration from JSON");

                Console.WriteLine($"✓ LLM configuration loaded successfully from: {filePath}");
                Console.WriteLine($"  Provider: {config.Provider}");
                Console.WriteLine($"  Model: {config.Model}");
                Console.WriteLine($"  BaseUrl: {config.BaseUrl}");

                return config;
            }
            catch (JsonException ex)
            {
                throw new InvalidOperationException(
                    $"Invalid JSON format in configuration file: {filePath}\n" +
                    $"Error: {ex.Message}\n" +
                    $"Please ensure the file contains valid JSON.",
                    ex
                );
            }
            catch (Exception ex) when (ex is not FileNotFoundException && ex is not InvalidOperationException)
            {
                throw new InvalidOperationException(
                    $"Error reading LLM configuration file: {filePath}\n" +
                    $"Error: {ex.Message}",
                    ex
                );
            }
        }
    }
}
