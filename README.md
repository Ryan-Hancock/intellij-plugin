<a href="https://encore.dev" alt="encore"><img width="189px" src="https://encore.dev/assets/img/logo.svg"></a>

# Encore GoLand Plugin

![Build](https://github.com/encoredev/intellij-plugin/workflows/Build/badge.svg)
[![Version](https://img.shields.io/jetbrains/plugin/v/20010.svg)](https://plugins.jetbrains.com/plugin/20010-encore/)
[![Downloads](https://img.shields.io/jetbrains/plugin/d/20010.svg)](https://plugins.jetbrains.com/plugin/20010-encore/)

<!-- Plugin description -->
This is [Encore's](https://encore.dev) official plugin for GoLand, which provides
support for the Encore Backend Engine.

This plugin allows you to run unit tests directly from within GoLand with support
for debug mode and breakpoints.

It also adds a `newapi` live template, within a Go file type `newapi` to get easy autocompletion for
a new API
<!-- Plugin description end -->

## Installation

- Using IDE built-in plugin system:
  
  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>Marketplace</kbd> > <kbd>Search for "Encore"</kbd> >
  <kbd>Install Plugin</kbd>
  
- Manually:

  Download the [latest release](https://github.com/encoredev/intellij-plugin/releases/latest) and install it manually using
  <kbd>Settings/Preferences</kbd> > <kbd>Plugins</kbd> > <kbd>⚙️</kbd> > <kbd>Install plugin from disk...</kbd>

## Configuration

The plugin can be configured in <kbd>Settings/Preferences</kbd> > <kbd>Tools</kbd> > <kbd>Encore</kbd>

### Encore App Directory

By default, the plugin auto-detects Encore apps by looking for `encore.app` in your project root directory. If your Encore app is located in a subdirectory, you can configure a custom path:

1. Go to <kbd>Settings/Preferences</kbd> > <kbd>Tools</kbd> > <kbd>Encore</kbd>
2. Set the "Encore app directory (optional)" to the directory containing your `encore.app` file
3. Reopen your project for the changes to take effect

This is useful for monorepo setups or projects where the Encore app is not at the root level.

## Building from Source

### Prerequisites

- Java 11 or higher
- Gradle (included via wrapper)

### Build Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/encoredev/intellij-plugin.git
   cd intellij-plugin
   ```

2. Build the plugin:
   ```bash
   ./gradlew buildPlugin
   ```

3. The compiled plugin will be available at `build/distributions/`

### Running in Development

To test the plugin in a development IDE instance:

```bash
./gradlew runIde
```

### Other Useful Commands

- Run tests: `./gradlew test`
- Run code quality checks: `./gradlew check`
- Verify plugin: `./gradlew verifyPlugin`
