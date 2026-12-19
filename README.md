# XLlama

AI chat and worksheet formulas for Microsoft Excel on Windows. The AI runs in Ollama on your own PC, or on a server at your company.

## Downloads

- **[XLlama Windows installer](https://pythonandvba.com/go/excel-xllama-add-in-download)**
- [Getting started](https://pythonandvba.com/go/excel-xllama-add-in-getting-started)

The installer is attached to the [latest release](https://github.com/Sven-Bo/xllama-releases/releases/latest). The download link stays the same for future releases.

## Install

Save your work and close Excel. Run `XLlama-Setup.exe`, then reopen Excel and select **XLlama** in the ribbon. Setup checks the required components. Start Ollama and choose or download a local model in XLlama, or [connect your company's AI server](https://pythonandvba.com/docs/xllama-add-in/guides/use-your-company-ai-server/).

Requires desktop Excel 2016 or newer on 64-bit Windows, the matching .NET 10 Desktop Runtime, WebView2, and Ollama or access to a compatible AI server. The installer contains x86/x64 Excel payloads; both have been tested in Excel. EXTRACT requires dynamic arrays. Native ARM64 Excel, Mac and Excel for the web are unsupported.

## Features

- Chat with a local Ollama model, streamed Markdown answers and saved conversations.
- Optional: an AI server on your network in place of Ollama on your PC (Ollama on another computer, or a server with an OpenAI-compatible API).
- Questions about numbers (totals, counts, top 10, growth, price versus quantity) are calculated from all visible rows, up to 200,000. The result table and what was calculated are shown.
- The Models page recommends a local model for your computer.
- Compact spreadsheet attachments, including separate selected ranges.
- `XLLAMA.PROMPT` and `XLLAMA.EXTRACT` worksheet formulas.
- Connection status, model management for Ollama on your PC, and Help → Diagnostics.
- Free: 20 AI responses in total, shared by chat and formulas, and five formula cells per workbook. Pro is a one-time payment for unlimited chat and formulas, plus conversion to values.

## Updates and removal

Close Excel before updating or uninstalling. Update with the latest installer.

Remove **XLlama** through Windows Settings → Apps → Installed apps. Saved chats, settings, license and usage records remain in place, along with Ollama and its models.

## Distribution and source visibility

This repository contains distribution information, not the application source project. GitHub's automatic **Source code** archives contain this release repository's contents; the C# application source is not included.

The download contains compiled XLL/DLL files and the interface assets needed to run XLlama. Interface HTML/CSS/JavaScript is readable. Compiled .NET assemblies can be decompiled; the installer does not guarantee source secrecy. Developer credentials and customer data are not included.

The installer is unsigned. Windows and company policies may block it or the add-in. The SHA-256 in the release notes verifies download integrity, not publisher identity.
