<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

--8<-- "snippets/resource-explorer-tech-preview.md"

# How Resource Explorer works

This page explains the ideas behind [Resource Explorer](/user-interfaces/resource-explorer/overview), using the names that its screen uses: resources, questions, perspectives, the stages, investigations, work lists, and publishing to Egeria.

We are looking for feedback on Resource Explorer: tell us what works for you and what does not by using the **Feedback** button on its screen, by raising an issue in the [egeria-trellis repository :material-github:](https://github.com/odpi/egeria-trellis/issues){ target=gh }, or by joining us on [Slack :fontawesome-brands-slack:](https://slack.lfaidata.foundation){ target=slack }.

## Resources, and registering them

A *resource* is something you want to look at: a [digital resource](/concepts/digital-resource) such as a database or a folder of files.  Resource Explorer works with four kinds:

* **Git repositories.**
* **PostgreSQL databases.**
* **File systems:** a folder and everything beneath it.
* **Datasets on open-data portals**, found by searching a portal that an administrator has registered.

Before Resource Explorer can look at a resource, you *register* it, by giving its address.  Registering writes nothing to Egeria.  A registered resource that nobody has surveyed yet shows **not yet surveyed**, never zero.  Many repositories can be found and imported at once, but nothing is registered until you choose the rows and click **Import Selected**.

A resource does not have to belong to anything.  It can be in no investigation or work list, or in several of each.

## Questions, analyses and surveys

Resource Explorer organizes everything it can find out as a catalog of *questions*, such as "Has this resource already been cataloged in Egeria, and when?".  Each question belongs to a stage, applies to certain kinds of resource, and names the way it is answered.

* An *analysis* is one check that measures something, such as counting the tables in a database.  It answers one or more questions.
* A *survey* is a set of analyses run together on one resource.  Each stage offers an overview survey that runs all of its analyses for that kind of resource, and narrower surveys that run only some of them.

You can focus the questions on what matters to you.  Filter them by [perspective](/concepts/perspective), described below, to see only the questions that a perspective cares about.  When you are working in an investigation, its purposes put the questions that serve them first.

Your questions decide what runs.  When a question needs an earlier step that has not run yet, Resource Explorer works out what is missing.  If the earlier step is cheap and within what you asked for, it simply runs, and the answer tells you so.  If it would cost more than you asked for, Resource Explorer tells you what it needs and how long it is likely to take, and waits for you to choose.

## Perspectives

The same resource matters differently to different people.  Each question is tagged with the [perspectives](/concepts/perspective) that care about it, such as Security, Architecture, Steward or Data Owner, and you can filter the questions by perspective.  A perspective is a filter on the questions, not a job title, and one person may use several.

## The stages: a funnel from cheap to costly

Surveying a resource costs time, and puts load on the resource.  A count of a database's tables takes seconds; a profile of every column's values can take minutes, and reads the rows.  So the questions are arranged in six stages, from the least costly to the most, and shown in a row across the top of the screen:

1. **Scouting:** a first look at what a resource is, who owns it and how big it is.  It is cheap, so it can be run across many resources.
2. **Discovery:** early signals, worked out from what Scouting collected, mostly without reading the resource again.  This includes whether the resource is already catalogued in Egeria, and whether it is worth a full survey.
3. **Assessment:** how mature, well kept and ready to use the resource is, judged against criteria such as security, documentation and quality.
4. **Analysis:** structure and measurement in detail, such as dependencies, deployment and column profiles.  Its answers are not scored.  This is also where *architecture recovery* proposes the components that a code repository is made of.
5. **Enrichment:** what only a person knows, such as the owner, how sensitive the data is and what it is meant for, and the answers to requests for action.
6. **Curate:** choose what goes to Egeria, then publish it.

Three more things sit around the stages.  They are not stages, and you can use them at any time:

* **Investigation:** why you are looking, and at what.  It is optional; see [Investigations](#investigations) below.
* **Understanding:** charts and evidence for whatever has been measured so far, and how a resource changes between runs.
* **Automate:** schedules that run surveys again, and subscriptions that tell you when an answer changes.  For a resource linked to a project in Egeria, a scheduled run publishes its results when it finishes, as described under [Publishing to Egeria](#publishing-to-egeria).

![The survey funnel: six stages, Scouting, Discovery, Assessment, Analysis, Enrichment and Curate, narrow the candidates, with the checks for code repositories beside each stage.  Investigation, Understanding and Automate sit around the stages.  Every stage reads from Egeria, and what you choose in Curate is published to the Egeria catalog.](survey-funnel.svg)

The funnel is a guide, not a rule.  Most resources can be set aside after Scouting or Discovery, and only those worth it go on to Assessment and Analysis.  But when a later stage's question is the one you need answered, you can go straight to it.  A resource that you set aside today can be looked at again later.

## Investigations

You do not need an investigation to look at a resource, but one is often useful.  An *investigation* says *why* you are looking at a set of resources.  It has a name, a description, a kind (such as Study, Task, Campaign, Experiment or Personal project) and one or more *purposes*.  Its *scope* is the set of resources it covers, which can mix every kind of resource.

An investigation can start in one of three ways:

* **In Resource Explorer only.**  It is held only in Resource Explorer until you publish it.
* **As a new project in Egeria.**  When you click **Publish to Egeria** on an investigation's page, it is recorded in Egeria as a [project](/concepts/project), with its scope as a collection, written as you.
* **Connected to a project that is already in Egeria.**  The investigation works with that project.

Purposes, such as Explore, Learn or Certify, order the questions: the questions that serve the investigation's purposes come first, and the others are grouped below them.  The list of purposes is kept in Egeria as a [valid-value list](/concepts/valid-value-definition), so everyone using the same Egeria sees the same choices.  You may type a purpose that is not in the list; it is kept as you wrote it, and marked as not in the list.

### Who can see an investigation

An investigation is either **shared**, so that everyone signed in to Resource Explorer sees it, or **creator-only**, so that only you see it.  What a creator-only investigation publishes is placed in [governance zones](/concepts/governance-zone) that only you can read, so Egeria's own security keeps it private.  The resources in its scope are not hidden: only what the investigation produces is private.

A *private investigation* is creator-only, and is kept out of Egeria by choice: it has no kind yet.  When you publish it to Egeria, you choose its kind, and whether it stays creator-only or becomes shared.  See [governance zoning](/features/governance-zoning/overview) for how zones control who can see what.

## Work lists

A *work list* lays out several resources of one kind as rows against one stage's questions, so that you can compare them.  From a work list you can run one survey across every resource in it, compare the results, narrow it to a shortlist, and then add the shortlist to an investigation or start a new investigation from it.

Creating a work list writes only to Resource Explorer.  Publishing one is a separate, explicit step: it becomes a [collection](/concepts/collection) (a working set) in Egeria, where [Resource Locator](/user-interfaces/resource-locator/overview) shows it too.

| Name | What it is |
|---|---|
| **Investigation** | *Why* you are looking: purposes, a description and verdicts. |
| **Scope** | *Which* resources, of any kind, the investigation covers. |
| **Work list** | A place to compare resources of one kind, and decide which are worth a closer look. |

## Reading an answer

Every answer carries a short word, shown with a mark on the screen, so that you can tell at a glance what kind of answer it is.

| Word | Means |
|---|---|
| answered | It was measured and checked.  "Answered automatically" means it was read from what is already recorded. |
| nothing found | It was measured, and there was nothing.  This is an answer. |
| partial | Measured, but only part of the picture. |
| not run | Nobody has looked yet. |
| no reader yet | There is no way to answer this automatically yet. |
| could not tell | Resource Explorer could not read it.  Not the same as "no". |
| needs you | A person has to act or answer. |
| running | Under way, or waiting its turn. |
| failed | It failed.  The text beside it says why. |

"Nothing found" and "not run" are never the same.  Nor is "could not read" the same as "nothing found": if the account used to read a database can see only part of it, the answer says that it was measured only as far as that account can see.

* **"As of" times.**  A number read from a resource that changes carries the time it was read, such as "as of 10-19".  Read a figure together with its time.
* **Evidence.**  Each answer names what it came from, and its **evidence** can be opened.
* **Confidence.**  A proposal, such as a component found by architecture recovery, carries a confidence from 0 to 100.  It reflects how directly the evidence supports the claim, not how important the thing is.
* **Requests for action.**  When a survey finds something that a person must answer or fix, it raises a [request for action](/types/6/0690-Request-For-Action).  Open requests are listed together at the top of the screen, where they can be completed, deferred, reassigned or dismissed.

## Where surveys run

Most analyses run inside Resource Explorer.  Some steps run in Egeria instead, on its engine host, as [survey action services](/concepts/survey-action-service): for example, Egeria's own survey of a folder can be started from the folder's page in Resource Explorer.

A *survey definition* says which steps make up a survey, and where each one runs.  It is a [governance action process](/concepts/governance-action-process) in Egeria, written as a Dr.Egeria document, and a survey definition can mix steps that run in Resource Explorer with steps that run in Egeria.  Either way, the results are published as [survey reports](/concepts/survey-report) with their annotations.  See [metadata discovery](/features/metadata-discovery/overview) for how Egeria's own surveys work.

## Publishing to Egeria

What you decide reaches Egeria only when you click **Publish**, and is written to Egeria as you.  Nothing is published because you accepted a finding or made a choice.  In Curate, deciding and sending are separate: every choice is saved in Resource Explorer first, and **Publish** lists what it is about to write before you click it.

When survey results reach Egeria depends on what runs the survey:

* **A survey that Egeria runs** writes its survey report to Egeria as it runs.  This includes Egeria's own surveys that you start from Resource Explorer, and Resource Explorer's steps when Egeria starts them.
* **A Resource Explorer survey on a resource linked to a project in Egeria**, for example because the resource is in the scope of an investigation that has been published to Egeria, publishes its results as you when it finishes, and the run dialog tells you so before you confirm.  A scheduled run does the same, writing as Resource Explorer's service account on behalf of the person who set the schedule, who must be allowed to publish the resource.
* **Any other Resource Explorer survey** keeps its results in Resource Explorer until you publish them.

What Egeria can receive:

* the survey you kept, as a [survey report](/concepts/survey-report) on the resource's [asset](/concepts/asset), with its annotations;
* your tags, as public [informal tags](/concepts/informal-tag), and the resource's group, as a [folio](/types/0/0021-Collections#folio-entity) collection;
* documentation sources, as [external references](/concepts/external-reference) on the asset;
* your own rating and notes, under your name, through Egeria's [feedback](/features/user-feedback/overview) support and the asset's [note log](/concepts/note-log).  Other people's ratings and notes wait for them to publish their own;
* the schemas, tables, files and folders that you chose to include, each as its own asset related to the resource;
* for a file system, a layout made from the [layout profile](/egeria-solutions/leveraging-files/overview#layouts-written-from-published-conventions) you chose, as a [directory layout](/types/5/0538-Directory-Schemas) shared by every folder that uses the same profile, and a [layout standard rule](/types/4/0438-Naming-Standards/#layoutstandardrule-entity) that governs the file system's folder.  The rule is `advisory` unless you choose `enforced`.  Egeria's folder survey then checks the folder against the layout.  What the layout can not carry from the profile is recorded with it, and **Withdraw** unlinks the folder again;
* for a code repository, the components and blueprints that you accepted from architecture recovery, as [solution components](/concepts/solution-component) and [solution blueprints](/concepts/solution-blueprint).  The **Publish** button names what it will write, for example "Publish 3 components, 1 blueprint".

After you click **Publish**, what the screen shows comes from what was read back from Egeria, not from the click itself.  If Egeria refuses an item, it shows **not sent**, or **not permitted**, with the reason, and the other items are still published.

Resource Explorer never deletes what it published: removing a tag removes its link to the resource, a correction to a note is a later note, and the elements it created stay in Egeria until their owner deletes them.  Running a survey again and publishing it links the annotations that have not changed again, rather than duplicating them.

## Asking in plain words

Beside every stage is a chat panel.  You can ask a question that nobody planned for, or a follow-up to an answer, in your own words.  The chat panel answers only about the resource you have selected, and the answer is built from what the surveys have stored for that resource.  It names the stored results that it used.  When nothing stored can answer, **what would answer this?** tells you which survey would.

!!! info "Further information"
    * [Resource Explorer](/user-interfaces/resource-explorer/overview) - what it is for, and who it is for.
    * [Survey reports](/concepts/survey-report) and [metadata discovery](/features/metadata-discovery/overview) - how Egeria records what a survey found.
    * [egeria-trellis git repository :material-github:](https://github.com/odpi/egeria-trellis){ target=gh } - the source code and its documentation.

--8<-- "snippets/abbr.md"
