# Day 21 — Azure DevOps Introduction: Organizations, Projects & Boards

**Phase 6 — Azure DevOps**

> Yesterday you built a complete three-tier application, and every single piece of it was built by hand. So here's an uncomfortable question. If I deleted it right now, could you rebuild it exactly? Could you tell me who changed that network rule, when, and why? Could a colleague pick up your work tomorrow morning without phoning you? The honest answer is no, because all of that lives in your head. Today that starts to change. Over the next five videos we take one application and move it from "I clicked some things and it works" to "a change is planned, reviewed, tested and deployed, and there's a record of every step." And today, before we write a line of code, we set up the place where all of that happens, including **one setting that will block you completely in two days' time if you skip it.**

---

## What You'll Learn

**Part One — The Platform**

- What DevOps actually means, without the buzzwords, and the problem it exists to solve
- The five services inside Azure DevOps, and which day of this phase covers each one
- **Organizations and projects**: how to structure them, and why creating one now needs an Azure subscription
- **The free pipeline grant**: how to check you have it today, and three things to do if you don't
- Choosing a process: Basic, Agile, Scrum or CMMI
- Adding a teammate: access levels against permissions, which are two different things

**Part Two — Azure Boards**

- Agile in plain English: epics, features, user stories, tasks, bugs, sprints
- Building a real backlog for the expenses app
- Planning a sprint, with dates, estimates and capacity
- Kanban boards, WIP limits, and the taskboard
- **Test Plans**: manual against automated testing, and the part of it that's free
- Queries, dashboards and the wiki
- Securing the organization, and an interview keyword table

---

## Before We Begin

**What today costs: nothing.** Every step today is ✅ Free Tier. But let me show you the whole price list now, because it covers the next five videos.

| | Free allowance | After that |
|---|---|---|
| **Users with Basic access** | First **5 users** | **$6** per user per month |
| **Stakeholder users** | **Unlimited** | Always free |
| **Azure Repos** | Unlimited private Git repositories | Included with Basic |
| **Microsoft-hosted pipelines** | **1 job at a time, 1,800 minutes a month, 60 minutes per job** — once enabled | **$40** per parallel job per month |
| **Self-hosted pipelines** | **1 job at a time, unlimited minutes** | **$15** per parallel job per month |
| **Azure Artifacts** | **2 GB** per organization | From **$2** per GB per month |
| **Azure Test Plans** | Simple tests on board cards are included with Basic. 30-day trial of the full product | **$52** per user per month 💳 |

For one person learning, or a team of up to five, the entire platform is free. We will not go past any of these limits in this phase.

!!! danger "The step you must not skip today"
    The free Microsoft-hosted pipeline allowance is **not switched on automatically**. Microsoft's documentation says it directly: you must enable it, by linking your organization to an Azure subscription.

    If you skip that, everything works perfectly today and tomorrow. Then on Day 23 your first pipeline fails before it runs a single step, with this message:

    ```text
    No hosted parallelism has been purchased or granted
    ```

    We check it in **Part 4**. Do it today, because if something is wrong you want two days to fix it, not two minutes.

**Set this up first:**

- The account and Azure subscription you've used through this course.
- **`Priya Sharma`** from Day 17. She becomes your reviewer and approver for this whole phase. If you deleted her, recreate her: **Microsoft Entra ID → Users → + New user → Create new user**. Two minutes.
- A **private/incognito browser window**, for signing in as Priya.

!!! note "A quick word about day numbers"
    In a few earlier videos I said things like "we'll do this with pipelines on Day 22." The capstone took the Day 20 slot, so this phase moved along by one: DevOps is **Days 21 to 25**, and the pipelines videos are **Days 23 and 24**. Every promise I made still gets kept, just one day later than I said.

---

## PART ONE — THE PLATFORM

### Part 1 — What DevOps Actually Means

#### The Problem

Picture a software team twenty years ago. **Developers** write code. **Operations** people keep servers running. They sit on different floors and they're rewarded for opposite things. Developers are paid to change things. Operations are paid to keep things stable, and the easiest way to keep something stable is to stop anyone changing it.

So releases become rare, and because they're rare they become huge. Three months of work goes live on one Saturday night. When something breaks, nobody knows which of the four hundred changes caused it. Everyone gets frightened of releasing, so they do it even less often, which makes the next one bigger and more frightening.

**DevOps is the way out of that spiral.** Here's the definition I'd like you to remember:

> **DevOps is a way of working where the people who build software and the people who run it share responsibility for the whole journey, using automation to make each change small, safe and frequent.**

Notice what that isn't. It isn't a tool. It isn't a job title, even though companies advertise it as one. It's a way of working, and tools like Azure DevOps make that way of working practical.

#### The Loop

You'll see DevOps drawn as a loop, because it never ends:

```text
      PLAN ──► CODE ──► BUILD ──► TEST ──► RELEASE ──► OPERATE ──► MONITOR
        ▲                                                             │
        └──────────────── what we learned goes back in ◄──────────────┘
```

You've already done part of this. **Operate** and **Monitor** were Days 19 and 20. What you've never had is everything on the left-hand side, and that's exactly what this phase gives you.

#### How Do You Know It's Working?

There are four measurements the whole industry uses, called the **DORA metrics**. They come up in interviews constantly:

| Metric | The plain question | Better means |
|---|---|---|
| **Deployment frequency** | How often do we release? | More often |
| **Lead time for changes** | How long from writing code to it being live? | Shorter |
| **Change failure rate** | What share of releases cause a problem? | Lower |
| **Failed deployment recovery time** | When we break it, how fast do we fix it? | Faster |

The first two are about **speed** and the last two are about **stability**. The surprising finding from years of research is that good teams are better at **both**. Small, frequent changes are safer, because when something breaks you only have one place to look.

---

### Part 2 — The Five Services

**Azure DevOps is one website containing five tools, and each one covers part of that loop.**

| Service | What it does | Think of it as | We cover it |
|---|---|---|---|
| **Azure Boards** | Plan and track work | The team's shared to-do list | **Today** |
| **Azure Repos** | Store code and review changes | The library, with a full history of every book | **Day 22** |
| **Azure Pipelines** | Build, test and deploy automatically | The factory line | **Days 23 and 24** |
| **Azure Artifacts** | Store and share your own packages | The parts warehouse | **Day 25** |
| **Azure Test Plans** | Organise manual testing | The inspection checklist | **Today**, Part 11. The full product is 💳 |

You don't have to use all five. Plenty of teams keep their code somewhere else and use only Boards and Pipelines. Each service can be switched off per project.

What makes the platform worth learning as a whole is that **they're connected**. By Day 24 you'll be able to click on a running production deployment and follow it backwards: this deployment contains this code change, which was approved by this person, and it exists because of this request on the board. That's called **traceability**, and for banks, hospitals and governments it's a legal requirement.

!!! note "What about GitHub?"
    Microsoft owns both GitHub and Azure DevOps, so you'll be asked which to choose. The fair answer: GitHub is the home of open-source software, and Microsoft puts most of its newest AI features there first. Azure DevOps is strong where a company wants planning, code, pipelines and approvals together under one set of permissions. Azure DevOps is fully supported and gets updates every few weeks, and a huge number of enterprises run on it. The ideas you learn this week carry over to either one.

!!! note "Azure DevOps Services or Azure DevOps Server?"
    You'll see both names. **Azure DevOps Services** is the cloud version at `dev.azure.com`, and it's what we use. **Azure DevOps Server** is a version companies install on their own machines. If a screen in a tutorial doesn't match yours, check which one they're using.

---

### Part 3 — Organizations and Projects

#### The Structure

```text
Organization    dev.azure.com/lwm-yourname        ← billing, users, security rules
   │
   ├── Project    LWM-Expenses                    ← one product or one team's work
   │      ├── Boards
   │      ├── Repos        (as many repositories as you like)
   │      ├── Pipelines
   │      └── Artifacts
   │
   └── Project    Another-Product
```

- An **organization** is the top-level container. Most companies have exactly one. Users, billing and security policies live here.
- A **project** is a workspace inside it, with its own boards, code and pipelines.

The common beginner mistake is making a new project for every small application. Projects are walls: work items and permissions don't flow easily between them. **One project per product or per team, with many repositories inside it, is the usual advice.** Start with fewer projects than you think you need.

#### An Azure DevOps Organization Is Not an Azure Resource

This catches everybody out. You won't find your organization in the Azure portal beside your virtual machines. It lives at a different address, **`dev.azure.com`**, and it has **its own permissions**.

So being **Owner** of an Azure subscription gives you nothing inside Azure DevOps, and being an administrator in Azure DevOps gives you nothing in Azure. They share one thing: **identity**. The same Microsoft Entra ID that signs you in to the portal can sign you in here. And on Day 23 we'll build a proper, secure bridge between the two.

#### Hands-On: Create Your Organization ✅

1. Go to **`https://dev.azure.com`** and sign in with the same account you use for the Azure portal. **✅**

2. If it's your first visit you may be asked to confirm your name and country. Then choose **New organization**. **✅**

3. Fill in the form: **✅**

    | Field | What to enter | Why |
    |---|---|---|
    | **Name** | `lwm-<yourname>` | It becomes part of every web address: `dev.azure.com/lwm-<yourname>`. Letters, numbers and hyphens, and it has to be unique worldwide. |
    | **Hosting geography** | The one nearest you | This is where your code and data are stored. |
    | **Azure subscription** | Your course subscription | **Required for new organizations now.** This is also the link that unlocks free pipelines. |

4. Select **Continue**. You're now the **organization owner**. **✅**

!!! warning "Why older tutorials don't match this screen"
    Until recently you could create an organization with nothing but an email address. **Now you need an active Azure subscription.** That doesn't mean you're charged. The subscription is only billed if you go past the free limits in the table at the start.

    If your subscription isn't in the list, your sign-in is probably pointing at the wrong directory. Open the **Azure portal → Settings (gear icon) → Directories**, switch to the directory that holds your subscription, sign in again, then come back and retry. You also need **Owner** or **Contributor** on that subscription.

#### Hands-On: Check the Directory Connection ✅

Priya lives in your Microsoft Entra ID directory, so your organization has to be connected to that same directory before you can add her.

1. In the bottom-left corner select **Organization settings**. Remember this button: it's the control room for everything at organization level. **✅**
2. Under **General**, select **Microsoft Entra ID**. **✅**
3. If you see your directory name and ID, you're connected. **You're done.** **✅**
4. If you see a **Connect directory** button instead, select it, choose your directory, select **Connect**, then sign out and back in when asked. **✅**

!!! tip "Do this on day one or not at all"
    Connecting an empty organization to a directory takes thirty seconds. Connecting one with eighty users in it means matching up every account. If you're ever asked to set up Azure DevOps for a company, make this your first step.

---

### Part 4 — The Free Pipeline Grant: Check It Today

This is the shortest part of the video and the most important one.

#### What a Parallel Job Is

When a pipeline runs, it needs a computer to run on. A **parallel job** is permission to use one computer at a time. Think of a lane in a swimming pool: with one lane, one swimmer goes at a time and the rest wait at the edge. You can have a hundred pipelines and it's no problem. One lane just means they take turns.

There are two kinds:

- **Microsoft-hosted** — Microsoft lends you a fresh, clean machine for each run. Free allowance: one lane, 1,800 minutes a month.
- **Self-hosted** — you supply the machine. Free allowance: one lane, no time limit, and **it's granted automatically**.

#### Hands-On: Confirm Billing and Parallel Jobs ✅

1. **Organization settings → General → Billing.** You should see your Azure subscription. If you see **Set up billing** instead, select it, choose your subscription, and **Save**. **✅**

2. **Organization settings → Pipelines → Parallel jobs.** **✅**

3. Find the **Microsoft-hosted** row under private projects. **You're looking for a free allowance: one parallel job and 1,800 minutes.** **✅**

    If you see it, take a screenshot and relax. You're ready for Day 23. If you've only just linked billing, give it half an hour and refresh.

#### If It Shows Zero

Some of you will see **0**. Don't panic. You have two days, and there are three ways forward:

| Option | What you do | Cost | Notes |
|---|---|---|---|
| **1. Check the subscription type** | If you're on the Azure **Free Trial**, upgrade it to **pay-as-you-go** in the Azure portal, then set up billing again | You only pay for what you use beyond free limits | See the note below |
| **2. Contact support** | Raise a billing request, which is free. There has also been a request form at `aka.ms/azpipelines-parallelism-request` | Free | Can take several business days, so start now |
| **3. Use your own machine** | Run a **self-hosted agent**. The free lane is already yours | Free on your own computer | We build one in Day 23, Part 12 |

!!! warning "Microsoft's own pages disagree about the Free Trial"
    I want to be straight with you, because this could waste your evening. Microsoft's **billing FAQ** lists trial and student subscriptions among the types you can create an organization with. Microsoft's **billing setup page** has a note saying Azure DevOps **doesn't support** the Azure Free Trial.

    So don't trust either page, and don't trust me. **Trust the number on your own Parallel jobs screen.** If it says 1, you're fine. If it says 0 and you're on a trial, the subscription type is the first thing to suspect.

!!! danger "Ignore any tutorial that says 'make your project public'"
    For years the popular trick was to make a project public and get unlimited free minutes. **That's finished.** You can't create public projects in Azure DevOps any more, and the ones that exist become private in 2027. You'll still find that advice all over the internet. It no longer works.

---

### Part 5 — Your First Project

#### Choosing a Process

When you create a project, you choose a **process**. That decides what your work items are called and what stages they move through. There are four:

| Process | Work items | States | Choose it when |
|---|---|---|---|
| **Basic** | Epic → Issue → Task | To Do, Doing, Done | You want the simplest thing that works |
| **Agile** | Epic → Feature → User Story → Task, plus Bug | New, Active, Resolved, Closed | Your team writes user stories. Very common |
| **Scrum** | Epic → Feature → Product Backlog Item → Task, plus Bug | New, Approved, Committed, Done | You follow Scrum by the book |
| **CMMI** | Epic → Feature → Requirement → Task, plus Bug, Risk, Review | Proposed, Active, Resolved, Closed | You need formal audit records |

We'll use **Agile**, because its vocabulary is what you'll hear in most workplaces and interviews.

!!! tip "Choose with a little care"
    You can customise a process later, but switching a busy project from one process to another is manual work, because the work item types don't match up. Agree it with the team before you start.

#### Hands-On: Create the Project ✅

1. Select the **Azure DevOps** logo at the top left to get back to your organization's home page. Select **+ New project**. **✅**
2. **Project name:** `LWM-Expenses`. **✅**
3. **Description:** `The expenses app from the capstone, now built properly`. **✅**
4. **Visibility:** Private. If you don't see a choice at all, that's because private is now the only choice. **✅**
5. Expand **Advanced**. Set **Version control** to **Git** and **Work item process** to **Agile**. Look carefully at that second one, because the form may have **Basic** preselected. **✅**
6. Select **Create**. **✅**

#### Hands-On: The Two-Minute Tour ✅

1. Look down the left-hand menu: **Overview, Boards, Repos, Pipelines, Test Plans, Artifacts**. Those are the five services plus a home page. **✅**
2. At the bottom left is **Project settings**. **✅**

    Stop here for a second, because this confuses people for months. There are **two** settings areas:

    - **Organization settings** applies to every project: users, billing, parallel jobs, security policies.
    - **Project settings** applies to this project only: teams, repositories, service connections.

    When you can't find a setting, you're usually in the wrong one of these two.

3. In **Project settings → Overview**, scroll to **Azure DevOps services**. Every service has an on/off switch, so a team can hide the ones it doesn't use. **Leave them all on.** We'll use a small, free piece of Test Plans in Part 11. **✅**

---

### Part 6 — Adding People: Access Levels and Permissions

#### Two Different Questions

This is the most commonly misunderstood thing in Azure DevOps, so here it is in one line each:

- **Access level** answers: *which features does this person's licence include?* It's about **money**.
- **Permissions** answer: *what are they allowed to do here?* It's about **security**.

You need **both**. Someone can be a project administrator and still not be able to open the code, because their licence doesn't include it.

| Access level | Cost | What it includes |
|---|---|---|
| **Stakeholder** | Free, unlimited | Boards, with limits. **No access to code** in private projects |
| **Basic** | First 5 free, then $6 a month | Boards, Repos, Pipelines, Artifacts, and simple tests on board cards. Everything we do in this phase |
| **Basic + Test Plans** | $52 a month 💳 | Basic, plus the full Test Plans service |
| **Visual Studio subscriber** | Included with that subscription | Detected automatically at sign-in |

**Stakeholder** is a genuinely useful one. Your manager, your customer, the person in finance who wants to see progress: they can all be added free of charge.

!!! warning "The classic support ticket"
    *"I've been added to the project but I can't see Repos."* Nine times out of ten that person is on **Stakeholder** access. No amount of extra permission fixes it. Change the **access level** to Basic.

#### Permission Groups

Permissions come through **groups**, the same principle you learned on Day 17: never grant to individuals if you can grant to a group.

| Group | Can do |
|---|---|
| **Readers** | Look at everything, change nothing |
| **Contributors** | The normal role for a team member: create work items, push code, run pipelines |
| **Build Administrators** | Manage pipelines and their settings |
| **Project Administrators** | Everything in this project |
| **Project Collection Administrators** | Everything in the whole organization. That's you, as owner |

"Project Collection" is an old name for organization. When you see it, read "organization".

#### Hands-On: Bring Priya In ✅

1. **Organization settings → General → Users → Add users**. **✅**
2. Fill it in: **✅**

    | Field | Value |
    |---|---|
    | **Users** | Priya's full sign-in name, such as `priya.sharma@yourtenant.onmicrosoft.com` |
    | **Access level** | **Basic** |
    | **Add to projects** | `LWM-Expenses` |
    | **Azure DevOps Groups** | **Project Contributors** |
    | **Send email invites** | Untick it. She's a test account with no mailbox |

3. Select **Add**. **✅**
4. In your private window, go to `https://dev.azure.com/lwm-<yourname>` and sign in as Priya. If she's asked to set up multi-factor authentication, that's the security defaults from Day 17 doing their job. **✅**
5. As Priya, open `LWM-Expenses`, then look for **Project settings**. She can open some pages, but she can't change them. **She's a Contributor, not an administrator.** **✅**

Keep that window open. From tomorrow, Priya is the person who has to approve your work before it goes anywhere.

---

## PART TWO — AZURE BOARDS

> **Halfway point.** You have an organization, a working project, a free pipeline allowance you've checked with your own eyes, and a teammate. Everything so far was setup. From here we use the thing: we're going to plan real work for a real application, and that plan is what we build over the next four days.

---

### Part 7 — Agile in Plain English

Boards is full of words that sound like jargon. Let's define them once, properly.

#### The Idea

**Agile** means: don't plan the entire year in January and discover in December that you built the wrong thing. Build a small piece, show it to someone, learn from it, and choose the next piece.

#### The Hierarchy

Work is broken down from big and vague to small and exact:

| Item | What it is | Rough size | Our example |
|---|---|---|---|
| **Epic** | A big goal | Months | *Modernise how staff claim expenses* |
| **Feature** | Something useful you could announce | Weeks | *Automatic policy checks* |
| **User Story** | One thing one kind of person wants to do | Days | *As an employee, I want my claim checked instantly* |
| **Task** | One piece of work by one person | Hours | *Write the function that checks the limit* |
| **Bug** | Something that's broken | Varies | *Negative amounts are being approved* |

A **user story** has a standard shape, and it's worth learning because it forces you to think:

> **As a** *[type of person]*, **I want** *[something]*, **so that** *[reason]*.

The last part matters the most. "Add an export button" is an instruction. "As a finance manager, I want to export claims so that I can load them into the payroll system" tells the developer *why*, and they might come back with a better idea than a button.

Every story also needs **acceptance criteria**: a short list that says how we'll know it's finished. Without it, "done" is an argument waiting to happen.

#### Sprints, Backlogs and Points

- **Backlog** — the ordered list of everything we might do. The top is most important.
- **Sprint** — a fixed period, usually two weeks, in which the team finishes a small set of stories from the top. Azure DevOps also calls it an **iteration**.
- **Story points** — a rough measure of how big a story is compared with other stories. Points measure effort and uncertainty, **not hours**.
- **Velocity** — how many points the team usually finishes in a sprint. You use it to predict what fits in the next one.
- **Kanban** — a different style with no sprints. Work flows across a board continuously, and you limit how much is in progress at once.

Many real teams mix the two, and Azure Boards supports both from the same set of work items.

---

### Part 8 — Building the Backlog

#### What We're Building

Here's our mission for the phase. The capstone's expenses app gets a small companion web service that answers one question: **does this claim follow company policy?** It's deliberately simple, a few dozen lines of code, because this week is about the delivery process and not about programming.

#### Hands-On: Create the Hierarchy ✅

1. **Boards → Backlogs**. At the top right is a selector for the backlog level. Choose **Epics**. **✅**

    If Epics isn't in the list, select the **gear icon** (team configuration) → **Backlogs**, tick **Epics**, and save.

2. Select **+ New Work Item**, type `Modernise how staff claim expenses`, and select **Add to top**. **✅**
3. Hover over the epic and select the **+** beside it to add a child **Feature**: `Automatic policy checks`. Save and close. **✅**
4. Add a second feature to the same epic: `Automated delivery`. **✅**
5. Change the backlog level to **Features**. Use the same **+** to add these **User Stories**: **✅**

    | Under the feature | User story title | We do it on |
    |---|---|---|
    | Automatic policy checks | `As an employee, I want my claim checked instantly so that I know if it will be paid` | Day 22 |
    | Automatic policy checks | `As an employee, I want to claim training costs so that I can take courses` | Day 22 |
    | Automated delivery | `As a developer, I want every change tested automatically so that bugs are caught early` | Day 23 |
    | Automated delivery | `As a team, we want deployments approved so that nothing reaches production unseen` | Day 24 |
    | Automated delivery | `As a developer, I want shared rules in a package so that two apps never disagree` | Day 25 |

That table is the plan for this whole phase, written the way a real team would write it.

#### Hands-On: Fill In One Story Properly ✅

1. Open **I want to claim training costs**. Have a good look at the form, because you'll spend a lot of time in it. **✅**
2. **Assigned to:** yourself. **✅**
3. **Acceptance Criteria:** **✅**

    ```text
    - "training" is accepted as a category
    - The limit for training is 300
    - A claim of 250 is approved and a claim of 400 is rejected
    - There is an automated test for both cases
    ```

4. **Planning → Story Points:** `2`. **Priority:** `2`. **✅**
5. Under **Related Work → Add link → New item**, create a child **Task**: `Add the training limit and its tests`. **✅**
6. In **Discussion**, type `@` and choose Priya, then write `Can you confirm the 300 limit?`. She'd normally get an email. **This is why teams use Boards instead of chat: the question and the answer stay attached to the work forever.** **✅**
7. Look at the top left of the form. Every work item has a **number**. **Write this one down.** Tomorrow, typing `#` and that number connects your code to this story. **Save and close.** **✅**

!!! tip "Area Path and Iteration Path"
    Two fields on that form confuse everyone. **Area Path** is *which part of the product or which team*. **Iteration Path** is *which sprint*. Where, and when. That's all they are.

---

### Part 9 — Planning a Sprint

#### Hands-On: Set the Dates ✅

1. **Boards → Sprints**. Your project already has some sprints with names like *Iteration 1*, but no dates. **✅**
2. Open the **Backlog** tab and select **Set dates**. **✅**
3. **Name:** `Sprint 1`. **Start:** today. **End:** two weeks from today. **Save and close.** **✅**

#### Hands-On: Fill the Sprint ✅

1. Go to **Boards → Backlogs** and set the level to **Stories**. **✅**
2. Open the **view options** menu at the top right and turn on the **Planning** pane. Your sprints appear on the right. **✅**
3. Drag the first four stories onto **Sprint 1**. Leave the Artifacts story in the backlog. **Deciding what you won't do is what planning actually is.** **✅**
4. Go back to **Sprints → Sprint 1 → Taskboard**. **✅**

#### Hands-On: Capacity ✅

1. In the sprint, open the **Capacity** tab. **✅**
2. Give yourself `4` hours a day, set **Activity** to **Development**, and add a day off. **✅**
3. Open the task you made, set **Remaining Work** to `3`, and save. **✅**
4. Turn on the **Work details** pane. It compares hours of work with hours available, and the bar goes red if you've promised too much. **✅**

!!! note "Story points and hours do different jobs"
    **Points** go on stories and help you decide how much to take on across several sprints. **Remaining Work** goes on tasks, in hours, and drives the **burndown chart**, which shows whether you'll finish this sprint. Plenty of good teams use points and skip hours altogether. Use the parts that help you.

---

### Part 10 — Boards, Columns and WIP Limits

#### Two Boards That Look Alike

| | **Board** (Kanban) | **Taskboard** (Sprint) |
|---|---|---|
| Where | Boards → Boards | Boards → Sprints → Taskboard |
| Shows | Stories, all of them | Tasks for this sprint, grouped by story |
| Who looks at it | The whole team, managers, customers | The team, every morning |

#### WIP Limits, and Why They Work

At the top of a column you'll see something like **1/5**. That's a **WIP limit**: *work in progress*. It says "no more than five things should be in this column."

Why limit it? Because five half-finished features are worth nothing to anybody, and one finished feature is worth something. When a column hits its limit, the right response isn't to start something new. It's to help finish something that's stuck.

Azure Boards doesn't stop you going over the limit. It turns the number **red**. It's a conversation starter, not a lock.

#### Hands-On: Use and Customise the Board ✅

1. **Boards → Boards**. Make sure the level is **Stories**. Drag **I want to claim training costs** from **New** to **Active**. **✅**
2. Open that story. Its **State** is now *Active*. **The board and the work item are the same data shown two ways.** **✅**
3. Select the **gear icon → Columns**. Add a column called `In review` between *Active* and *Resolved*, map it to the state **Active**, and set its WIP limit to `2`. **✅**
4. Tick **Split column into doing and done** on *Active*. Now you can tell "someone's working on it" from "finished here and waiting to be picked up." Those are very different situations. **✅**
5. Under **Definition of done** for the *In review* column, type: `Reviewed by someone else. All tests pass.` Save. **✅**
6. Still in settings, open **Styles**, and add a rule that turns a card red when **Priority = 1**. **✅**

---

### Part 11 — Test Plans: When a Person Should Test

There's a fifth service we haven't opened yet. **Azure Test Plans** organises testing that's done **by a person**.

#### Automated or Manual?

On Day 23 a machine will run our tests on every change. So why would anybody still test by hand?

Because some questions need a person. A machine can prove that a training claim of 400 is rejected. It can't easily tell you that the rejection message is confusing, or that the button is hard to find on a phone.

| | **Automated testing** | **Manual testing** |
|---|---|---|
| **Who does it** | A pipeline | A person following steps, or just exploring |
| **Good at** | Checking the same thing a thousand times | Noticing what nobody thought to check |
| **Cost of repeating it** | Almost nothing | Somebody's time, every single time |
| **Use it for** | Rules, calculations, anything you check on every release | New screens, ease of use, a customer's final approval |

**The simple rule: automate what you repeat, and keep people for judgement.**

#### The Words

| Term | Meaning | In our app |
|---|---|---|
| **Test plan** | All the testing for one sprint or release | *Sprint 1 testing* |
| **Test suite** | A group of related test cases inside a plan | *Training claims* |
| **Test case** | Steps to follow, each with an **expected result** | *Claim 400 for training. Expect: rejected* |
| **Test run** | One time that somebody carried out the tests, with the results | *Priya, Tuesday, passed* |

When a step fails, the tester can create a **bug** from the same screen. It comes with the steps already filled in, and it's linked to the test. No more emails saying "it doesn't work."

There's also **exploratory testing**: no script, just a curious person trying things. The free **Test & Feedback** browser extension captures screenshots and notes while they do it.

#### What's Free and What Isn't

| Access level | What you can do |
|---|---|
| **Stakeholder**, free | Exploratory testing with the Test & Feedback extension |
| **Basic**, first 5 free | Also add and run simple tests **from a card on the board** ✅ |
| **Basic + Test Plans**, $52 a month 💳 | Also create and manage your own test plans, suites and configurations |

The middle row is a nice surprise, because it's the licence you already have. Let's use it.

#### Hands-On: Turn Acceptance Criteria Into Tests ✅

1. **Boards → Boards**, at the **Stories** level. Find the card **I want to claim training costs**. **✅**
2. Open the card's **…** menu and select **Add test**. Type `A training claim of 250 is approved` and press **Enter**. Then type `A training claim of 400 is rejected` and press **Enter**. **✅**

    Look where those came from. They're the **acceptance criteria** you wrote in Part 8. Good criteria turn into tests almost word for word. If you can't turn one into a test, it was too vague.

3. Select the first test to open it. Under **Steps**, add one step: **✅**

    | Action | Expected result |
    |---|---|
    | `Check a training claim of 250` | `The answer says approved: true` |

4. **Save and close**. Do the same for the second one, with 400 and `The answer says approved: false`. **✅**
5. Look at the card. It has a small test icon with a count. **Now the story says what's wanted, and how we'll know it works.** **✅**

We can't run them yet, because the app doesn't exist. **Tomorrow, Priya runs both of them before the code goes in.**

!!! note "Azure DevOps made a test plan for you"
    When you add a test from a card, Azure Boards quietly creates a test plan and a suite to hold it. You didn't need the paid licence for that. You'd need it to create and organise plans yourself.

#### Do You Need the Full Product? 💳

For this course, and for many small teams, no. Where it earns its price is a team with **dedicated testers**, or an industry such as **banking or healthcare**, where you have to prove to an auditor who tested what, when, and what happened.

!!! danger "The free trial can turn into a bill"
    There's a **30-day free trial** of the full product, and it's a fair way to look around. But you give the *Basic + Test Plans* licence to a person, and **when the trial ends, you're charged for everyone who still has it.** You linked billing today, so this applies to you.

    If you try it, set a reminder, and change everybody back to **Basic** in **Organization settings → Users** before day 30.

---

### Part 12 — Queries and Dashboards

#### Hands-On: A Query ✅

A backlog of nine items needs no searching. A backlog of nine hundred does.

1. **Boards → Queries → New query**. **✅**
2. Build this: **✅**

    | And/Or | Field | Operator | Value |
    |---|---|---|---|
    | | **Work Item Type** | = | `User Story` |
    | And | **State** | <> | `Closed` |
    | And | **Assigned To** | = | `@Me` |

3. **Run query**, then **Save query** as `My open stories` in **Shared Queries**, so other people can see it. **✅**

`@Me` is called a **macro**. It means whoever is looking, so one saved query works for the whole team. `@Today` and `@CurrentIteration` are the other two you'll use all the time.

#### Hands-On: A Dashboard ✅

1. **Overview → Dashboards → Create a dashboard**. Name it `Team Overview`. **✅**
2. Add these widgets from the list: **Query Tile** (pointing at your saved query), **Sprint Overview**, and **Burndown**. **✅**
3. Select **Done editing**. **✅**

You'll come back here on Day 23 and add a widget that shows whether the build is healthy.

---

### Part 13 — The Wiki

Every team has knowledge that lives in one person's head: how to set up a laptop, why that decision was made, who to call at 3am. The **wiki** is where it goes instead.

#### Hands-On: One Useful Page ✅

1. **Overview → Wiki → Create project wiki**. **✅**
2. Title: `Team Handbook`. The editor uses **Markdown**, a simple way to format plain text. **✅**

    ````text
    # Team Handbook

    ## How we work
    1. Every change starts as a work item
    2. Nobody pushes straight to main
    3. Somebody else reviews every change

    ## Our delivery flow

    ```mermaid
    graph LR
      Plan --> Code --> Review --> Test --> Deploy
    ```
    ````

3. **Save**. The block marked `mermaid` turns into a real diagram. **✅**

Those three rules aren't there for show. Tomorrow we make Azure DevOps **enforce** rules two and three.

---

### Part 14 — Securing the Organization

Before any code goes in here, spend three minutes on the locks.

#### Personal Access Tokens

A **personal access token**, or **PAT**, is a long password that a program uses to act as you. They're convenient, and they're one of the most commonly leaked credentials in the industry, because people paste them into scripts and forget them.

Three rules:

- **Use a normal sign-in instead whenever you can.** Tomorrow Git will sign in through your browser and you won't need a PAT at all.
- **If you must create one, give it the smallest scope and the shortest life.** Days, not a year.
- **Never create one for "All accessible organizations."** Microsoft is retiring those. The current published date for the old ones to stop working is **27 January 2027**.

#### Hands-On: Three Settings Worth Checking ✅

1. **Organization settings → Security → Policies**. Read down the list. **External guest access** and **SSH authentication** are both decisions a real company makes on purpose. Leave them as they are. **✅**
2. On the same page, look at the policies about **personal access tokens**: restricting global tokens, restricting full-scope tokens, and setting a maximum lifetime. In a company, turn these on. **✅**
3. **Organization settings → Pipelines → Settings**. Find **Disable creation of classic build pipelines** and **Disable creation of classic release pipelines**. On a new organization they're normally **on** already. Leave them on, and on Day 23 I'll explain why that's good. **✅**

---

### Part 15 — Interview and Exam Quick Reference

| If you're asked… | The answer is… |
|---|---|
| "What is DevOps?" | A **way of working** where building and running software are a shared responsibility, using automation to make changes **small, safe and frequent**. Not a tool |
| "Name the five Azure DevOps services" | **Boards, Repos, Pipelines, Test Plans, Artifacts** |
| "What are the DORA metrics?" | **Deployment frequency, lead time for changes, change failure rate, failed deployment recovery time** |
| "Organization or project?" | Organization: **users, billing, policies**. Project: **one product or team's** boards, code and pipelines |
| "One project or many?" | **Fewer.** One project with many repositories, unless teams need real separation |
| "I'm Owner of the subscription but can't get into Azure DevOps" | Correct. **Separate permission systems.** They share identity only |
| "A user can see Boards but not Repos" | They have **Stakeholder** access. Change the **access level** to **Basic** |
| "Access level or permission?" | Access level is the **licence**. Permission is the **security rule**. You need both |
| "What's free?" | **5 Basic users, unlimited Stakeholders, unlimited private repos, 1,800 hosted minutes, 1 self-hosted job, 2 GB of Artifacts** |
| "`No hosted parallelism has been purchased or granted`" | **Link billing** to a valid subscription. Or use a **self-hosted agent** |
| "Can we make the project public for free minutes?" | **No.** Public projects are retired |
| "Which process should we pick?" | **Basic** for simplicity, **Agile** for user stories, **Scrum** for Scrum teams, **CMMI** for formal audit |
| "Epic, feature, story, task?" | Months, weeks, days, hours |
| "Area path or iteration path?" | **Where** or which team, and **when** or which sprint |
| "Sprint or Kanban?" | Sprint: **fixed time box**. Kanban: **continuous flow with WIP limits** |
| "What does a WIP limit do?" | Exposes bottlenecks. In Azure Boards it **warns**, it doesn't block |
| "What is Azure Test Plans for?" | Organising **manual** and exploratory testing: plans, suites, cases and runs. Pipelines handle **automated** tests |
| "Test plan, suite or case?" | Plan: the testing for a **sprint or release**. Suite: a **group** of cases. Case: **steps with expected results** |
| "Do I need the paid licence to test by hand?" | To **create plans and suites**, yes: Basic + Test Plans. **Basic** can add and run tests from a **board card** |
| "Story points or hours?" | Points compare **story size** over many sprints. Hours track **tasks** inside one |

---

## Cleanup

**Nothing to clean up.** Azure DevOps costs nothing at this size, and we need all of it tomorrow.

- **Keep** the organization, the `LWM-Expenses` project, the backlog, and Priya. **✅**
- **Check one last time** that **Organization settings → Pipelines → Parallel jobs** shows your free Microsoft-hosted job. If it shows 0, start on Part 4's options **tonight**. **✅**

---

## Summary

We started with a question: could anybody else rebuild, explain or continue what you built yesterday? They couldn't, and that's the gap DevOps fills.

**DevOps is a way of working, not a product.** Small changes, made often, with automation checking each one. And teams that work this way turn out to be both faster **and** more stable, because a small change that goes wrong is easy to find.

**Azure DevOps is five connected tools.** Boards for planning, Repos for code, Pipelines for automation, Artifacts for packages, Test Plans for manual testing. The connection between them is the valuable part.

**You learned the structure.** An organization holds users, billing and policy. A project holds one team's work. It's separate from your Azure subscription, with its own permissions, joined only by identity and billing.

**You checked the pipeline grant,** which is the step that catches out almost everyone who follows an older tutorial.

**And you planned real work.** An epic, two features and five user stories, with acceptance criteria and a sprint with dates. That isn't practice data. It's exactly what we build next.

**You wrote the tests before the code.** Two manual tests are sitting on the training story, taken straight from its acceptance criteria.

### What's Next

**Day 22 — Azure Repos.** Right now there's a story on your board, sitting in the *Active* column, saying staff should be able to claim training costs. Tomorrow you build it. You'll create a Git repository, write the code, and then do something that feels strange the first time: you'll make it **impossible for yourself** to change the main branch without somebody else's approval. And when Priya reviews your work, she's going to find something you missed.

---

## Key Takeaways

**DevOps and the platform**

- **DevOps is a way of working, not a tool or a job title.** The goal is small, safe, frequent change.
- **Four DORA metrics:** deployment frequency, lead time, change failure rate, recovery time. Good teams do well on all four.
- **Five services:** Boards, Repos, Pipelines, Test Plans, Artifacts. Use the ones you need.
- **Creating an organization now needs an Azure subscription.** You're only billed beyond the free limits.
- **Azure DevOps permissions and Azure RBAC are separate systems.** Subscription Owner means nothing in here.

**Money and limits**

- **Free:** 5 Basic users, unlimited Stakeholders, unlimited private repositories, 2 GB of Artifacts.
- **The hosted pipeline grant — one job, 1,800 minutes a month, 60 minutes per job — must be enabled by linking billing.** Check it under **Organization settings → Parallel jobs**.
- **One self-hosted job is free automatically, with no time limit.** It's your backup plan.
- **Public projects are retired.** The old trick for unlimited minutes is gone.

**People**

- **Access level is the licence. Permission is the security rule.** A person needs both.
- **"I can't see Repos" nearly always means Stakeholder access.**
- **Grant to groups, not individuals.** Contributors is the normal role for a team member.

**Boards**

- **Epic → Feature → User Story → Task.** Months, weeks, days, hours.
- **"As a… I want… so that…"** and the *so that* is the important part.
- **Every story needs acceptance criteria,** or "done" becomes an argument.
- **Points measure size, not time.** Hours belong on tasks.
- **WIP limits exist to make you finish things** before starting new ones.
- **Every work item has a number.** Tomorrow, `#number` ties your code to your plan.

**Security**

- **Avoid personal access tokens.** If you need one, keep the scope small and the life short.
- **Global personal access tokens are being retired.** Don't create new ones.
