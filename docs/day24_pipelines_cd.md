# Day 24 — Azure Pipelines: Continuous Deployment (CD)

**Phase 6 — Azure DevOps**

> There's a file called `app.zip` sitting in Azure DevOps. It's been planned, reviewed, tested and stamped with a version. It has done everything right, and it has never helped a single human being, because it isn't running anywhere. Today we close that last gap. By the end of this video you'll merge one small change and then take your hands off the keyboard. It will build, test itself, deploy itself to a development website, check that the website is really working, and then stop and wait politely for Priya to say yes before it touches production. And then I'm going to break it: a version that passes every test you wrote, that a careful reviewer would approve, and that doesn't work at all. Because deploying is the easy half. The half that gets you hired is knowing what happens next.

---

## What You'll Learn

**Part One — From File to Website**

- Continuous **delivery** against continuous **deployment**, a one-word difference interviewers love
- Creating development and production websites, for free
- **Environments** and **deployment jobs**, and what they record that a normal job doesn't
- One pipeline with three stages: Build, Dev, Production
- **Smoke tests**: making the pipeline prove the site works

**Part Two — Control and Recovery**

- **Approvals and checks**: human approval, branch control, business hours, locks
- Why those rules are deliberately **not** in the YAML file
- A complete release, from idea to production
- Deploying something broken, and watching production stay safe
- **Three ways to roll back**, and when to use each
- 💳 Deployment slots: swapping versions with no downtime
- Rolling, blue-green and canary explained, deploying to VMs, and an interview keyword table

---

## Before We Begin

**What today costs.**

| | Cost | Today |
|---|---|---|
| App Service plan **Free F1**, Linux, with two web apps on it | **Free** | ✅ |
| Pipeline minutes | Inside the 1,800 free minutes | ✅ About 40 today |
| Environments, approvals and checks | **Free** | ✅ |
| **Deployment slots**, which need a **Standard S1** plan | About **$0.10 an hour** on Linux | 💳 Instructor demo, about 20 minutes |

**Parts 1 to 10 are completely free.** Only Part 11 is an instructor demo.

**Set this up first:**

- `expenses-web`, with yesterday's pipeline green on `main`.
- **`rg-lwm-devops`** and the service connection **`sc-lwm-azure`**.
- Priya in her private window. Today she decides what reaches production.
- Your story for today: *"As a team, we want deployments approved."* I'll call it **`#14`**.

!!! note "Using your own agent?"
    If you're running on the self-hosted agent from Day 23, write `pool: name: lwm-linux` wherever I write `pool: vmImage: ubuntu-latest`. Start the VM now if it's stopped.

---

## PART ONE — FROM FILE TO WEBSITE

### Part 1 — Delivery, Deployment, and Ways to Release

#### Two Phrases, One Difference

- **Continuous delivery**: every change that passes is **ready** to go to production. **A person presses the button.**
- **Continuous deployment**: every change that passes **goes** to production. **There's no button.**

Neither one is "better". A bank with regulations to follow uses the first. A website that releases fifty times a day uses the second. **Today we do both at once:** continuous *deployment* to development, and continuous *delivery* to production.

#### Ways to Release

There are different strategies for replacing an old version with a new one. You should be able to explain each of them:

| Strategy | How it works | Good | Bad |
|---|---|---|---|
| **Replace everything** | Stop the old one, start the new one | Simple | A short outage, and everyone gets a bad version at once |
| **Rolling** | Replace servers a few at a time | No extra servers needed | Two versions run together for a while. Going back is slow |
| **Blue-green** | Run old (blue) and new (green) side by side, then switch all traffic at once | **Instant switch, instant way back** | You pay for two copies during the change |
| **Canary** | Send 5% of users to the new version, watch, then increase | A bad version hurts very few people | Needs good monitoring and more machinery |

In Azure App Service, **deployment slots** give you blue-green, and slots can also send a percentage of traffic, which gives you canary. Part 11.

---

### Part 2 — Somewhere to Deploy

We need two websites: one for the team to try things on, and one for real users. Both fit on a single free plan.

#### Hands-On: Create Both Web Apps ✅

1. **Azure portal → App Services → + Create → Web App**. **✅**

    | Setting | Value |
    |---|---|
    | **Resource group** | `rg-lwm-devops` |
    | **Name** | `app-lwm-exp-dev-<yourname>` |
    | **Publish** | Code |
    | **Runtime stack** | **Node 24 LTS** |
    | **Operating system** | **Linux** |
    | **Region** | Your usual one |
    | **Linux plan** | Create new: `plan-lwm-expenses` |
    | **Pricing plan** | **Free F1** |

2. **Review + create → Create**. **✅**
3. Do it again for **`app-lwm-exp-prod-<yourname>`**, and this time choose the **existing plan** `plan-lwm-expenses`. **✅**
4. In **each** app: **Settings → Environment variables → App settings → + Add**. **✅**

    | App | Name | Value |
    |---|---|---|
    | dev | `APP_ENVIRONMENT` | `development` |
    | prod | `APP_ENVIRONMENT` | `production` |

    **Apply**, then **Apply** again, and confirm.

5. Open both websites from the **Overview** page. You'll see Azure's default welcome page. There's nothing of ours there yet. **✅**

**Look at what we just did with `APP_ENVIRONMENT`.** The same `app.zip` will go to both places, and each website tells it where it is. **Build once, and let the configuration live in the environment.** If you find yourself building a separate "production version" of your code, stop. You'd be releasing something you never tested.

!!! note "Your web address might look longer than you expect"
    Newer web apps often get an address with random characters and the region in it, for security. So don't guess the address. Copy it from **Overview → Default domain**. Our pipeline won't guess either. It asks Azure for the real one.

!!! warning "Free F1 has limits"
    You get 60 minutes of processor time a day, and the site goes to sleep when nobody's using it, so the first visit can be slow. That's fine for learning. It's also why our check later on is patient and tries more than once.

---

### Part 3 — Environments and Deployment Jobs

#### What an Environment Is

**An environment in Azure Pipelines is a name for a place you deploy to, with a memory and a guard on the door.**

- **Memory**: it records every deployment, including which run, which commits and which work items.
- **Guard**: approvals and checks attach to it.

It isn't the web app itself. It's Azure DevOps' *record* of that place. We'll make two, and they can be empty. Empty environments still give you history and approvals.

#### What a Deployment Job Is

A **deployment job** is a special type of job for deploying. There are three differences from a normal job:

| | Normal `job:` | `deployment:` job |
|---|---|---|
| Records history in an environment | No | **Yes** |
| Downloads your code | Yes, automatically | **No.** You deploy the artifact, not the source |
| Downloads the artifacts | No | **Yes, automatically** |

That second row catches people out. Your script can't find a file that's plainly in the repository. If you really need the source code in a deployment job, add `- checkout: self`.

#### Hands-On: Create the Environments ✅

1. **Pipelines → Environments → Create environment**. Name `expenses-dev`, Resource **None**. **Create**. **✅**
2. Again, for **`expenses-prod`**. **✅**

    Don't add an approval yet. I want you to see it work without one first.

!!! tip "Create environments yourself, before the pipeline does"
    If a pipeline names an environment that doesn't exist, Azure Pipelines can create it for you. That sounds helpful, but a small typing mistake such as `expenses-prd` then gives you a brand-new environment **with no approvals on it at all.** Create them deliberately.

---

### Part 4 — The Three-Stage Pipeline

#### The Plan

```text
 merge to main
      │
      ▼
 ┌─────────┐      ┌──────────────┐               ┌──────────────┐
 │  BUILD  │ ───► │  DEPLOY DEV  │ ───► [ ✋ ] ──► │ DEPLOY PROD  │
 │ test    │      │ + smoke test │     approval   │ + smoke test │
 │ package │      │  automatic   │     (Part 6)   │              │
 └─────────┘      └──────────────┘               └──────────────┘
      │                   ▲                              ▲
      └───── app.zip ─────┴──────── the same file ───────┘
```

#### The Whole File

Yesterday's steps become the first stage, moved in a few spaces but otherwise unchanged. Then come two deployment stages.

**Replace `<yourname>` in two places.**

```yaml title="azure-pipelines.yml"
trigger:
  branches:
    include:
      - main
  paths:
    exclude:
      - README.md

variables:
  nodeVersion: '24.x'
  devAppName: app-lwm-exp-dev-<yourname>
  prodAppName: app-lwm-exp-prod-<yourname>

stages:
  - stage: Build
    displayName: Build and test
    jobs:
      - job: BuildAndTest
        pool:
          vmImage: ubuntu-latest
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

  - stage: DeployDev
    displayName: Deploy to development
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: DeployWeb
        displayName: Deploy the web app
        pool:
          vmImage: ubuntu-latest
        environment: expenses-dev
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureWebApp@1
                  name: deployApp
                  displayName: Deploy to App Service
                  inputs:
                    azureSubscription: sc-lwm-azure
                    appType: webAppLinux
                    appName: $(devAppName)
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

  - stage: DeployProd
    displayName: Deploy to production
    dependsOn: DeployDev
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    jobs:
      - deployment: DeployWeb
        displayName: Deploy the web app
        pool:
          vmImage: ubuntu-latest
        environment: expenses-prod
        strategy:
          runOnce:
            deploy:
              steps:
                - task: AzureWebApp@1
                  name: deployApp
                  displayName: Deploy to App Service
                  inputs:
                    azureSubscription: sc-lwm-azure
                    appType: webAppLinux
                    appName: $(prodAppName)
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

#### The Lines That Matter

**`condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))`** — build validation runs this same file for every pull request. Without this line, **a pull request that nobody has approved could deploy itself.** And there's `succeeded()` inside the `and`, exactly as I warned you yesterday.

**`package: $(Pipeline.Workspace)/drop/app.zip`** — the deployment job downloaded the artifact for us, into a folder with the artifact's name.

**`azureSubscription: sc-lwm-azure`** — the badly named setting that everybody trips over. It wants the **service connection's** name, not the subscription's.

**The smoke test** is the part most tutorials leave out. "The deployment task went green" only means *the files were copied*. It doesn't mean the app started. So we ask the website itself: *are you healthy, and are you the version I just sent you?* It tries for a few minutes, because an app takes time to wake up. If the answer never comes, the stage fails.

**`$(deployApp.AppServiceApplicationUrl)`** — we named the deployment step `deployApp`, and it hands back the site's real address.

!!! note "Yes, the two deployment stages are nearly identical"
    If that bothers you, good. You have the right instincts. Tomorrow we remove the duplication with a **template**. Today I'd like you to see everything written out in full.

---

### Part 5 — The First Deployment

#### Hands-On: Ship It ✅

1. In VS Code: **✅**

    ```bash
    git switch main
    git pull
    git switch -c feature/deploy-pipeline
    ```

2. Replace `azure-pipelines.yml` with the file above, **with your own app names**. Commit and push: **✅**

    ```bash
    git commit -am "Deploy to dev and production #14"
    git push -u origin feature/deploy-pipeline
    ```

3. Open a pull request. Watch build validation run: **Build runs, and both deployment stages are skipped.** Our condition works. **✅**
4. Priya approves. Complete the pull request. **✅**
5. Go to **Pipelines** and open the new run on `main`. The three stages are drawn as boxes. **✅**
6. When it reaches *Deploy to development*, it stops: **This pipeline needs permission to access resources.** Select **View → Permit** for the environment, and for the service connection. The same thing happens at production. You only do this once. **✅**
7. Wait for green. Then open the **Smoke test** log. You'll probably see a few patient attempts, and then: `Version 20261229.1 is live and healthy.` **✅**
8. **Open both websites.** One says *development* and one says *production*. **Both show the same version number, because both are running the same file.** **✅**

You merged a pull request, and a website changed. You didn't open the Azure portal, zip anything, or copy anything.

#### Hands-On: Look at the Record ✅

1. **Pipelines → Environments → `expenses-prod`**. Your deployment is listed. Open it. **✅**
2. Look at the **Changes** and **Work items** tabs. It knows **which commits** and **which stories** went live. **✅**

    When somebody asks "what went out on Tuesday?", this is your answer, and you didn't have to write any of it down.

---

## PART TWO — CONTROL AND RECOVERY

> **Halfway point.** You have real continuous deployment, all the way to production. That should make you a bit nervous, because right now a merge goes straight to your users with nothing in between. The second half is about putting a person in the right place, and about what to do when things go wrong.

---

### Part 6 — Approvals

#### Hands-On: Put Priya on the Door ✅

1. **Pipelines → Environments → `expenses-prod`** → the **Approvals and checks** tab → **+** → **Approvals → Next**. **✅**
2. Fill it in: **✅**

    | Setting | Value |
    |---|---|
    | **Approvers** | Priya Sharma |
    | **Instructions to approvers** | `Check the dev site first. Is the version correct? Any open bugs?` |
    | **Allow approvers to approve their own runs** | **Off** |
    | **Timeout** | 1 day |

3. **Create**. **✅**

#### Why This Isn't in the YAML

You've just added a rule about production, and you didn't touch the pipeline file. That's a very deliberate design, and it's the best question in this whole video.

**If the approval were written in the YAML, then anybody who could edit the YAML could remove it.** So approvals belong to the **environment**, and the person in charge of the environment controls them. A developer can change the pipeline as much as they like. They can't change who guards production.

The same checks can also be attached to service connections, variable groups, agent pools and repositories.

!!! note "While it waits, it costs nothing"
    A run that's waiting for approval **doesn't use your parallel job**. It can wait all weekend and your other pipelines keep running.

---

### Part 7 — The Other Checks

Approvals are just one kind. Here are the ones worth knowing:

| Check | What it does | Example |
|---|---|---|
| **Approvals** | A person says yes | Production |
| **Branch control** | Only allows code from certain branches | **Only `main` may reach production** |
| **Business hours** | Only deploys inside a time window | Not on Friday at 6pm |
| **Exclusive lock** | One deployment at a time | Two merges a minute apart can't collide |
| **Query Azure Monitor alerts** | Stops if an alert is firing | Don't deploy onto a site that's already on fire. That's Day 19 joining in |
| **Invoke REST API / Azure Function** | Asks another system | Is there an approved change ticket? |
| **Required template** | The pipeline must be based on an approved template | Company standards. More tomorrow |

#### Hands-On: Two More Guards ✅

1. On `expenses-prod`, add **Branch control**. **Allowed branches:** `refs/heads/main`. Tick **Verify branch protection**. **✅**

    It needs the **full** name. Plain `main` won't match.

    "But we already have a condition in the YAML for that." We do, and somebody could delete that line in a branch and run the pipeline from there. **The condition is convenience. The check is security.**

2. Add **Exclusive lock**. By default, if several runs are queued, only the **latest** one goes ahead, which is normally what you want. **✅**
3. Look at **Business hours**, and read its options. Don't add it, or your own demo won't work this evening. **✅**

!!! tip "In an emergency"
    An administrator of the environment can **bypass** a check during an incident. The run shows who did it. As with branch policies: a very short list of people, and always visible.

---

### Part 8 — One Complete Release

Now let's do the whole journey in one go: an idea on Monday, in production the same day. Finance has decided the meals limit should go from 75 to 80.

#### Hands-On: Idea to Production ✅

1. **Plan.** Create a user story: `As an employee, I want the meals limit raised to 80`. Add it to the sprint, and create a branch from it: `feature/meals-limit-80`. **✅**
2. **Code.** Fetch and switch to it. In `src/rules.js`, change `meals: 75` to `meals: 80`. Commit with the story number, and push. **✅**
3. **Review.** Open the pull request. The build runs by itself. Priya approves. Complete it. **Hands off the keyboard now.** **✅**
4. **Build and Dev.** It builds, tests, deploys to development, and checks it. **✅**
5. **It stops.** Open the run: *Deploy to production — waiting for approval*. **✅**
6. **Try approving it yourself.** You can't. You're not on the list. **✅**
7. **Check dev like a real approver.** On the development site, open `/api/check?category=meals&amount=78`. It says **approved**. On production, the same address says **over the limit of 75**. **Two environments, two versions, and you can see the difference.** **✅**
8. **Approve.** In Priya's window: **Pipelines** → the run → **Review**. She reads your instructions, adds a comment, and selects **Approve**. **✅**
9. A few minutes later, try the production address again. **Approved.** **✅**

!!! tip "Defer approval"
    In the approval window there's an option called **Defer approval**. Priya can say yes now, and have it take effect at 9pm when things are quiet. Nobody has to stay up late.

---

### Part 9 — Break It

Everything so far has gone well. That isn't the skill.

I want to show you a bug that **passes every test**. It's a real one that catches people out all the time. App Service tells your app which port to use, through a setting called `PORT`. Our code respects that. Let's "simplify" it.

#### Hands-On: A Version That Can't Work ✅

1. Create a branch, `feature/simplify-port`. In `server.js`, change this line: **✅**

    ```javascript
    const port = 3000;
    ```

    It looks harmless. It works perfectly on your laptop.

2. Commit with `#14`, push, and open a pull request. **The build passes. All the tests are green.** Priya looks at one simple line, and approves. Complete it. **✅**
3. Watch the run. **Build: green.** Then *Deploy to development* starts. **✅**
4. The app comes up listening on port 3000. App Service is knocking on a different port, and nobody's answering. **The stage goes red.** You'll see it either in the smoke test or in the deployment step itself, if App Service reports the failed start first. **✅**
5. Look at production. **Not failed. Skipped.** It was never touched, and Priya was never even asked. **✅**
6. **Open the production website. It's fine.** Your users have no idea anything happened. **✅**

    **This is what a development environment is for.** Not because it's nice to have one, but because some bugs only exist when the code is really running in the real place. No unit test would have found this one.

---

### Part 10 — Going Back

Development is broken. If this were production, it would be 2am and your phone would be ringing. You have three ways to go back.

#### Way 1: Run the Last Good Deployment Again

**The fastest.** The old artifact is still there. Send it out again.

#### Hands-On ✅

1. **Pipelines → expenses-web**. Find the **last fully green** run, the one with the meals change. **✅**
2. Open it, and on the **Deploy to development** stage, choose **Rerun stage** from the stage's menu. **✅**
3. Wait for the smoke test. **Development is healthy again**, and the version on the page has gone **backwards**. **✅**

    Nothing was rebuilt. **The exact file that worked before is working again.** That's what "build once" buys you.

#### Way 2: Revert the Change

Way 1 fixes the *website*. But the bad code is still in `main`, and **the next merge will bring it straight back.** So you also need this:

1. **Repos → Pull requests → Completed** → open the port change → **… → Revert**. **✅**
2. It creates a branch that undoes it. Open the pull request, let the build pass, have Priya approve, and complete. **✅**
3. Development deploys and passes. Approve production, or reject it if you'd rather. Either way, `main` is healthy again. **✅**

#### Way 3: Swap Slots

Instant, and it needs a paid plan. That's the next part.

#### Which One?

| Situation | Do this |
|---|---|
| Production is down, right now | **Way 1 or Way 3 immediately.** Then Way 2 |
| It's only broken in development | **Way 2** |
| The new version **changed the database** | **Stop and think.** Old code may not understand the new data |

!!! danger "Databases don't roll back"
    You can put old code back in seconds. You can't un-delete a column. If a release removes a database column and you go back to the old code, the old code looks for something that isn't there any more.

    The professional answer is to **only make changes that both versions can live with**. Add the new column first. Release the code that uses it. Remove the old one weeks later, when you're certain. This is called **expand and contract**, and saying it in an interview makes a very good impression.

!!! tip "Abandon a bad run"
    So that nobody deploys that broken version again by accident, open the failed run and choose **Abandon** from its menu. It becomes read-only, and its stages can't be rerun. It can't be undone, and that's the point.

---

### Part 11 — Deployment Slots 💳

> **Instructor demo.** Slots need a **Standard S1** plan, about $0.10 an hour on Linux. Watch this one. You already know the idea from Day 6. What's new is that the pipeline does it.

#### The Idea

A **slot** is a second copy of your web app, with its own address, running on the same plan. You deploy to the `staging` slot, check it there, and then **swap**. Azure warms up the new version before it moves any traffic, so nobody waits and nobody sees an error.

**And the old version is now sitting in the staging slot.** Something wrong? Swap again. That's your instant way back.

#### Hands-On: Swap From the Pipeline 💳

1. On the production app: **Scale up (App Service plan)** → **Standard S1**. **💳**
2. **Deployment slots → + Add slot**. Name `staging`, and clone the settings from production. **💳**
3. The deployment steps in the production stage become: **💳**

    ```yaml
    - task: AzureWebApp@1
      name: deployApp
      displayName: Deploy to the staging slot
      inputs:
        azureSubscription: sc-lwm-azure
        appType: webAppLinux
        appName: $(prodAppName)
        deployToSlotOrASE: true
        resourceGroupName: rg-lwm-devops
        slotName: staging
        package: $(Pipeline.Workspace)/drop/app.zip
        startUpCommand: node server.js

    # the smoke test goes here, and now it checks staging BEFORE users see it

    - task: AzureAppServiceManage@0
      displayName: Swap staging into production
      inputs:
        azureSubscription: sc-lwm-azure
        Action: Swap Slots
        WebAppName: $(prodAppName)
        ResourceGroupName: rg-lwm-devops
        SourceSlot: staging
    ```

4. Look at the **order**. Deploy, **test**, then swap. Before, we tested production after our users already had it. **💳**
5. Swap back in the portal: **Deployment slots → Swap**. The version goes back within seconds. **💳**
6. In **Deployment slots** there's also a **Traffic %** column. Put `10` beside staging, and one visitor in ten gets the new version. **That's a canary release.** Set it back to 0. **💳**
7. **Delete the slot, and scale the plan back to Free F1.** **💳**

!!! warning "Settings that shouldn't move"
    When you swap, app settings swap too, unless you tick **Deployment slot setting** on them. A staging database connection string that travels into production is a very bad day. Mark anything that belongs to the *place* rather than the *version*.

---

### Part 12 — Deploying to Virtual Machines

Not everything runs on App Service. The app tier in your capstone ran on two virtual machines. How would a pipeline update those?

**Add the machines to an environment.** When you create an environment and choose **Virtual machines** as the resource, Azure DevOps gives you a script to run on each one. It installs an agent, and the VM appears in the environment.

Then you can use a **rolling** strategy:

```yaml
jobs:
  - deployment: DeployToVMs
    environment:
      name: expenses-vms
      resourceType: VirtualMachine
    strategy:
      rolling:
        maxParallel: 50%          # half the machines at a time
        deploy:
          steps:
            - script: |
                sudo unzip -o "$(Pipeline.Workspace)/drop/app.zip" -d /opt/expenses
                sudo systemctl restart expenses
        postRouteTraffic:
          steps:
            - script: curl -fsS http://localhost:3000/health
        on:
          failure:
            steps:
              - script: echo "Restore the previous version here"
```

Read it alongside your capstone. Two VMs behind a load balancer, `maxParallel: 50%`. One is updated while the other one serves everybody. The **health probe** you built takes the restarting machine out of service for you. That's how these pieces fit together in real companies.

Notice there's no `pool:`. **The steps run on the virtual machine itself.**

Those extra blocks are **lifecycle hooks**: `preDeploy`, `deploy`, `routeTraffic`, `postRouteTraffic`, and `on: failure / success`. You can use them with `runOnce` too.

!!! note "What about deployment groups?"
    Many tutorials teach **deployment groups** for this. They're the **classic** version of the same idea, and they only work with classic release pipelines. In YAML, use an **environment with virtual machine resources**. If you're asked about both, that's the distinction to give.

---

### Part 13 — Seeing What's Deployed, and Classic Releases

#### Hands-On: Three Useful Views ✅

1. **Pipelines → Environments.** The latest deployment in each place, at a glance. **✅**
2. **Your pipeline → Stages view.** It shows which run is live in each stage. **"What version is in production?" is one click.** **✅**
3. Open a run that's waiting, or has failed, and look at the options on a later stage. You may see **Run stage**, which starts a stage **out of order**, for an urgent fix. It needs its own permission, *Manage stage run order*. You can also mark a stage `isSkippable: false`, so nobody can jump past it. **✅**

#### Recognising a Classic Release

At work you'll meet **Pipelines → Releases**: a screen with boxes for *Artifacts* on the left and *Stages* on the right, joined by lines. That's a **classic release pipeline**.

| Classic release | YAML equivalent |
|---|---|
| Release pipeline | Stages in `azure-pipelines.yml` |
| Pre-deployment approval | Approval on an **environment** |
| Deployment gates | **Checks** on an environment |
| Deployment group | Environment with VM resources |
| Task group | **Template** (tomorrow) |
| Artifact source | `resources: pipelines:` or `publish` / `download` |

They still work and they're still supported. Microsoft puts its new features and its security improvements into YAML, so build new things there. **Knowing this translation table is really valuable, because migrating classic releases to YAML is a common job for a new DevOps engineer.**

#### Which Metrics Did You Just Improve?

Think back to the DORA metrics from Day 21. **Deployment frequency**: any time you merge. **Lead time**: minutes. **Change failure rate**: lower, because development catches things first. **Recovery time**: one click on *Rerun stage*. All four, in two days.

---

### Part 14 — Interview and Exam Quick Reference

| If you're asked… | The answer is… |
|---|---|
| "Continuous delivery or deployment?" | Delivery: **ready** for production, a person decides. Deployment: goes **automatically** |
| "What is an environment?" | A named deployment target with **history** and **approvals and checks** |
| "Job or deployment job?" | A deployment job records **history**, supports **strategies**, downloads **artifacts**, and **doesn't check out source** |
| "My deployment job can't find a file from the repo" | It doesn't download the source. Add **`checkout: self`**, or put the file in the artifact |
| "Require approval before production" | An **approval on the environment** |
| "Why not put approvals in the YAML?" | Whoever can edit the YAML could **remove** them |
| "Only `main` may deploy to production" | **Branch control** check, using **`refs/heads/main`** |
| "Two deployments mustn't run at once" | **Exclusive lock** |
| "Don't deploy while an alert is firing" | **Query Azure Monitor alerts** check |
| "Does a waiting approval use a parallel job?" | **No** |
| "The deployment was green but the site is down" | Green means the files were copied. Add a **smoke test** |
| "A pull request deployed itself" | Missing condition. Use **`and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))`** |
| "Fastest rollback?" | **Swap slots**, or **rerun the last good stage**. Then **revert** the code |
| "Why not just rebuild the old version?" | It might come out differently. **Build once, deploy many** |
| "How do you roll back a database?" | You mostly **don't**. Use **expand and contract** |
| "Rolling, blue-green, canary?" | A few servers at a time; two full copies and a switch; a small share of users first |
| "Blue-green on App Service?" | **Deployment slots.** Needs **Standard** or higher |
| "Which plan has slots?" | **Standard, Premium, Isolated.** Not Free or Basic |
| "Deploy to VMs from YAML" | **Environment with VM resources** and the **rolling** strategy |
| "Deployment groups?" | The **classic** version of that |
| "Different settings in dev and production?" | Same artifact, with settings on **each app**. Never separate builds |

---

## Cleanup

1. **💳 If you did the slots demo:** delete the `staging` slot and scale `plan-lwm-expenses` back to **Free F1**. **Check it twice.** That's the one thing today that costs money by the hour. **✅**
2. **Keep both web apps, both environments and `rg-lwm-devops`.** They're free, and tomorrow we improve this same pipeline. **✅**
3. If you use a self-hosted agent, **stop the VM**. **✅**

---

## Summary

This morning there was a zip file nobody could use. Now there's a road from an idea to production, and changes can travel along it safely.

**One file went everywhere.** Built once, tested once, and deployed unchanged to development and then to production. The version number on the page proves it.

**We didn't trust a green tick.** The smoke test asks the running website whether it's healthy, and whether it's the version we just sent. That's the difference between "deployed" and "working".

**We put a person where judgement is needed**, and we put that rule in a place where the pipeline can't remove it. That's the key idea of the day: **the people who write the pipeline aren't the people who guard production.**

**Then we broke it.** One innocent line passed every test and a human review, and it couldn't possibly work. Development caught it. Production didn't notice.

**And we went back.** Rerun the last good stage, and the site's healthy in minutes. Revert the pull request, and the code is healthy too. You need both. And you know the one thing that doesn't go back: data.

### What's Next

**Day 25 — Azure Artifacts, templates and caching.** There are two things in our project that should be bothering you.

First, our YAML has the same thirty lines written twice, once for development and once for production. What happens when we have ten applications?

Second, imagine the mobile team wants our expense rules too. The easy thing is to copy `rules.js` into their project. Then finance changes a limit, somebody updates one copy, and two of the company's apps now disagree about its own policy. Tomorrow we fix both. We turn the rules into a proper package with a version number, publish it to a private feed, and reduce that long pipeline to less than fifty lines. And then we finish the phase.

---

## Key Takeaways

**Concepts**

- **Delivery means ready. Deployment means done.** The difference is whether a person presses the button.
- **Build once, deploy many times.** Never rebuild for production.
- **Configuration belongs to the environment, not the build.** Use app settings.

**Pipelines**

- **Use `deployment:` jobs for deployments.** They record history, and they download artifacts for you, but not source code.
- **Protect deployment stages with a branch condition and `succeeded()`**, or a pull request could deploy itself.
- **`azureSubscription` means the service connection's name.**
- **Create environments by hand.** A typing mistake can otherwise create one with no protection.
- **Always smoke test.** A green deployment only proves the files were copied. Check the version as well as the status.

**Approvals and checks**

- **Approvals live on the environment, not in the YAML**, so a pipeline author can't remove them.
- **Don't let people approve their own runs.**
- **Branch control needs the full name: `refs/heads/main`.**
- **A waiting approval doesn't use a parallel job.**

**Recovery**

- **Rerun the last good stage** to fix the site. **Revert the pull request** to fix the code. Do both.
- **Databases don't roll back.** Make changes that the old and new versions can both live with.
- **Development environments catch what unit tests can't.**
- **Practise rolling back before you need to.**

**Strategies**

- **Rolling** replaces a few servers at a time, **blue-green** switches between two copies, **canary** starts with a few users.
- **Slots give App Service blue-green and canary**, on Standard or higher. Mark environment settings as **slot settings**.
- **For VMs in YAML, use environments with VM resources.** Deployment groups are the classic version.
