# Laravel Zed Extension

The Laravel Zed extension integrates the [Laravel LSP](https://github.com/laravel/lsp) server with Zed, providing completions, hover information, diagnostics, links, and code actions for your PHP and Blade files.

## Installation

Open the Extensions page from the Zed command palette with `zed: extensions`, search for "Laravel", and select **Install**.

### Requirements

- Zed PHP language support for PHP files.
- The Blade extension for Blade files.
- PHP and Composer available to your Laravel project.

## Configuration

No configuration is required by default. The extension automatically downloads the latest standalone Laravel LSP server binary and starts it for PHP and Blade files. The following platforms are supported:

- macOS arm64 and x64
- Linux arm64 and x64
- Windows x64

### Initialization Options

To pass initialization options directly to the Laravel LSP server, you may configure `lsp.laravel.initialization_options`:

```json
{
  "lsp": {
    "laravel": {
      "initialization_options": {
        "phpEnvironment": "sail"
      }
    }
  }
}
```

For the full list of available configuration options, see the [Laravel LSP repository](https://github.com/laravel/lsp).

## Force-Updating the Laravel LSP

The extension checks for Laravel LSP updates at most once every two hours. To force an update check without waiting, delete the update-check timestamp file from the extension's work directory:

- macOS:

  ```sh
  rm -f "$HOME/Library/Application Support/Zed/extensions/work/laravel/laravel-lsp/.last-update-check"
  ```

- Linux:

  ```sh
  rm -f "$HOME/.local/share/zed/extensions/work/laravel/laravel-lsp/.last-update-check"
  ```

- Windows (PowerShell):

  ```powershell
  Remove-Item "$env:LOCALAPPDATA\Zed\extensions\work\laravel\laravel-lsp\.last-update-check" -ErrorAction Ignore
  ```

Then, run `editor: restart language server` from the command palette. The extension will immediately check for the latest `laravel/lsp` release and download it if a newer version is available.
