# Claude Code - ToDo

A simple, clean to-do list app that runs entirely in your web browser. Add tasks, check them off as you finish them, and see a live counter of how many tasks you still have left for the day. Your list is saved automatically in your browser, so it'll still be there the next time you open the app on the same computer.

There's nothing to install and no internet connection required once you have the file — it's a single web page.

![A to-do list with an input box, a counter showing remaining tasks, and a list of items you can check off.](https://img.shields.io/badge/runs%20in-your%20browser-4f46e5)

## What it does

- ✅ Add new tasks
- ✅ Click a task to mark it done (or undo it)
- ✅ Delete tasks you no longer need
- 🔢 A counter shows how many tasks are still remaining for the day
- 🎉 Celebrates when you've finished everything
- 💾 Remembers your list automatically (saved in your browser)

## How to download and run it

You don't need to know how to code to use this. Just follow these steps.

### The easy way (no software to install)

This is the simplest option and works for everyone.

1. Open the project page in your web browser:
   **https://github.com/Ronitt272/Claude-Code---ToDo**
2. Near the top of the page, click the green **`< > Code`** button.
3. In the little menu that appears, click **Download ZIP**.
4. Find the downloaded file (usually in your **Downloads** folder). It will be named something like `Claude-Code---ToDo-main.zip`.
5. **Unzip it:**
   - **Windows:** Right-click the file → **Extract All…** → **Extract**.
   - **Mac:** Double-click the file.
   This creates a normal folder with the project files inside.
6. Open that folder and find the file named **`index.html`**.
7. **Double-click `index.html`.** It will open in your web browser, and the app is ready to use! 🎉

That's it. To open the app again later, just double-click `index.html` again — no need to re-download.

### The developer way (using Git)

If you have [Git](https://git-scm.com/downloads) installed and are comfortable with a terminal/command prompt, you can do this instead:

```bash
# 1. Download (clone) the project
git clone https://github.com/Ronitt272/Claude-Code---ToDo.git

# 2. Go into the project folder
cd Claude-Code---ToDo

# 3. Open the app in your browser
#    On Windows:
start index.html
#    On Mac:
open index.html
```

## How to use the app

- **Add a task:** Type into the box at the top and press **Enter** (or click **Add**).
- **Mark a task done:** Click the checkbox or the task text. It gets a line through it.
- **Undo a task:** Click it again.
- **Delete a task:** Click the **×** on the right side of the task.
- **Clear all finished tasks:** Click **Clear completed** at the bottom.

The counter near the top always shows how many tasks you still have left to do today.

## Frequently asked questions

**Do I need to be online to use it?**
No. After you've downloaded the file, the app works completely offline.

**Where is my list saved?**
In your web browser on your computer. If you open the app in a different browser or on a different computer, you'll start with a fresh list. Clearing your browser's data will also erase the list.

**Do I need to install anything?**
No. Any modern web browser (Chrome, Edge, Safari, Firefox) can run it.

## For developers

This is a single-file app — all the HTML, CSS, and JavaScript live in `index.html`. There is no build step, no dependencies, and no server. See [`CLAUDE.md`](CLAUDE.md) for a short architecture overview.
