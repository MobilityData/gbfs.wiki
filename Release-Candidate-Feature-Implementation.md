<details>
  <summary>This page has been archived</summary>

As described in the [GBFS governance](https://github.com/NABSA/gbfs#governance--overview-of-the-change-process),
when changes are made to the specification, the changes are placed into Release Candidate (RC) status. The changes remain in RC status pending implementation.
* **Implementation requirements are that at least 1 producer and 1 consumer implement the changes.**
* **The implementors MUST be stakeholders other than The Advocate (who opened the PR).**
* **Once implemented successfully, the change is merged into an official current release.**

To support this process and ensure it is as timely as possible, [MobilityData](https://www.mobilitydata.org) tracks implementation through one-on-one discussions and other stakeholder events and by examining GBFS datasets. To improve this tracking process, GBFS data producers and consumers are encouraged to add their organization here if they have implemented or are planning on implementing any of these release candidate changes. After votes are called, MobilityData will update this list to reflect organizations that included an implementation note in their vote.

Please [✏️  edit this page](https://github.com/NABSA/gbfs/wiki/Release-Candidate-Feature-Implementation/_edit) to add your organization.

##  [v3.0-RC](https://github.com/NABSA/gbfs/gbfs.md)
The following items have passed through the voting process and will be included in the next MAJOR version.

**Implementation Status:**
 
| Feature | Producer | Consumer |
| ---- | :----: | :----: |
|[#182](https://github.com/NABSA/gbfs/pull/182) - Require license_url, add attribution fields  |  ✅  [Feed](https://data.rideflamingo.com/gbfs/3/manifest.json) received from [Flamingo](https://flamingoscooters.com/) | 🚧 [whereto.app](https://www.futuretap.com/apps/whereto) working on integration  |
|[#247](https://github.com/NABSA/gbfs/pull/247) - Required rotation of deeplinks vehicle identifier  |  ✅  [Feed](https://data.rideflamingo.com/gbfs/3/manifest.json) received from [Flamingo](https://flamingoscooters.com/)  | ❌  |
|[#328](https://github.com/NABSA/gbfs/pull/328) - Change to OSM Opening Hours format for times and dates |   ✅  [Feed](https://data.rideflamingo.com/gbfs/3/manifest.json) received from [Flamingo](https://flamingoscooters.com/) and [Feed](https://data-sharing.tier-services.io/tier_paris/gbfs/3.0/) received from [TIER](https://www.tier.app/) | 🚧 [whereto.app](https://www.futuretap.com/apps/whereto) working on integration  |
|[#354](https://github.com/NABSA/gbfs/pull/354) - Semantic Changes: Bike becomes Vehicle  |   ✅  [Feed](https://data.rideflamingo.com/gbfs/3/manifest.json) received from [Flamingo](https://flamingoscooters.com/) and [Feed](https://data-sharing.tier-services.io/tier_paris/gbfs/3.0/) received from [TIER](https://www.tier.app/) | 🚧 [whereto.app](https://www.futuretap.com/apps/whereto) working on integration  |
|[#370](https://github.com/NABSA/gbfs/pull/370) - Extending vehicle_types.json  |   ✅  [Feed](https://data.rideflamingo.com/gbfs/3/manifest.json) received from [Flamingo](https://flamingoscooters.com/)  | 🚧 [whereto.app](https://www.futuretap.com/apps/whereto) working on integration  |
|[#384](https://github.com/NABSA/gbfs/pull/384) - File requirements and Clarifying changes  |   ✅  [Feed](https://data.rideflamingo.com/gbfs/3/manifest.json) received from [Flamingo](https://flamingoscooters.com/)  | 🚧 [whereto.app](https://www.futuretap.com/apps/whereto) working on integration  |
|[#407](https://github.com/MobilityData/gbfs/pull/407) - Changes to data structures  |  ✅  [Feed](https://data-sharing.tier-services.io/tier_paris/gbfs/3.0/) received from [TIER](https://www.tier.app/)  | ❌  |
|[#454](https://github.com/MobilityData/gbfs/pull/454) - Feed_contact_email required  |   ✅  [Feed](https://data.rideflamingo.com/gbfs/3/manifest.json) received from [Flamingo](https://flamingoscooters.com/) and [Feed](https://data-sharing.tier-services.io/tier_paris/gbfs/3.0/) received from [TIER](https://www.tier.app/) | 🚧 [whereto.app](https://www.futuretap.com/apps/whereto) working on integration  |
|[#457](https://github.com/MobilityData/gbfs/pull/457) - Reservation price  |  ❌  | ❌  |
|[#460](https://github.com/MobilityData/gbfs/pull/460) - Internationalization of free-form text  |   ✅  [Feed](https://data.rideflamingo.com/gbfs/3/manifest.json) received from [Flamingo](https://flamingoscooters.com/) and [Feed](https://data-sharing.tier-services.io/tier_paris/gbfs/3.0/) received from [TIER](https://www.tier.app/) | 🚧 [whereto.app](https://www.futuretap.com/apps/whereto) working on integration  |
|[#462](https://github.com/MobilityData/gbfs/pull/462) - New endpoint - manifest.json  |   ✅  [Feed](https://data.rideflamingo.com/gbfs/3/manifest.json) received from [Flamingo](https://flamingoscooters.com/) and [Feed](https://data-sharing.tier-services.io/gbfs/3.0/manifest) received from [TIER](https://www.tier.app/) | 🚧 [whereto.app](https://www.futuretap.com/apps/whereto) working on integration  |
|[#470](https://github.com/MobilityData/gbfs/pull/470) - Add description to vehicle_types  |   ✅  [Feed](https://data.rideflamingo.com/gbfs/3/manifest.json) received from [Flamingo](https://flamingoscooters.com/)  | 🚧 [whereto.app](https://www.futuretap.com/apps/whereto) working on integration  |
|[#474](https://github.com/MobilityData/gbfs/pull/474) - Require lowercase enums |  ✅  [Feed](https://data.rideflamingo.com/gbfs/3/manifest.json) received from [Flamingo](https://flamingoscooters.com/) and [Feed](https://data-sharing.tier-services.io/tier_paris/gbfs/3.0/) received from [TIER](https://www.tier.app/) | 🚧 [whereto.app](https://www.futuretap.com/apps/whereto) working on integration  |
|[#481](https://github.com/MobilityData/gbfs/pull/481) - Geofencing refactor  |   ✅  [Feed](https://data.rideflamingo.com/gbfs/3/manifest.json) received from [Flamingo](https://flamingoscooters.com/) and [Feed](https://data-sharing.tier-services.io/tier_paris/gbfs/3.0/) received from [TIER](https://www.tier.app/) | 🚧 [whereto.app](https://www.futuretap.com/apps/whereto) working on integration  |


**Potential Implementors** 
| Feature | Organization  | Product owner | Producer / Consumer | Notes |
| -------------| ------------- | ------------- | -------------  |------------- |
| [Required rotation of deeplinks vehicle identifier](https://github.com/NABSA/gbfs/pull/247) |[Google](https://developers.google.com/maps/) |[@kanagy](https://github.com/kanagy) | Consumer |[Google noted](https://github.com/NABSA/gbfs/pull/247#issuecomment-982157074) they will use whatever links are present in the feed.| 
| [Semantic Changes: Bike becomes Vehicle](https://github.com/NABSA/gbfs/pull/354) | [Superpedestrian](https://superpedestrian.com/) | [@ezmckinn](https://github.com/ezmckinn) | Producer | Superpedestrian noted (via email) they would implement the change | 
| [Reservation Price](https://github.com/NABSA/gbfs/pull/457) | [Superpedestrian](https://superpedestrian.com/) | [@ezmckinn](https://github.com/ezmckinn) | Producer | Superpedestrian noted (via email) they would implement the change. | 
| [Internationalization of free form text](https://github.com/MobilityData/gbfs/pull/460) | [nextbike by TIER](https://www.nextbike.de/en/) | [@rootsixtysix](https://github.com/rootsixtysix) | Producer | [nextbike by TIER noted](https://github.com/MobilityData/gbfs/pull/460#issuecomment-1396773209) they would implement the change.|
| [New endpoint - manifest.json](https://github.com/MobilityData/gbfs/pull/462) | [whereto.app](https://www.futuretap.com/apps/whereto) | [@futuretap](https://github.com/futuretap) | Consumer | [whereto.app noted](https://github.com/MobilityData/gbfs/pull/462#issuecomment-1378455234) they will make use of this new endpoint. |
| [New endpoint - manifest.json](https://github.com/MobilityData/gbfs/pull/462) | [Superpedestrian](https://superpedestrian.com/) | [@ezmckinn](https://github.com/ezmckinn) | Producer | Superpedestrian noted (via email) they would produce this new endpoint. | 
| [Require lowercase enums](https://github.com/MobilityData/gbfs/pull/474) | [Joyride](https://joyride.city/) | [@benwedge](https://github.com/benwedge) | Producer | [Joyride noted](https://github.com/MobilityData/gbfs/pull/474#issuecomment-1448279607) they would comply with this change. |
| [Require lowercase enums](https://github.com/MobilityData/gbfs/pull/474) | [Entur](https://entur.no/) | [@testower](https://github.com/testower) | Consumer | [Entur noted](https://github.com/MobilityData/gbfs/pull/474#issuecomment-1448136836) they would implement this change. |
| [Geofencing refactor](https://github.com/MobilityData/gbfs/pull/481) | [CROW](https://crowplatform.com/) | [@sven4all](https://github.com/sven4all) | Consumer | [CROW noted](https://github.com/MobilityData/gbfs/pull/481#issuecomment-1447936089) they will implement these changes in the coming month. |
| [Geofencing refactor](https://github.com/MobilityData/gbfs/pull/481) | [Entur](https://entur.no/) | [@testower](https://github.com/testower) | Consumer | [Entur noted](https://github.com/MobilityData/gbfs/pull/481#issuecomment-1447706707) they will implement support for these changes. |
| | Your organization here?| | | | |


### Version: [vx.x]()

**Implementation Status:**
 
| Feature | Producer | Consumer |
| :----: | :----: | :----: |
|  ❌  |  ❌  | ❌  |

**Potential Implementors** 
| Feature | Organization  | Product owner | Producer / Consumer | Notes |
| ------------- | ------------- | ------------- | -------------  |------------- |

--->
</details>

**The Release Candidate Feature Implementation is now available on [gbfs.org](https://gbfs.org/specification/#implementation-status)**.