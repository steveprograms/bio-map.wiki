# bio-map: Getting Started for Contributors

_Last updated October 30, 2026._

## Start here

This guide takes you from a fresh computer to running bio-map on your own machine, then through making and sharing code changes.

**What needs to be installed**

| Terminal (Mac) or PowerShell (Windows)<br>(You can use GitHub desktop instead of typing commands into your terminal) | Typing commands |
| Git | Tracking every change to the code and syncing with GitHub |
| Node.js (includes npm) | Running the app and installing its packages |
| VS Code | Reading and editing the code |
| A GitHub account | Where the shared copy of the code lives |

**Good terms to know**

| Repository (repo) | The project folder, with its full history. The shared copy lives on GitHub. |
| Clone | Download your own working copy of the repo. |
| Branch | A separate line of work, so your changes don't affect anyone else's until they're reviewed. The main line is called `main`. |
| Commit | A save point: a set of changes with a short message saying what and why. |
| Push / pull | Send your commits up to GitHub / bring others' commits down to your copy. |
| Pull request (PR) | A request to merge your branch into `main`, where others can review it. |
| `localhost:3000` | The app running on your own computer, viewable only by you in your browser. |

In the commands below, type or paste the text in the grey boxes and press **Return** (Mac) or **Enter** (Windows). Lines starting with `#` are notes; you don't type them.

## 1. One-time setup

You do this once per computer. Install in the order below, then close and reopen your terminal so it picks up the new tools.

### Open a terminal

- **Mac:** press **Cmd + Space**, type `Terminal`, press Return. Keep it in your Dock for later.
- **Windows:** press the **Windows key**, type `PowerShell`, press Enter. Use PowerShell rather than Command Prompt: the commands in this guide are written for it. (On Windows 11, PowerShell opens inside an app called Terminal; that's fine.)

The terminal always works in one folder at a time, like `getwd()` in R. `pwd` shows which folder you're in; `cd foldername` moves into a folder; `cd ..` goes up one level.

### Install Git

- **Mac:** in Terminal, run `git --version`. If Git isn't installed, macOS offers to install the "command line developer tools". Click **Install** and wait a few minutes.
- **Windows:** download Git from [git-scm.com/downloads](https://git-scm.com/downloads) and run the installer. Keep the default choices, with one change: on the "default editor" screen, choose **Visual Studio Code**.

### Install Node.js

Download the installer marked **LTS** (long-term support) from [nodejs.org](https://nodejs.org) and run it with the default choices. npm, the package manager, comes with it. The app needs Node 20.9 or newer.

### Install VS Code

Download from [code.visualstudio.com](https://code.visualstudio.com) and install.

- **Mac:** drag it into Applications, open it once, then press **Cmd + Shift + P**, type `shell command`, and choose **Shell Command: Install 'code' command in PATH**. This lets you open a folder in VS Code from Terminal.
- **Windows:** keep "Add to PATH" ticked during install (it is by default).

### Seting up Git

1. In your terminal, sign in:

```
gh auth login
```

Answer the questions with: **GitHub.com** → **HTTPS** → **Yes** (authenticate Git with your GitHub credentials) → **Login with a web browser**. Copy the one-time code it shows, press Enter, and paste the code into the browser page that opens.

### Tell Git who you are

Your name and email appear on every commit you make. Use the email on your GitHub account:

```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Check everything is installed

Close and reopen the terminal, then run each line. Each should print a version number, not an error:

```
git --version
node --version
npm --version
code --version
gh --version
```

If one says "command not found" (Mac) or "is not recognized" (Windows), see [Troubleshooting](#troubleshooting).

## 2. Get the code

### Copy the repo's address

Open the `bio-map` repo on GitHub. Click the green **Code** button, choose the **HTTPS** tab, and click the copy icon. The address ends in `bio-map.git`.

### Clone it into a projects folder

Keep your code in one folder, for example `code` inside Documents. Don't put it in a folder that is synced by iCloud, OneDrive, etc.

**Mac:**

```
cd ~/Documents
mkdir code
cd code
git clone PASTE-THE-ADDRESS-HERE
cd bio-map
```

**Windows (PowerShell):**

```
cd $HOME\Documents
mkdir code
cd code
git clone PASTE-THE-ADDRESS-HERE
cd bio-map
```

Replace `PASTE-THE-ADDRESS-HERE` with the address you copied (paste with **Cmd + V** on Mac; **Ctrl + V** or a right-click in PowerShell). If `mkdir code` says the folder already exists, that's fine: carry on.

### Open it in VS Code

From the `bio-map` folder in your terminal:

```
code .
```

(The `.` means "this folder".) Or open VS Code and use **File → Open Folder…** and pick `bio-map`. If VS Code asks whether you trust the authors of the files, choose **Yes**.

## 3. Run the app

The commands are the same on Mac and Windows. Run them from the `bio-map` folder (the VS Code terminal is already there).

### Install the packages (first time, and after updates)

```
npm install
```

This downloads every package the app depends on into a `node_modules` folder, like `install.packages()` for a whole project at once. Warnings are normal, only lines saying **ERR!** are a problem. Run it again whenever someone changes `package.json` (you'll see it in the changes you pull).

### Start the app

```
npm run dev
```

When it prints a line with `http://localhost:3000`, open that address in your browser. You should see the app running in the browser.

- The app reloads by itself when you save a file, so leave it running while you work.
- To stop it, click in the terminal and press **Ctrl + C** (on Mac too).
- The data files the map uses are already in the repo (`public/data/`), so you don't need to download or build any data. Rebuilding data is covered in `DATA.md` in the repo, and most people never need it.

### Tests

The project has two kinds of automated tests. Run them before pushing a change.

Before your first end-to-end run, download the test browser once:

```
npx playwright install chromium
```

#### Running the tests

| `npm test` | Unit tests: the statistics, map layer settings, panels and data files, without a browser |
| `npm run test:e2e` | End-to-end tests: opens the real app in a browser and clicks through it like a person |
| `npm run build` | Builds the app the way the live site does, including a full type check that the tests don't do |

## 4. Making a code change (adding a feature, fixing a bug, etc)

For any change to the codebase, you'll follow the same loop: make a new branch, make your code changes and save them, commit with git, push with git, open a pull request on GitHub, merge into the `main` branch after reviewing.

```mermaid
flowchart LR
    A[Pull latest main] --> B[Make a branch]
    B --> C[Edit and test]
    C --> D[Commit]
    D -- more changes --> C
    D --> E[Push to GitHub]
    E --> F[Open pull request]
    F --> G[Review]
    G -- changes requested --> C
    G -- approved --> H[Merge into main]
    H -. next change .-> A
```

You can commit many times before pushing, and push code up to GitHub as many times as needed. Only committing and pushing directly to `main` (which shouldn't be possible), and merging a Pull Request into `main` on GitHub will add your changes to the working demo app.

### Step by step

1. **Start from the latest `main`.** There may be new work on `main` that your local copy of the branch doesn't have, so you'll pull with `git pull` when on `main` so that your `main` branch is synced with GitHub's `main` branch:

   ```
   git checkout main
   git pull
   npm install
   ```
2. **Make a new branch** named for what you're doing:

   ```
   git checkout -b your-new-branch-name-here
   ```

3. **Make any code changes** in VS Code. Save often. Use `npm run dev` to run the app locally and check how your changes affect the app as you go.
4. **See what you changed since your last 'commit':**

   ```
   git status
   git diff
   ```

   `git status` lists changed and new files; `git diff` shows the exact lines (press **q** to leave it). To throw away your changes to one file and get back the last committed version: `git restore path/to/file`.
5. **Check before committing.** Run `npm test` and `npm run build`. If you changed anything on the map or a panel, also run `npm run test:e2e`.
6. **Commit** (save a checkpoint). This is different than saving in VSCode - When you save in VSCode, VSCode remembers your changes. But `git` isn't saving them yet. You'll need to 'stage' your changes (`git add` commands), and then 'commit' those changes (which take what you've staged, and add them to your branch as a new 'commit'.

   ```
   git add -A
   git commit -m "Put your message describing what the changes your committing do, surrounded by double quotes, eg. Adds color to county lines"
   ```

7. **Push your branch to GitHub.** The first you push a new branch you've created, you'll need this command to link your locally created branch to a version of it that will exist on GitHub and be synced to your local branch:

   ```
   git push -u origin whatever-you-named-your-new-branch
   ```

   After that, you can just use `git push` to push any newly committed changes.
8. **Open a pull request:**

Go to the repo on GitHub, where a yellow banner offers **Compare & pull request**. In the description, say what you changed, why, and how you checked it ("ran all tests; checked smoke-days on the map for California").
9. **Review.** Other teammates can make comments on your Pull Request, request changes, or approve it.
10. **Merge.** Once you and/or other teammates are happy with the Pull Request, click **Merge pull request** on GitHub. This takes your committed changes on the branch you created, and adds them to the `main` branch, along with your commit history. When changes occur to the `main` branch, the `main` code will be re-deployed to the Vercel url and the demo application will update (barring deploy errors).

### If `main` moved while you worked


### Important Notes on Committing

- Don't commit passwords, API keys, tokens, etc. Committing and pushing means that what you've committed ends up on the public GitHub repository.
- Don't commit really large raw data files.
- Try to create a new branch for each change/feature/bug you're working on.

## 6. Vercel, Deploys, and the Demo app

The public site, [bio-risk-map.vercel.app](https://bio-risk-map.vercel.app), is hosted by **Vercel**. It's connected to the GitHub repo and **deploys `main` automatically**: a few minutes after a pull request is merged, the change is live. There's no separate manual step required to re-deploy `main` which is why every code change should go through a pull request first and not just be committed/merged directly to `main`.

## Common Commands

(Same for Mac and Windows unless noted)

| Go to the project | Mac: `cd ~/Documents/code/bio-map` · Windows: `cd $HOME\Documents\code\bio-map` |

| Open it in VS Code | `code .` |

| Install or update packages | `npm install` |

| Start the app (then open localhost:3000) | `npm run dev` |

| Stop the app | **Ctrl + C** in its terminal |

| Run unit tests / browser tests / full build | `npm test` · `npm run test:e2e` · `npm run build` |

| Get the latest `main` | `git switch main` then `git pull` |

| Start a new branch | `git switch -c feature/short-name` |

| See what changed | `git status` · `git diff` |

| Commit everything | `git add -A` then `git commit -m "What changed"` |

| Push (first time on a branch) | `git push -u origin feature/short-name` |

| Push (after that) | `git push` |

| Open a pull request | `gh pr create --fill --base main` |

| Bring `main` into your branch | `git pull origin main` |

| Delete a merged branch | `git branch -d feature/short-name` |

| List your branches (current one starred) | `git branch` |

| Show recent commits | `git log --oneline -10` |
