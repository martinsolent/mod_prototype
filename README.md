# Assessment & Moderation Workflow

A proposal prototype for academic quality assurance on Moodle. It takes an assessment from the brief through peer review, marking, sample selection, internal moderation and external examination, with online forms in place of uploaded documents, sign-offs at each stage and a dashboard across the computing programme.

It was first vibe coded with Figma Make and GitHub Copilot, then reworked into one joined-up flow with Claude Code. All modules, people and marks in it are made up.

[Link to the (static) prototype](https://martinsolent.github.io/mod_prototype/)

[About this prototype, with the overview video](https://martinsolent.github.io/mod_prototype/about.html)

![Programme moderation dashboard](docs/images/dashboard.png)

## Contents

- [Trying the prototype](#trying-the-prototype)
- [Workflow overview](#workflow-overview)
- [Workflow A: before students start](#workflow-a-before-students-start)
- [Workflow B: after marking](#workflow-b-after-marking)
- [Franchise partners](#franchise-partners)
- [When external moderation applies](#when-external-moderation-applies)
- [Programme dashboard](#programme-dashboard)
- [Complete academic cycle](#complete-academic-cycle)
- [Use case diagrams](#use-case-diagrams)
- [Who does what](#who-does-what)
- [Not built yet](#not-built-yet)
- [Running the code](#running-the-code)

## Trying the prototype

The yellow "Prototype controls" bar stands in for the Moodle login and is not part of the product. Pick a person under "Signed in as". Everything in that bar, and any button that starts with "Prototype:", is there to help you try it out.

You do not need to type anything. On each form the bar offers example answers ("Fill in the brief", "Fill in a sign-off" and so on). The button fills the fields and you then press the form's own button. In real use people fill these in themselves.

![Prototype controls with an example answers button](docs/images/prototype-controls.png)

The Course tab lists your modules, the stage each has reached and who it is waiting on.

![My modules list](docs/images/my-modules.png)

| Start with | What it shows |
| --- | --- |
| COM501, main campus | The whole flow, from a draft brief to an acknowledged external examiner report |
| COM612, franchise partner A | Franchise marking and moderation, then the parent institution check |
| COM402, main campus | A normal undergraduate first year module, which finishes without an external examiner |
| COM402, degree apprenticeship | The same Level 4 module for apprentices, which is externally moderated |

The other modules (COM401 to COM603) give the dashboard a spread of stages. Work is saved in your browser, and "Reset demo" puts everything back. No emails are sent: each banner and history panel shows who would be emailed.

### If you are not sure what to do next

Look at the top of the page. The "Next" button in the yellow bar names the next step. After a hand-off, the banner underneath has a matching "Prototype: continue as" button. Either one signs you in as the person it is waiting on and takes you to their screen.

![The Next button in the yellow bar and the continue button in the banner, both ringed](docs/images/next-step.png)

If you open a stage that has not been reached yet, such as sample selection while the brief is still a draft, choose "Prototype: fill in the earlier steps and open this page". It completes what comes before with example answers.

### If you have missed a box

A message says what is wrong. Press OK and the page moves to the first empty box and outlines everything still missing in red. A note at the top of the screen lists them, and each one drops off as you fill it in.

![External examiner form with the empty name, date and tick box outlined in red](docs/images/missing-fields.png)

## Workflow overview

There are two workflows, at different points in the academic year.

| | Workflow A: before students start | Workflow B: after marking |
| --- | --- | --- |
| When | Before teaching begins | Once the work has been marked |
| Question being asked | Is the assessment well designed? | Is the marking fair and consistent? |
| What is checked | The assessment brief | A sample of marked work |
| Who checks it | Peer reviewer | Internal moderator, then external examiner |
| Result | Brief approved and published | Moderation signed off and reported on |

Anything can be sent back with a comment, and it has to be answered and signed again before it moves on.

## Workflow A: before students start

```mermaid
flowchart TD
    Start([Module leader plans the assessment]) --> A1[Assessment brief]
    A1 --> A2[Peer review checklist]
    A2 -->|Send to peer review| B1{Peer reviewer decides}
    B1 -->|Send back with comments| C1[Module leader amends and replies]
    C1 -->|Resubmit| B1
    B1 -->|Sign off| D1[Brief approved]
    D1 -->|Publish| E1([Published, ready for teaching])

    classDef form fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#000
    classDef decision fill:#fff9c4,stroke:#f57f17,stroke-width:3px,color:#000
    classDef back fill:#fff3e0,stroke:#ff9800,stroke-width:2px,color:#000
    classDef done fill:#e8f5e9,stroke:#4caf50,stroke-width:2px,color:#000
    class A1,A2 form
    class B1 decision
    class C1 back
    class D1,E1 done
```

| Stage | Who | What they do |
| --- | --- | --- |
| Assessment brief | Module leader | Fills in the module details, task, marking grid, learning outcomes, AI use statement and dates |
| Checklist | Module leader | Confirms each component, chooses a peer reviewer and sends it |
| Peer review | Peer reviewer | Reads the brief, comments on each component, then signs it off or sends it back |
| Amendments | Module leader | Responds to the comments and resubmits |
| Publish | Module leader | Publishes the approved brief |

![Peer review feedback returned to the module leader](docs/images/peer-review-returned.png)

<details>
<summary>The assessment brief form</summary>

![Assessment brief form](docs/images/assessment-brief.png)

![Marking grid with four learning outcomes and criteria for each grade band](docs/images/marking-grid.png)

</details>

## Workflow B: after marking

```mermaid
flowchart TD
    Start([Students submit and work is marked in Moodle]) --> M[Confirm marking is complete]
    M --> S[Select sample and moderator]
    S -->|Send| I{Internal moderator decides}
    I -->|Request clarification| Q[Module leader replies]
    Q -->|Resubmit| I
    I -->|Sign off| C[Module leader countersigns]
    C --> X{External moderation needed?}
    X -->|No| Done([Complete])
    X -->|Yes, release| EE[External examiner reports on the process]
    EE --> R[Module leader and course leader receive the report]
    R -->|Module leader acknowledges| Done

    classDef form fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#000
    classDef decision fill:#fff9c4,stroke:#f57f17,stroke-width:3px,color:#000
    classDef back fill:#fff3e0,stroke:#ff9800,stroke-width:2px,color:#000
    classDef examiner fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#000
    class M,S,C form
    class I,X decision
    class Q back
    class EE,R examiner
```

| Stage | Who | What they do |
| --- | --- | --- |
| Marking | Module leader | Confirms that marking and feedback are complete, which opens the sample |
| Sample selection | Module leader | Checks the sample and chooses an internal moderator |
| Internal moderation | Internal moderator | Says whether grades and feedback are appropriate, then signs off or raises a query |
| Query | Module leader | Replies and resubmits |
| Countersign | Module leader | Countersigns, then releases to the external examiner or completes the process |
| External moderation | External examiner | Reports on whether the process works and grading is fair, with suggestions |
| Report | Module leader, course leader | Both read it; the module leader acknowledges it |

The recommended sample is 10% of submissions, with at least 5 and no more than 15. The work stays on Moodle and is never sent anywhere. External examiners do not mark and cannot send work back.

![Sample selection, waiting for marking to be confirmed](docs/images/sample-selection.png)

![A moderation query waiting for the module leader's reply](docs/images/moderation-query.png)

![External examiner questions and feedback](docs/images/external-examiner.png)

## Franchise partners

The parent institution writes and peer reviews the brief. The franchise partner delivers, marks and internally moderates it, and the parent institution then checks that the process was followed.

```mermaid
flowchart TD
    P([Brief published by the parent institution]) --> M[Franchise tutor confirms marking]
    M --> S[Franchise tutor selects the sample]
    S --> I{Franchise internal moderator}
    I -->|Query| Q[Franchise tutor replies]
    Q -->|Resubmit| I
    I -->|Sign off| PM{Parent institution moderator}
    PM -->|Send back| Q
    PM -->|Approve| C[Parent module leader countersigns]
    C --> E([External examiner, where required])

    classDef partner fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#000
    classDef decision fill:#fff9c4,stroke:#f57f17,stroke-width:3px,color:#000
    classDef back fill:#fff3e0,stroke:#ff9800,stroke-width:2px,color:#000
    classDef parent fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#000
    class M,S partner
    class I,PM decision
    class Q back
    class P,C parent
```

Each place of delivery has its own sample, signatures and report. When the parent institution sends something back, the franchise internal moderator has to sign again.

![Parent institution sign off](docs/images/parent-sign-off.png)

## When external moderation applies

All levels are externally moderated except the normal undergraduate first year. Level 4 apprenticeship modules, and modules that lead to a Level 4 qualification such as an HNC, are externally moderated. For a Level 4 module the sample selection form asks which route applies.

```mermaid
flowchart TD
    L{Is it a Level 4 module?}
    L -->|No| Y([Externally moderated])
    L -->|Yes| R{Which route?}
    R -->|Apprenticeship| Y
    R -->|Leads to a qualification such as an HNC| Y
    R -->|Normal undergraduate first year| N([Internal moderation only])
```

## Programme dashboard

The Dashboard tab shows every assessment delivery in the computing programme and how far each has got.

- Counts for each stage, including how many have been sent back
- One row per delivery, from peer review to external moderation, with who it is waiting on and since when
- Filters for stage, level, provider and sent-back work
- Completion figures for the university and each franchise partner, with a drill-down
- A detail view showing who signed each step, with a link to the record

Franchise staff see only their own partner. External examiners do not have the dashboard. Everyone else sees the whole programme.

![Drill-down into a franchise partner](docs/images/dashboard-drill-down.png)

## Complete academic cycle

```mermaid
flowchart TD
    subgraph Pre["Before teaching: Workflow A"]
        A[Assessment brief] --> B[Peer review and approval]
    end
    B --> S[Students complete and submit work]
    S --> M[Work is marked]
    subgraph Post["After marking: Workflow B"]
        C[Sample selection] --> D[Internal moderation]
        D --> E[External moderation]
    end
    M --> C
    E --> F([Complete])
```

The statuses behind these diagrams, and who is emailed at each hand-off, are in [flow_chart/mod_flow_chart.md](flow_chart/mod_flow_chart.md).

## Use case diagrams

### Workflow A

```mermaid
flowchart LR
    ML[Module leader]
    PR[Peer reviewer]
    subgraph A["Before teaching"]
        U1([Write the assessment brief])
        U2([Complete the checklist])
        U3([Review the brief])
        U4([Sign off or send back])
        U5([Respond and resubmit])
        U6([Publish the brief])
    end
    ML --- U1
    ML --- U2
    ML --- U5
    ML --- U6
    PR --- U3
    PR --- U4

    classDef actor fill:#4a5568,stroke:#2d3748,stroke-width:3px,color:#fff
    class ML,PR actor
```

### Workflow B

```mermaid
flowchart LR
    ML[Module leader or franchise tutor]
    IM[Internal moderator]
    PM[Parent institution moderator]
    EE[External examiner]
    CL[Course leader]
    subgraph B["After marking"]
        U1([Confirm marking is complete])
        U2([Select sample and moderator])
        U3([Moderate: sign off or query])
        U4([Answer queries])
        U5([Check the franchise process])
        U6([Countersign and release])
        U7([Report on the process])
        U8([Read the report])
        U9([Acknowledge the report])
        U10([Monitor the dashboard])
    end
    ML --- U1
    ML --- U2
    ML --- U4
    ML --- U6
    ML --- U8
    ML --- U9
    IM --- U3
    PM --- U5
    EE --- U7
    CL --- U8
    CL --- U10

    classDef actor fill:#4a5568,stroke:#2d3748,stroke-width:3px,color:#fff
    class ML,IM,PM,EE,CL actor
```

Countersigning, releasing and acknowledging are done by the parent institution's module leader, including on franchise deliveries.

## Who does what

| Role | Workflow A | Workflow B |
| --- | --- | --- |
| Module leader | Writes the brief, answers peer review, publishes | Confirms marking, selects the sample, answers queries, countersigns, acknowledges the report |
| Peer reviewer | Reviews the brief and signs it off or sends it back | |
| Internal moderator | | Moderates the sample and signs off or queries |
| Franchise tutor | | Confirms marking, selects the sample, answers queries |
| Franchise internal moderator | | Moderates the franchise sample |
| Parent institution moderator | | Checks the franchise process |
| External examiner | | Reports on the process and the fairness of grading |
| Course leader | | Reads external reports and follows progress on the dashboard |

## Not built yet

- Creating a new module or assessment, and choosing which students are in the sample
- Real emails and PDF downloads
- Links to student work, and marking status, from Moodle
- Required answers on the brief and on the external examiner questions
- Due dates, reminders and overdue flags on the dashboard

## Running the code

The prototype is a self-contained static page. Open `index.html` in a browser, or use the GitHub Pages link above.
