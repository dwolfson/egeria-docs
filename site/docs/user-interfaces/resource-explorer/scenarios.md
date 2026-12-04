<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

--8<-- "snippets/resource-explorer-tech-preview.md"

# Example scenarios

These scenarios show the stages of [Resource Explorer](/user-interfaces/resource-explorer/overview) working together on realistic jobs.  They use the [Coco Pharmaceuticals](/practices/coco-pharmaceuticals) demonstration data, which is fictional, together with public open data and public code repositories.  Each one names the people involved, the resources, the path through Resource Explorer and what is published to Egeria.  They describe outcomes rather than screens: [How Resource Explorer works](/user-interfaces/resource-explorer/how-it-works) explains the ideas they rely on.

We are looking for feedback on Resource Explorer: tell us what works for you and what does not by using the **Feedback** button on its screen, by raising an issue in the [egeria-trellis repository :material-github:](https://github.com/odpi/egeria-trellis/issues){ target=gh }, or by joining us on [Slack :fontawesome-brands-slack:](https://slack.lfaidata.foundation){ target=slack }.

## Make a clinical trial's data sources ones the catalog can vouch for

### Who and why

[Peter Profile](/practices/coco-pharmaceuticals/personas/peter-profile), an information analyst at Coco Pharmaceuticals, is asked by [Erin Overview](/practices/coco-pharmaceuticals/personas/erin-overview), the information architect, to prepare the data sources of a clinical trial for a new auditing requirement.  The regulator needs each reported figure to trace to the file it came from, and each file that was replaced to be visibly retired.  Cataloging everything the trial touches would bury the sources that matter, so Peter looks first and catalogs only what proves worth keeping.

### The resources

* The trial's database, `coco_pharma`, where the figures are held.
* The drop folder, `loading_bay`, where the hospitals' weekly files arrive.
* The public OpenLineage repository, a candidate tool for recording how files move from the folder to the database.

### The path through Resource Explorer

1. Start an investigation, with its purpose.
2. Register the three resources.
3. **Scouting:** run each resource's overview survey, and read the answers.
4. **Discovery:** check what is already catalogued in Egeria.
5. **Assessment** and **Analysis:** go deeper only where it is needed, for example profiling the database's columns.
6. **Enrichment:** record the owner, how sensitive the data is and what it is meant for.
7. **Curate:** include or leave out each schema, table and folder.
8. **Publish**, and check that it arrived.

### What is published to Egeria

The investigation as a project; a survey report with its annotations for each resource; the chosen schemas, tables and folders as assets; and Peter's tags, notes and ratings, under Peter's name.

### What to read next

* [How Resource Explorer works](/user-interfaces/resource-explorer/how-it-works), for the stages and for what publishing sends.
* [Survey reports](/concepts/survey-report), for what Egeria records about each survey.

## First look at an unfamiliar file share

### Who and why

[Tanya Tidie](/practices/coco-pharmaceuticals/personas/tanya-tidie), the trial's data steward, has been given a new file share.  She must say what is in it, whether any of it is personal or sensitive, and who can read it.

### The resources

A folder of fictional files in the demonstration environment, such as the `loading_bay` drop folder.

### The path through Resource Explorer

1. Register the folder.  A line on the folder's page tells you whether Egeria itself can read it.
2. Run the scouting survey: counts, sizes, file types and signs of a recognisable layout.
3. Read what the folder scan measured, and the folders that describe themselves with a README or similar file.
4. Run the analysis survey.  It profiles the columns of the data files, reads the narrative files, proposes matches to Egeria's [data classes](/concepts/data-class), finds duplicate files and reports who can read what.  Nothing is written into the folder, and the data-class matches are only proposals.
5. In **Curate**, confirm the data-class matches that are right, and reject the rest.
6. Publish the folder, then the confirmed data-class matches.

Where Egeria can read the folder, Egeria's own folder survey can also be run from the folder's page in Resource Explorer.

### What is published to Egeria

The folder's asset and its survey report; one data-class annotation for each match that Tanya confirmed; and Egeria's own folder survey, when it was run from the folder's page.

### What to read next

* [Data classes](/concepts/data-class), for how Egeria describes the kinds of value a column or file holds.
* [Metadata discovery](/features/metadata-discovery/overview), for Egeria's own surveys.

## Find and vet an open dataset

### Who and why

[Callie Quartile](/practices/coco-pharmaceuticals/personas/callie-quartile), a data scientist, needs outside data for a study.  She wants a dataset whose licence, coverage and contents she can rely on, and she wants the one she chooses to be in the catalog for others.

### The resources

Datasets listed on a public open-data portal, such as a CKAN portal, that an administrator has registered in Resource Explorer.

### The path through Resource Explorer

1. On the investigation, state the data request: subjects, period, places, grain, licence and formats.  Each reads *not stated* until it is filled in.
2. Search the registered portal.
3. Choose the rows that look right, and import them.
4. Read each dataset's page.  Where the portal gave no value, the page says *not reported by this source*, which is not the same as zero or empty.
5. Scout the shortlist, and narrow it down.
6. Profile what is left.
7. Publish one dataset to Egeria.  Each step of the publish reports its own result, and clicking **Publish** again picks up where it stopped, rather than creating a second copy.
8. Look again later, to see whether the portal has changed the datasets.

Profiling and publishing a dataset are available from the Trellis 6.3 technical preview onwards.

### What is published to Egeria

The chosen dataset as an asset, with its publisher, its coverage where the portal stated it, and its licence, written as Callie.

### What to read next

* [How Resource Explorer works](/user-interfaces/resource-explorer/how-it-works), for investigations and work lists.

## Recover the architecture of a code repository

### Who and why

[Erin Overview](/practices/coco-pharmaceuticals/personas/erin-overview), the information architect, is judging an open-source project before the team adopts it.  She wants to know what it is made of, and to record its structure in Egeria if the team goes ahead.

### The resources

A public code repository, such as the OpenLineage repository from the first scenario.

### The path through Resource Explorer

1. Register the repository.
2. Run **Scouting**.
3. Run architecture recovery, in **Analysis**.
4. Read the proposed components.  Each one shows its evidence, which may be a package manifest, a deployment file, markers in the code or coupling between modules; its shape; and a confidence from 0 to 100.  A proposal is one tool's best reading of the code, not a statement of what the architecture is.
5. In **Curate**, under **Structure**, accept or reject the proposed components and blueprints.  Accepting writes nothing to Egeria on its own.
6. Publish.  The **Publish** button names what it will write, for example "Publish 3 components, 1 blueprint".
7. Read the result for each item: written, already there, failed with Egeria's reason, or not permitted.

### What is published to Egeria

The accepted components as [solution components](/concepts/solution-component) and a [solution blueprint](/concepts/solution-blueprint), written as Erin, together with the repository's survey report.

### What to read next

* [Solution blueprints](/egeria-solutions/solution-blueprints/overview), for how Egeria uses blueprints and components.

!!! info "Further information"
    * [Resource Explorer](/user-interfaces/resource-explorer/overview) - what it is for, and who it is for.
    * [How Resource Explorer works](/user-interfaces/resource-explorer/how-it-works) - the ideas behind these scenarios.
    * [Coco Pharmaceuticals](/practices/coco-pharmaceuticals) - the fictional company whose data the scenarios use.

--8<-- "snippets/abbr.md"
