<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

--8<-- "snippets/resource-explorer-tech-preview.md"

# Running Resource Explorer

This page describes how to get [Resource Explorer](/user-interfaces/resource-explorer/overview) running, and what it needs from Egeria.  It is a map rather than an installation manual: the guides in the egeria-trellis repository have the steps and every setting.

We are looking for feedback on Resource Explorer: tell us what works for you and what does not by using the **Feedback** button on its screen, by raising an issue in the [egeria-trellis repository :material-github:](https://github.com/odpi/egeria-trellis/issues){ target=gh }, or by joining us on [Slack :fontawesome-brands-slack:](https://slack.lfaidata.foundation){ target=slack }.

## Ways to run it

### With Egeria Workspaces

Resource Explorer runs as part of the *trellis* optional runtime of [Egeria Workspaces](/egeria-workspaces), alongside the Quickstart environment.  The runtime starts Resource Explorer's web server and its background worker in containers.

The Egeria Workspaces portal has a tile that opens Resource Explorer.  When the portal and Resource Explorer share a secret, opening the tile signs you in to Resource Explorer as the person who is signed in to the portal; without it, the tile still opens Resource Explorer, which then asks you to sign in.

### From the git repository

Resource Explorer is one of the [Trellis](/concepts/trellis) applications in the [egeria-trellis :material-github:](https://github.com/odpi/egeria-trellis){ target=gh } git repository.  Clone it and follow its Quickstart, which takes you from a fresh clone to a running application.  An Egeria platform is still needed, since it is the identity provider.

## What it needs

* **An Egeria platform, release 6.3 or later.**  Egeria is the shared catalog that Resource Explorer publishes to, and also its identity provider: there is no separate Resource Explorer account, so without Egeria nobody can sign in.
* **PostgreSQL with the pgvector extension.**  Resource Explorer keeps its working state, such as survey results and decisions not yet published, and its search index in PostgreSQL.  By default it shares the PostgreSQL that the other Trellis applications use.
* **A language-model server.**  By default this is a local [Ollama](https://ollama.com) server.  Hosted models can be configured instead.

## Identities

**People sign in with their own Egeria user identity.**  A person signs in with their Egeria user id and password, or arrives already signed in from the portal.  The password is used once, to get a token from Egeria, and is not stored.  Every read and write that Resource Explorer makes for that person is made as them, so Egeria's own records show who did what, and Egeria's own security decides what they may see and change.  A session lasts as long as Egeria's token, about an hour, and ends when the Egeria platform restarts.

**Resource Explorer also has a service account of its own,** an Egeria account set up for Resource Explorer and never used by a person.  It does the work that no person is present for:

* scheduled runs, which it makes on behalf of the person who set the schedule, who must be allowed to publish the resource;
* surveys that Egeria starts on Resource Explorer's engine host (see below);
* keeping the reference lists that Resource Explorer relies on present in Egeria, such as the list of [valid values](/concepts/valid-value-definition) for investigation purposes and the [data classes](/concepts/data-class) it matches against.  It only adds what is missing: it never changes or deletes an entry.

The service account never acts for a person who started something themselves.  If a person's sign-in has expired before their run publishes, nothing is published, and the run tells you so.  Work in a creator-only investigation never runs as the service account: its owner runs it while signed in.

**Administrators** are named in Resource Explorer's configuration.  Only they can use the administration actions described below.

## Surveys on Egeria's engine host

Resource Explorer's worker can act as an [engine host](/concepts/engine-host) for Egeria.  Egeria then sees Resource Explorer as a [survey action engine](/concepts/survey-action-engine), and an [engine action](/concepts/engine-action) that Egeria creates for it is run by Resource Explorer, which reports the result back to Egeria as a native engine host does.

This is off unless an administrator turns it on, and the engine must also be declared in Egeria; **Admin > Reconcile > Repair** can make the declaration.  The engine host works as Resource Explorer's service account, and records who asked for each action.  It leaves alone any action whose target is in a creator-only investigation.

## Governance zones and who may curate

Resource Explorer adds no [governance zone](/concepts/governance-zone) to what it publishes, unless a deployment configures one.  What a creator-only investigation publishes is the exception: it is placed in zones that only its creator can read.

Who may curate and publish follows Egeria's own security:

* A person who is not signed in may not.
* Where zones are not in use, any signed-in person may.
* Where zones are in use, Resource Explorer checks, before it writes, what Egeria's own zone security would allow that person to do for every operation the action needs.  An item that is not permitted shows that, with the reason, and the rest of the action goes on.

See [governance zoning](/features/governance-zoning/overview) for how zones control who can see and change what.

## Administration inside the app

The **Admin** panel has four areas:

* **Configure:** annotation types, groups, repository discovery sources, the question catalog, API fetch addresses, value-profile settings and the folders that Egeria can read.
* **Reconcile:** bringing Resource Explorer and Egeria back into line: alignment, links, the publish queue and repairs.
* **Observe:** background work, the feedback people have given, and the logs.
* **Open data:** the open-data portals that people can search, and their datasets.

## The command line

Resource Explorer also has a command line, `resource-explorer`.  For example, `resource-explorer web` starts the web server.  The command line is described in the user guide in the egeria-trellis repository.

!!! info "Further information"
    The guides in the [egeria-trellis repository :material-github:](https://github.com/odpi/egeria-trellis){ target=gh }:

    * [Quickstart :material-github:](https://github.com/odpi/egeria-trellis/blob/main/QUICKSTART.md){ target=gh } - from a fresh clone to a running application.
    * [Deploying Trellis with the Quickstart :material-github:](https://github.com/odpi/egeria-trellis/blob/main/docs/deploying-trellis-with-quickstart.md){ target=gh } - the trellis optional runtime, and developer set-ups on a Mac or Linux.
    * [Resource Explorer administration guide :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/admin-guide.md){ target=gh } - its settings, identities and zones.
    * [Resource Explorer user guide :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/user-guide.md){ target=gh } - the screen, and the command line.

--8<-- "snippets/abbr.md"
