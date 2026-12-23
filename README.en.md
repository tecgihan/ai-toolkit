[日本語](README.md) | **English** | [Français](README.fr.md)

# TecGihan AI Toolkit

TecGihan AI Toolkit lets AI applications (Claude Desktop, the ChatGPT desktop app, Claude Code and Codex) operate
Tec Gihan Co., Ltd. products (Windows applications). It runs on your PC and connects the AI application to our products.

This repository is for distribution only. The installers are in [Releases](https://github.com/tecgihan/ai-toolkit/releases).
The source code is not published.

## Installation

1. From [Releases](https://github.com/tecgihan/ai-toolkit/releases), download the installer for your language:

   | Language | File |
   |---|---|
   | English | `TecGihanAIToolkit-<version>-en.msi` |
   | Français | `TecGihanAIToolkit-<version>-fr.msi` |
   | 日本語 (Japanese) | `TecGihanAIToolkit-<version>.msi` |

   The language selects the installer screens, the manual, the license terms and the messages of the tools.
   Install only one of them.
2. Check that the file is genuine by comparing its SHA-256 with the value shown in the Release (PowerShell):

   ```powershell
   Get-FileHash .\TecGihanAIToolkit-<version>-en.msi -Algorithm SHA256
   ```

3. Open the installer. Administrator rights are not required, and no other software such as .NET is needed.
   - The installer is not digitally signed, so Windows shows "Windows protected your PC".
     After confirming that you downloaded the file from this page, click "More info" and then "Run anyway".
   - Before installing, read the [License Terms](Terms.txt). The Toolkit is installed only if you accept them in the installer.
4. To connect your AI application, see the manual after installation: Start menu → "TecGihan" →
   "TecGihan AI Toolkit Manual".

## Supported products

| Product | Version | Checked by Tec Gihan |
|---|---|---|
| SeatTracer V4 | 4.16.1.0 or later | Passed the Toolkit 0.2.0.0 conformance test (2026-11) |
| SeatTracer V3 | 3.3.0.0 or later | Passed the Toolkit 0.2.0.0 conformance test (2026-11, simulation mode). Calibration, recording and external trigger were also checked with real measurement units |
| ST Data Correction Application | 1.5.0.0 or later | Passed the Toolkit 0.2.0.0 conformance test (2026-12, including a conversion job and its cancellation) |
| HapLog (Wearable Contact Sensor System) | 1.1.3 or later | Passed the Toolkit 0.2.1.0 conformance test (2026-12, two instances in simulation mode; no nonconformity with real amplifiers and calibrators either). Zero adjustment, recording and calibration were also checked with real devices |
| Integrated Measurement System | 1.12.0.0 or later | Passed the Toolkit 0.2.1.0 conformance test (2026-12, two instances in simulation mode, including a recording job and its cancellation) |

We update this list on this page when more products are supported. Products in the list can be used without upgrading
the Toolkit.

## Requirements

- Windows (64-bit). We test on Windows 11.
- A version of our product that supports operation from AI (see the list above).
- AI applications installed on your PC (desktop apps and CLIs). ChatGPT and Claude used in a web browser cannot use the Toolkit.

## Information sent to AI services

The Toolkit and our products communicate only within your PC, and the Toolkit sends no information to Tec Gihan.
However, the AI application sends information such as the product status, measured values, logs and file names to the
servers of its AI provider. Decide whether that information may be sent according to your organization's rules
(Article 4 of the License Terms).

## Dangerous operations

Dangerous operations, such as moving equipment, are not executed immediately even if the AI requests them. They are
executed only after you check the details and the safety of the surroundings on the product's screen and approve them.

## License terms and third-party software

- [License Terms](Terms.txt). This is a translation; the [Japanese original](利用条件.txt) prevails (Article 13).
- [Third-party software notices](THIRD-PARTY-NOTICES.txt) (also installed in the `licenses` folder)
