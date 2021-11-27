Welcome to the Playwright.Synchronous wiki!

# Installation
Create a console project and add the Playwright dependency.

Run commands:

`dotnet tool install --global Microsoft.Playwright.CLI`

`dotnet add package Microsoft.Playwright --version 1.17.0`

`dotnet add package Playwright.Synchronous --version 1.17.0.2`

`playwright install`

# First project
Add code to Program.cs
```csharp
using Microsoft.Playwright;
using Playwright.Synchronous;

class Program
{
    public static void Main()
    {
        var playwright = PlaywrightSynchronous.Create();
        var browser = playwright.Chromium.Launch();
        var page = browser.NewPage();

        page.Goto("https://playwright.dev/dotnet");
        page.Screenshot(new PageScreenshotOptions { Path = "screenshot.png" });

        browser.Close();
        playwright.Dispose();
    }
}