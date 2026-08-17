# Expleo.Playwright.AI.SelfHealing

**AI-Powered Self-Healing Locators for Playwright .NET**

[![.NET 10.0](https://img.shields.io/badge/.NET-10.0-blue)](https://dotnet.microsoft.com/)
[![Playwright](https://img.shields.io/badge/Playwright-1.62.0-green)](https://playwright.dev/dotnet/)

An intelligent test automation library that automatically fixes broken locators in Playwright tests using AI/LLM-powered self-healing capabilities. Say goodbye to flaky tests caused by changing selectors!

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Key Features](#-key-features)
- [How It Works](#-how-it-works)
- [Installation](#-installation)
- [Quick Start](#-quick-start)
- [Configuration](#-configuration)
  - [appsettings.json Setup](#appsettingsjson-setup)
  - [Supported LLM Providers](#supported-llm-providers)
- [Creating Page Object Models](#-creating-page-object-models)
- [Usage Examples](#-usage-examples)
- [Architecture](#-architecture)
- [Best Practices](#-best-practices)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

**Expleo.Playwright.AI.SelfHealing** is a .NET library that brings AI-powered self-healing capabilities to Playwright test automation. When a web element cannot be found with its original selector, the library automatically:

1. ✅ Tries alternative cached selectors from previous test runs
2. 🔍 Attempts multiple fallback strategies (ID, name, text, ARIA roles, etc.)
3. 🤖 Uses AI (LLMs like GPT-4, Llama, etc.) to analyze the page and suggest new working selectors
4. 💾 Caches successful selectors for future use

This dramatically reduces test maintenance overhead and improves test reliability in dynamic web applications.

---

## ✨ Key Features

- **🤖 AI-Powered Healing**: Uses OpenAI, Azure OpenAI, or local LLMs (Ollama) to intelligently find elements
- **💾 Smart Caching**: Stores healed locators to avoid repeated AI calls
- **🔄 Multi-Strategy Fallback**: Tries multiple selector types before calling AI
- **🎯 Semantic Context**: Supports human-readable descriptions to help AI understand element purpose
- **⚡ Fast Performance**: Caching and fallback strategies minimize AI API calls
- **🔧 Easy Integration**: Drop-in replacement for standard Playwright locators
- **📊 Detailed Logging**: Console output shows healing progress and strategy usage
- **🌐 Multiple LLM Support**: Works with OpenAI, Azure OpenAI, and local models via Ollama

---

## 🔄 How It Works

The self-healing process follows a hierarchical strategy:

```
┌─────────────────────────────────────┐
│  1. Try Original Selector           │
│     ↓ (If fails)                    │
│  2. Check Cache for Healed Locator  │
│     ↓ (If fails)                    │
│  3. Try Alternative Strategies      │
│     (ID, name, text, role, etc.)    │
│     ↓ (If all fail)                 │
│  4. Call AI/LLM to Analyze Page     │
│     ↓                               │
│  5. Cache & Use AI-Suggested Locator│
└─────────────────────────────────────┘
```

**Example Scenario:**
```csharp
// Your test has this selector:
await page.Locator("//input[@id='old-username-field']").FillAsync("user");

// Page changes, ID becomes 'new-username-field' → Test breaks! ❌

// With self-healing using AiFindElementAsync:
private Task<ILocator> usernameField => page.AiFindElementAsync(
    "//input[@id='old-username-field']",
    "username input field"
);

await usernameField.FillAsync("user");

// Library auto-detects failure, analyzes page with AI, finds new selector → Test passes! ✅
```

---

## 📦 Installation

### Prerequisites
- .NET 10.0 or higher
- Playwright for .NET (1.62.0+)

### Install NuGet Package

```powershell
# Package Manager Console
Install-Package Expleo.Playwright.AI.SelfHealing

# .NET CLI
dotnet add package Expleo.Playwright.AI.SelfHealing
```

---

## 🚀 Quick Start

### 1. Configure appsettings.json

Create an `appsettings.json` file in your test project root:

```json
{
  "Provider": "OpenAI",
  "ApiKey": "sk-proj-your-openai-api-key",
  "BaseUrl": "https://api.openai.com",
  "Model": "gpt-4o-mini",
  "Temperature": 0.1,
  "MaxTokens": 1000
}
```

**Add to your `.csproj` to auto-copy on build:**
```xml
<ItemGroup>
  <None Update="appsettings.json">
	<CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

### 2. Create a Page Object Model

```csharp
using Expleo.Playwright.AI.SelfHealing.Extensions;
using Microsoft.Playwright;

namespace YourProject.Pages
{
	public class LoginPage
	{
		private IPage page;

		// Define locators using AiFindElementAsync
		private Task<ILocator> usernameInput => page.AiFindElementAsync(
			"//input[@id='username']",
			"username input field"
		);

		private Task<ILocator> passwordInput => page.AiFindElementAsync(
			"//input[@id='password']",
			"password input field"
		);

		private Task<ILocator> loginButton => page.AiFindElementAsync(
			"//button[@type='submit']",
			"login submit button"
		);

		public LoginPage(IPage page)
		{
			this.page = page;
		}

		public async Task Login(string username, string password)
		{
			await usernameInput.FillAsync(username);
			await passwordInput.FillAsync(password);
			await loginButton.ClickAsync();
		}
	}
}
```

### 3. Use in Your Test

```csharp
using Microsoft.Playwright;
using NUnit.Framework;
using YourProject.Pages;

[TestFixture]
public class LoginTests
{
	private IPlaywright playwright;
	private IBrowser browser;
	private IPage page;

	[SetUp]
	public async Task Setup()
	{
		playwright = await Playwright.CreateAsync();
		browser = await playwright.Chromium.LaunchAsync();
		page = await browser.NewPageAsync();
	}

	[Test]
	public async Task TestLogin()
	{
		await page.GotoAsync("https://example.com/login");

		var loginPage = new LoginPage(page);
		await loginPage.Login("testuser", "password123");

		// Add your assertions here
	}

	[TearDown]
	public async Task TearDown()
	{
		await browser.CloseAsync();
		playwright.Dispose();
	}
}
```

---

## ⚙️ Configuration

### appsettings.json Setup

The library reads configuration from `appsettings.json` in your test project's output directory.

**Configuration Properties:**

| Property | Required | Description | Default |
|----------|----------|-------------|---------|
| `Provider` | Yes | LLM provider: `"OpenAI"` or `"Local"` | `"OpenAI"` |
| `ApiKey` | Yes (for OpenAI) | Your OpenAI API key | Empty string |
| `BaseUrl` | Yes | API endpoint URL | `"https://api.openai.com"` |
| `Model` | Yes | Model name | `"gpt-4o-mini"` |
| `Temperature` | No | Randomness (0.0-1.0, lower = more deterministic) | `0.1` |
| `MaxTokens` | No | Max response length in tokens | `1000` |

---

### Supported LLM Providers

#### 🟢 OpenAI (Recommended)

```json
{
  "Provider": "OpenAI",
  "ApiKey": "sk-proj-YOUR_OPENAI_API_KEY",
  "BaseUrl": "https://api.openai.com",
  "Model": "gpt-4o-mini",
  "Temperature": 0.1,
  "MaxTokens": 1000
}
```

**Popular Models:**
- `gpt-4o-mini` - Fast, cost-effective (recommended)
- `gpt-4o` - More powerful, higher cost
- `gpt-3.5-turbo` - Older, cheaper alternative

**Get an API Key:**
1. Visit [OpenAI Platform](https://platform.openai.com/)
2. Sign up / Log in
3. Navigate to **API Keys**
4. Click **Create new secret key**
5. Copy and paste into `appsettings.json`

---

#### 🔵 Azure OpenAI

```json
{
  "Provider": "OpenAI",
  "ApiKey": "your-azure-openai-key",
  "BaseUrl": "https://your-resource-name.openai.azure.com/openai/deployments/your-deployment-name",
  "Model": "gpt-4o-mini",
  "Temperature": 0.1,
  "MaxTokens": 1000
}
```

Replace `your-resource-name` and `your-deployment-name` with your Azure OpenAI resource details.

---

#### 🟡 Local LLM (Ollama)

```json
{
  "Provider": "Local",
  "ApiKey": "",
  "BaseUrl": "http://localhost:11434",
  "Model": "llama3.2",
  "Temperature": 0.1,
  "MaxTokens": 1000
}
```

**Setup Ollama:**
1. Install [Ollama](https://ollama.ai/)
2. Pull a model: `ollama pull llama3.2`
3. Ensure Ollama service is running
4. Use configuration above

---

## 📝 Creating Page Object Models

### Recommended Pattern

Create Page Object Models using the `AiFindElementAsync` extension method for clean, maintainable code:

```csharp
using Expleo.Playwright.AI.SelfHealing.Extensions;
using Microsoft.Playwright;

namespace YourProject.Pages
{
	public class SelfHealingHomePage
	{
		private IPage page;

		// Define locators as properties using AiFindElementAsync
		private Task<ILocator> productText => page.AiFindElementAsync(
			"text=Products",
			"for product text"
		);

		private Task<ILocator> searchBox => page.AiFindElementAsync(
			"//input[@id='search']",
			"main search input box"
		);

		private Task<ILocator> cartButton => page.AiFindElementAsync(
			"//button[@aria-label='Cart']",
			"shopping cart button"
		);

		public SelfHealingHomePage(IPage page)
		{
			this.page = page;
		}

		public async Task<string> GetProductText()
		{
			return await productText.GetTextAsync();
		}

		public async Task SearchProduct(string searchTerm)
		{
			await searchBox.FillAsync(searchTerm);
			await searchBox.PressAsync("Enter");
		}

		public async Task ClickCart()
		{
			await cartButton.ClickAsync();
		}
	}
}
```

### Key Concepts

#### 1. **Import Required Namespace**
```csharp
using Expleo.Playwright.AI.SelfHealing.Extensions;
```
This enables the `AiFindElementAsync` extension method on `IPage`.

#### 2. **Define Locators with AI Self-Healing**

Instead of traditional Playwright locators:
```csharp
// ❌ Traditional approach (no self-healing)
private ILocator productText => page.Locator("text=Products");
```

Use **AiFindElementAsync** for AI-powered self-healing:
```csharp
// ✅ AI self-healing approach
private Task<ILocator> productText => page.AiFindElementAsync(
	"text=Products",           // Primary selector
	"for product text"         // Human-readable description (used by AI)
);
```

**Parameters:**
- **First parameter**: Your XPath, CSS selector, or text selector (can be intentionally weak or even broken)
- **Second parameter**: Human-readable description that helps AI understand what element you're looking for

#### 3. **Locator Declaration Pattern**

```csharp
private Task<ILocator> elementName => page.AiFindElementAsync("selector", "description");
```

**Important Notes:**
- Return type is `Task<ILocator>` (not `ILocator`)
- Use lambda expression `=>` (not method body)
- Locators are evaluated lazily when accessed
- Can directly await the property to use Playwright methods

#### 4. **Using Locators in Action Methods**

```csharp
public async Task YourActionMethod(string parameter)
{
	await yourElement.ClickAsync();        // Click
	await yourElement.FillAsync("text");   // Fill text
	await yourElement.SelectOptionAsync("option"); // Select option
	var text = await yourElement.GetTextAsync();   // Get text content

	// All standard Playwright ILocator methods work
}
```

Use standard Playwright `ILocator` methods by directly awaiting the property.

#### 5. **Complete Example**

```csharp
using Expleo.Playwright.AI.SelfHealing.Extensions;
using Microsoft.Playwright;

namespace YourProject.Pages
{
	public class LoginPage
	{
		private IPage page;

		private Task<ILocator> usernameInput => page.AiFindElementAsync(
			"//input[@id='username']",
			"username input field"
		);

		private Task<ILocator> passwordInput => page.AiFindElementAsync(
			"//input[@id='password']",
			"password input field"
		);

		private Task<ILocator> loginButton => page.AiFindElementAsync(
			"//button[@type='submit']",
			"login submit button"
		);

		private Task<ILocator> errorMessage => page.AiFindElementAsync(
			"//div[@class='error']",
			"error message display"
		);

		public LoginPage(IPage page)
		{
			this.page = page;
		}

		public async Task Login(string username, string password)
		{
			await usernameInput.FillAsync(username);
			await passwordInput.FillAsync(password);
			await loginButton.ClickAsync();
		}

		public async Task<bool> IsErrorDisplayed()
		{
			return await errorMessage.IsVisibleAsync();
		}

		public async Task<string> GetErrorMessage()
		{
			return await errorMessage.GetTextAsync();
		}
	}
}
```

### Alternative: Direct Usage in Tests

For simple scenarios, you can use `AiFindElementAsync` directly in your tests without Page Objects:

```csharp
using Expleo.Playwright.AI.SelfHealing.Extensions;
using Microsoft.Playwright;
using NUnit.Framework;

[Test]
public async Task TestLogin()
{
	await page.GotoAsync("https://example.com/login");

	// Use AiFindElementAsync directly
	await (await page.AiFindElementAsync("//input[@id='username']", "username field"))
		.FillAsync("testuser");

	await (await page.AiFindElementAsync("//input[@id='password']", "password field"))
		.FillAsync("password123");

	await (await page.AiFindElementAsync("//button[@type='submit']", "login button"))
		.ClickAsync();
}
```

---

## 💡 Usage Examples

### Basic Example with Page Object

```csharp
using Expleo.Playwright.AI.SelfHealing.Extensions;
using Microsoft.Playwright;
using NUnit.Framework;

// Page Object
namespace YourProject.Pages
{
	public class GoogleSearchPage
	{
		private IPage page;

		private Task<ILocator> searchBox => page.AiFindElementAsync(
			"//textarea[@name='q']",
			"main search input box on Google homepage"
		);

		private Task<ILocator> searchButton => page.AiFindElementAsync(
			"//input[@name='btnK']",
			"Google Search button"
		);

		public GoogleSearchPage(IPage page)
		{
			this.page = page;
		}

		public async Task Search(string query)
		{
			await searchBox.FillAsync(query);
			await searchBox.PressAsync("Enter");
		}
	}
}

// Test Class
[TestFixture]
public class SelfHealingTests
{
	private IPlaywright playwright;
	private IBrowser browser;
	private IPage page;

	[SetUp]
	public async Task Setup()
	{
		playwright = await Playwright.CreateAsync();
		browser = await playwright.Chromium.LaunchAsync(new BrowserTypeLaunchOptions
		{
			Headless = false
		});
		page = await browser.NewPageAsync();
	}

	[Test]
	public async Task SearchTest()
	{
		await page.GotoAsync("https://www.google.com");

		var searchPage = new GoogleSearchPage(page);
		await searchPage.Search("Playwright automation");

		// Wait for results
		await page.WaitForLoadStateAsync(LoadState.NetworkIdle);
	}

	[TearDown]
	public async Task TearDown()
	{
		await browser.CloseAsync();
		playwright.Dispose();
	}
}
```

### Example: E-Commerce Shopping Flow

```csharp
using Expleo.Playwright.AI.SelfHealing.Extensions;
using Microsoft.Playwright;

namespace YourProject.Pages
{
	public class ProductPage
	{
		private IPage page;

		private Task<ILocator> productTitle => page.AiFindElementAsync(
			"//h1[@class='product-title']",
			"product title heading"
		);

		private Task<ILocator> addToCartButton => page.AiFindElementAsync(
			"//button[contains(text(), 'Add to Cart')]",
			"add to cart button"
		);

		private Task<ILocator> quantityInput => page.AiFindElementAsync(
			"//input[@id='quantity']",
			"quantity input field"
		);

		private Task<ILocator> priceLabel => page.AiFindElementAsync(
			"//span[@class='price']",
			"product price label"
		);

		public ProductPage(IPage page)
		{
			this.page = page;
		}

		public async Task<string> GetProductTitle()
		{
			return await productTitle.GetTextAsync();
		}

		public async Task<string> GetPrice()
		{
			return await priceLabel.GetTextAsync();
		}

		public async Task SetQuantity(int quantity)
		{
			await quantityInput.ClearAsync();
			await quantityInput.FillAsync(quantity.ToString());
		}

		public async Task AddToCart()
		{
			await addToCartButton.ClickAsync();
		}
	}
}

// Test Usage
[Test]
public async Task PurchaseProductTest()
{
	await page.GotoAsync("https://example-shop.com/product/123");

	var productPage = new ProductPage(page);

	// Verify product details
	var title = await productPage.GetProductTitle();
	Assert.That(title, Does.Contain("Laptop"));

	// Add multiple items to cart
	await productPage.SetQuantity(2);
	await productPage.AddToCart();
}
```

---

## 🏗️ Architecture

### Project Structure

```
Expleo.Playwright.AI.SelfHealing/
├── Extensions/
│   └── PlaywrightExtensions.cs      # Extension methods (future enhancement)
├── LLM/
│   ├── GetLocatorsFromLLMs.cs       # AI prompt & response handling
│   ├── LLMClient.cs                 # LLM communication client
│   ├── LocatorCache.cs              # Persistent caching for healed locators
│   └── SelfHealingLocators.cs       # Main self-healing logic
└── Modals/
	├── HealedLocator.cs             # Data model for cached locators
	├── LLMConfig.cs                 # Configuration model
	└── LocatorSuggestions.cs        # AI response model
```

### Core Components

#### 1. **SelfHealingLocators**
Main entry point for self-healing functionality. Orchestrates the healing process:
- Tries current selector
- Checks cache
- Attempts alternative strategies
- Calls AI if needed

#### 2. **GetLocatorsFromLLMs**
Handles AI communication:
- Constructs prompts for LLM
- Sends page source to AI
- Parses AI responses into structured locator suggestions

#### 3. **LocatorCache**
Manages persistent storage:
- Saves healed locators to JSON file
- Retrieves cached locators by original selector
- Prevents redundant AI calls

#### 4. **LLMClient**
HTTP client for LLM APIs:
- Sends requests to OpenAI, Azure OpenAI, or local LLMs
- Handles authentication and configuration

---

## 📚 Best Practices

### 1. **Provide Descriptive Semantic Context**

```csharp
// ✅ Good - Clear, descriptive context
private Task<ILocator> submitButton => page.AiFindElementAsync(
	"//button[@id='submit']",
	"submit button on checkout page for placing order"
);

// ❌ Bad - Vague context
private Task<ILocator> submitButton => page.AiFindElementAsync(
	"//button[@id='submit']",
	"button"
);
```

The semantic context helps AI understand the element's purpose when the original selector fails.

### 2. **Use Page Object Model Pattern**

```csharp
// ✅ Good - Organized in Page Object
public class CheckoutPage
{
	private IPage page;

	private Task<ILocator> emailInput => page.AiFindElementAsync(
		"//input[@id='email']",
		"email address input on checkout form"
	);

	private Task<ILocator> placeOrderButton => page.AiFindElementAsync(
		"//button[@type='submit']",
		"place order button"
	);

	public CheckoutPage(IPage page)
	{
		this.page = page;
	}

	public async Task CompleteCheckout(string email)
	{
		await emailInput.FillAsync(email);
		await placeOrderButton.ClickAsync();
	}
}

// ❌ Bad - Scattered in test methods
[Test]
public async Task CheckoutTest()
{
	await (await page.AiFindElementAsync("//input[@id='email']", "email"))
		.FillAsync("test@test.com");
	// Repeated code in every test
}
```

### 3. **Leverage Caching**

The library automatically caches healed locators. On subsequent test runs, cached selectors are used first, avoiding AI calls.

**Cache File Location:** `healed-locator-cache.json` in the test output directory

**Benefits:**
- ⚡ Faster test execution (no AI API calls for cached elements)
- 💰 Reduced API costs
- 🔄 Consistent element finding across test runs

### 4. **Monitor Console Logs**

The library outputs detailed logs:
```
✓ Element found using current strategy: //input[@id='username']
→ Attempting AI-based healing (attempts remaining: 2)
Response From LLM is: {"id":"username","xpath":"//input[@name='username']",...}
✓ Using cached healed locator: id = 'username' (Originally healed on: 2024-01-15 10:30:00)
```

### 5. **Use Meaningful Selector Descriptions**

Make the semantic context specific to help AI identify the correct element:

```csharp
// ✅ Excellent - Very specific
private Task<ILocator> checkoutButton => page.AiFindElementAsync(
	"//button[@id='checkout-btn']",
	"proceed to checkout button on shopping cart page"
);

// ✅ Good - Reasonably specific
private Task<ILocator> checkoutButton => page.AiFindElementAsync(
	"//button[@id='checkout-btn']",
	"checkout button"
);

// ⚠️ Okay - Generic but usable
private Task<ILocator> checkoutButton => page.AiFindElementAsync(
	"//button[@id='checkout-btn']",
	"button for checkout"
);

// ❌ Poor - Too vague
private Task<ILocator> checkoutButton => page.AiFindElementAsync(
	"//button[@id='checkout-btn']",
	"button"
);
```

### 6. **Keep Locator Properties Simple**

```csharp
// ✅ Good - Clean property declaration
private Task<ILocator> usernameInput => page.AiFindElementAsync(
	"//input[@id='username']",
	"username input field"
);

public async Task Login(string username)
{
	await usernameInput.FillAsync(username);
}

// ❌ Bad - Don't add logic in locator property
private Task<ILocator> usernameInput => 
	page.GetByIdAsync("username").Result != null 
		? page.GetByIdAsync("username") 
		: page.AiFindElementAsync("//input[@id='username']", "username");
```

### 7. **Choose the Right LLM Provider**

- **OpenAI**: Best for accuracy and speed (recommended for CI/CD)
- **Azure OpenAI**: Enterprise-grade, good for corporate environments
- **Local (Ollama)**: Free, privacy-focused, good for local development

---

## ⚠️ Troubleshooting

### Issue: "LLM configuration file not found"

**Cause:** `appsettings.json` is not in the output directory.

**Solution:** Add to your `.csproj`:
```xml
<ItemGroup>
  <None Update="appsettings.json">
	<CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
  </None>
</ItemGroup>
```

---

### Issue: "Failed to deserialize LLM configuration"

**Cause:** Invalid JSON syntax in `appsettings.json`.

**Solution:** 
- Validate JSON at [jsonlint.com](https://jsonlint.com/)
- Ensure all property names match exactly (case-sensitive)

---

### Issue: "Element not found after all healing attempts"

**Cause:** AI couldn't find a suitable selector after all retries.

**Possible Reasons:**
1. Element doesn't exist on the page
2. Element is in an iframe (not currently supported)
3. Element requires user interaction to appear
4. Semantic context is too vague

**Solutions:**
- Verify element exists in browser DevTools
- Add more specific semantic context
- Increase `retryAttempts` parameter
- Check page load state before calling `FindElementAsync`

---

### Issue: "Timeout waiting for element"

**Cause:** Default timeout (3 seconds) is too short for slow-loading elements.

**Solution:** Currently, timeouts are hardcoded. Future enhancement: configurable timeouts.

**Workaround:**
```csharp
// Wait for page to load fully before healing
await page.WaitForLoadStateAsync(LoadState.NetworkIdle);

var locator = new SelfHealingLocators(page, "//div[@id='slow-element']");
await locator.FindElementAsync(semanticContext: "slow loading element");
```

---

### Issue: "OpenAI API rate limit exceeded"

**Cause:** Too many AI calls in a short period.

**Solutions:**
1. Let caching work (run tests multiple times, cache will reduce API calls)
2. Use `gpt-4o-mini` model (higher rate limits)
3. Upgrade OpenAI plan
4. Use local LLM (Ollama) for development

---

## 🤝 Contributing

Contributions are welcome! Here are areas for improvement:

### Planned Enhancements
- [ ] Implement `AiFindElementAsync` extension method on `IPage`
- [ ] Add configurable timeouts
- [ ] Support iframe element healing
- [ ] Add telemetry and metrics
- [ ] Improve cache invalidation strategies
- [ ] Add support for more LLM providers (Anthropic Claude, Google Gemini)

### How to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

[Add your license information here]

---

## 📞 Support

For issues, questions, or feature requests:
- Open an issue on GitHub
- Contact the development team

---

## 🙏 Acknowledgments

- Built with [Playwright for .NET](https://playwright.dev/dotnet/)
- AI capabilities powered by OpenAI and Ollama
- Inspired by the need for resilient, low-maintenance test automation

---

**Happy Testing! 🎉**

*Self-healing tests mean less maintenance and more confidence.*
