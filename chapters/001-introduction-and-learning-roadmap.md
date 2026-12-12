# 001 — Introduction and learning roadmap

Welcome to Sublime Text Notes. This first chapter explains what Sublime Text is, what it is not, how these notes are organized, and how to practice without risking important files.

## What is Sublime Text?

Sublime Text is a cross-platform text editor. You can use it to write ordinary text, edit source code, search through folders, compare changes, open projects, run external build tools, and customize your editing environment. It is known for a fast keyboard-driven workflow, but you do not need to memorize shortcuts before you begin.

An editor changes files. A programming language gives meaning to code. A compiler, interpreter, or runtime executes that code. These are related jobs, but they are different tools:

| Job | Example |
|---|---|
| Edit a file | Write `hello.py` in Sublime Text |
| Interpret code | Run `python hello.py` with Python installed |
| Manage changes | Use Git to save and compare versions |
| Build inside the editor | Configure a Sublime Text build system to call Python |

Sublime Text can help call an external tool, but it does not automatically install Python, Node.js, Git, or any other command-line program.

## Learn the editor in layers

A beginner can learn Sublime Text in a useful order:

1. **Understand the window.** Learn tabs, groups, the sidebar, the status bar, and the Command Palette.
2. **Edit text confidently.** Practice selection, multiple cursors, search, replace, indentation, and saving.
3. **Open a project.** Learn folder navigation, project files, and project-specific settings.
4. **Customize safely.** Use user settings, key bindings, snippets, and packages without editing the built-in defaults.
5. **Connect tools.** Configure build systems, the command-line launcher, Git integration, and language tooling.
6. **Develop extensions.** Learn the Python API and package structure only after everyday workflows are comfortable.

This order is why the course begins with small tasks and introduces package development later.

## A safe practice setup

Create a scratch folder named `sublime-practice`. Put copies of sample files there. Use plain text files first; they work even when you have not installed a programming language.

Example file `notes.txt`:

```text
Sublime Text practice

Task 1: learn how to select a word.
Task 2: find every use of the word task.
Task 3: save a second copy as notes-copy.txt.
```

When an exercise asks you to change settings or key bindings, use the user configuration area opened by Sublime Text's Preferences menu. Avoid editing files inside the installation folder: updates can replace them, and a syntax mistake there may make the editor harder to recover.

## Version, platform, and terminology

These notes focus on the current Sublime Text 4 documentation. Some screens, menus, file paths, and shortcuts differ between Windows, macOS, and Linux. If a chapter gives a keyboard shortcut, treat it as a starting point and check the menu item or the official documentation for your platform.

A few terms used throughout the course:

- **View:** An open text buffer displayed in a tab.
- **Window:** The application window that contains groups and views.
- **Group:** A region of a window that can show one or more tabs.
- **Project:** A saved definition of folders and project-specific editor settings.
- **Package:** A collection of Sublime Text resources such as syntax definitions, snippets, themes, or plugins.
- **Build system:** A configuration that runs an external command and displays its output in Sublime Text.

We will explain each term when it becomes useful; this list is only a preview.

## How to use each chapter

Read one chapter, open Sublime Text, and repeat the examples. Attempt exercises before reading the answer. When a challenge asks you to customize something, write down your original setting first so you can undo the change. If a shortcut differs on your computer, use the menu or Command Palette to find the equivalent command.

Do not install a large collection of packages at the beginning. First learn the built-in tools. Later chapters explain how to choose packages, back up configuration, and troubleshoot conflicts.

## Example: editing without running code

1. Open Sublime Text.
2. Create a new file.
3. Type `My first Sublime Text note`.
4. Save it in your scratch folder as `first-note.txt`.
5. Close the tab and reopen the file from the sidebar or Command Palette.

This simple sequence teaches the core loop: create, edit, save, close, and reopen. No programming runtime is needed.

## Exercises with answers

### Exercise 1: Editor or programming language?

Is Sublime Text a programming language?

**Answer:** No. It is a text editor. You can write programs in it, but another tool such as Python or Node.js runs those programs.

### Exercise 2: Separate the jobs

You write `print("Hello")` in a file and want to see the output. Which tool edits the file, and which tool executes it?

**Answer:** Sublime Text edits the file. A Python interpreter executes it, provided Python is installed and available to your operating system.

### Exercise 3: Make a safe workspace

Why should a beginner practice in a scratch folder rather than changing files in an important project?

**Answer:** A scratch folder makes experiments easy to undo and reduces the chance of damaging project files. It is also a good place to test settings and search/replace operations.

### Exercise 4: Find a platform-specific shortcut

A chapter gives a shortcut that does not work on your computer. What should you do?

**Answer:** Check the equivalent menu item or Command Palette command, then consult the official key bindings documentation for your platform. Do not assume the same keys are used on every OS.

## Challenge: create your practice notebook

Create a folder named `sublime-practice`. Inside it, make two text files: `todo.txt` and `ideas.txt`. Add three lines to each, save them, close their tabs, and reopen them. Then write down one menu command you used and one keyboard shortcut you discovered.

**Worked solution:** `todo.txt` might contain three tasks, while `ideas.txt` contains three short notes. Save both in the scratch folder. Reopen each from the sidebar or Command Palette. Record any shortcut shown beside the menu command on your operating system. The exact shortcut can differ by platform; the important result is that both files reopen with their saved contents.

## Key takeaways

- Sublime Text edits text; language runtimes execute programs.
- Begin with the built-in editor and a scratch folder.
- Learn in layers: interface, editing, projects, customization, tools, then plugins.
- Prefer user configuration over changing built-in installation files.
- Use platform-specific documentation when shortcuts and paths differ.

## References

- [Official Sublime Text documentation](https://www.sublimetext.com/docs/)
- [Official Sublime Text download and release information](https://www.sublimetext.com/download)
- [Sublime Text support forum](https://forum.sublimetext.com/)