# Day 22 — Azure Repos: Git, Pull Requests & Branch Policies

**Phase 6 — Azure DevOps**

> Everybody has a folder somewhere with files called `report_final`, `report_final_v2`, and `report_final_v2_REALLY_FINAL`. That's version control. It's terrible version control, but it's an attempt at solving a real problem: you want to change something without losing what you had. Now imagine five people editing that folder at once, and the files are the application your company runs on. Today we do it properly. You'll write the first real code of this phase, and then you'll do something that sounds backwards: you'll lock **yourself** out of your own main branch. By the end of the video, no change can reach production-bound code without a second person agreeing to it, and that includes you, the owner of the entire organization.

---

## What You'll Learn

**Part One — Git and Your First Repository**

- What Git is, and the nine words that cover almost everything you'll do with it
- Creating a repository, cloning it, and signing in **without a password or a token**
- Writing the expenses app and pushing it
- **Why deleting a secret from your code doesn't delete it**, shown live
- Branching strategies: which one to choose, and why most teams are moving to the simplest

**Part Two — Working Safely as a Team**

- **Branch policies**: the rules that protect `main`, and what each one really does
- Watching Azure DevOps reject your own push
- A complete **pull request**: branch, push, review, comment, fix, approve, merge
- The four merge types, in pictures
- Creating a merge conflict on purpose and fixing it calmly
- Pull request templates, tags, reverting, and an interview keyword table

---

## Before We Begin

**What today costs: nothing.** Unlimited private repositories are included, and every step is ✅ Free Tier.

| | Cost | Today |
|---|---|---|
| Azure Repos, for up to 5 Basic users | **Free** | ✅ |
| Git and Visual Studio Code | **Free** | ✅ |
| Copilot code reviews in pull requests | Billed by usage to your Azure subscription | 💳 mentioned only |
| Advanced Security: secret, code and dependency scanning | Billed per person who commits code | 💳 mentioned only |

**Set this up first:**

- The organization and `LWM-Expenses` project from Day 21, with the backlog.
- **The number of your story** *"As an employee, I want to claim training costs."* You wrote it down yesterday. In this script I'll call it **`#12`**. **Use your own number wherever you see `#12`.**
- **`Priya Sharma`**, signed in to Azure DevOps in a private window.
- Two free programs installed on your computer:
    - **Git** from `https://git-scm.com`. On Windows, accept the defaults and make sure **Git Credential Manager** stays ticked.
    - **Visual Studio Code** from `https://code.visualstudio.com`.

!!! tip "Do I need to install Node.js?"
    Our app is written in JavaScript and runs on **Node.js**. You can follow today without installing it. If you want to run the app on your own computer, install the **LTS** version from `https://nodejs.org`. From tomorrow, the pipeline runs it for us.

!!! note "How deep do we go on Git?"
    This video teaches the Git you need for day-to-day work in Azure Repos. If you want the deep version, there's a full Git section in my separate DevOps series, linked in the description. You don't need it to follow along.

---

## PART ONE — GIT AND YOUR FIRST REPOSITORY

### Part 1 — What Git Is

#### The Idea

**Git is a tool that remembers every version of every file in a folder, who changed it, when, and why.** It runs on your own computer. It doesn't need the internet.

**Azure Repos is a place in the cloud to keep that folder and its history, so a team can share it.** It adds the things Git doesn't have: permissions, code reviews and rules.

So Git is the tool, and Azure Repos is the home.

#### Nine Words

These nine words cover about 95% of daily work:

| Word | Plain meaning |
|---|---|
| **Repository** (repo) | A project folder with its complete history |
| **Clone** | Download a full copy to your computer, history included |
| **Commit** | Save a snapshot, with a message saying why |
| **Branch** | A separate line of work, so you don't disturb anyone |
| **Push** | Send your commits up to Azure Repos |
| **Pull** | Bring other people's commits down to you |
| **Merge** | Combine one branch into another |
| **Pull request** (PR) | Ask the team to review your branch before it's merged |
| **main** | The branch everyone agrees is the official version |

#### Where Your Work Lives

The part that confuses beginners is that a change passes through four places:

```text
 YOUR COMPUTER                                               AZURE REPOS
┌──────────────┐  git add   ┌──────────┐  git commit  ┌────────────┐  git push  ┌──────────┐
│ Working files│ ─────────► │ Staging  │ ───────────► │ Local repo │ ─────────► │  Remote  │
│ (you edit)   │            │ (chosen) │              │ (saved)    │            │ (shared) │
└──────────────┘            └──────────┘              └────────────┘            └──────────┘
```

**A commit is not shared.** You can commit all day and nobody sees a thing until you **push**. When a colleague says "I can't see your change," this diagram is the reason.

!!! note "You'll see 'TFVC' as an option"
    When creating a repository, Azure DevOps also offers **TFVC**, Team Foundation Version Control. It's an older system where the server holds everything. **Always choose Git.** TFVC exists for companies with old projects that haven't moved.

---

### Part 2 — Creating the Repository

Every project starts with one empty repository that has the same name as the project. A project can hold as many as you like, and we'll make our own.

#### Hands-On: Create `expenses-web` ✅

1. Open `LWM-Expenses` → **Repos → Files**. **✅**
2. Select the repository name at the top of the page to open the list, then **+ New repository**. **✅**
3. Fill it in: **✅**

    | Setting | Value | Why |
    |---|---|---|
    | **Repository type** | Git | |
    | **Repository name** | `expenses-web` | Short, lowercase, hyphens |
    | **Add a README** | Ticked | Gives the repo a first commit, so there's a `main` branch |
    | **Add a .gitignore** | **Node** | See below |

4. **Create**. **✅**

**`.gitignore`** is a list of files Git should pretend don't exist. Choosing *Node* fills it in with the usual ones, such as `node_modules`, which can hold thousands of downloaded files that don't belong in your history.

---

### Part 3 — Signing In Without a Password

Git on your computer has to prove who you are to Azure Repos. There are three ways:

| Method | How it works | Use it? |
|---|---|---|
| **Browser sign-in** through Git Credential Manager | A browser window opens and you sign in normally, MFA included. A short-lived token is stored safely and refreshed for you | **Yes. This is the recommended one** |
| **SSH key** | A key pair: private half on your computer, public half in Azure DevOps | Good on Linux and macOS |
| **Personal access token** | A long password you create and paste in | Last resort. It leaks easily |

You met this idea on Day 17: **short-lived tokens beat long-lived passwords.** If a token that lasts an hour leaks, you have a small problem. If a token that lasts a year leaks, you have a big one.

#### Hands-On: Clone It ✅

1. Open **VS Code**, then **Terminal → New Terminal**. Tell Git who you are. This name gets stamped on every commit: **✅**

    ```bash
    git config --global user.name "Your Name"
    git config --global user.email "you@example.com"
    ```

2. Ask Git to use browser sign-in tokens for Azure Repos rather than creating personal access tokens behind the scenes: **✅**

    ```bash
    git config --global credential.azreposCredentialType oauth
    ```

3. In Azure DevOps, on the **Files** page of `expenses-web`, select **Clone** at the top right. Then select **Clone in VS Code**. **✅**
4. Allow the browser to open VS Code, choose a folder on your computer, and sign in when the window appears. **✅**
5. When VS Code asks, **open the cloned repository** and choose to trust the folder. **✅**

You now have a full copy, with its history. If the button doesn't work on your computer, copy the HTTPS address from the same **Clone** window and run `git clone <address>` in the terminal.

!!! warning "If sign-in fails"
    The usual cause is an old saved password for a different account. On Windows open **Credential Manager → Windows Credentials**, remove anything that starts with `git:https://dev.azure.com`, and try again. You'll get a fresh sign-in window.

---

### Part 4 — Writing the App

Now the code. It's a small web service with one job: tell an employee whether a claim follows company policy.

Don't worry if you've never written JavaScript. I'll explain what each file is for, and you can copy the contents straight from the course notes.

#### Hands-On: Create Five Files ✅

In VS Code, use the **New File** icon in the Explorer. If you type a path like `src/rules.js`, VS Code creates the folder for you.

**1. `package.json`** — the app's identity card: its name and the commands it supports. **✅**

```json title="package.json"
{
  "name": "expenses-web",
  "version": "1.0.0",
  "private": true,
  "description": "LearnWithMithran expenses app",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "test": "node --test",
    "test:ci": "node --test --test-reporter=spec --test-reporter-destination=stdout --test-reporter=junit --test-reporter-destination=test-results.xml"
  },
  "engines": {
    "node": ">=22"
  }
}
```

**2. `package-lock.json`** — the exact version of everything the app depends on. Ours depends on nothing yet, so it's short. It becomes important tomorrow. **✅**

```json title="package-lock.json"
{
  "name": "expenses-web",
  "version": "1.0.0",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "expenses-web",
      "version": "1.0.0",
      "engines": {
        "node": ">=22"
      }
    }
  }
}
```

**3. `src/rules.js`** — the company policy. Each category has a limit, and a function checks a claim against it. **✅**

```javascript title="src/rules.js"
// The company expense policy, in one place.
const LIMITS = { travel: 500, meals: 75, software: 200 };

function checkClaim(category, amount) {
  const limit = LIMITS[category];
  if (limit === undefined) {
    return { approved: false, reason: `Unknown category: ${category}` };
  }
  if (!Number.isFinite(amount) || amount <= 0) {
    return { approved: false, reason: 'Amount must be a positive number' };
  }
  if (amount > limit) {
    return { approved: false, reason: `Over the ${category} limit of ${limit}` };
  }
  return { approved: true, reason: 'Within policy' };
}

module.exports = { LIMITS, checkClaim };
```

**4. `server.js`** — the web server. It answers on three addresses: a home page, `/health`, and `/api/check`. **✅**

```javascript title="server.js"
const http = require('node:http');
const fs = require('node:fs');
const path = require('node:path');
const { checkClaim } = require('./src/rules');

const port = process.env.PORT || 3000;
const environment = process.env.APP_ENVIRONMENT || 'local';

// The pipeline writes version.txt. On your own machine it doesn't exist.
const versionFile = path.join(__dirname, 'version.txt');
const version = fs.existsSync(versionFile)
  ? fs.readFileSync(versionFile, 'utf8').trim()
  : 'dev-build';

const page = `<!doctype html>
<title>LWM Expenses</title>
<h1>LWM Expenses</h1>
<p>Environment: <b>${environment}</b> | Version: <b>${version}</b></p>
<p>Try <a href="/api/check?category=meals&amount=60">a 60 meal claim</a>.</p>`;

function sendJson(res, status, body) {
  res.writeHead(status, { 'Content-Type': 'application/json' });
  res.end(JSON.stringify(body));
}

const server = http.createServer((req, res) => {
  const url = new URL(req.url, 'http://localhost');
  if (url.pathname === '/health') {
    return sendJson(res, 200, { status: 'ok', version, environment });
  }
  if (url.pathname === '/api/check') {
    const category = url.searchParams.get('category');
    const amount = Number(url.searchParams.get('amount'));
    return sendJson(res, 200, checkClaim(category, amount));
  }
  if (url.pathname === '/') {
    res.writeHead(200, { 'Content-Type': 'text/html' });
    return res.end(page);
  }
  return sendJson(res, 404, { error: 'Not found' });
});

server.listen(port, () => console.log(`Listening on ${port}, version ${version}`));
```

Remember the word **version** in that file. On Day 24 it lets us prove exactly which build is running in production.

**5. `test/rules.test.js`** — automated tests. Each one makes a claim and says what the answer must be. **✅**

```javascript title="test/rules.test.js"
const { describe, test } = require('node:test');
const assert = require('node:assert');
const { checkClaim } = require('../src/rules');

describe('expense policy', () => {
  test('approves a meal within the limit', () => {
    assert.strictEqual(checkClaim('meals', 60).approved, true);
  });

  test('rejects a meal over the limit', () => {
    assert.strictEqual(checkClaim('meals', 90).approved, false);
  });

  test('rejects an unknown category', () => {
    assert.strictEqual(checkClaim('holidays', 10).approved, false);
  });

  test('rejects a negative amount', () => {
    assert.strictEqual(checkClaim('travel', -5).approved, false);
  });
});
```

If you installed Node.js, try `npm test` and you'll see four passes. Then run `npm start` and open `http://localhost:3000`. Press **Ctrl+C** to stop it. **✅**

#### Hands-On: Commit and Push ✅

1. Select the **Source Control** icon in VS Code. Your five new files are listed, each marked **U** for untracked. **✅**
2. Hover over **Changes** and select **+** to stage them all. That's `git add`. **✅**
3. Type a message: `Add expense policy checker with tests`. Select **Commit**. **✅**
4. Select **Sync Changes** to push. **✅**

    The same thing in the terminal, so you recognise it:

    ```bash
    git add .
    git commit -m "Add expense policy checker with tests"
    git push
    ```

5. Go back to Azure DevOps → **Repos → Files** and refresh. **Your code is there.** **✅**
6. Open **Repos → Commits** and select yours. Every line you added is shown in green. **✅**

!!! tip "Write commit messages for a tired stranger"
    `fixed stuff` helps nobody. A good message finishes this sentence: *"If you apply this commit, it will…"* → *"Add expense policy checker with tests."* The tired stranger reading it at 2am in eight months is usually you.

---

### Part 5 — The Secret That Won't Delete

On Day 18 I told you that deleting a password from your code doesn't delete it. Now I can show you. We'll use a throwaway repository and a completely fake password.

#### Hands-On: Leak a Fake Secret ✅

1. In **Repos**, create another repository called `secret-demo`, with a README. **✅**
2. On its **Files** page, open the menu and choose **New → File**, named `config.txt`. Paste this and select **Commit**: **✅**

    ```text
    DatabasePassword=NotARealPassword-JustForTheDemo
    ```

3. "Oh no, that shouldn't be there." So open the file, choose **Delete** from its menu, and commit. **It's gone. The file list is clean.** **✅**
4. Now open **Repos → Commits**. Select the commit that *added* the file. **✅**

    **There's the password.** Anyone who can read this repository can read it, today or in five years. Everyone who cloned it has a copy on their laptop.

5. Clean up: **Project settings → Repositories → `secret-demo` → … → Delete**. **✅**

!!! danger "What to do when it really happens"
    **Change the password first. Immediately.** Before you clean up, before you write an apology. Treat it as stolen the moment it was pushed.

    Rewriting history to remove it is possible, but it's difficult, it disrupts everyone, and it can't reach the copies people already have. **Changing the secret is the fix. Cleaning up is just tidying.**

    And the way to prevent it is Day 18: the secret lives in Key Vault, and your code holds only a reference. 💳 There's also a paid add-on, GitHub Advanced Security for Azure DevOps, that blocks a push when it recognises a secret.

---

### Part 6 — Branching Strategies

A **branching strategy** is your team's agreement about when to create branches and when to merge them. There are three names to know:

**1. Feature branches with pull requests.** `main` is always in good shape. Each piece of work gets a short branch, and it returns through a pull request.

```text
main      ●────●─────────●──────────●────►
               \       /  \        /
feature/a       ●────●     \      /
feature/b                   ●────●
```

**2. GitFlow.** Several permanent branches: `main`, `develop`, plus `feature/`, `release/` and `hotfix/` branches. It suits software with scheduled, numbered releases, where you support several versions at once.

**3. Trunk-based development.** Everyone merges to `main` at least once a day, using very short branches. Unfinished work is hidden behind an on/off switch in the code called a **feature flag**.

| | Feature branches + PR | GitFlow | Trunk-based |
|---|---|---|---|
| **Complexity** | Low | High | Low, but needs discipline |
| **Branches live for** | Days | Weeks | Hours |
| **Merge conflicts** | Few | Many | Very few |
| **Good for** | Most teams | Scheduled, versioned releases | Experienced teams with strong automated tests |

**We'll use feature branches with pull requests, and it's what I'd recommend to almost any team starting out.** Whichever you choose, one rule beats all the others: **the longer a branch lives, the more it hurts to merge.** Keep them short.

Use folder-style names: `feature/training-category`, `bugfix/negative-amount`. Azure Repos shows them as folders, and you can apply rules to a whole folder at once.

---

## PART TWO — WORKING SAFELY AS A TEAM

> **Halfway point.** Your code is stored, shared, and has a history. But right now anyone on the team can push anything to `main` at any time, with nobody checking. That includes you at the end of a long Friday. The rest of today is about fixing that.

---

### Part 7 — Branch Policies

#### What They Are

**A branch policy is a rule Azure Repos enforces on a branch.** The moment you turn on one required policy, two things happen automatically:

- **Nobody can push directly to that branch.** Changes can only arrive by pull request.
- **The branch can't be deleted.**

Here's the full menu:

| Policy | What it does | My advice |
|---|---|---|
| **Require a minimum number of reviewers** | Somebody else must approve | **Always on** |
| **Check for linked work items** | Every change must be tied to a story or bug | **On.** This is your audit trail |
| **Check for comment resolution** | No merging while a question is still open | **On.** Cheap and very effective |
| **Limit merge types** | Controls how history looks | On, once you've picked a style |
| **Build Validation** | The code must build and pass its tests | **The most valuable one. We add it tomorrow** |
| **Status Checks** | An outside service must say yes | When you have such a tool |
| **Automatically included reviewers** | Certain people are added when certain files change | For sensitive folders |

#### Hands-On: Protect `main` ✅

1. **Repos → Branches**. Hover over `main`, select the **… menu → Branch policies**. **✅**
2. Turn on **Require a minimum number of reviewers**. Set it to **1**. **✅**

    Now look at the options underneath, because this is where teams get it wrong:

    | Option | Set it to | Why |
    |---|---|---|
    | **Allow requestors to approve their own changes** | **Off** | If you can approve yourself, there's no review |
    | **Prohibit the most recent pusher from approving their own changes** | **On** | Closes a loophole: a reviewer adds their own code to your branch, then approves it |
    | **Allow completion even if some reviewers vote to wait or reject** | **Off** | A "no" should mean no |
    | **When new changes are pushed** | **Reset all approval votes** | Otherwise I could get approval, then add something completely different |

3. Turn on **Check for linked work items**, set to **Required**. **✅**
4. Turn on **Check for comment resolution**, set to **Required**. **✅**
5. Turn on **Limit merge types** and tick only **Squash merge**. I'll explain that choice in Part 11. **✅**
6. Go back to **Repos → Branches**. There's now a small **policy badge** beside `main`. **✅**

!!! tip "Working alone?"
    If you have no Priya account, turn **Allow requestors to approve their own changes** on, so you can finish the exercises. Just know that in a real team that setting makes the review meaningless.

---

### Part 8 — Watch It Say No

A rule you haven't tested is a rule you're only hoping for. Let's try to break it.

#### Hands-On: Push to a Protected Branch ✅

1. In VS Code, add a line to `README.md`: `Quick change straight to main`. **✅**
2. Commit it, and push. **✅**

    ```text
    ! [remote rejected] main -> main (TF402455: Pushes to this branch are not permitted;
      you must use a pull request to update this branch.)
    ```

    **You own this organization, and you were refused.** That's the point. Most bad changes aren't made by attackers. They're made by good people in a hurry.

3. Undo your local commit. In VS Code: **Source Control → … menu → Commit → Undo Last Commit**, then discard the change to `README.md`. In the terminal that's: **✅**

    ```bash
    git reset --soft HEAD~1
    git restore --staged README.md
    git restore README.md
    ```

!!! warning "Someone can still get past the rules"
    There are two permissions that skip policies: **Bypass policies when completing pull requests** and **Bypass policies when pushing**. You'll find them in **Project settings → Repositories → `expenses-web` → Security**. As an administrator you could grant them to yourself.

    Emergencies do happen, so a team may give these to one or two people. Keep the list tiny, and know that a bypass is recorded on the pull request, along with the reason.

---

### Part 9 — Your First Pull Request

Time for real work. Employees want to claim training costs: a limit of 300.

#### Hands-On: Start From the Work Item ✅

1. **Boards → Boards**, and open **I want to claim training costs**. **✅**
2. Under **Development**, select **Create a branch**. **✅**

    | Field | Value |
    |---|---|
    | **Name** | `feature/training-category` |
    | **Based on** | `expenses-web`, branch `main` |
    | **Work items to link** | Already filled in |

3. **Create branch**. **✅**

    Look at what you didn't have to do. You didn't need to remember to link anything. **The branch knows which story it belongs to from the moment it's created.**

4. Back in VS Code, fetch the new branch and switch to it. Use the branch name in the bottom-left corner, or: **✅**

    ```bash
    git fetch
    git switch feature/training-category
    ```

5. In `src/rules.js`, change one line: **✅**

    ```javascript
    const LIMITS = { travel: 500, meals: 75, software: 200, training: 300 };
    ```

6. Commit with this message, using your own story number, and push: **✅**

    ```bash
    git commit -am "Add training category with a limit of 300 #12"
    git push
    ```

    Typing **`#12`** in a message links the commit to that work item.

#### Hands-On: Open the Pull Request ✅

1. In **Repos → Files** you'll see a banner saying you just updated a branch. Select **Create a pull request**. **✅**

    The other way: **Repos → Pull requests → New pull request**. When you push a new branch from the terminal, the output also includes a link that opens this page.

2. Check the direction at the top: **`feature/training-category` into `main`**. **✅**
3. Fill in the rest: **✅**

    - **Title:** `Add training category to the expense policy`
    - **Description:** say what changed and **why**. The reviewer can already see *what* from the code.
    - **Reviewers:** Priya
    - **Work items:** already linked

4. **Create**. **✅**

Now look at the page. It shows your policies as a checklist: **reviewers not yet approved**, **work item linked**, **comments resolved**. And the merge button won't work.

!!! tip "Not ready yet? Make it a draft"
    Select the arrow beside **Create** and choose **Create as draft**. It says "have a look, but I'm not finished." Drafts can't be merged, and they don't trigger build validation.

---

### Part 10 — The Review

#### Hands-On: Priya Finds Something ✅

1. In your private window, as **Priya**, open **Repos → Pull requests** and select yours. **✅**
2. Open the **Files** tab. She sees exactly one line changed: old in red, new in green. **✅**
3. She hovers over the new line, selects the **comment** icon, and writes: **✅**

    > The acceptance criteria on the story ask for automated tests, one for 250 and one for 400. I can't see any. What happens if someone removes this line by accident next month?

    **She's right.** Go and look at your story from yesterday. You wrote those criteria yourself.

4. From the vote button at the top right, she chooses **Wait for author**. **✅**

The votes mean different things, and they do come up in interviews:

| Vote | Meaning | Counts as approval? |
|---|---|---|
| **Approve** | Good to go | Yes |
| **Approve with suggestions** | Good to go, with small ideas you can ignore | Yes |
| **Wait for author** | Nearly there, please fix something | **No, and it blocks** |
| **Reject** | This shouldn't go in | **No, and it blocks** |

#### Hands-On: Fix It ✅

1. Back as yourself in VS Code, on the same branch, add two tests to `test/rules.test.js`, just after the last test and before the final `});`: **✅**

    ```javascript
      test('approves training within the limit', () => {
        assert.strictEqual(checkClaim('training', 250).approved, true);
      });

      test('rejects training over the limit', () => {
        assert.strictEqual(checkClaim('training', 400).approved, false);
      });
    ```

2. Commit and push: **✅**

    ```bash
    git commit -am "Add tests for the training limit #12"
    git push
    ```

3. Refresh the pull request. **It updated itself.** A pull request follows the branch, so you never open a second one to fix the first. **✅**
4. Reply to Priya's comment, `Good catch, both added`, and select **Resolve**. The *comments must be resolved* check goes green. **✅**
5. As Priya, look at the **Updates** tab, which shows what changed since she last looked. She votes **Approve**. **✅**

#### Hands-On: Priya Runs the Manual Tests ✅

The automated tests check the rule. But yesterday you also put two **manual** tests on the story's card, so let's use them before this goes in.

1. Start the app from your branch with `npm start`, and leave it running. **✅**

    No Node.js on your computer? Install it from **nodejs.org**, or just watch this part. The rest of the day works without it.

    In a real team, Priya would fetch your branch and run it on her own computer. Here you're both on the same one.

2. As **Priya**, open **Boards → Boards**, and expand the tests on the training card. **✅**
3. On *A training claim of 250 is approved*, open the **…** menu and select **Run test**. The **Test Runner** opens in a new window. If nothing happens, allow pop-ups for `dev.azure.com`. **✅**
4. In another tab, open `http://localhost:3000/api/check?category=training&amount=250`. It says `"approved":true`. In the Test Runner, mark the step as **passed**, then **Save and close**. **✅**
5. Do the same for the second test, with `amount=400`. It says `"approved":false`, **which is exactly what we expected, so the test passes.** That confuses people the first time: the claim failed, and the test didn't. **✅**
6. Look at the card. Both tests show as passed, with Priya's name on the result. Stop the app with **Ctrl+C**. **✅**

Notice how long that took for two tiny checks. Now imagine doing it on every change, forever. **That's the case for tomorrow's video.**

!!! tip "How to review without being a pain"
    Review the code, never the person. Ask questions instead of giving orders: *"What happens if this is empty?"* lands better than *"You forgot to handle empty."* Say when something is only a matter of taste. And keep pull requests small, because people review fifty lines carefully and wave a thousand lines through.

!!! note "💳 AI reviewers"
    Azure Repos can now ask **GitHub Copilot** to review a pull request, either on request or automatically through a branch policy. It's billed by usage to your Azure subscription. It's good at spotting common mistakes. It didn't sit in the meeting where the limit of 300 was agreed, so it doesn't replace Priya.

---

### Part 11 — Merging

#### The Four Merge Types

Say your branch has three commits. Here's how `main` looks afterwards:

| Merge type | Result on `main` | Good because | Watch out for |
|---|---|---|---|
| **Merge (no fast-forward)** | All 3 commits, plus a merge commit | Keeps every detail | History looks like a railway map |
| **Squash commit** | **1 tidy commit** | One pull request = one line of history. Simple to undo | You lose the small steps in between |
| **Rebase and fast-forward** | 3 commits in a straight line | Clean line, details kept | Commits are rewritten |
| **Semi-linear merge** | 3 commits in a line, plus a merge commit | Tidy, and you can still see each PR | The hardest one to explain |

We chose **Squash**, because nobody reading the history next year cares about "fix typo" and "fix typo again". They want *"Add training category to the expense policy."*

#### Hands-On: Complete It ✅

1. As yourself, open the pull request. Every check is green. Select **Complete**. **✅**
2. In the panel: **✅**

    | Option | Set |
    |---|---|
    | **Merge type** | Squash commit. It's the only one our policy allows |
    | **Complete associated work items after merging** | Ticked |
    | **Delete feature/training-category after merging** | Ticked |

3. **Complete merge**. **✅**
4. **Open your board.** The story has moved to a finished state by itself. **✅**
5. Open the story and look at **Development**. The branch, the commits and the pull request are all listed there. **✅**

    Six months from now someone will ask, *"Why is the training limit 300, and who agreed to it?"* The answer is on this screen: the request, the discussion, the code, the reviewer, and the date. **That's traceability, and you got it for free just by working this way.**

6. Bring your own computer up to date: **✅**

    ```bash
    git switch main
    git pull
    ```

!!! tip "Auto-complete saves a lot of waiting"
    Instead of **Complete**, you can choose **Set auto-complete** as soon as you open a pull request. The moment the last approval and the last check go green, it merges itself. Tomorrow, when a build has to pass as well, you'll use this constantly.

!!! note "`Fixes #12` and squash merges"
    You may read that writing `Fixes #12` in a commit message closes the work item. That does work when a commit reaches the main branch, but Microsoft's documentation says those keywords **aren't processed when a pull request is squash merged**. We're fine, because we ticked **Complete associated work items**. Just don't rely on the keyword alone.

---

### Part 12 — A Merge Conflict, On Purpose

The phrase frightens beginners, so let's cause one in a safe place.

**A merge conflict means two people changed the same line, and Git won't guess which one you want.** That's all it is. Nothing's broken and nothing's lost.

#### Hands-On: Cause It ✅

1. From an up-to-date `main`, create the first branch: **✅**

    ```bash
    git switch -c feature/title-one
    ```

    In `server.js`, change the heading to `<h1>LWM Expenses Portal</h1>`. Commit and push:

    ```bash
    git commit -am "Rename heading to portal #12"
    git push -u origin feature/title-one
    ```

2. Go back to `main` and create a **second** branch from the same starting point: **✅**

    ```bash
    git switch main
    git switch -c feature/title-two
    ```

    Change **the same line** to `<h1>Expenses by LWM</h1>`. Commit and push:

    ```bash
    git commit -am "Rebrand heading #12"
    git push -u origin feature/title-two
    ```

3. Open a pull request for `feature/title-one`. Have Priya approve it, and complete it. **✅**
4. Open a pull request for `feature/title-two`. **It reports a conflict, and it can't be completed.** **✅**

#### Hands-On: Fix It ✅

1. Bring the latest `main` into your branch: **✅**

    ```bash
    git switch feature/title-two
    git fetch origin
    git merge origin/main
    ```

2. VS Code marks the spot: **✅**

    ```text
    <<<<<<< HEAD
    <h1>Expenses by LWM</h1>
    =======
    <h1>LWM Expenses Portal</h1>
    >>>>>>> origin/main
    ```

    Above the `=======` is **your** version. Below it is **theirs**.

3. Select **Accept Incoming Change** to keep the version already in `main`. In real life, this is the moment you walk over and **ask the other person**. **✅**
4. Save the file, then finish the merge: **✅**

    ```bash
    git commit -am "Merge main and keep the portal heading"
    git push
    ```

5. The conflict warning disappears from the pull request. Our branch now adds nothing new, so choose **Abandon** from the menu, and delete the branch. **✅**
6. Switch back to `main` and pull. **✅**

!!! tip "How to have fewer conflicts"
    Short branches, small pull requests, and pulling `main` often. A conflict after one day is a minute's work. A conflict after three weeks can take the afternoon.

---

### Part 13 — Four Features Worth Knowing

#### Hands-On: A Pull Request Template ✅

Stop typing the same description every time. If the repository contains a file at a particular path, Azure Repos uses it to fill in every new pull request.

1. Create a branch called `feature/pr-template`. **✅**
2. Add a file named `.azuredevops/pull_request_template.md`: **✅**

    ```markdown title=".azuredevops/pull_request_template.md"
    ## What changed and why

    ## How I tested it

    ## Checklist
    - [ ] There is a test for this change
    - [ ] No passwords, keys or connection strings
    - [ ] The README is still correct
    ```

3. Commit it with `#12` in the message, push, open a pull request, have Priya approve it, and complete it. **That's your fourth time round the loop, and it's already starting to feel normal.** **✅**

#### Hands-On: Tags ✅

A **tag** is a permanent label on one commit, such as "this is what we released."

1. **Repos → Tags → New tag**. **✅**
2. **Name:** `v1.0.0`. **Based on:** `main`. **Description:** `First version with training claims`. **Create**. **✅**

#### Revert and Cherry-Pick

Both are in the **… menu** of a completed pull request:

- **Revert** creates a new branch that undoes the whole change, ready for a new pull request. **This is how you undo something in shared code.** You don't erase history. You add a new entry that reverses the old one.
- **Cherry-pick** copies the change onto a different branch, for example to put an urgent fix into an older release.

This is where Squash pays off. One pull request is one commit, so undoing it is one click.

#### Automatically Included Reviewers

In **Branch policies** you can say: *whenever a file in this folder changes, add this person or group, and require their approval.* Real examples:

- `/azure-pipelines.yml` needs the platform team, because **whoever controls the pipeline controls production**
- `/database/*` needs the database team

Keep that first one in mind for Day 24.

---

### Part 14 — Interview and Exam Quick Reference

| If you're asked… | The answer is… |
|---|---|
| "Git or Azure Repos?" | **Git is the tool. Azure Repos hosts it**, and adds permissions, pull requests and policies |
| "Git or TFVC?" | **Git**, for anything new. TFVC is the older centralised system |
| "Commit or push?" | Commit saves **locally**. Push **shares** it |
| "Best way to authenticate Git to Azure Repos?" | **Microsoft Entra sign-in through Git Credential Manager.** Short-lived tokens. Avoid PATs |
| "How do you stop direct pushes to main?" | A **branch policy**. Any required policy forces changes through pull requests |
| "How do you stop people approving their own code?" | Leave **Allow requestors to approve their own changes** off, and turn on **Prohibit the most recent pusher from approving** |
| "Someone changed the code after it was approved" | Turn on **Reset all approval votes** when new changes are pushed |
| "Every change must be tied to a requirement" | **Check for linked work items: Required** |
| "Broken code must never reach main" | **Build validation** policy. That's Day 23 |
| "The security team must approve changes to one folder" | **Automatically included reviewers**, with a path filter |
| "A password was committed. What first?" | **Change the password.** Then clean up. Deleting the file leaves it in history |
| "Which merge type for a clean history?" | **Squash** |
| "How do you undo a merged pull request?" | **Revert.** It creates a new change that reverses it |
| "What causes a merge conflict?" | Two changes to the **same lines**. Prevent them with short branches |
| "Feature branches, GitFlow or trunk-based?" | Feature branches for **most teams**, GitFlow for **scheduled versioned releases**, trunk-based for **mature teams with strong tests** |
| "Merge automatically once everything passes" | **Set auto-complete** |
| "Somebody needs to bypass policy in an emergency" | A **bypass permission**, given to very few people. It's recorded |

---

## Cleanup

**Keep everything.** It's all free, and tomorrow starts exactly here.

- **Keep** `expenses-web` with its branch policies. **✅**
- Check that **`secret-demo`** is deleted. **✅**
- In **Repos → Branches**, delete any leftover `feature/` branches. **✅**

---

## Summary

Yesterday you had a plan and no code. Today the code exists, and so does the discipline around it.

**Git remembers everything.** That's its great strength, and you saw the other side of it as well: a password you delete is still there in the history. When a secret leaks, you change the secret.

**You signed in without a password or a token**, using the same browser sign-in as everything else.

**Then you took away your own power.** With four policies on `main`, the owner of the organization can't push to it. Every change needs a branch, a linked reason, another person's approval, and an answer to every question.

**And it worked straight away.** You forgot the tests. You'd written the acceptance criteria yourself, only a day earlier, and still forgot. Priya caught it in thirty seconds. That's not a story about being careless. It's the reason reviews exist.

**Finally, the story closed itself.** Request, discussion, code, review and approval are all joined together, and nobody had to fill in a form to make that happen.

### What's Next

**Day 23 — Azure Pipelines: Continuous Integration.** There's still a hole in our process, and it's a big one. Priya approved your tests by *reading* them. She never ran them. Neither did Azure DevOps. For all anybody knows, they fail.

Tomorrow we fix that. Every push will be built and tested by a machine, automatically, within a minute or two. We'll add **build validation** as the fifth policy, so broken code can't be merged even if a person approves it. And we'll keep two promises from Phase 5: a pipeline that signs in to Azure with **no stored password at all**, and one that reads a secret straight from Key Vault.

---

## Key Takeaways

**Git**

- **Git is the tool, Azure Repos is the home.** Git works offline. A commit is private until you push it.
- **Staging → commit → push.** "I can't see your change" nearly always means you didn't push.
- **Commit messages explain why**, for someone who wasn't there.
- **Deleting a secret doesn't remove it from history.** Change the secret first, then clean up.
- **Sign in with Microsoft Entra through Git Credential Manager.** Personal access tokens are a last resort.

**Branching**

- **Short branches are the most important habit.** Merging gets harder every day you wait.
- **Feature branches with pull requests suit most teams.** GitFlow is for scheduled, versioned releases.
- **Create the branch from the work item**, and the link is made for you.

**Branch policies**

- **One required policy is enough to block direct pushes**, even for administrators.
- **Don't let people approve their own changes, and reset votes when new code arrives.** Without both of those, approval means very little.
- **Require linked work items and resolved comments.** They cost nothing and give you an audit trail.
- **Bypass permissions exist.** Know who has them, and keep the list short.

**Pull requests**

- **Small pull requests get real reviews.** Huge ones get waved through.
- **A pull request follows its branch.** Push again and it updates.
- **"Wait for author" and "Reject" both block the merge.** "Approve with suggestions" doesn't.
- **Squash gives you one commit per pull request**, which makes history readable and undoing simple.
- **Revert adds a new change that reverses the old one.** Never rewrite shared history.
- **A merge conflict is a question, not an error.** Git found two answers and wants you to choose.
