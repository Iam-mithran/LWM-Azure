# Day 23 — Azure Pipelines: Continuous Integration (CI)

**Phase 6 — Azure DevOps**

> Yesterday Priya approved your tests. She read them carefully, she nodded, and she clicked Approve. And at no point did anybody actually **run** them. Our whole careful process, the protected branch, the review, the linked story, rests on one person looking at some text and believing it works. Today we bring in a teammate who never gets tired, never takes your word for it, and runs every test on every change at three in the morning if that's when you push. By the end of this video, broken code can't be merged into `main` **even if a human approves it**. And then we'll keep a promise from Day 17: a pipeline that signs in to your Azure subscription with no password, no key and no secret stored anywhere.

---

## What You'll Learn

**Part One — Your First Real Pipeline**

- What continuous integration is, and the problem it removes
- Reading YAML without fear, and the anatomy of a pipeline
- **Agents**: whose computer runs your code, and what's on it
- Building a pipeline that installs, tests, reports and packages the app
- Triggers: on push, on a path, on a schedule
- Breaking the build on purpose, and reading a failure properly

**Part Two — Making It Trustworthy**

- **Build validation**: the fifth branch policy, and the most valuable
- Variables, parameters, and the three different syntaxes everyone mixes up
- **A service connection with no stored secret**, using workload identity federation
- **Secrets from Key Vault** at runtime, and what log masking does and doesn't protect
- A **self-hosted agent** on your own virtual machine
- Jobs, stages, dependencies and the matrix
- An interview keyword table

---

## Before We Begin

**What today costs.**

| | Cost | Today |
|---|---|---|
| Microsoft-hosted agent | **Free**: 1,800 minutes a month, 60 minutes per job | ✅ We'll use roughly 15 minutes |
| Key Vault, Standard | $0.03 per 10,000 operations | ✅ Rounds to zero |
| Service connection, variable groups | **Free** | ✅ |
| Self-hosted agent on a `Standard_B1s` VM (Part 12, optional) | Inside the 750 free hours on a free account, otherwise about **$0.01 an hour**, plus a small charge for the public IP address | ⚠️ Delete it afterwards |
| A second hosted parallel job | **$40** a month | 💳 Not needed |

!!! danger "Check this before anything else"
    Go to **Organization settings → Pipelines → Parallel jobs** and make sure the **Microsoft-hosted** row shows a free job.

    If it shows **0**, every pipeline today fails instantly with `No hosted parallelism has been purchased or granted`. You have two choices: follow the options in **Day 21, Part 4**, or **watch Part 12 first**, build your own agent, and use it for the whole day. Everything else works exactly the same.

**Set this up first:**

- `expenses-web` from Day 22, with its branch policies on `main`.
- Your story numbers. Today's story is *"As a developer, I want every change tested automatically."* I'll call it **`#13`**. Use your own number.
- Priya, signed in to a private window.

---

## PART ONE — YOUR FIRST REAL PIPELINE

### Part 1 — What Continuous Integration Is

#### The Problem

There's a sentence that has started more arguments between developers than any other: **"Well, it works on my machine."**

And it's usually true. Your machine has a library you installed last year and forgot about. It has a file you never committed. It has a newer version of Node. Your machine is a unique snowflake, and production is a different one.

#### The Answer

**Continuous integration, or CI, means that every time anybody pushes a change, a clean computer automatically builds the code and runs all the tests.**

The two important words are **every** and **clean**:

- **Every** change is checked, so when something breaks you know precisely which change broke it. It was the last one.
- **Clean** means the machine has never seen your code before. If it only works because of something on your laptop, you find out in two minutes instead of two weeks.

The output of CI is an **artifact**: one packaged, tested file that's ready to deploy. Here's a principle to hold on to for tomorrow: **build once, deploy many times.** You don't rebuild for production. You deploy the very same file you tested.

---

### Part 2 — YAML and the Shape of a Pipeline

#### Two Kinds of Pipeline

| | **YAML pipeline** | **Classic pipeline** |
|---|---|---|
| **Defined in** | A text file in your repository | Forms on a web page |
| **Version history** | Yes, it's code | Limited |
| **Reviewed in a pull request** | **Yes** | No |
| **For new work** | **Always this one** | No |

On new organizations, creating classic pipelines is **disabled by default**. You saw that setting on Day 21. You'll still meet classic pipelines at work, because thousands of companies have them, and we'll talk about recognising them tomorrow.

#### YAML in Two Minutes

YAML is a way of writing settings in plain text. There are four rules:

```yaml
name: value                # 1. A name, a colon, a SPACE, then a value

parent:                    # 2. Indentation means "belongs to"
  child: value

list:                      # 3. A dash means "an item in a list"
  - first
  - second

script: |                  # 4. A pipe means "several lines of text follow"
  echo one
  echo two
```

**Use spaces, never the Tab key.** Two spaces per level. Nine out of ten YAML errors are indentation.

#### The Anatomy

```text
Pipeline                         the whole file
 └── Stage     "Build"           a big phase, such as Build, Dev, Production
      └── Job   "BuildAndTest"   runs on ONE agent, from start to finish
           ├── Step              one action
           │    ├── script:      a command you write yourself
           │    └── task:        a ready-made action that Microsoft or others maintain
           └── Step
```

- **Trigger**: what starts it.
- **Pool**: which machine runs it.
- **A job is the unit that gets a machine.** Two jobs means two machines, and **they don't share files**. That surprises everybody once.
- If you only need one job, you can leave out stages and jobs and just write `steps:`. That's what we'll do today.

A **task** has a name and a version, like `UseNode@1`. The `@1` matters. It pins you to version 1, so a future version 2 can't break your pipeline overnight.

---

### Part 3 — Agents: Whose Computer Is This?

An **agent** is a small program that waits for work, runs your steps, and reports back. The computer it lives on is what we care about.

**Microsoft-hosted agents** are virtual machines that Microsoft creates for your job and **destroys when it ends**. Every run starts fresh.

| Image | Label | Notes |
|---|---|---|
| **Ubuntu 24.04** | `ubuntu-latest` | What we use. Fast to start |
| Ubuntu 26.04 | `ubuntu-26.04` | Newer, and you choose it by name |
| Ubuntu 22.04 | `ubuntu-22.04` | **Being removed on 17 April 2027** |
| Windows Server | `windows-latest` | For .NET Framework and Windows-only tools |
| macOS | `macos-latest` | For iPhone and Mac apps |

Each Linux or Windows machine has 2 processor cores, 7 GB of memory, and at least 10 GB of free disk. They come with Git, Node, Python, .NET, Java, Docker, the Azure CLI and much more already installed.

!!! warning "`latest` moves"
    `ubuntu-latest` means 24.04 today. One day Microsoft will point it at a newer version, and your pipeline will move with it. For most apps that's what you want. If you need no surprises, write the exact name, such as `ubuntu-24.04`, and accept that you'll have to update it when it's retired.

**Self-hosted agents** are machines that you provide. Use one when you need to reach a private network, when you need special software, or when you've run out of free minutes. We build one in Part 12.

---

### Part 4 — The First Run

#### Hands-On: Hello, Pipeline ✅

1. **Pipelines → Pipelines → Create Pipeline**. **✅**
2. **Where is your code?** Azure Repos Git. **✅**
3. **Select a repository:** `expenses-web`. **✅**
4. **Configure your pipeline:** choose **Starter pipeline**. If you're offered a Node.js one, ignore it. I want you to understand every line. **✅**
5. Read what it gives you. A trigger, a pool, and two steps that print text. **✅**
6. Select the arrow beside **Save and run → Save and run**. **✅**
7. Now look at the choice it offers. **Commit directly to the main branch** won't work, because yesterday we made that impossible. Choose **Create a new branch for this commit** and name it `feature/ci-pipeline`. Leave **Start a pull request** unticked. **Save and run**. **✅**

    That's worth noticing. **The pipeline is code, so the pipeline obeys the same rules as code.** Nobody can quietly change how your software gets built.

8. Select the job and watch the log live. **✅**

#### Hands-On: Read a Log Like a Professional ✅

1. Look at the steps on the left. You wrote two, but there are more: **Initialize job**, **Checkout**, and some at the end that tidy up. Azure Pipelines adds those. **✅**
2. Open **Initialize job**. It tells you the machine image and its version, which is the first thing to check when something worked yesterday and doesn't today. **✅**
3. Open **Checkout**. It's an ordinary Git download of your repository. **✅**
4. Go back to the run summary. Note the **run number**, something like `20261228.1`. That's today's date and the first run of the day. **We'll use that number as our version.** **✅**

---

### Part 5 — The Real Pipeline

Now let's build the proper one.

#### The Whole File

```yaml title="azure-pipelines.yml"
trigger:
  branches:
    include:
      - main
  paths:
    exclude:
      - README.md

pool:
  vmImage: ubuntu-latest

variables:
  nodeVersion: '24.x'

steps:
  - task: UseNode@1
    displayName: Install Node.js $(nodeVersion)
    inputs:
      version: $(nodeVersion)

  - script: npm ci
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
        src/**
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

#### Step by Step

**`UseNode@1`** puts a specific version of Node.js on the machine. The image already has one, but we don't want to depend on whichever one that is.

**`npm ci`**, not `npm install`. The difference is a good interview question. `npm install` may pick newer versions of your dependencies. **`npm ci` installs exactly what the lock file says**, and fails if the lock file doesn't match. In a pipeline you want the same result every time, so always `ci`.

**`npm run test:ci`** runs the same tests as on your laptop, and also writes the results to a file in **JUnit** format, which is a standard that nearly every testing tool can produce.

**`PublishTestResults@2`** reads that file and turns it into proper charts. Look at the line `condition: succeededOrFailed()`. Normally, when a step fails, the rest are skipped. But when the tests fail is **exactly when you need the report**, so this step runs either way.

**`CopyFiles@2`** collects only what the app needs to run. The tests don't go to production.

**`Stamp the version`** writes the run number into `version.txt`. Remember that `server.js` reads this file. From now on, the app can always tell you which build it is.

**`publish`** stores the zip file with the run, under the name `drop`. We skip that for pull requests, because nobody deploys an unmerged change.

#### Hands-On: Build It ✅

1. In VS Code, get the branch the wizard made: **✅**

    ```bash
    git fetch
    git switch feature/ci-pipeline
    ```

2. Replace the contents of `azure-pipelines.yml` with the file above. Commit and push: **✅**

    ```bash
    git commit -am "Build, test and package the app #13"
    git push
    ```

3. Nothing happens, and that's correct. Our trigger says `main` only. So start it by hand: **Pipelines → expenses-web → Run pipeline**, choose the branch `feature/ci-pipeline`, and **Run**. **✅**
4. When it finishes, open the **Tests** tab. **Six tests, 100% passed.** That's six because of the two Priya asked for. **✅**
5. Go back to **Summary** and select the **published artifact**. Open `drop` and download `app.zip`. **That file is the finished product.** It's what we deploy tomorrow. **✅**

---

### Part 6 — Triggers

A trigger answers one question: *when should this run?*

| Trigger | Written as | Use it for |
|---|---|---|
| **Push** | `trigger:` with branch names | Building `main` after every merge |
| **Paths** | `paths: include / exclude` | Not building because someone fixed a typo in the README |
| **Schedule** | `schedules:` with a cron time | Slow overnight tests |
| **Another pipeline** | `resources: pipelines:` | "Run me when that one finishes" |
| **Pull request** | **A branch policy**, not YAML | Part 8 |
| **None** | `trigger: none` | Only run when someone asks |

!!! danger "The most common wrong answer on the internet"
    You'll find many examples that use `pr:` in the YAML file to build pull requests. **If your code is in Azure Repos, `pr:` does nothing at all.** No error, no warning, no build. That keyword is for code hosted in GitHub and Bitbucket.

    In Azure Repos, pull request builds come from the **Build Validation branch policy**. That's Part 8.

A few details that save time:

- **If you leave out `trigger:` completely, every push to every branch starts a build.** People burn through their free minutes this way. Always write it.
- **`batch: true`** means if five people push while a build is running, they're combined into one next build instead of queueing five.
- Put **`[skip ci]`** in a commit message to skip the build for that push.
- Scheduled times are in **UTC**.

```yaml
schedules:
  - cron: '30 1 * * 1-5'      # 01:30 UTC, Monday to Friday
    displayName: Overnight build
    branches:
      include:
        - main
    always: false             # skip it if nothing has changed
```

---

### Part 7 — Break It on Purpose

A test that has never failed hasn't proved anything. Let's see what failure looks like while we're calm.

#### Hands-On: A Realistic Mistake ✅

1. Still on `feature/ci-pipeline`, open `src/rules.js` and change the meals limit from `75` to `750`. One extra zero, the sort of slip that happens every day. **✅**
2. Commit, push, and run the pipeline on your branch again. **✅**
3. It fails. Look at the summary: **the error appears without opening a single log.** **✅**
4. Open **Tests**. It says **1 failed**, and gives you the name in plain English: *rejects a meal over the limit*. **✅**

    That's why test names matter. You know what's broken before you've looked at any code.

5. Look at the steps. *Publish test results* **ran**, even though the tests failed. That's our `succeededOrFailed()` condition working. *Zip the app* and *Publish the artifact* were **skipped**. **A failed build produces nothing you could accidentally deploy.** **✅**
6. **Don't fix it yet.** We need it broken for the next part. **✅**

!!! tip "How to read a failed pipeline"
    1. Find the **first** red step. Later ones are often just consequences.
    2. Read the log from the **bottom up**. The real error is usually in the last few lines.
    3. Ask: **did it ever work?** If yes, what changed: the code, the pipeline, or the machine image?
    4. Still stuck? Run it again with **Enable system diagnostics** ticked. You'll get a far more detailed log.

---

## PART TWO — MAKING IT TRUSTWORTHY

> **Halfway point.** You have a pipeline that builds, tests, reports and packages your app. But it's optional: somebody has to remember to run it, and nothing happens if they ignore the result. A check that can be ignored will be ignored. The second half is about making it count, and then giving it safe access to Azure.

---

### Part 8 — Build Validation: The Fifth Policy

This is what I promised at the end of yesterday's video.

#### Hands-On: Require a Passing Build ✅

1. **Repos → Branches → `main` → … → Branch policies**. **✅**
2. Next to **Build Validation**, select **+**. **✅**
3. Fill it in: **✅**

    | Setting | Value | Why |
    |---|---|---|
    | **Build pipeline** | `expenses-web` | |
    | **Trigger** | **Automatic** | Runs whenever the pull request's branch changes |
    | **Policy requirement** | **Required** | *Optional* only gives a warning |
    | **Build expiration** | **Immediately when `main` is updated** | See below |
    | **Display name** | `Build and test` | |

4. **Save**. **✅**

**Build expiration** deserves a moment. Your pull request passed on Monday. On Tuesday somebody else's change was merged. Is your Monday result still valid? Maybe not, because the two changes might not work *together*. *Immediately* means test again. On a very busy repository, teams choose a number of hours instead, to save time.

Here's a subtle and lovely detail. **Build validation doesn't test your branch. It tests your branch already merged with `main`**, before the merge has really happened. It answers the question you actually care about: *if we merge this, will `main` still work?*

#### Hands-On: Try to Merge Broken Code ✅

1. Open a pull request from `feature/ci-pipeline` into `main`. Link story `#13`. Add Priya. **✅**
2. The build starts **by itself**. **✅**
3. As Priya, **approve it right now**, without looking. Reviewers do this more often than they'd admit. **✅**
4. The build fails. Look at the pull request: approved by a human, linked to a story, comments resolved, and **it still can't be merged.** **✅**

    **That's the difference between a process and a hope.** Yesterday her approval was enough. Today it's necessary, but it isn't sufficient.

5. In VS Code, set the meals limit back to `75`. Commit and push. **✅**
6. Two things happen. The build starts again, and **Priya's approval disappears**, because yesterday we told it to reset votes when new code arrives. **✅**
7. This time she reads it, and approves. Select **Set auto-complete**, choose **Squash**, and tick **Delete branch**. When the build goes green, **it merges itself**. **✅**
8. Go to **Pipelines**. Another run has started on `main`, because of our trigger. That one publishes the real artifact. **✅**

---

### Part 9 — Variables, and the Three Syntaxes

#### Where Values Come From

| Kind | Example | Set where |
|---|---|---|
| **Your own** | `nodeVersion: '24.x'` | In the YAML file |
| **Predefined** | `$(Build.BuildNumber)` | Azure Pipelines fills it in |
| **Variable group** | Shared by several pipelines | **Pipelines → Library** |
| **Secret** | Hidden in the logs | A Key Vault, through a variable group |
| **Parameter** | Chosen when you press Run | `parameters:` in the YAML file |

The predefined ones you'll use most:

| Variable | Contains |
|---|---|
| `Build.BuildNumber` | The run number, such as `20261228.1` |
| `Build.SourceBranch` | The full branch name: `refs/heads/main` |
| `Build.Reason` | Why it ran: `Manual`, `IndividualCI`, `PullRequest`, `Schedule` |
| `Build.SourcesDirectory` | Where your code was downloaded to |
| `Build.ArtifactStagingDirectory` | A clean folder for things you're going to publish |
| `Pipeline.Workspace` | The top folder for this run |

#### Three Ways to Read a Variable

This confuses everyone, including people with years of experience. The difference is **when** the value is filled in:

| Syntax | Name | Filled in | Use it for |
|---|---|---|---|
| `${{ variables.x }}` | Template expression | **Before** the run starts, while the file is being read | Choosing which steps or stages exist |
| `$[ variables.x ]` | Runtime expression | When the run starts | Conditions, and working out variables |
| `$(x)` | Macro | **Just before each step** runs | Almost everything inside a step |

If you only remember one thing: **inside a step, use `$(x)`.** If a value mysteriously comes out empty, you've probably used the wrong one for the moment you're in.

#### Parameters: Asking a Question

A parameter puts a choice on the **Run pipeline** screen:

```yaml
parameters:
  - name: runSlowTests
    displayName: Run the slow tests as well?
    type: boolean
    default: false

steps:
  - ${{ if eq(parameters.runSlowTests, true) }}:
      - script: npm run test:slow
        displayName: Slow tests
```

When the box isn't ticked, that step doesn't get skipped. **It doesn't exist.** That's what "before the run starts" means. Parameters also have a type and can offer a fixed list of values, so they're safer than letting people type anything they like.

---

### Part 10 — A Connection to Azure With No Password

On Day 17 you registered an application, looked at its **Client secrets** tab, and then I showed you the tab next to it: **Federated credentials**. I said we'd come back. Here we are.

#### The Problem

Tomorrow this pipeline will deploy to your Azure subscription, so it needs to sign in. The old way was to create a client secret and paste it into Azure DevOps. That secret works from anywhere in the world, for anybody who has it, until it expires. And when it does expire, always on a Friday, every deployment stops.

#### Workload Identity Federation

The modern way works like this:

```text
 ┌──────────────────┐  1. "I'm service connection      ┌─────────────────────┐
 │                  │      sc-lwm-azure. Here's my     │                     │
 │                  │      signed proof."              │ Microsoft Entra ID  │
 │ Azure Pipelines  │ ───────────────────────────────► │                     │
 │                  │                                  │ 2. Does the app     │
 │                  │  3. A short-lived access token   │    registration     │
 │                  │ ◄─────────────────────────────── │    trust it? Yes.   │
 └────────┬─────────┘                                  └─────────────────────┘
          │
          │  4. Do the work, using that token
          ▼
 ┌──────────────────┐
 │      Azure       │
 └──────────────────┘
```

**Trust replaces the secret.** You tell Entra ID once: "believe tokens that come from this exact service connection." After that there's nothing to store, nothing to leak, nothing to rotate, and nothing to expire on a Friday.

It's the same idea as a managed identity, for something that lives outside Azure.

#### Hands-On: Create a Resource Group ✅

1. In the **Azure portal**, create a resource group called **`rg-lwm-devops`**, in your usual region. **✅**

    We'll use this same group today, tomorrow and on Day 25, and delete it at the end of the phase.

#### Hands-On: Create the Service Connection ✅

1. In Azure DevOps: **Project settings → Pipelines → Service connections → New service connection** (or **Create service connection**). **✅**
2. Choose **Azure Resource Manager → Next**. **✅**
3. Fill it in: **✅**

    | Field | Value | Why |
    |---|---|---|
    | **Identity type** | App registration (automatic) | Azure DevOps creates it for you |
    | **Credential** | **Workload identity federation** | No secret |
    | **Scope level** | Subscription | |
    | **Subscription** | Yours | |
    | **Resource group** | **`rg-lwm-devops`** | **Least privilege.** Leave this empty and the pipeline can change your whole subscription |
    | **Service connection name** | `sc-lwm-azure` | |
    | **Grant access permission to all pipelines** | **Unticked** | We'll allow pipelines one at a time |

4. **Save**. You need the **Owner** role on the subscription, because this creates a role assignment. **✅**

#### Hands-On: See What It Made ✅

1. Open the connection and select **Manage App registration**. You're now in Entra ID. **✅**
2. **Certificates & secrets → Client secrets: zero.** Then **Federated credentials: one.** Open it. You'll see an **issuer** beginning `https://login.microsoftonline.com` and a **subject** that identifies this one service connection. **✅**

    **That's the promise from Day 17, kept.** There's no secret, because there's no secret to have.

3. Go back and select **Manage service connection roles**. That opens access control for **`rg-lwm-devops`**, where the app has **Contributor**. On that group, and nowhere else. **✅**

!!! note "If you see an older issuer"
    Connections made some time ago may show an issuer starting with `https://vstoken.dev.azure.com`. That older type is **retired on 1 July 2027**. Azure DevOps shows a warning and an **Update** button on those connections. New ones, like yours, are already correct.

!!! warning "Unused connections get switched off"
    Azure DevOps may automatically **disable a service connection that hasn't been used for 100 days**. If a pipeline you haven't touched in months suddenly can't sign in, look there first. The fix is **… → Enable**.

---

### Part 11 — Secrets From Key Vault

Another promise. On Day 18 I said that Azure DevOps uses the same pattern as everything else: an identity, a role, and a reference instead of a value.

#### Hands-On: The Vault ✅

1. **Azure portal → Key vaults → + Create.** Resource group `rg-lwm-devops`, name `kv-lwm-devops-<yourname>`, **Standard** tier, permission model **Azure role-based access control**. **✅**
2. **Give yourself permission to write secrets.** You created the vault, and you still can't put a secret in it. Day 18: **control plane isn't data plane**. Go to **Access control (IAM) → Add role assignment → Key Vault Secrets Officer → yourself**. **✅**
3. Wait a minute or two, then **Objects → Secrets → + Generate/Import**. Name `ExpensesApiKey`, value `demo-key-12345`. **✅**
4. **Give the pipeline permission to read.** **Access control (IAM) → Add role assignment → Key Vault Secrets User**. For the member, choose **User, group, or service principal** and search for the app registration from Part 10. Its name starts with your organization and project names. **✅**

    Notice that being *Contributor* on the resource group wasn't enough for the pipeline either. The same lesson, again.

#### Hands-On: The Variable Group ✅

1. **Pipelines → Library → + Variable group**. Name it `vg-expenses-secrets`. **✅**
2. Turn on **Link secrets from an Azure key vault as variables**. **✅**
3. Choose the connection `sc-lwm-azure`, then your vault. If you're asked to **Authorize**, do. **✅**
4. **+ Add**, tick `ExpensesApiKey`, **OK**, then **Save**. **✅**

    **Only the name is stored here.** The value is fetched from the vault each time a pipeline runs. Change it in the vault, and the next run gets the new one.

#### Hands-On: Use It ✅

1. From an up-to-date `main`, create a branch and a new file: **✅**

    ```bash
    git switch main
    git pull
    git switch -c feature/azure-access-demo
    ```

    ```yaml title="pipelines/azure-access-demo.yml"
    trigger: none

    pool:
      vmImage: ubuntu-latest

    variables:
      - group: vg-expenses-secrets

    steps:
      - checkout: none

      - task: AzureCLI@2
        displayName: Who am I, and what can I see?
        inputs:
          azureSubscription: sc-lwm-azure
          scriptType: bash
          scriptLocation: inlineScript
          inlineScript: |
            az account show --query "{signedInAs:user.name, type:user.type}" --output table
            az group list --query "[].name" --output table

      - script: 'echo "The key is: $(ExpensesApiKey)"'
        displayName: Try to print the secret

      - script: 'echo "The key has ${#API_KEY} characters"'
        displayName: Use the secret properly
        env:
          API_KEY: $(ExpensesApiKey)
    ```

2. Commit with `#13`, push, then: **Pipelines → New pipeline → Azure Repos Git → `expenses-web` → Existing Azure Pipelines YAML file**. Choose your branch and `/pipelines/azure-access-demo.yml`. **Continue → Run**. **✅**
3. **It stops and asks for permission.** This pipeline has never used that connection or that variable group. Select **View → Permit** for each one. **✅**

    That's what we gained by not ticking *Grant access to all pipelines*. A new pipeline can't quietly help itself to your Azure subscription.

4. Read the output: **✅**

    - **Who am I:** signed in as a **service principal**, and the list of resource groups contains **only `rg-lwm-devops`**. Everything else in your subscription is invisible.
    - **Try to print the secret:** `The key is: ***`. It's masked.
    - **Use the secret properly:** `The key has 14 characters`. The program had the real value all along.

5. Open a pull request for the file and merge it. **✅**

!!! danger "Masking is a safety net, not a lock"
    Azure Pipelines replaces the **exact** text of a secret with `***`. If a script changes that text first, by reversing it or encoding it for example, the masking no longer recognises it and prints it.

    So: **anybody who can edit your pipeline can get at the secrets it uses.** The real protection is everything around it. The YAML is in a protected branch, changes are reviewed, and each pipeline has to be permitted. That's why yesterday I said to protect `azure-pipelines.yml` in particular.

!!! note "Why the `env:` line?"
    Ordinary variables become environment variables automatically. **Secret ones don't, on purpose.** You have to hand them over deliberately with `env:`. That's also the safer way to use them, because the value never becomes part of the command text.

---

### Part 12 — A Self-Hosted Agent

**Do this part if your Microsoft-hosted allowance shows 0. Otherwise it's optional, but you'll learn a lot from it.**

#### When to Use One

| Choose **Microsoft-hosted** | Choose **self-hosted** |
|---|---|
| Almost always, to begin with | You must reach a **private network**, like the capstone's locked-down SQL database |
| You want zero maintenance | You need special software, or a much bigger machine |
| Every run should start clean | You've used your free minutes. This one has no time limit |

#### Hands-On: Create the Machine ✅ ⚠️

1. Azure portal → **Virtual machines → + Create**. Use a **new resource group `rg-lwm-agent`**, so it's easy to delete by itself. Name `vm-agent-01`, image **Ubuntu Server 24.04 LTS**, size **Standard_B1s**, SSH public key, inbound port 22. **✅**
2. Once it's running, restrict port 22 to your own IP address: **Networking → the SSH rule → Source: My IP address**. **✅**

    You can also use a computer you already own. An agent runs perfectly well on Windows, macOS or Linux at home, and **it only makes outgoing connections**, so you don't open anything in your router.

#### Hands-On: Install the Agent ✅

1. **Organization settings → Pipelines → Agent pools → Add pool.** Type **Self-hosted**, name `lwm-linux`. **✅**
2. **User settings** (the icon beside your picture) **→ Personal access tokens → New Token**. Name `agent-setup`, **expiry 1 day**, scope **Custom defined → Show all scopes → Agent Pools (Read & manage)**. Create it and copy the token. **✅**

    This is one of the few good reasons to make a PAT. It's used **once**, to register the agent, and never again. So give it one day.

3. Open the `lwm-linux` pool → **New agent → Linux**. The page shows the download address for the current version. **Copy it from there** rather than from any tutorial, this one included. **✅**
4. Connect to the VM with SSH, and run the following, using your own address: **✅**

    ```bash
    sudo apt-get update && sudo apt-get install -y zip unzip
    mkdir myagent && cd myagent
    curl -fL -o agent.tar.gz "<the download address you copied>"
    tar zxf agent.tar.gz
    sudo ./bin/installdependencies.sh
    ./config.sh
    ```

5. Answer the questions: **✅**

    | Question | Answer |
    |---|---|
    | Server URL | `https://dev.azure.com/lwm-<yourname>` |
    | Authentication type | `PAT`, then paste the token |
    | Agent pool | `lwm-linux` |
    | Agent name | Press Enter |
    | Work folder | Press Enter |

6. Run it as a service, so it survives a restart: **✅**

    ```bash
    sudo ./svc.sh install
    sudo ./svc.sh start
    ```

7. In Azure DevOps, open the pool's **Agents** tab. It's **Online**. **✅**
8. **Delete the personal access token.** The agent doesn't need it any more. **✅**

#### Using It

One change in your YAML:

```yaml
pool:
  name: lwm-linux        # instead of vmImage: ubuntu-latest
```

!!! warning "What you're taking on"
    **A self-hosted agent isn't clean between runs.** Files left by one job are there for the next. You also have to install updates, and it needs whatever tools your pipeline uses. That's why we installed `zip` above.

    And think about security: **an agent runs whatever code the pipeline tells it to.** Don't put one on a machine that holds anything precious, and never run it as root.

---

### Part 13 — Jobs, Stages and the Matrix

So far we've had one job. Here's how it grows.

#### Several Jobs

```yaml
jobs:
  - job: Test
    steps:
      - script: echo testing

  - job: Lint
    steps:
      - script: echo checking style

  - job: Package
    dependsOn: [Test, Lint]
    steps:
      - script: echo packaging
```

- Without `dependsOn`, **jobs run at the same time**, if you have enough parallel jobs. On the free allowance they take turns.
- **Stages are the opposite**: they run **one after another** by default.
- **Every job gets a fresh machine.** To pass files between jobs, you have to publish an artifact in one and download it in the other.

#### The Matrix

Does your app work on two versions of Node? Don't write it twice:

```yaml title="pipelines/matrix-demo.yml"
trigger: none

strategy:
  matrix:
    node_22:
      nodeVersion: '22.x'
    node_24:
      nodeVersion: '24.x'

pool:
  vmImage: ubuntu-latest

steps:
  - task: UseNode@1
    inputs:
      version: $(nodeVersion)
  - script: npm ci
  - script: npm test
```

#### Hands-On: Run the Matrix ✅

1. On a new branch, add that file. Commit with `#13`, push, and create a pipeline from it, the same way as in Part 11. Run it. **✅**
2. **Two jobs appear from one definition.** With one free parallel job, the second waits for the first. That wait is exactly what $40 a month removes. **✅**
3. Merge it through a pull request, or delete the branch. Your choice. **✅**

#### Conditions

| Condition | Runs when |
|---|---|
| `succeeded()` | Everything before it passed. **This is the default** |
| `failed()` | Something failed. Good for sending an alert |
| `succeededOrFailed()` | Either, but not if somebody cancelled the run |
| `always()` | No matter what, even after a cancel |

!!! warning "A custom condition replaces the default"
    Write `condition: eq(variables['Build.SourceBranch'], 'refs/heads/main')` and you've just **removed** the rule that says "only if everything before me worked." Your step would now run after a failure.

    Always combine them: `and(succeeded(), eq(...))`. Tomorrow we use this to protect a deployment, so it really matters.

#### Hands-On: Put the Build on Your Dashboard ✅

1. **Overview → Dashboards → Team Overview → Edit**. Add a **Build History** widget and point it at `expenses-web`. **✅**

---

### Part 14 — Interview and Exam Quick Reference

| If you're asked… | The answer is… |
|---|---|
| "What is CI?" | On **every push**, a **clean machine** builds the code and runs the tests |
| "YAML or classic?" | **YAML.** Versioned, reviewed, repeatable. Classic creation is off by default in new organizations |
| "Stage, job, step, task?" | Stage: a phase. Job: a unit that runs on **one agent**. Step: one action. Task: a **ready-made** step |
| "`npm ci` or `npm install`?" | **`npm ci`** in pipelines. It installs exactly what's in the lock file |
| "Build pull requests in Azure Repos" | **Build Validation branch policy.** `pr:` in YAML is **ignored** for Azure Repos |
| "What does build validation test?" | Your branch **already merged** with the target |
| "The tests failed and there's no test report" | Add **`condition: succeededOrFailed()`** to the publish step |
| "Microsoft-hosted or self-hosted?" | Hosted: clean and no upkeep. Self-hosted: **private networks**, special tools, no time limit |
| "`No hosted parallelism has been purchased or granted`" | **Link billing**, or use a self-hosted agent |
| "Files from job 1 are missing in job 2" | Different machines. **Publish and download an artifact** |
| "Connect a pipeline to Azure with no secret" | Service connection with **workload identity federation** |
| "Limit what a pipeline can do in Azure" | Scope the service connection to a **resource group** |
| "Use Key Vault secrets in a pipeline" | **Variable group linked to the vault**, and give the identity **Key Vault Secrets User** |
| "Is a masked secret safe?" | Only from accidents. **Anyone who can edit the pipeline can extract it** |
| "A secret variable is empty in my script" | Pass it with **`env:`**. Secrets aren't mapped automatically |
| "`${{ }}`, `$[ ]` or `$( )`?" | Before the run, at the start of the run, just before each step |
| "Variable or parameter?" | Parameters are **typed**, chosen at start, and can **change the pipeline's shape** |
| "My step runs even after a failure" | A custom condition **replaced** the default. Use **`and(succeeded(), …)`** |
| "Test on several versions at once" | **`strategy: matrix`** |
| "The connection stopped working after months" | It may have been **disabled after 100 days** without use |

---

## Cleanup

1. **If you built the agent VM and don't need it**, remove it from **Agent pools → `lwm-linux` → Agents**, then delete the resource group **`rg-lwm-agent`**. **This is the only thing from today that keeps costing money.** **✅**
2. **If the agent is how you run pipelines**, keep it, and **Stop** the VM whenever you're not recording or practising. **✅**
3. **Keep `rg-lwm-devops`**, the Key Vault, the service connection and the variable group. We need the group and the connection tomorrow. **✅**
4. Check that the `agent-setup` token is deleted. **✅**

---

## Summary

We began with an awkward fact: nobody had ever run the tests.

**Now a machine runs them on every change.** A clean one, with nothing on it that might hide a mistake. It installs the exact dependencies, runs the tests, reports each one by name, and packages the app into a single file stamped with its version.

**Then we gave it authority.** Priya approved broken code, and it still couldn't be merged. That's how it should work: people judge whether a change is a good idea, and machines check whether it works. Neither can do the other's job.

**We kept the promise from Day 17.** The pipeline signs in to Azure through workload identity federation. We opened the app registration and counted the secrets: zero. And it can only see one resource group.

**We kept the promise from Day 18.** A secret arrived from Key Vault at runtime, masked in the logs, and never stored in Azure DevOps. And you learned the honest limit of masking: it stops accidents, not people.

**And if Microsoft gave you no free minutes, you built your own agent**, which now works for you with no time limit.

### What's Next

**Day 24 — Azure Pipelines: Continuous Deployment.** Look at where we've stopped. There's a file called `app.zip`. It's tested, versioned and approved, and it's sitting in storage doing nothing. Nobody can use it.

Tomorrow it goes live. One pipeline will take a change all the way from a merge to a running website: first to a development environment automatically, then a pause, where **Priya has to approve before production is touched.** We'll deploy a version that passes every single test and is still completely broken, watch the pipeline catch it, and then practise the skill that matters the most at 2am: going back.

---

## Key Takeaways

**CI**

- **CI means every change is built and tested on a clean machine.** It's the end of "works on my machine."
- **Build once, deploy many times.** The artifact you test is the artifact you ship.
- **Use `npm ci`** in pipelines, so every build installs the same thing.
- **Always publish test results, even on failure**, with `succeededOrFailed()`.
- **Stamp the version into the app.** Tomorrow it proves what's running.

**Pipelines**

- **YAML pipelines are code**: reviewed, versioned, and protected by the same policies.
- **Always write a `trigger:`.** If you leave it out, every branch builds and your minutes disappear.
- **`pr:` does nothing for Azure Repos.** Use the Build Validation policy.
- **Every job gets its own machine.** Share files with artifacts.
- **A custom condition removes the default "only if it worked."** Wrap it in `and(succeeded(), …)`.
- **Inside a step, use `$(name)`.** `${{ }}` is filled in before the run even starts.

**Azure access and secrets**

- **Workload identity federation means no stored secret.** Nothing to leak, rotate or expire.
- **Scope service connections to a resource group**, and don't grant access to all pipelines.
- **Link a variable group to Key Vault.** The identity needs **Key Vault Secrets User**; Contributor isn't enough.
- **Masking prevents accidents only.** Protect the pipeline file itself.
- **Unused service connections can be disabled after 100 days.**

**Agents**

- **Microsoft-hosted: clean, maintained, 1,800 free minutes a month, 60 minutes per job.**
- **Self-hosted: one free job with no time limit**, but you look after it and it isn't clean between runs.
- **Use a self-hosted agent to reach private networks.** Hosted ones can't get in.
