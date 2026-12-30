# Copilot Instructions for Evil Mail

## Project Overview

Evil Mail is a historical bulk email sending utility built with **Object Pascal (Delphi 7)** and discontinued in **December 2013**. The repository is preserved as an educational and archival reference. No new features or bug fixes are planned.

## Repository Structure

```
evil-mail/
├── .changes/
│   └── unreleased/               # chlog fragments awaiting the next release
├── .github/
│   ├── CODEOWNERS                # @rios0rios0 owns every path; code-owner review required on main
│   ├── copilot-instructions.md   # This file
│   ├── skills/
│   │   └── code-review/
│   │       └── SKILL.md          # Copilot code-review skill tailored to this repo
│   └── workflows/
│       ├── checks.yaml           # PR gate: rebase + changelog rule (calls rios0rios0/pipelines)
│       ├── claude-review.yaml    # Claude PR review (calls rios0rios0/pipelines)
│       └── claude-mention.yaml   # @claude responder (calls rios0rios0/pipelines)
├── EM.dpr                        # Delphi project file – application entry point, creates Form1 and Form2
├── EM.res                        # Compiled application resources (icon)
├── UEM.pas                       # Main form unit – SMTP config, email composition, sending logic, recipient list
├── UEM.dfm                       # Main form layout – GroupBoxes, Edit fields, Buttons, ListBox, StatusBar, ProgressBar
├── UEMP.pas                      # HTML preview form unit – loads Preview.HTML into an embedded WebBrowser
├── UEMP.dfm                      # Preview form layout – fullscreen WebBrowser component
├── Clear.bat                     # Cleanup script – removes Delphi temporary files (*.dcu, *.dsk, *.cfg, etc.)
├── Imgs/
│   └── Icon.ico                  # Application icon
├── Resources/
│   ├── Dlls.res                  # Compiled resource file containing embedded OpenSSL DLLs
│   ├── libeay32.dll              # OpenSSL cryptographic library (source for embedding)
│   └── ssleay32.dll              # OpenSSL SSL/TLS library (source for embedding)
├── AGENTS.md                     # Instructions shared by every coding agent (companion to this file)
├── CHANGELOG.md
├── CLAUDE.md                     # Claude Code entry point; contains only `@AGENTS.md`
├── CONTRIBUTING.md
├── LICENSE                       # GNU General Public License v3.0
└── README.md
```

## Technology Stack

| Component        | Details                                                                               |
|------------------|---------------------------------------------------------------------------------------|
| **Language**     | Object Pascal (Delphi 7)                                                              |
| **IDE**          | Borland Delphi 7 (or compatible: Embarcadero RAD Studio)                              |
| **SMTP Library** | Indy 9 (`TIdSMTP`, `TIdMessage`, `TIdAttachment`, `TIdSSLIOHandlerSocket`)            |
| **SSL**          | OpenSSL (`libeay32.dll`, `ssleay32.dll`) embedded as Win32 resources in `Dlls.res`   |
| **HTML Preview** | `TWebBrowser` (OLE/COM Internet Explorer control via `SHDocVw`)                       |
| **Connectivity** | WinInet API (`InternetGetConnectedState`)                                              |
| **UI Styles**    | `TXPManifest` for Windows XP visual themes                                            |
| **Platform**     | Windows only (Win32)                                                                  |

## Architecture

The application has two forms:

1. **Form1 (`TForm1` in `UEM.pas`)** – the main window with three `TGroupBox` sections:
   - **Settings** (`grpdefi`): SMTP host (`edtsmtp`), port (`edtporta`), username (`edtusuario`), password (`edtsenha`) with show/hide toggle (`chksenha`)
   - **Message** (`grpmsg`): sender email (`edtremetente`), sender display name (`edtnomeremet`), subject (`edtassunto`, defaults to `(Sem Assunto)`), HTML body memo (`mmocorpomsg`), and optional attachment (`edtanexo`)
   - **Recipient List** (`grplista`): a `TListBox` (`lstdestinos`) with a right-click popup menu for add/modify/remove/clear/import/export operations

2. **Form2 (`TForm2` in `UEMP.pas`)** – the HTML preview window. `TForm1.btnvisuhtmlClick` saves the memo to `Preview.HTML` in the working directory, and `TForm2.FormShow` navigates an embedded `TWebBrowser` to that file

### Email Sending Flow (`btnenviarmsgClick`)

1. `CheckConexao()` verifies internet connectivity via `WinInet`
2. Progress bar (`pb1`) and status bar (`stat1`) are initialised
3. For each recipient in `lstdestinos`, `TIdMessage` is configured with the HTML body, sender info, and subject
4. `TIdSMTP` authenticates with `atLogin` and connects to the configured host/port
5. The message is sent; the connection is disconnected after each recipient
6. On completion, a success dialog is shown

### First-Run Behaviour (`FormCreate`)

On startup, if `libeay32.dll` or `ssleay32.dll` are not present in `C:\Windows\System32\`, they are extracted from the embedded `Dlls.res` resource and written there to enable SSL/TLS.

## Build Instructions (Historical)

There is no automated build system. Compilation requires a Windows machine with Borland Delphi 7 or a compatible IDE.

1. Open `EM.dpr` in **Borland Delphi 7** (or Embarcadero RAD Studio)
2. Ensure **Indy 9** components are installed in the IDE
3. Compile: **Ctrl+F9** (compile only) or **F9** (build and run)

> **Note:** Run `Clear.bat` to remove Delphi temporary files (`.dcu`, `.dsk`, `.cfg`, etc.) from the working directory.

## Tests and Linting

This project has no automated tests or linters, and no build or deployment pipeline. Three workflows call reusable workflows in `rios0rios0/pipelines`: `claude-review.yaml` and `claude-mention.yaml` (the Claude review and `@claude` responders, needing the `CLAUDE_CODE_OAUTH_TOKEN` secret) and `checks.yaml`, which runs the shared `quality:basic-checks` gate — rebase status and the changelog-fragment rule — on every pull request to `main`. None of them compile Delphi code. The project is a preserved historical archive and no testing infrastructure exists.

## Development Workflow

Because this project is archived and no longer maintained, there is no active development workflow. If making historical corrections or documentation updates:

1. Edit the relevant `.pas`, `.dfm`, or documentation files
2. Open the project in Delphi 7 / RAD Studio to verify compilation if source changes are made
3. Submit a pull request with a clear description of the archival correction

## Coding Conventions

- **Language:** Object Pascal with Delphi 7 naming conventions
  - Form component names use lowercase prefixes (e.g., `edt` for `TEdit`, `btn` for `TButton`, `lbl` for `TLabel`, `mmo` for `TMemo`, `lst` for `TListBox`, `grp` for `TGroupBox`, `pb` for `TProgressBar`, `stat` for `TStatusBar`, `dlg` for dialogs)
  - Event handlers follow Delphi's auto-generated pattern: `<ComponentName><EventName>` (e.g., `btnenviarmsgClick`)
- **UI strings:** The application UI is in Brazilian Portuguese (Português do Brasil)
- **Error handling:** The send loop catches each recipient's failure and writes it to the status bar (`stat1`) instead of aborting; `MessageBox` dialogs are used for prompts, validation errors, and confirmations; no structured logging

## Common Tasks

| Task                            | How                                                                          |
|---------------------------------|------------------------------------------------------------------------------|
| Build the project               | Open `EM.dpr` in Delphi 7, press **Ctrl+F9**                                |
| Run the application             | Press **F9** in Delphi 7, or run the compiled `EM.exe` directly              |
| Clean build artefacts           | Run `Clear.bat` in the project root                                          |

## Notes for AI Assistants

- This is a **Windows-only Win32 application**; all file paths, DLL handling, and UI controls are Windows-specific
- The project is **discontinued** – avoid suggesting feature additions, refactors, or library upgrades
- The source code contains **Brazilian Portuguese** UI strings; do not translate them
- The `Resources/Dlls.res` file is a binary compiled resource – it cannot be edited as plain text
- OpenSSL DLLs (`libeay32.dll`, `ssleay32.dll`) in the `Resources/` folder are **legacy versions** bundled for historical compatibility only
- `.pas` sources are ANSI (Windows-1252) encoded; `�` in Portuguese literals is a UTF-8 display artifact, not a bug. Do not re-encode them to UTF-8, and edit them only with a method that preserves the encoding — UTF-8-only editors refuse or corrupt them
- The HTML preview couples the two forms through the `Preview.HTML` file path; changing it in one unit breaks the other
- The `ContentType := 'text/plain'` then `'text/HTML'` sequence around `Body.Text` in the send loop is intentional Indy 9 behavior; do not simplify it

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->
