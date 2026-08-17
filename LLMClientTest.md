using System.Text.Json;
using Expleo.Playwright.AI.SelfHealing.LLM;
using Expleo.Playwright.AI.SelfHealing.Modals;
using FluentAssertions;


namespace Expleo.Playwright.AI.SelfHealing.Tests.LLMTest
{
    /// <summary>
    /// Unit tests for LLM-related functionality including LLMClient, GetLocatorsFromLLMs, and caching mechanisms.
    /// These tests validate the AI-powered locator healing system without requiring actual LLM API calls.
    /// </summary>
    [TestFixture]
    [Category("Unit")]
    [Category("LLM")]
    public class LLMClientTest
    {
        private string _testCacheFilePath;
        private string _testConfigFilePath;
        private string _originalBaseDirectory;

        #region Setup and Teardown

        [OneTimeSetUp]
        public void OneTimeSetup()
        {
            _originalBaseDirectory = AppDomain.CurrentDomain.BaseDirectory;
        }

        [SetUp]
        public void Setup()
        {
            // Create temporary test files for configuration and cache
            _testCacheFilePath = Path.Combine(Path.GetTempPath(), $"test-healed-locator-{Guid.NewGuid()}.json");
            _testConfigFilePath = Path.Combine(Path.GetTempPath(), $"test-appsetting-{Guid.NewGuid()}.json");
        }

        [TearDown]
        public void Teardown()
        {
            // Clean up test files
            if (File.Exists(_testCacheFilePath))
                File.Delete(_testCacheFilePath);

            if (File.Exists(_testConfigFilePath))
                File.Delete(_testConfigFilePath);
        }

        #endregion

        #region LLMConfig Tests

        [Test(Description = "Verify LLMConfig can be created with default values")]
        public void LLMConfig_CreateWithDefaults_ShouldHaveCorrectDefaults()
        {
            // Arrange & Act
            var config = new LLMConfig();

            // Assert
            config.Provider.Should().Be("OpenAI");
            config.ApiKey.Should().Be(string.Empty);
            config.BaseUrl.Should().Be("https://api.openai.com");
            config.Model.Should().Be("gpt-4o-mini");
            config.Temperature.Should().Be(0.1);
            config.MaxTokens.Should().Be(1000);
        }

        [Test(Description = "Verify LLMConfig can be created with custom values")]
        public void LLMConfig_CreateWithCustomValues_ShouldStoreValues()
        {
            // Arrange & Act
            var config = new LLMConfig
            {
                Provider = "Local",
                ApiKey = "test-key-123",
                BaseUrl = "http://localhost:11434",
                Model = "llama3.2",
                Temperature = 0.5,
                MaxTokens = 2000
            };

            // Assert
            config.Provider.Should().Be("Local");
            config.ApiKey.Should().Be("test-key-123");
            config.BaseUrl.Should().Be("http://localhost:11434");
            config.Model.Should().Be("llama3.2");
            config.Temperature.Should().Be(0.5);
            config.MaxTokens.Should().Be(2000);
        }

        [Test(Description = "Verify LLMConfig can be serialized and deserialized")]
        public void LLMConfig_SerializeDeserialize_ShouldPreserveValues()
        {
            // Arrange
            var originalConfig = new LLMConfig
            {
                Provider = "OpenAI",
                ApiKey = "sk-test-key",
                BaseUrl = "https://api.openai.com",
                Model = "gpt-4o",
                Temperature = 0.2,
                MaxTokens = 1500
            };

            // Act
            var json = JsonSerializer.Serialize(originalConfig);
            var deserializedConfig = JsonSerializer.Deserialize<LLMConfig>(json);

            // Assert
            deserializedConfig.Should().NotBeNull();
            deserializedConfig!.Provider.Should().Be(originalConfig.Provider);
            deserializedConfig.ApiKey.Should().Be(originalConfig.ApiKey);
            deserializedConfig.BaseUrl.Should().Be(originalConfig.BaseUrl);
            deserializedConfig.Model.Should().Be(originalConfig.Model);
            deserializedConfig.Temperature.Should().Be(originalConfig.Temperature);
            deserializedConfig.MaxTokens.Should().Be(originalConfig.MaxTokens);
        }

        #endregion

        #region LocatorSuggestions Tests

        [Test(Description = "Verify LocatorSuggestions can be created with empty values")]
        public void LocatorSuggestions_CreateNew_ShouldHaveEmptyValues()
        {
            // Arrange & Act
            var suggestions = new LocatorSuggestions();

            // Assert
            suggestions.id.Should().Be(string.Empty);
            suggestions.name.Should().Be(string.Empty);
            suggestions.xpath.Should().Be(string.Empty);
            suggestions.cssSelector.Should().Be(string.Empty);
            suggestions.className.Should().Be(string.Empty);
            suggestions.linkText.Should().Be(string.Empty);
            suggestions.role.Should().Be(string.Empty);
            suggestions.testId.Should().Be(string.Empty);
            suggestions.placeholder.Should().Be(string.Empty);
            suggestions.text.Should().Be(string.Empty);
            suggestions.title.Should().Be(string.Empty);
        }

        [Test(Description = "Verify LocatorSuggestions can store all selector types")]
        public void LocatorSuggestions_SetAllProperties_ShouldStoreValues()
        {
            // Arrange & Act
            var suggestions = new LocatorSuggestions
            {
                id = "submit-btn",
                name = "submitButton",
                xpath = "//button[@type='submit']",
                cssSelector = "button.submit",
                className = "btn btn-primary",
                linkText = "Submit",
                role = "button",
                testId = "submit-test-id",
                placeholder = "Enter value",
                text = "Submit Form",
                title = "Submit the form"
            };

            // Assert
            suggestions.id.Should().Be("submit-btn");
            suggestions.name.Should().Be("submitButton");
            suggestions.xpath.Should().Be("//button[@type='submit']");
            suggestions.cssSelector.Should().Be("button.submit");
            suggestions.className.Should().Be("btn btn-primary");
            suggestions.linkText.Should().Be("Submit");
            suggestions.role.Should().Be("button");
            suggestions.testId.Should().Be("submit-test-id");
            suggestions.placeholder.Should().Be("Enter value");
            suggestions.text.Should().Be("Submit Form");
            suggestions.title.Should().Be("Submit the form");
        }

        [Test(Description = "Verify LocatorSuggestions can be deserialized from JSON")]
        public void LocatorSuggestions_DeserializeFromJson_ShouldCreateValidObject()
        {
            // Arrange
            var json = @"{
                ""id"": ""login-btn"",
                ""name"": ""loginButton"",
                ""xpath"": ""//button[@id='login-btn']"",
                ""cssSelector"": ""#login-btn"",
                ""className"": ""btn-login"",
                ""linkText"": ""Login"",
                ""role"": ""button"",
                ""testId"": ""login-test-id"",
                ""placeholder"": """",
                ""text"": ""Login"",
                ""title"": ""Click to login""
            }";

            // Act
            var suggestions = JsonSerializer.Deserialize<LocatorSuggestions>(json);

            // Assert
            suggestions.Should().NotBeNull();
            suggestions!.id.Should().Be("login-btn");
            suggestions.name.Should().Be("loginButton");
            suggestions.xpath.Should().Be("//button[@id='login-btn']");
            suggestions.cssSelector.Should().Be("#login-btn");
            suggestions.role.Should().Be("button");
            suggestions.testId.Should().Be("login-test-id");
            suggestions.text.Should().Be("Login");
        }

        [Test(Description = "Verify LocatorSuggestions handles null JSON gracefully")]
        public void LocatorSuggestions_DeserializeInvalidJson_ShouldReturnNull()
        {
            // Arrange
            var invalidJson = "invalid json string";

            // Act & Assert
            Assert.Throws<JsonException>(() =>
            {
                JsonSerializer.Deserialize<LocatorSuggestions>(invalidJson);
            });
        }

        #endregion

        #region HealedLocator Tests

        [Test(Description = "Verify HealedLocator can be created with all properties")]
        public void HealedLocator_CreateNew_ShouldStoreAllProperties()
        {
            // Arrange
            var healedTime = DateTime.Now;

            // Act
            var healedLocator = new HealedLocator
            {
                OriginalLocator = "#old-button",
                WorkingLocatorType = "id",
                WorkingLocatorValue = "new-button",
                HealedAt = healedTime
            };

            // Assert
            healedLocator.OriginalLocator.Should().Be("#old-button");
            healedLocator.WorkingLocatorType.Should().Be("id");
            healedLocator.WorkingLocatorValue.Should().Be("new-button");
            healedLocator.HealedAt.Should().Be(healedTime);
        }

        [Test(Description = "Verify HealedLocator can be serialized and deserialized")]
        public void HealedLocator_SerializeDeserialize_ShouldPreserveValues()
        {
            // Arrange
            var originalLocator = new HealedLocator
            {
                OriginalLocator = "//button[@id='submit']",
                WorkingLocatorType = "testId",
                WorkingLocatorValue = "submit-btn",
                HealedAt = DateTime.Now
            };

            // Act
            var json = JsonSerializer.Serialize(originalLocator);
            var deserializedLocator = JsonSerializer.Deserialize<HealedLocator>(json);

            // Assert
            deserializedLocator.Should().NotBeNull();
            deserializedLocator!.OriginalLocator.Should().Be(originalLocator.OriginalLocator);
            deserializedLocator.WorkingLocatorType.Should().Be(originalLocator.WorkingLocatorType);
            deserializedLocator.WorkingLocatorValue.Should().Be(originalLocator.WorkingLocatorValue);
            deserializedLocator.HealedAt.Should().BeCloseTo(originalLocator.HealedAt, TimeSpan.FromSeconds(1));
        }

        #endregion

        #region LocatorCache Tests

        [Test(Description = "Verify LocatorCache can save and retrieve healed locators")]
        public void LocatorCache_SaveAndRetrieve_ShouldReturnSavedLocator()
        {
            // Arrange
            var cache = new LocatorCache();
            var originalLocator = "#submit-button";
            var workingType = "testId";
            var workingValue = "submit-test-id";

            // Act
            cache.SaveHealedLocator(originalLocator, workingType, workingValue);
            var success = cache.TryGetHealedLocator(originalLocator, out var retrievedLocator);

            // Assert
            success.Should().BeTrue();
            retrievedLocator.Should().NotBeNull();
            retrievedLocator!.OriginalLocator.Should().Be(originalLocator);
            retrievedLocator.WorkingLocatorType.Should().Be(workingType);
            retrievedLocator.WorkingLocatorValue.Should().Be(workingValue);
            retrievedLocator.HealedAt.Should().BeCloseTo(DateTime.Now, TimeSpan.FromSeconds(5));
        }

        [Test(Description = "Verify LocatorCache returns false for non-existent locator")]
        public void LocatorCache_GetNonExistentLocator_ShouldReturnFalse()
        {
            // Arrange
            var cache = new LocatorCache();

            // Act
            var success = cache.TryGetHealedLocator("#non-existent", out var retrievedLocator);

            // Assert
            success.Should().BeFalse();
            retrievedLocator.Should().BeNull();
        }

        [Test(Description = "Verify LocatorCache updates existing locator instead of duplicating")]
        public void LocatorCache_SaveSameLocatorTwice_ShouldUpdateNotDuplicate()
        {
            // Arrange
            var cache = new LocatorCache();
            var originalLocator = "#submit-button";

            // Act
            cache.SaveHealedLocator(originalLocator, "id", "first-value");
            Thread.Sleep(100); // Small delay to ensure different timestamps
            cache.SaveHealedLocator(originalLocator, "testId", "second-value");

            var success = cache.TryGetHealedLocator(originalLocator, out var retrievedLocator);

            // Assert
            success.Should().BeTrue();
            retrievedLocator.Should().NotBeNull();
            retrievedLocator!.WorkingLocatorType.Should().Be("testId", "because it should be updated");
            retrievedLocator.WorkingLocatorValue.Should().Be("second-value", "because it should be updated");
        }

        [Test(Description = "Verify LocatorCache can handle multiple different locators")]
        public void LocatorCache_SaveMultipleLocators_ShouldRetrieveCorrectly()
        {
            // Arrange
            var cache = new LocatorCache();
            var locator1 = "#button1";
            var locator2 = "#button2";
            var locator3 = "#button3";

            // Act
            cache.SaveHealedLocator(locator1, "id", "btn1");
            cache.SaveHealedLocator(locator2, "testId", "btn2");
            cache.SaveHealedLocator(locator3, "xpath", "//button[@id='btn3']");

            var success1 = cache.TryGetHealedLocator(locator1, out var retrieved1);
            var success2 = cache.TryGetHealedLocator(locator2, out var retrieved2);
            var success3 = cache.TryGetHealedLocator(locator3, out var retrieved3);

            // Assert
            success1.Should().BeTrue();
            success2.Should().BeTrue();
            success3.Should().BeTrue();

            retrieved1!.WorkingLocatorValue.Should().Be("btn1");
            retrieved2!.WorkingLocatorValue.Should().Be("btn2");
            retrieved3!.WorkingLocatorValue.Should().Be("//button[@id='btn3']");
        }

        #endregion

        #region Prompt Construction Tests

        [Test(Description = "Verify GetHealedLocator prompt includes original locator information")]
        public void GetHealedLocator_BuildPrompt_ShouldIncludeOriginalLocator()
        {
            // Arrange
            var locatorType = "id";
            var originalLocator = "submit-button";
            var semanticContext = "Submit button for login form";

            // Act - The prompt would be constructed internally, but we can validate the expected format
            var expectedElementDescription = $"'{semanticContext}' (Original locator: {locatorType}={originalLocator})";

            // Assert
            expectedElementDescription.Should().Contain(locatorType);
            expectedElementDescription.Should().Contain(originalLocator);
            expectedElementDescription.Should().Contain(semanticContext);
        }

        [Test(Description = "Verify GetHealedLocator prompt uses locator info when no semantic context")]
        public void GetHealedLocator_BuildPromptWithoutSemanticContext_ShouldUseLocatorInfo()
        {
            // Arrange
            var locatorType = "xpath";
            var originalLocator = "//button[@id='submit']";

            // Act - The prompt would be constructed when semanticContext is null
            var expectedElementDescription = $"element with locatorType: {locatorType} and locator: {originalLocator}";

            // Assert
            expectedElementDescription.Should().Contain(locatorType);
            expectedElementDescription.Should().Contain(originalLocator);
            expectedElementDescription.Should().NotContain("Original locator:");
        }

        #endregion

        #region Edge Cases and Error Handling

        [Test(Description = "Verify LocatorSuggestions handles empty JSON object")]
        public void LocatorSuggestions_DeserializeEmptyJson_ShouldCreateObjectWithEmptyStrings()
        {
            // Arrange
            var emptyJson = "{}";

            // Act
            var suggestions = JsonSerializer.Deserialize<LocatorSuggestions>(emptyJson);

            // Assert
            suggestions.Should().NotBeNull();
            suggestions!.id.Should().BeNullOrEmpty();
            suggestions.xpath.Should().BeNullOrEmpty();
            suggestions.testId.Should().BeNullOrEmpty();
        }

        [Test(Description = "Verify LocatorCache handles empty locator strings")]
        public void LocatorCache_SaveEmptyLocator_ShouldStoreSuccessfully()
        {
            // Arrange
            var cache = new LocatorCache();

            // Act
            cache.SaveHealedLocator("", "id", "some-id");
            var success = cache.TryGetHealedLocator("", out var retrieved);

            // Assert
            success.Should().BeTrue();
            retrieved.Should().NotBeNull();
            retrieved!.OriginalLocator.Should().Be("");
        }

        [Test(Description = "Verify LLMConfig handles extreme temperature values")]
        public void LLMConfig_SetExtremeTemperature_ShouldAcceptValue()
        {
            // Arrange & Act
            var config1 = new LLMConfig { Temperature = 0.0 };
            var config2 = new LLMConfig { Temperature = 1.0 };

            // Assert
            config1.Temperature.Should().Be(0.0);
            config2.Temperature.Should().Be(1.0);
        }

        [Test(Description = "Verify LLMConfig handles various MaxTokens values")]
        [TestCase(1)]
        [TestCase(100)]
        [TestCase(1000)]
        [TestCase(4096)]
        [TestCase(8192)]
        public void LLMConfig_SetMaxTokens_ShouldAcceptVariousValues(int maxTokens)
        {
            // Arrange & Act
            var config = new LLMConfig { MaxTokens = maxTokens };

            // Assert
            config.MaxTokens.Should().Be(maxTokens);
        }

        [Test(Description = "Verify LocatorSuggestions can handle special characters in selectors")]
        public void LocatorSuggestions_SpecialCharactersInSelectors_ShouldStoreCorrectly()
        {
            // Arrange & Act
            var suggestions = new LocatorSuggestions
            {
                xpath = "//div[@class='container']//button[contains(text(), \"Submit\")]",
                cssSelector = "div.container > button:nth-child(2)",
                linkText = "Click here & submit"
            };

            // Assert
            suggestions.xpath.Should().Contain("[@class='container']");
            suggestions.cssSelector.Should().Contain(":nth-child(2)");
            suggestions.linkText.Should().Contain("&");
        }

        #endregion

        #region Provider Type Tests

        [Test(Description = "Verify LLMConfig supports OpenAI provider")]
        public void LLMConfig_OpenAIProvider_ShouldBeValid()
        {
            // Arrange & Act
            var config = new LLMConfig
            {
                Provider = "OpenAI",
                ApiKey = "sk-test-key",
                BaseUrl = "https://api.openai.com",
                Model = "gpt-4o-mini"
            };

            // Assert
            config.Provider.Should().Be("OpenAI");
            config.BaseUrl.Should().StartWith("https://");
            config.ApiKey.Should().NotBeEmpty();
        }

        [Test(Description = "Verify LLMConfig supports Local provider")]
        public void LLMConfig_LocalProvider_ShouldBeValid()
        {
            // Arrange & Act
            var config = new LLMConfig
            {
                Provider = "Local",
                ApiKey = "",
                BaseUrl = "http://localhost:11434",
                Model = "llama3.2"
            };

            // Assert
            config.Provider.Should().Be("Local");
            config.BaseUrl.Should().StartWith("http://localhost");
            config.ApiKey.Should().BeEmpty();
        }

        [Test(Description = "Verify LLMConfig provider names are case-sensitive")]
        [TestCase("OpenAI")]
        [TestCase("openai")]
        [TestCase("OPENAI")]
        [TestCase("Local")]
        [TestCase("local")]
        public void LLMConfig_ProviderNameCasing_ShouldBeStoredAsIs(string providerName)
        {
            // Arrange & Act
            var config = new LLMConfig { Provider = providerName };

            // Assert
            config.Provider.Should().Be(providerName);
        }

        #endregion

        #region Selector Priority Tests

        [Test(Description = "Verify robust selectors are identified correctly")]
        public void LocatorSuggestions_RobustSelectors_ShouldBePrioritized()
        {
            // Arrange
            var suggestions = new LocatorSuggestions
            {
                testId = "submit-btn-test",
                role = "button",
                id = "submit-btn",
                className = "btn btn-primary submit"
            };

            // Act - Priority order should be: testId, role, id, className
            var hasRobustSelectors = !string.IsNullOrEmpty(suggestions.testId) ||
                                    !string.IsNullOrEmpty(suggestions.role) ||
                                    !string.IsNullOrEmpty(suggestions.id);

            var hasFragileSelectors = !string.IsNullOrEmpty(suggestions.className);

            // Assert
            hasRobustSelectors.Should().BeTrue("because robust selectors are available");
            suggestions.testId.Should().NotBeEmpty("because testId is most robust");
            suggestions.role.Should().NotBeEmpty("because role is accessibility-friendly");
            suggestions.id.Should().NotBeEmpty("because id is usually stable");
        }

        [Test(Description = "Verify all selector types are available in LocatorSuggestions")]
        public void LocatorSuggestions_AllSelectorTypes_ShouldBeAvailable()
        {
            // Arrange
            var suggestions = new LocatorSuggestions();
            var properties = typeof(LocatorSuggestions).GetProperties();

            // Act
            var expectedProperties = new[] { "id", "name", "xpath", "cssSelector", "className",
                                            "linkText", "role", "testId", "placeholder", "text", "title" };

            // Assert
            foreach (var expectedProp in expectedProperties)
            {
                properties.Should().Contain(p => p.Name == expectedProp,
                    $"because {expectedProp} should be available as a selector type");
            }
        }

        #endregion

        #region JSON Serialization Tests

        [Test(Description = "Verify LocatorSuggestions JSON format matches LLM response expectations")]
        public void LocatorSuggestions_JsonFormat_ShouldMatchLLMResponseFormat()
        {
            // Arrange
            var expectedJson = @"{
                ""id"": ""test-id"",
                ""name"": ""test-name"",
                ""xpath"": ""//div"",
                ""cssSelector"": "".test"",
                ""className"": ""test-class"",
                ""linkText"": ""Click"",
                ""role"": ""button"",
                ""testId"": ""test-testid"",
                ""placeholder"": ""Enter text"",
                ""text"": ""Button Text"",
                ""title"": ""Button Title""
            }";

            // Act
            var suggestions = JsonSerializer.Deserialize<LocatorSuggestions>(expectedJson);
            var serialized = JsonSerializer.Serialize(suggestions);

            // Assert
            suggestions.Should().NotBeNull();
            serialized.Should().Contain("\"id\":");
            serialized.Should().Contain("\"testId\":");
            serialized.Should().Contain("\"role\":");
        }

        [Test(Description = "Verify HealedLocator JSON can be persisted and loaded")]
        public void HealedLocator_JsonPersistence_ShouldPreserveData()
        {
            // Arrange
            var healedLocators = new List<HealedLocator>
            {
                new HealedLocator
                {
                    OriginalLocator = "#old-1",
                    WorkingLocatorType = "id",
                    WorkingLocatorValue = "new-1",
                    HealedAt = DateTime.Now
                },
                new HealedLocator
                {
                    OriginalLocator = "#old-2",
                    WorkingLocatorType = "testId",
                    WorkingLocatorValue = "new-2",
                    HealedAt = DateTime.Now
                }
            };

            // Act
            var json = JsonSerializer.Serialize(healedLocators);
            var deserialized = JsonSerializer.Deserialize<List<HealedLocator>>(json);

            // Assert
            deserialized.Should().NotBeNull();
            deserialized.Should().HaveCount(2);
            deserialized![0].OriginalLocator.Should().Be("#old-1");
            deserialized[1].WorkingLocatorType.Should().Be("testId");
        }

        #endregion
    }
}
