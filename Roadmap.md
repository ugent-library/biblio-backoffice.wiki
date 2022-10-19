# Biblio Roadmap

## Infrastructure and Design Overhaul November 2022

We are going for _feature parity_ in November 2022 – which means what was possible in the original Biblio is possible too in the new Biblio interface. It might not work in the same way, but you'll be able to accomplish what you did before.

### Architecture `Status: In progress`

**The invisible parts that make all the visible parts possible**. We're restructuring the architecture in a sustainable way, to be able to adapt better to our audiences in the future.

Feature | | Category | Status |
-- | -- | -- | -- |
**💾 _Snapshot_ database** | _Creating a minimal database for publications and datasets._ | Development architecture | `DONE(BETA)` |
**🏗 Nomad** | _Makes running different environments and roll out features for different audiences possible._ | Development architecture | `Learning` |
**🏗 Temporal workflow engine** | _Makes long-lasting tasks possible in the background, so you an leave the page without worrying and visible to anyone using Biblio._ | Development architecture | `Development` |
**💻 GRPC API and remote client** | _In the long, this interface will enable people (internal in the first place, external in the second place) to use, improve and reuse the data inside Biblio._ | Development architecture | `Development` |
**🏃🏼‍♀️ Data migration & clean-up 🧼** | _We have to migrate the data from the old to the new architecture. Since we have a new interface with some new assumptions, the data has to be cleaned along the way._ | Development architecture | `Development` |

### Features `Status: Building, testing and adapting`
**🤝 Reaching feature parity for researchers & librarians 🤝**

Feature | | Category | Status | Audience |
-- | -- | -- | -- | -- |
**📖 New publication policy** | _There's a new policy for publications at UGent, Biblio needs to allow and reflect this._ | Policy | `DONE(TESTING)` | `Everyone` |
**💬 Setting up communication flow** | _Allow for primary communication between researchers and librarians with statuses & message fields._ | Communication | `DONE(TESTING)` | `Everyone` |
**✍️ Adding authors, editors, creators** | _Restructure the way creators, editors and authors are added, in a more transparent way._ | Publication and dataset details | `DONE(TESTING)` | `Everyone` |
**☕️ Filter & Sort** | _Enable librarians and researchers to filter and sort in Biblio in various ways so they can do their work accordingly._ | Overview | `Development` | `Everyone` |
**🔭 Dashboard** | _Give librarians a way to get overview on all the records to be reviewed & curated, so they can do their work accordingly._ | Overview | `DONE(TESTING)` | `Librarians` |
**📤 Export** | _Enable librarians to export data._ | Overview | `DONE(TESTING)` | `Librarians` |
**🖼 First version for data curation** | _Make sure data curators are supported in their job._ | Redesign Biblio interface | `DONE(TESTING)` | `Librarians` |
**🧪 Testing** | _Testing for the involved librarians during the month of October and November_ | Quality assurance | `Progress` | `Librarians` |
**🪲 Bug fixing** | _Hunting for bugs & UX crashes_ | Quality assurance | `Progress` | `Everyone` |
**🦮 Accessibility strategy** | _Make sure where we need to improve, and plan for the future._ | Accessibility | `Analysis` | `Everyone` |
**💬 Improve communication** | _"You don't have to sound smart, you have to make them feel smart". Make copy more accessible, and the steps more manageable._ | Accessibility | `Progress` | `Researchers` |

[View everything we've already done](https://github.com/orgs/ugent-library/projects/2/views/6).

## Further developments

_Starting after November, we'll focus on continuous development. This means changes will not have a big launch, but rather implemented and shared whenever they are ready._

Feature | | Category |
-- | -- | -- |
**💬 In-app messaging functionality & notifications** | _Make interaction with researchers and administrative manageable_  | Collaboration and integration
**💭 External messaging infrastructure** | _This infrastructure would make features possible such as data exchange through push notifications_  | Collaboration and integration
**📝 _MutantDB_ database** | _A database thats tracks changes to a publication on a more detailed level._ | Development architecture |
**🆔 Importing records with other persistent identifiers** | _For example, we need to be able to ingest datasets with other identifiers than we already have, that are industry standard._  | Data ingestion
**🆔 Use ROR ID for Collaborative research units (SVOs)** | _Use this standardised way to refer to Collaborative research units to be able to integrate with other organisations such as GISMO_  | Collaboration and integration
**🍽 Table view** | _View records in Biblio in a table view next to the list view_ | Development architecture |