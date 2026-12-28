# Day 25 — Azure Artifacts: Packages, Templates & Finishing the Phase

**Phase 6 — Azure DevOps**

> The mobile team has heard about our expense rules, and they want them in their app. That's a compliment, and it's also a trap. The easy thing is for somebody to open `rules.js`, copy it, paste it into the mobile project, and be finished in ten seconds. Then in March, finance changes the meals limit. Somebody updates the website and forgets about the other copy. Now an employee checks their claim on their phone, it says approved, they submit it on the website, and it's rejected. Two apps from the same company disagree about the company's own policy. Nobody wrote a bug. Somebody just pressed Ctrl+C. Today we fix that properly. We turn those rules into a package with a version number, publish it to a private feed, and let every app ask for the version it wants. Then we do exactly the same thing to our own pipeline, which has a copy-and-paste problem too.

---

## What You'll Learn

**Part One — Your Own Package**

- What a package is, and what a **feed** is
- Azure Artifacts compared with the pipeline artifacts you've used since Day 23
- **Semantic versioning**: what the three numbers promise
- Creating a feed, and who's allowed to do what
- Publishing a package from a pipeline, with no stored password
- Why a published version can never be changed

**Part Two — Sharing Safely**

- Using the package in your app, on your laptop and in the pipeline
- **Upstream sources**: public packages through your own front door
- **Dependency confusion**, a real attack, and how feeds block it
- **Views and promotion**, retention and storage
- **Pipeline templates**, which cut our pipeline down dramatically
- Caching, Universal Packages, and an interview keyword table
- Cleaning up the whole phase

---

## Before We Begin

**What today costs.**

| | Cost | Today |
|---|---|---|
| Azure Artifacts storage | **2 GB free** per organization, then from **$2 per GB** per month | ✅ We'll use a few kilobytes |
| Users of the feed | Included with a Basic licence. The first 5 are free | ✅ |
| Pipeline minutes | Inside the 1,800 free minutes | ✅ About 30 today |
| Pipeline caching | **Free** | ✅ |

**Everything in this video is free. There are no paid demos.**

**Set this up first:**

- `expenses-web`, with Day 24's pipeline green on `main`.
- Both web apps, both environments, and `sc-lwm-azure`.
- Priya, for a few approvals.
- Your story: *"As a developer, I want shared rules in a package so that two apps never disagree."* It has been waiting in the backlog since Day 21. **Drag it into the sprint now.** I'll call it **`#15`**.

!!! note "Using your own agent?"
    Same as before: `pool: name: lwm-linux` wherever I write `vmImage: ubuntu-latest`.

---

## PART ONE — YOUR OWN PACKAGE

### Part 1 — What a Package Is

**A package is a piece of code with a name, a version number, and a way to ask for it.**

You've used them already, whenever you've typed `npm install something`. Somebody else wrote it, gave it a version, and put it on a shelf. You asked for it by name.

- The shelf is called a **registry**, or in Azure Artifacts, a **feed**.
- The tool that fetches things from the shelf is a **package manager**.

Every programming language has its own:

| Language | Package manager | Public shelf |
|---|---|---|
| JavaScript | **npm** | npmjs.com |
| .NET | **NuGet** | nuget.org |
| Python | **pip**, **twine** | PyPI |
| Java | **Maven**, **Gradle** | Maven Central |
| Rust | **Cargo** | crates.io |
| Any files at all | **Universal Packages** | None, this one belongs to Azure |

**Azure Artifacts gives you a private shelf that supports all of them.** Your company's code goes there, where only your company can see it.

#### Two Things With Nearly the Same Name

This confuses everybody, and it's a favourite interview question:

| | **Pipeline artifact** | **Azure Artifacts package** |
|---|---|---|
| **Example** | `drop/app.zip` | `@lwm/expense-rules` version `1.1.0` |
| **What it is** | The output of **one run** | A published product with its own life |
| **Used by** | Later stages of that pipeline | **Any** project, any developer, any pipeline |
| **Found by** | The run it came from | **Name and version** |
| **Lives** | As long as the run is kept | Until you delete it, or retention does |
| **Storage bill** | Included | Counts towards your 2 GB |

A quick test: **are you handing it to the next stage, or to other people?** Next stage, pipeline artifact. Other people, package.

---

### Part 2 — What Three Numbers Promise

Look at any package version: `2.4.1`. Those aren't just numbers that go up. They're a promise. It's called **semantic versioning**, or **SemVer**.

```text
        2     .     4     .     1
      MAJOR       MINOR       PATCH
        │           │           │
        │           │           └── I fixed something. Nothing you use has changed.
        │           └────────────── I added something. Your code still works.
        └────────────────────────── I broke something. Read the notes first.
```

Let's use our own rules as the example:

| Change to `expense-rules` | New version | Why |
|---|---|---|
| Fixed a spelling mistake in a message | `1.0.0` → `1.0.1` | Patch |
| Added a new category | `1.0.1` → `1.1.0` | Minor. Old code still works |
| Renamed `checkClaim` to `validateClaim` | `1.1.0` → `2.0.0` | **Major.** Every app calling the old name breaks |

And when you *ask* for a package, you can say how much change you'll accept:

| You write | You accept |
|---|---|
| `1.1.0` | Exactly that one |
| `~1.1.0` | Patches: `1.1.1`, `1.1.9`, but not `1.2.0` |
| **`^1.1.0`** | Minor and patch: anything **below `2.0.0`**. This is npm's default |

A version with a dash, such as `1.2.0-beta.1`, is a **prerelease**. It says "try it, but don't rely on it."

!!! note "The lock file is what keeps you safe"
    With `^1.1.0`, does your build change by itself when 1.2.0 comes out? **No, because of `package-lock.json`.** It records the exact version you installed, and `npm ci` obeys it. The range says what you'd *accept*. The lock file says what you *have*. This is exactly why we commit it.

---

### Part 3 — Creating a Feed

#### Hands-On: Your Private Shelf ✅

1. In your project, open **Artifacts → + Create Feed**. **✅**

    Your project may already show a feed with the organization's name. Leave it alone. We want one with a clear purpose.

2. Fill it in: **✅**

    | Setting | Value | Why |
    |---|---|---|
    | **Name** | `lwm-packages` | |
    | **Visibility** | **Members of your organization** (or specific people) | Who can see it |
    | **Upstream sources** | **Tick** *Include packages from common public sources* | Part 8 |
    | **Scope** | **Project: LWM-Expenses** | Microsoft's recommended choice |

3. **Create**. **✅**

**Scope** decides where the feed lives:

- **Project-scoped**: it belongs to one project. You can still share it with others.
- **Organization-scoped**: it belongs to everyone. **You can't turn it into a project-scoped one afterwards.**

Start with project scope unless you're sure.

#### The Four Roles

| Role | Can do |
|---|---|
| **Feed Reader** | Install packages that are already in the feed |
| **Feed and Upstream Reader (Collaborator)** | The same, **plus** bring new packages in from public sources |
| **Feed Publisher (Contributor)** | The same, **plus publish** |
| **Feed Owner** | Everything, including permissions |

#### Hands-On: Let the Pipeline Publish ✅

**This is the step everybody misses.** A pipeline has its own identity, called the **Build Service**. By default it's a **Collaborator** on new feeds. It can read, and it can't publish.

1. In your feed, select the **gear icon** (Feed settings) → **Permissions**. **✅**
2. Find **LWM-Expenses Build Service (lwm-yourname)**. If it isn't listed, use **Add users/groups** and search for it. **✅**
3. Set its role to **Feed Publisher (Contributor)**, and save. **✅**

That's Day 17 all over again: *who, what, and where*. If you skip this, publishing fails with a **403**, and now you know what a 403 means: we know who you are, and you're not allowed.

---

### Part 4 — Building the Package

#### Hands-On: A New Repository ✅

1. **Repos** → the repository selector → **New repository**. Name `expense-rules`, with a README, and the **Node** `.gitignore`. **✅**
2. **Clone in VS Code**, and create these files. **✅**

The rules move here. Notice the meals limit is 80, the change finance asked for yesterday:

```javascript title="index.js"
// The company expense policy, in one place.
const LIMITS = { travel: 500, meals: 80, software: 200, training: 300 };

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

```json title="package.json"
{
  "name": "@lwm/expense-rules",
  "version": "1.0.0",
  "description": "The company expense policy",
  "main": "index.js",
  "files": ["index.js"],
  "scripts": {
    "test": "node --test",
    "test:ci": "node --test --test-reporter=spec --test-reporter-destination=stdout --test-reporter=junit --test-reporter-destination=test-results.xml"
  },
  "engines": {
    "node": ">=22"
  }
}
```

Two things to notice:

- **`@lwm/`** is a **scope**, a family name for all of our company's packages. Always use one. You'll see in Part 9 that it's also a safety feature.
- **`files`** lists what goes into the package. Without it, npm includes nearly everything in the folder, and people have published things that way that they really didn't mean to.

And the tests, which come along with the code they protect:

```javascript title="test/rules.test.js"
const { describe, test } = require('node:test');
const assert = require('node:assert');
const { checkClaim } = require('../index');

describe('expense policy', () => {
  test('approves a meal at the limit', () => {
    assert.strictEqual(checkClaim('meals', 80).approved, true);
  });

  test('rejects a meal over the limit', () => {
    assert.strictEqual(checkClaim('meals', 81).approved, false);
  });

  test('approves training within the limit', () => {
    assert.strictEqual(checkClaim('training', 250).approved, true);
  });

  test('rejects training over the limit', () => {
    assert.strictEqual(checkClaim('training', 400).approved, false);
  });

  test('rejects an unknown category', () => {
    assert.strictEqual(checkClaim('holidays', 10).approved, false);
  });

  test('rejects a negative amount', () => {
    assert.strictEqual(checkClaim('travel', -5).approved, false);
  });
});
```

#### Hands-On: Tell npm Where the Shelf Is ✅

1. In your feed, select **Connect to Feed → npm**. It shows you the exact line for your organization. **✅**
2. Create a file called `.npmrc` in `expense-rules` with that line: **✅**

    ```ini title=".npmrc"
    registry=https://pkgs.dev.azure.com/lwm-<yourname>/LWM-Expenses/_packaging/lwm-packages/npm/registry/
    ```

    The page may show a second line, `always-auth=true`. Current versions of npm don't need it.

!!! danger "The address goes in Git. The password never does"
    The `.npmrc` in your repository contains **only the address**, and it's right to commit it. A token must **never** go in that file. On your laptop the token lives in your *user* folder. In a pipeline, a task adds it for a few minutes. Keep those two things apart in your mind.

#### Hands-On: See What You'd Ship ✅

```bash
npm test
npm pack --dry-run
```

The second command lists the package's contents without publishing: `index.js`, `package.json` and the README. No tests, no `.npmrc`. **Get into the habit of looking.** **✅**

---

### Part 5 — Publishing From a Pipeline

You *could* run `npm publish` from your laptop. Don't. Then nobody would know whether it was tested, or which commit it came from. **Only the pipeline publishes.**

#### Hands-On: The First Version ✅

1. Add this file to `expense-rules`: **✅**

    ```yaml
    trigger:
      branches:
        include:
          - main

    pool:
      vmImage: ubuntu-latest

    steps:
      - task: UseNode@1
        displayName: Install Node.js
        inputs:
          version: '24.x'

      - script: npm run test:ci
        displayName: Run unit tests

      - task: PublishTestResults@2
        displayName: Publish test results
        condition: succeededOrFailed()
        inputs:
          testResultsFormat: JUnit
          testResultsFiles: test-results.xml
          failTaskOnMissingResultsFile: true

      - task: npmAuthenticate@0
        displayName: Sign in to the feed
        inputs:
          workingFile: .npmrc

      - script: npm publish
        displayName: Publish the package
        condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    ```

    Save it as `azure-pipelines.yml`. The important step is **`npmAuthenticate@0`**. It adds a short-lived token to that one file, for this one job. No password was created, so there's no password to lose.

2. Commit with `#15` and push. This is a brand-new repository with no policies yet, so you can push straight to `main`. **✅**
3. **Pipelines → New pipeline → Azure Repos Git → `expense-rules`**. It finds your file. **Run**. **✅**
4. When it's green, go to **Artifacts → lwm-packages**. There it is: **`@lwm/expense-rules 1.0.0`**. **✅**
5. Open it. You'll see the install command, the README, the list of versions, and where it came from. **✅**

!!! tip "Protect every repository at once"
    We've left `expense-rules` unprotected to keep the video moving. In real life you'd set the policies for **all** repositories in one place: **Project settings → Repositories → Policies → Branch Policies**, for the default branch.

---

### Part 6 — A Version Is Forever

#### Hands-On: Try to Publish It Again ✅

1. Open the pipeline and select **Run pipeline** again, without changing anything. **✅**
2. **It fails.** The message says that the feed already contains that version. **✅**

It's annoying for about a minute, and then you realise that it's one of the best features of a package feed. **A published version is immutable. It can never be changed.** Not by you, and not by an administrator.

If `1.0.0` could be changed, then two computers with `1.0.0` might have different code. Every guarantee from the last three days would be gone. Even **deleting** a version doesn't free its number.

So every publish needs a new number, and people forget. Let's have the pipeline do it.

#### Hands-On: Automatic Version Numbers ✅

1. Change the top and the bottom of the file. The complete version: **✅**

    ```yaml title="azure-pipelines.yml"
    trigger:
      branches:
        include:
          - main

    pool:
      vmImage: ubuntu-latest

    variables:
      majorMinor: '1.1'
      patch: $[counter(variables['majorMinor'], 0)]

    steps:
      - task: UseNode@1
        displayName: Install Node.js
        inputs:
          version: '24.x'

      - script: npm run test:ci
        displayName: Run unit tests

      - task: PublishTestResults@2
        displayName: Publish test results
        condition: succeededOrFailed()
        inputs:
          testResultsFormat: JUnit
          testResultsFiles: test-results.xml
          failTaskOnMissingResultsFile: true

      - script: npm version $(majorMinor).$(patch) --no-git-tag-version
        displayName: Set the version to $(majorMinor).$(patch)

      - task: npmAuthenticate@0
        displayName: Sign in to the feed
        inputs:
          workingFile: .npmrc

      - script: npm publish
        displayName: Publish the package
        condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    ```

2. Commit with `#15` and push. The feed now has **1.1.0**. **✅**
3. Run the pipeline once more by hand. This time it works, and you have **1.1.1**. **✅**

**`counter`** is a small function that remembers a number for each value you give it. While `majorMinor` is `1.1`, it counts 0, 1, 2. **Change it to `1.2` and the count starts again from 0.**

So the machine handles the patch number, and a **person** decides on minor and major. That's the right split. A computer can count, but it can't know that you've broken somebody's code.

!!! note "Gaps in the numbers are fine"
    The counter goes up on every run, including ones that fail or aren't on `main`. You might go from 1.1.3 to 1.1.6. Nobody minds. A version has to be unique and increasing, that's all.

---

## PART TWO — SHARING SAFELY

> **Halfway point.** You have a private feed, and a pipeline that publishes tested, numbered packages into it. So far, nobody's using them. In the second half we become our own first customer, look at a real attack that has hit some of the largest companies in the world, and then use the same "one copy, with a version" idea to clean up our pipeline.

---

### Part 7 — Using the Package

Now we'll take the rules **out** of the website and ask for the package instead.

#### Hands-On: Sign In on Your Laptop ✅

1. In `expenses-web`, on a new branch: **✅**

    ```bash
    git switch main
    git pull
    git switch -c feature/use-rules-package
    ```

2. Copy the `.npmrc` file from `expense-rules` into `expenses-web`. **✅**
3. **On Windows**, install the sign-in helper once, then run it: **✅**

    ```powershell
    npm install -g vsts-npm-auth --registry https://registry.npmjs.com --always-auth false
    vsts-npm-auth -config .npmrc
    ```

    It opens a sign-in window, and stores the token in your **user** folder. If you get a **401** in a few weeks, the token has expired. Run it again with `-F` on the end.

    **On macOS or Linux**, use **Connect to Feed → npm → Other**, and follow the steps on that page. You create a token with only the **Packaging (Read)** permission, and it goes into the `.npmrc` in your **home** folder, not the project's one.

#### Hands-On: Swap the Copy for the Package ✅

1. Install it: **✅**

    ```bash
    npm install @lwm/expense-rules
    ```

    Look at `package.json`. There's a new `dependencies` section with `^1.1.1`. Look at `package-lock.json`. It has the exact version, the address, and an **integrity** value, which is a fingerprint of the file. If a single byte ever changes, `npm ci` refuses to install it.

2. In `server.js`, change one line: **✅**

    ```javascript
    const { checkClaim } = require('@lwm/expense-rules');
    ```

3. **Delete `src/rules.js`** and `test/rules.test.js`. The rules and their tests live in the package now. **✅**
4. The website still deserves a test of its own, one that checks it's really **connected** to the rules: **✅**

    ```javascript title="test/package.test.js"
    const { describe, test } = require('node:test');
    const assert = require('node:assert');
    const { checkClaim } = require('@lwm/expense-rules');

    describe('shared expense rules', () => {
      test('the package is installed and answers', () => {
        assert.strictEqual(checkClaim('meals', 60).approved, true);
      });

      test('the package enforces the limits', () => {
        assert.strictEqual(checkClaim('meals', 5000).approved, false);
      });
    });
    ```

    Notice that it doesn't test the *exact* limit. That's the package's job. If we repeated it here, we'd have two copies again.

5. Run `npm test`, then `npm start`, and try the page. **✅**

#### Hands-On: Teach the Pipeline ✅

The build now needs to sign in to the feed, and the deployed zip needs to include the installed package.

1. In `azure-pipelines.yml`, add this **just before** *Install dependencies*: **✅**

    ```yaml
          - task: npmAuthenticate@0
            displayName: Sign in to the feed
            inputs:
              workingFile: .npmrc
    ```

2. In the *Collect the files the app needs* step, replace `src/**` with `node_modules/**`: **✅**

    ```yaml
              Contents: |
                server.js
                package.json
                package-lock.json
                node_modules/**
    ```

    We ship the installed packages inside the zip, so that **the website never needs to contact the feed.** What we tested is exactly what runs. `.npmrc` isn't in the list, so the token can't travel to the web server.

3. Commit with `#15`, push, and open a pull request. The build passes, Priya approves, you complete it, and she approves production. **✅**
4. Open the site. **Nothing looks different, and that's a success.** The rules just stopped being a copy. **✅**

#### Hands-On: Change the Policy Once ✅

Now for the reason we did all this. Finance raises training to 350.

1. In **`expense-rules`**, change `training: 300` to `training: 350` and set `majorMinor: '1.2'`. Commit and push. The feed gets **1.2.0**. **✅**
2. Is the website using it? **No.** Check it: a 340 training claim is still rejected. **The lock file is protecting you.** Nothing changed until you decided it should. **✅**
3. In `expenses-web`, on a new branch: **✅**

    ```bash
    npm update @lwm/expense-rules
    git commit -am "Use expense rules 1.2 #15"
    ```

4. Pull request, build, approve, deploy. **The 340 claim is now approved.** **✅**

The mobile team does exactly the same thing, when it suits them. **One source of truth, and each team chooses its own moment.** That's the whole argument for packages.

---

### Part 8 — Upstream Sources

You ticked a box when you created the feed: *Include packages from common public sources*. Here's what it does.

```text
                      ┌─────────────────────────────┐
  npm install ──────► │      lwm-packages feed      │
                      │                             │
                      │ 1. Did WE publish it?       │ ── yes ──► here you are
                      │ 2. Have we saved a copy?    │ ── yes ──► here you are
                      │ 3. Ask npmjs.com, and       │
                      │    KEEP A COPY              │ ──────────► here you are
                      └─────────────────────────────┘
```

**One address for everything**, both your own packages and the public ones. And the first time someone asks for a public package, **the feed saves a copy.**

That matters more than it sounds. In 2016 a developer removed an 11-line package called `left-pad` from the public npm registry, and builds failed all over the world. **If your feed has a saved copy, your build doesn't care.**

#### Hands-On: Watch It Happen ✅

1. In `expenses-web`: **✅**

    ```bash
    npm install dayjs --no-save
    ```

    `dayjs` is a small, popular library for working with dates. `--no-save` means "don't add it to my project", because this is just a demonstration.

2. Go to **Artifacts → lwm-packages** and refresh. **`dayjs` is there**, and its source is **npmjs**. You didn't publish it. The feed did that when you asked for it. **✅**
3. Tidy up with `npm prune`. **✅**

!!! warning "Who can bring new packages in?"
    It takes the **Collaborator** role to save something new from a public source. A plain **Feed Reader** can only install what's already there. If a colleague gets an error for one new package while everything else works, this is why. Some companies do that deliberately, so that somebody has to approve every new package.

---

### Part 9 — Dependency Confusion

This is a real attack, and once you know it you can't stop noticing it.

In 2021, a security researcher found the **names** of private packages that large companies used internally. He registered packages with **the same names** on the public registries, with **very high version numbers**. The companies' build systems looked in both places, saw a "newer" version on the public one, and installed his. His code ran inside Apple, Microsoft and dozens of others. He was being responsible about it, and he was paid rewards for reporting it. A criminal would have done the same thing quietly.

#### How You're Protected

| Protection | What it does |
|---|---|
| **One registry** in `.npmrc` | npm asks your feed, and only your feed. It never compares two places |
| **Your own packages win** | The feed looks at what you published first |
| **Externally-sourced versions blocked** | Once **you** have published a package name, the feed won't accept public versions of it. **On by default** |
| **A scope**, `@lwm/` | A name on the public registry that's much harder for a stranger to take, if your company registers it |
| **The lock file** | The integrity fingerprint has to match |

#### Hands-On: See the Setting ✅

1. In the feed, open **`@lwm/expense-rules`** and look in its **…** menu for **Allow externally-sourced versions**. **It's off. Leave it off.** **✅**

!!! danger "The mistake that opens the door"
    Don't put two registries in one project "just to make it work". If a public package won't install through your feed, find out why. It's nearly always the Collaborator role. Adding the public registry beside your private one is exactly the setup that attack needs.

---

### Part 10 — Views, Promotion and Retention

#### Views

You've published 1.2.0. Is it *ready*? Some teams want the newest version, and others want only what's been proven.

A **view** is a filtered window onto the same feed. Every feed starts with three:

| View | Meaning |
|---|---|
| **@Local** | **Everything**, and where every publish arrives. The default |
| **@Prerelease** | Good enough to try |
| **@Release** | Approved for everyone |

You can't publish directly to Release. You publish, test, and then **promote**. The package isn't rebuilt or copied. It just gets a label. **It's build once, deploy many again, this time for packages.**

#### Hands-On: Promote a Version ✅

1. Open **`@lwm/expense-rules`**, choose version **1.2.0**, and select **Promote**. Choose **@Release**. **✅**
2. Go back to the feed and use the view selector at the top to choose **@Release**. **Only 1.2.0 is there.** **✅**

A cautious team points at the view by adding it to the feed's name in their `.npmrc`:

```ini
registry=https://pkgs.dev.azure.com/lwm-<yourname>/LWM-Expenses/_packaging/lwm-packages@Release/npm/registry/
```

Remember that a view only shows what has been promoted to it. That includes public packages, so a team using `@Release` needs those promoted as well. We'll stay on the main feed.

#### Retention

Every build publishes a version, so a feed grows forever unless you stop it.

#### Hands-On: Keep It Tidy ✅

1. **Feed settings → Feed details**. Tick **Enable package retention**. **✅**
2. **Maximum number of versions per package:** `10`. **Days to keep recently downloaded packages:** `30`. **Save**. **✅**

3. Check your storage in **Organization settings → Artifacts → Storage**. **✅**

**Versions that have been promoted to a view are kept**, which is a second good reason to use promotion. And anything deleted waits in the **recycle bin for 30 days**.

!!! tip "Deprecate instead of deleting"
    If you publish a bad version, don't delete it, because somebody's build may depend on it. Use **Deprecate**. It still installs, but shows a warning: *"This has a bug, use 1.2.1."* Delete only for something dangerous, like a password in the package. And if that happens, **change the password too.** Deleting isn't enough.

---

### Part 11 — Templates: The Same Cure for Pipelines

Yesterday you had two deployment stages that were nearly identical, and I asked you to live with it for a day. It's the same disease as `rules.js`: two copies, and one day somebody updates only one of them.

**A template is a piece of pipeline in its own file, with parameters.** Put it in its own repository, and every pipeline in the company can use it.

#### Hands-On: The Template Repository ✅

1. Create a third repository: **`pipeline-templates`**. Clone it. **✅**
2. The build steps: **✅**

    ```yaml title="steps/node-build.yml"
    parameters:
      - name: nodeVersion
        type: string
        default: '24.x'

    steps:
      - task: UseNode@1
        displayName: Install Node.js ${{ parameters.nodeVersion }}
        inputs:
          version: ${{ parameters.nodeVersion }}

      - task: npmAuthenticate@0
        displayName: Sign in to the feed
        inputs:
          workingFile: .npmrc

      - task: Cache@2
        displayName: Restore the npm cache
        inputs:
          key: 'npm | "$(Agent.OS)" | package-lock.json'
          restoreKeys: |
            npm | "$(Agent.OS)"
          path: $(Pipeline.Workspace)/.npm

      - script: npm ci --cache "$(Pipeline.Workspace)/.npm"
        displayName: Install dependencies

      - script: npm run test:ci
        displayName: Run unit tests

      - task: PublishTestResults@2
        displayName: Publish test results
        condition: succeededOrFailed()
        inputs:
          testResultsFormat: JUnit
          testResultsFiles: test-results.xml
          testRunTitle: Unit tests
          failTaskOnMissingResultsFile: true

      - task: CopyFiles@2
        displayName: Collect the files the app needs
        inputs:
          Contents: |
            server.js
            package.json
            package-lock.json
            node_modules/**
          TargetFolder: $(Build.ArtifactStagingDirectory)/app

      - script: echo "$(Build.BuildNumber)" > "$(Build.ArtifactStagingDirectory)/app/version.txt"
        displayName: Stamp the version

      - task: ArchiveFiles@2
        displayName: Zip the app
        inputs:
          rootFolderOrFile: $(Build.ArtifactStagingDirectory)/app
          includeRootFolder: false
          archiveFile: $(Build.ArtifactStagingDirectory)/app.zip

      - publish: $(Build.ArtifactStagingDirectory)/app.zip
        displayName: Publish the artifact
        artifact: drop
        condition: and(succeeded(), ne(variables['Build.Reason'], 'PullRequest'))
    ```

3. The deployment stage. Everything that was different between dev and production is now a **parameter**: **✅**

    ```yaml title="stages/deploy-web.yml"
    parameters:
      - name: stageName
        type: string
      - name: displayName
        type: string
      - name: dependsOn
        type: string
      - name: environmentName
        type: string
      - name: appName
        type: string
      - name: serviceConnection
        type: string
        default: sc-lwm-azure

    stages:
      - stage: ${{ parameters.stageName }}
        displayName: ${{ parameters.displayName }}
        dependsOn: ${{ parameters.dependsOn }}
        condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
        jobs:
          - deployment: DeployWeb
            displayName: Deploy the web app
            pool:
              vmImage: ubuntu-latest
            environment: ${{ parameters.environmentName }}
            strategy:
              runOnce:
                deploy:
                  steps:
                    - task: AzureWebApp@1
                      name: deployApp
                      displayName: Deploy to App Service
                      inputs:
                        azureSubscription: ${{ parameters.serviceConnection }}
                        appType: webAppLinux
                        appName: ${{ parameters.appName }}
                        package: $(Pipeline.Workspace)/drop/app.zip
                        startUpCommand: node server.js

                    - bash: |
                        for attempt in $(seq 1 20); do
                          if curl -fsSL --max-time 20 "$APP_URL/health" | grep -q "\"version\":\"$EXPECTED\""; then
                            echo "Version $EXPECTED is live and healthy."
                            exit 0
                          fi
                          echo "Attempt $attempt: version $EXPECTED isn't answering yet."
                          sleep 10
                        done
                        echo "##vso[task.logissue type=error]Version $EXPECTED never became healthy."
                        exit 1
                      displayName: Smoke test
                      env:
                        APP_URL: $(deployApp.AppServiceApplicationUrl)
                        EXPECTED: $(Build.BuildNumber)
    ```

4. Commit, push, and give it a version. **Templates deserve version numbers just as much as packages do.** **✅**

    ```bash
    git add .
    git commit -m "Build and deploy templates #15"
    git push
    git tag v1
    git push origin v1
    ```

#### Hands-On: The New Pipeline ✅

1. In `expenses-web`, on a new branch, this is now the **whole** pipeline: **✅**

    ```yaml title="azure-pipelines.yml"
    trigger:
      branches:
        include:
          - main
      paths:
        exclude:
          - README.md

    resources:
      repositories:
        - repository: templates
          type: git
          name: LWM-Expenses/pipeline-templates
          ref: refs/tags/v1

    stages:
      - stage: Build
        displayName: Build and test
        jobs:
          - job: BuildAndTest
            pool:
              vmImage: ubuntu-latest
            steps:
              - template: steps/node-build.yml@templates

      - template: stages/deploy-web.yml@templates
        parameters:
          stageName: DeployDev
          displayName: Deploy to development
          dependsOn: Build
          environmentName: expenses-dev
          appName: app-lwm-exp-dev-<yourname>

      - template: stages/deploy-web.yml@templates
        parameters:
          stageName: DeployProd
          displayName: Deploy to production
          dependsOn: DeployDev
          environmentName: expenses-prod
          appName: app-lwm-exp-prod-<yourname>
    ```

2. Pull request, build, merge. The first run may ask for permission to use the `pipeline-templates` repository. Select **Permit**. **✅**
3. Open the run. **It looks exactly like yesterday's.** The same stages, the same steps, the same approval. **✅**
4. In the run's **…** menu, choose the option to **download or view the full YAML**. Azure Pipelines shows you the complete file with every template filled in. **When a template misbehaves, look here first.** **✅**

Adding a test environment is now seven lines. A second application is a few dozen. And fixing the smoke test for **every** application means changing one file.

**`ref: refs/tags/v1`** is the important line. Without it, you'd get whatever is on the template repository's default branch **right now**, and somebody's experiment could break every pipeline in the company at once. Point at a tag, and move when you're ready.

#### Caching

You may have spotted a new step in there. **`Cache@2`** keeps downloaded packages between runs. The **key** contains `package-lock.json`, so if your dependencies change, the cache changes.

With one tiny package, it saves us nothing, and it may even cost a few seconds. With a real application and a thousand packages, it saves minutes on every run. A cache nobody uses for **seven days** is removed. **Never put anything in a cache that you can't download again.** It's there to be fast, not to be safe.

#### Include or Extend?

What you've just used is an **include**: your pipeline pulls pieces in. There's a second style, called **extends**, where your pipeline is built **from** a template and can only fill in the gaps it allows:

```yaml
extends:
  template: company-pipeline.yml@templates
  parameters:
    appName: app-lwm-exp-prod-<yourname>
```

**Include is about convenience. Extends is about control.** A security team writes a template that always runs a scan. Then they add the **Required template** check to the production environment, the one from yesterday's list. A pipeline that isn't built from their template can't deploy, no matter who wrote it.

---

### Part 12 — Universal Packages

Not everything is a library. What about a machine learning model, a set of test data, or an installer?

**Universal Packages** store **any files at all**, with a name and a version, up to **4 TB** each. You use them with the Azure CLI:

```bash
az artifacts universal publish \
  --organization https://dev.azure.com/lwm-<yourname> \
  --project LWM-Expenses --scope project \
  --feed lwm-packages \
  --name test-data --version 1.0.0 \
  --description "Sample claims for testing" \
  --path ./data
```

Use them when you want versioned files and a clear owner. For ordinary file storage, use a storage account, as you did on Day 7. And keep an eye on the size, because these count towards your 2 GB.

---

### Part 13 — The Whole Phase, in One Picture

#### Hands-On: Follow the Thread ✅

On Day 21 I made a claim: that by now you could click on a running deployment and trace it back to the reason it exists. Let's check.

1. **Pipelines → Environments → `expenses-prod`** → the latest deployment. **✅**
2. **Work items** tab → open your story. **✅**
3. On the story, look at the links: **commits, a branch, a pull request, a build, and the deployment.** **✅**
4. Open the pull request. **Who** approved it, **what** they said, and proof that the tests passed. **✅**

5. **Boards → Sprints → Taskboard.** Close the stories that are finished. Look at the burndown chart. **That's a completed sprint.** **✅**

From a running website, to the build, to the review, to the code, to **why somebody wanted it**. That's four clicks. Auditors ask companies for this, and many of them spend weeks putting it together by hand.

#### What You Built

```text
 Boards        Repos            Pipelines                          Azure
 ┌──────┐     ┌─────────┐      ┌───────┐   ┌─────┐   ┌──────┐
 │Story │ ──► │ Branch  │ ───► │ Build │──►│ Dev │──►│ Prod │ ───► live website
 │ #15  │     │ PR      │      │ Test  │   │Smoke│   │ ✋   │
 └──────┘     │ Review  │      └───────┘   └─────┘   └──────┘
              └─────────┘          ▲
                                   │ npm ci
                              ┌────┴─────┐
                              │ Artifacts│  @lwm/expense-rules
                              └──────────┘
```

#### Your Security Checklist

Five days, and here's every protection you've put in place:

| Protection | From |
|---|---|
| Nobody pushes directly to `main` | Day 22 |
| Every change has a review, a passing build, and a reason | Days 22 and 23 |
| No Azure password stored anywhere | Day 23, workload identity federation |
| The pipeline can only touch one resource group | Day 23 |
| Secrets stay in Key Vault | Day 23 |
| The people who write pipelines can't approve production | Day 24 |
| Only `main` can reach production | Day 24, branch control |
| Published packages can't be altered, and outsiders can't replace them | Today |

!!! warning "Personal access tokens are being tightened"
    One date to know: **global personal access tokens**, the kind that work across *every* organization you belong to, **stop working on 27 January 2027**. If you ever join a team with old scripts using one, that's a job to do now. Use a service connection, or a managed identity, and if you really need a token, give it one organization, the smallest scope, and a short life.

---

### Part 14 — Interview and Exam Quick Reference

| If you're asked… | The answer is… |
|---|---|
| "What is Azure Artifacts?" | Private **feeds** for npm, NuGet, Python, Maven, Cargo and Universal Packages |
| "Pipeline artifact or Azure Artifacts?" | Output of **one run**, against a **named, versioned** package for anyone |
| "Explain 2.4.1" | Major: **breaking**. Minor: **new, compatible**. Patch: **fix** |
| "`^` or `~`?" | `^1.2.0` allows anything below 2.0.0. `~1.2.0` allows patches only |
| "The pipeline gets a 403 when publishing" | Give the **Build Service** the **Feed Publisher (Contributor)** role |
| "Default feed role of the Build Service?" | **Collaborator**. It can read and save from upstream, but **not publish** |
| "Can I overwrite version 1.0.0?" | **No. Versions are immutable**, even after deleting. Publish 1.0.1 |
| "Version numbers that increase automatically" | The **`counter()`** function |
| "How does a pipeline sign in to an npm feed?" | **`npmAuthenticate@0`**. No stored token |
| "What are upstream sources?" | Your feed fetches from public registries **and keeps a copy** |
| "What is dependency confusion?" | A public package with your **private package's name** and a higher version |
| "How do you prevent it?" | **One registry**, upstream sources, a **scope**, a lock file, and external versions left **blocked** |
| "Mark a package as approved" | **Promote** it to the **@Release** view |
| "Can I publish straight to @Release?" | **No.** Publish to the feed, then promote |
| "Remove a bad version" | **Deprecate** it. Delete only if it's dangerous |
| "The feed keeps growing" | **Retention policy.** Promoted versions are kept |
| "Reuse YAML across projects" | **Templates** in their own repository, fixed to a **tag** |
| "Include or extends?" | Include **adds** pieces. Extends **controls** the structure |
| "Force every pipeline to use our template" | **Required template** check on the environment |
| "Speed up `npm ci`" | **`Cache@2`**, with the lock file in the key |
| "Version a 10 GB file" | **Universal Packages** |

---

## Cleanup

This is the end of the phase, so let's tidy up properly. **Do these in order.**

1. **Stop the pipelines from trying to deploy.** **Pipelines → `expenses-web` → … → Settings → Disabled**. Do the same for the demo pipelines. **✅**
2. **In Azure, delete `rg-lwm-devops`.** That removes both websites, the plan and the Key Vault. **✅**
3. **Purge the Key Vault.** **Key vaults → Manage deleted vaults → select it → Purge**. You met soft delete on Day 18: until you purge it, the name stays taken. **✅**
4. **Delete the service connection `sc-lwm-azure`** in **Project settings**. The resource group it could use no longer exists. Then check **Entra ID → App registrations** and delete the matching app if it's still there. **✅**
5. **Delete the variable group** `vg-expenses-secrets`. Its vault has gone. **✅**
6. **If you made an agent VM:** remove the agent from the pool, then delete **`rg-lwm-agent`**. **This is the one that costs money.** **✅**
7. **User settings → Personal access tokens.** Revoke any you don't recognise or need. **✅**

**Keep the organization, the project, the three repositories and the feed.** They cost nothing. We'll come back to them on **Day 31**, when the capstone gets its second half.

---

## Summary

We began with a copy and paste. It's such a small thing, and it's how two parts of one company end up disagreeing.

**The rules now live in one place**, with a name and a version. When finance changed a limit, we changed one file. The website didn't move until we decided it should, because the lock file held it still. The mobile team can move when they're ready.

**A published version can't be changed.** You tried, and it refused. That one annoying rule is what lets everybody else trust it.

**Public packages now come through your own front door.** The feed keeps a copy, so a package disappearing from the internet isn't your emergency. And nobody can slip in a fake one with your package's name.

**Then we used the same cure on our own pipeline.** The two copied stages became one template with parameters, with its own version. The same idea, three times in one video: **have one copy, give it a version, and let people choose when to move.**

And this ends the phase. **Five days ago you had an app that only existed because you'd built it by hand.** Now there's a backlog that says why, a repository that remembers everything, a machine that tests every change, a pipeline that delivers it, a person who guards production, and a package that others can build on. That isn't a training exercise. That's how professional teams work.

### What's Next

**Day 26 — ARM Templates and Bicep.** You've just automated everything about your **application**. But think about how those two web apps came to exist. You clicked. You filled in a form twice, and you typed `production` into a box by hand. And in the capstone you did that for hours.

So here's the next question: **if your whole resource group were deleted tonight, could you rebuild it by breakfast, exactly as it was?** Next time, you write your infrastructure as code. A file that says "I want a network, two servers and a database", and Azure builds it. You review it in a pull request, and you deploy it from a pipeline, using everything you've learned this week.

Phase 7 starts there.

---

## Key Takeaways

**Packages**

- **A package is code with a name and a version.** It's the cure for copy and paste.
- **Pipeline artifacts go to the next stage. Packages go to other people.**
- **Major breaks things, minor adds, patch fixes.** The version number is a promise.
- **Versions are immutable.** A number can never be used twice, even after deleting.
- **Commit your lock file.** The range says what you'd accept, the lock file says what you have.

**Feeds**

- **The Build Service needs Feed Publisher (Contributor) to publish.** It's the number one cause of a 403.
- **`npmAuthenticate@0` signs in without a stored token.** Commit the feed's address, never a password.
- **Upstream sources keep a copy** of each public package you use.
- **Use one registry, and a scope like `@yourcompany/`**, to block dependency confusion.
- **Publish, test, then promote** to @Release. Promoted versions survive retention.
- **Deprecate bad versions.** Delete only dangerous ones.
- **2 GB is free** for each organization. Turn on retention before you need it.

**Templates**

- **If you've copied YAML, make a template.**
- **Keep templates in their own repository, and point at a tag**, never at a moving branch.
- **Include for convenience, extends for control.** Enforce it with the Required template check.
- **Caches are for speed only.** Never rely on one being there.

**The phase**

- **Plan, version, test, deploy, package.** Each step is linked to the one before it.
- **Every production deployment should lead back to a reason.** Yours do.
- **Automate the checks, and keep people for the judgement.**
