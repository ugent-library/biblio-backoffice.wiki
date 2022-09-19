# Biblio Roadmap

## Infrastructure and Design Overhaul November 2022

We are going for _feature parity_ in November 2022 – which means what was possible in the original Biblio is possible too in the new Biblio interface. It might not work in the same way, but you'll be able to accomplish what you did before.

### Architecture

**The invisible parts that make all the visible parts possible**. We're restructuring the architecture in a sustainable way, to be able to adapt better to our audiences in the future.

Feature | | Category | Status |
-- | -- | -- | -- |
**💾 _Snapshot_ database** | _Creating a minimal database for publications and datasets._ | Development architecture | `DONE (BETA)` |
**🏗 Nomad** | _Makes running different environments and roll out features for different audiences possible._ | Development architecture | `Set up, in learning phase` |
**🏗 Temporal workflow engine** | _Makes long-lasting tasks possible in the background, so you an leave the page without worrying and visible to anyone using Biblio._ | Development architecture | `In Development` |

### For Researchers

`Status: Building, testing and adapting`

Feature | | Category | Status |
-- | -- | -- | -- |
**🤝 Reaching feature parity for researchers** | _Make sure that the functionalities in the old interface are possible in the new interface for researchers._ | Redesign Biblio interface| `In Test for Feedback` |
**📖 New publication policy** | _There's a new policy for publications at UGent, Biblio needs to allow and reflect this._ | Policy | `In Design` |
**✍️ Adding authors and editors** | _Restructure the way editors and authors are added, in a more transparent way._ | Publication and dataset details | `In Design` |

### For Librarians

`Status: Building, testing and adapting`

Feature | | Category | Status |
-- | -- | -- | -- |
**🕵️ Reaching feature parity for reviewers** | _Make sure reviewers can accomplish the same job in the new interface._ | Redesign Biblio interface| |
**🖼 First version for data curation** | _Make sure data curators are supported in their job._ | Redesign Biblio interface | |


## Further developments

_Starting after November, we'll focus on continuous development. This means changes will not have a big launch, but rather implemented and shared whenever they are ready._

Feature | | Category |
-- | -- | -- |
**🆔 Use ROR ID for Collaborative research units (SVOs)** | _Use this standardised way to refer to Collaborative research units to be able to integrate with other organisations such as GISMO  | Collaboration and integration
**📝 _MutantDB_ database** | _A database thats tracks changes to a publication on a more detailed level._ | Development architecture |
**🍽 Table view** | _View records in Biblio in a table view next to the list view_ | Development architecture |