# MaxLLM Community Preview

A free Windows app that turns text-based invoice PDFs into an Excel workbook locally. Attach invoices in chat, click **Make Excel**, then download the workbook. No account, internet connection, or AI model is needed for this export.

## Install

1. Download **MaxLLM-Community-Setup.exe** from this GitHub release.
2. Run Setup, choose a dedicated local folder on your PC, and click **Install**. No ZIP extraction or admin access is required.
3. Open **MaxLLM Community Preview** from Start or its Desktop shortcut. Try the included **sample-invoice.pdf** in the install folder.

The preview requires 64-bit Windows. This installer is unsigned; verify its SHA-256 and follow your organization's Windows security policy.

**SHA-256:** f5c0d477ce63d0f4ae0e27b4d626efb84c65ecec970b01203597ed06a2a8567c

## What to expect

- The **Invoices** sheet contains extracted fields with source references where available. **Needs review** flags scanned PDFs, missing or conflicting data, and ambiguous cases instead of guessing.
- This preview is for small batches of text-based invoices: up to five PDFs, 8 MiB per file, 20 MiB total, and 50 pages per file. It is not a scanned-document OCR or accounting integration.
- Optional local model chat requires an initial engine and model download. If setup fails, select **Back to chat** to keep using PDF-to-Excel. Detected chat interruptions are marked instead of appearing finished.
- Automation and Tasks are not included in this edition.

## Uninstall

See [UNINSTALL.md](UNINSTALL.md). Setup creates the uninstaller on your PC; there is no separate uninstall download.