---
title: Software Projects
description: Open-source desktop applications and developer templates by mjselan.
---

# mjselan

I am an experienced IT professional.
This page lists my open-source desktop applications and developer templates.
My main interest is practical software that helps customers get real value from new AI tools.

All projects use the **GPL-3.0** license and target Windows, macOS, and Linux.

---

## Desktop Applications

### 1. Google AI Studio Viewer

![Google AI Studio Viewer](https://raw.githubusercontent.com/mjselan/Google-AI-Studio-Viewer/master/Screenshot.png)

A native desktop application that shows and searches Google AI Studio conversations.

Google AI Studio saves chats as JSON files in Google Drive.
The web interface does not give fast full-text search across old chats.
This application connects to Google Drive with read-only OAuth access.
It copies conversations into a local SQLite database for fast offline search.

- **Repository:** [mjselan/Google-AI-Studio-Viewer](https://github.com/mjselan/Google-AI-Studio-Viewer)
- **License:** GPL-3.0
- **Technology:** C++20, Qt 6 Widgets, SQLite, CMake, QtKeychain
- **Platforms:** Windows, macOS, Linux

#### Key Features

- **Three-pane layout:** View conversations on the left, prompts in the center, and Markdown responses on the right.
- **Offline search:** Search titles, prompts, system instructions, and responses in the local SQLite database.
- **Attachment search:** Search text, code, and PDF files in Google Drive and open the parent conversation.
- **Inline previews:** View uploaded code, text files, and images inside the prompt pane.
- **Attachment toggle:** Collapse large code files or logs into a small badge to keep the view clear.
- **Reasoning view:** Show or hide model thought blocks in Light and Dark themes.
- **Background sync:** Update chats automatically with rate limits and retry delays. Press `F5` to sync manually.
- **Read-only OAuth 2.0:** Request only the `drive.readonly` scope. Use RFC 7636 PKCE with SHA-256 and a loopback callback on `127.0.0.1`.
- **Secure token storage:** Save access and refresh tokens in the operating system vault with QtKeychain.
- **Local server option:** Connect to an OpenAI-compatible server on `http://localhost:8000`, such as Ollama, LM Studio, llama.cpp, or vLLM.

**Note:** To connect to Google Drive, you must create an OAuth Desktop client in Google Cloud Console.

---

### 2. MdEditor (Markdown Editor)

![MdEditor](https://raw.githubusercontent.com/mjselan/MdEditor/main/Screenshot.png)

A small offline Markdown editor with a split view and live preview.

Type Markdown on the left and view the formatted result on the right.
The application uses C++20 and Qt 6 Widgets.
It does not require an account, telemetry, or a network connection.

- **Repository:** [mjselan/MdEditor](https://github.com/mjselan/MdEditor)
- **Releases:** [Download installers](https://github.com/mjselan/MdEditor/releases)
- **License:** GPL-3.0-or-later
- **Technology:** C++20, Qt 6 Widgets, CMake, Ninja, optional KF6Sonnet
- **Platforms:** Windows, macOS, Linux

#### Key Features

- **Live preview:** Limit preview updates to once every 250 ms. Typing stays fast on documents with more than 10,000 lines.
- **Syntax highlighting:** Color headings, bold, italic, strikethrough, code, quotes, lists, and links. Update only changed text blocks.
- **Editing tools:** Use keyboard shortcuts, line numbers, automatic list continuation, and multi-line indent controls.
- **Markdown and math:** Render CommonMark, GitHub Flavored Markdown tables, and task lists. Convert LaTeX math (`$...$` and `$$...$$`) to Unicode.
- **Synchronized scroll:** Scroll the editor pane and the preview pane together.
- **File support:** Use drag-and-drop, recent files, and native `.md` and `.markdown` file associations.
- **Crash recovery:** Save a recovery snapshot every 30 seconds for changed files. Delete the snapshot when the application closes normally.
- **Find and replace:** Press `Ctrl+F` or `Ctrl+H` to search and replace text with match counts and case options.
- **Status bar:** Show live counts for words, characters, and lines.
- **Theme support:** Follow the system Light or Dark theme. Change the theme manually in the View menu.
- **Code-drawn icons:** Draw toolbar and brand icons in code with no external image files.
- **Export and print:** Export documents to HTML or PDF. Print with a light-mode stylesheet.
- **Outline panel:** Press `Ctrl+Shift+O` to list headings and jump to a section.
- **Image paste:** Paste a clipboard image to save a PNG in an `assets/` folder and insert the Markdown link.
- **Optional spell check:** Enable spell check automatically when the build finds KDE Frameworks 6 Sonnet.

---

### 3. CodeReviewBrowser

![CodeReviewBrowser](https://raw.githubusercontent.com/mjselan/CodeReviewBrowser/main/docs/image.png)

A fast native file browser and code editor for code review.

Use this application to read source files without a large IDE.
It also packs selected text files into one `codetree.txt` file for review.

- **Repository:** [mjselan/CodeReviewBrowser](https://github.com/mjselan/CodeReviewBrowser)
- **Releases:** [Download installers](https://github.com/mjselan/CodeReviewBrowser/releases)
- **License:** GPL-3.0
- **Technology:** C++20, Qt 6 Widgets, CMake, Ninja
- **Platforms:** Windows, macOS, Linux

#### Key Features

- **Three-pane layout:** View a folder tree, a file list, and a file preview in resizable panes.
- **Folder navigation:** Use Back, Forward, Up, an editable path bar, recent folders, and drag-and-drop.
- **Read-only by default:** Open files in read-only mode to prevent accidental edits. Click once to unlock editing.
- **Encoding preservation:** Keep the original text encoding, BOM, and line endings (`LF`, `CRLF`, `CR`, or `Mixed`) when you save.
- **Syntax highlighting:** Color code in more than 15 languages with line numbers and zoom controls.
- **Large-file safety:** Stop syntax highlighting for very large files and very long lines.
- **Binary file safety:** Detect binary and unreadable files by content. Keep them visible, but exclude them from preview, edit, and export.
- **Tri-state checkboxes:** Select folders or single text files. Ignore `.gitignore` matches and common build or version-control folders automatically.
- **Background tasks:** Run folder scans, statistics, and exports outside the user interface thread.
- **Selection panel:** Open the Selection Summary panel to remove, clear, save, or load JSON selection files and view totals.
- **`codetree.txt` export:** Save or copy selected files in sorted path order with a Unicode tree and Markdown code blocks.
- **Themes and refresh:** Switch between System, Light, and Dark themes. Refresh files automatically when external tools change them.

---

## Templates

Reusable starter repositories for new software projects.
More templates for frameworks such as MFC and C# are planned.

### OpenCode-Qt

A reusable Qt 6 and C++20 project template for new cross-platform applications.

Copy this repository when you start a new Qt 6 desktop application.
It includes build setup, packaging scripts, and OpenCode V2 configuration.

- **Repository:** [mjselan/OpenCode-Qt](https://github.com/mjselan/OpenCode-Qt)
- **License:** GPL-3.0
- **Technology:** C++20, Qt 6, CMake, Python, GitHub Actions, OpenCode V2
- **Target Platforms:** Windows, macOS, Linux

#### Key Features

- **Starter files:** Includes minimal source and test files (`src/main.cpp` and `tests/test_app.cpp`) that you can replace.
- **CMake setup:** Includes `CMakeLists.txt` and `CMakePresets.json` for debug and release builds.
- **Placeholder system:** Replace seven placeholders (such as `<APP_NAME>` and `<APP_BINARY>`) in files and file names to configure a new project.
- **Environment locator:** Run `tools/find_env.py --write-cmake` to find Qt, CMake, and Ninja automatically.
- **Windows wrapper:** Use `tools\windows\devcmd.bat` to set up MSVC, Qt, and Ninja for commands.
- **Installer scripts:** Includes cross-platform packaging scripts and folders under `Installer/`.
- **Docs and skills:** Includes project conventions under `docs/` and platform skills under `.opencode/skills/`.
- **OpenCode V2 config:** Includes `opencode.json`, `.clangd`, and `AGENTS.md` with setup instructions for `clangd`.

**Note:** Automated CI builds fail on the unedited template because `<APP_NAME>` and `<APP_BINARY>` contain `<` and `>`. Use `[skip ci]` in commit messages on this template repository.

---

## Design Principles

These projects follow three rules:

- **Low resource use:** Compiled C++20 binaries start fast and use little memory.
- **Privacy:** The applications do not include telemetry or user accounts. Data stays on your disk unless you connect Google Drive in Google AI Studio Viewer.
- **Cross-platform support:** All projects target Windows, macOS, and Linux from one codebase.