<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

--8<-- "snippets/resource-explorer-tech-preview.md"

# Example scenarios

These scenarios show [Resource Explorer](/user-interfaces/resource-explorer/overview) and Egeria working together on realistic jobs.  Resource Explorer takes the first look at a resource: what is in it, what it seems to be and what looks wrong.  Egeria then keeps checking it against what has been agreed, and records what needs action.  The scenarios use the fictional [Coco Pharmaceuticals](/practices/coco-pharmaceuticals) company and demonstration data, and each one comes with a workbook that you can run.

We are looking for feedback on Resource Explorer: tell us what works for you and what does not by using the **Feedback** button on its screen, by raising an issue in the [egeria-trellis repository :material-github:](https://github.com/odpi/egeria-trellis/issues){ target=gh }, or by joining us on [Slack :fontawesome-brands-slack:](https://slack.lfaidata.foundation){ target=slack }.

## A tablet-compaction sweep follows its campaign layout

[Run the workbook :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/coco-workbooks/8.%20manufacturing/compaction-sweep-follows-its-layout.ipynb){ target=gh }

### Who and why

A process engineer at Coco Pharmaceuticals' Bucharest site simulates tablet compaction as a design-of-experiments campaign.  The campaign is evidence for the quality-by-design (QbD) design space only if it is what it claims to be.  A copy of a design point, a scratch file or a misnamed folder must be caught before the results feed a decision.

[Peter Profile](/practices/coco-pharmaceuticals/personas/peter-profile), an information analyst, writes the layout that campaigns are expected to follow.

### The resources

Two small campaigns, one clean and one with deliberate faults, made from a public list of file names.  The files are empty, because only their names are checked.  A campaign looks like this:

```
campaign=2026-11-clean/
    _campaign_manifest.json
    _directory_schema.json
    baseline/                                         shared geometry, mesh and materials
    dp=001_pressure=125.0_cup=0.80_fric=0.10/         a design point that ran once
    dp=002_pressure=150.0_cup=0.80_fric=0.10/         a design point that was retried
        attempt=01/
        attempt=02/
```

### The path

1. Write the campaign's [directory layout](/types/5/0538-Directory-Schemas) and an enforced [layout standard rule](/types/4/0438-Naming-Standards) with [Dr.Egeria](/user-interfaces/dr-egeria/overview).
2. Link the layout to the rule, and the campaign folders to the rule.
3. Run Egeria's folder survey on each folder.
4. Read the conformance score and the path violations.
5. Run Resource Explorer's checks on the same folders, and compare.

### What you see

| Campaign | Egeria conformance score | Path violations |
|---|---|---|
| clean | 100 | none |
| faulty | 92 | 3: a copied design point, a misnamed design point and a scratch file |

Given the same layout, Resource Explorer's Egeria-compatible check reports the same violations and the same score.  Its own `cae-sweep` layout profile goes further: it recognizes the campaign and its design points, names the misnamed one as such, and reports two missing files.

!!! warning "Missing files that Egeria does not report yet"
    In the faulty campaign one design point has no `kpis.json` and another has no `input_deck.inp`.  A design point needs these files *unless* it keeps its runs in `attempt=NN/` folders, and an Egeria directory layout cannot yet express "required unless".  Egeria therefore does not report them, and a score of 100 does not mean that every design point has its results.  Resource Explorer's profile check does report both.

### What is written to Egeria

The directory layout; the layout standard rule; the two folders, each governed by the rule; and, for each survey, a [survey report](/concepts/survey-report) with the folder's conformance score and, for the faulty campaign, a request for action for each path violation.  Resource Explorer's checks in this scenario write nothing to Egeria.

### What you need

An Egeria quickstart environment from [egeria-workspaces](/egeria-workspaces/quick-start/overview) whose platform includes directory layouts (Egeria 6.4).  The workbook states the other requirements.

### What to read next

* [Directory schemas](/types/5/0538-Directory-Schemas), for how a layout is described.
* [How Resource Explorer works](/user-interfaces/resource-explorer/how-it-works), for investigations, surveys and publishing.

## Coming next

Hospital deliveries for the drop-foot clinical trial: checking that each weekly delivery follows the layout agreed with the hospital, so that a bad one is caught when it arrives rather than when the analysis fails.

!!! info "Further information"
    * [Resource Explorer](/user-interfaces/resource-explorer/overview) - what it is for, and who it is for.
    * [How Resource Explorer works](/user-interfaces/resource-explorer/how-it-works) - the ideas behind these scenarios.
    * [Coco Pharmaceuticals](/practices/coco-pharmaceuticals) - the fictional company whose data the scenarios use.

--8<-- "snippets/abbr.md"
