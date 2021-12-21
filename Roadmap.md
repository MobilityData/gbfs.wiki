👋  [MobilityData](https://mobilitydata.org/) created this space for you to share your big picture plans and to see ours.

This is meant to be a list of major features coming up in the current quarter. (Features added in the previous two quarters can be found at the end of the page. For a full version history of GBFS, see [Complete Version History](https://github.com/NABSA/gbfs/wiki/Complete-Version-History).

Please [✏️  edit this page](https://github.com/NABSA/gbfs/wiki/Roadmap/_edit) to add your vision, interest, and work.

List of main point of contacts for the product roadmap:
| Organization | Project owner |
| ------------- | ------------- |
| [MobilityData](https://github.com/MobilityData) | [@heidiguenin](https://github.com/heidiguenin)|
| [Transport.data.gouv.fr](https://transport.data.gouv.fr/) | [@fchaubouis](https://github.com/fchabouis)|
| [Fluctuo](https://fluctuo.com/) | [@pierrickp](https://github.com/PierrickP)|

Please get in touch with us at [sharedmobility@mobilitydata.org](mailto:sharedmobility@mobilitydata.org) to coordinate contribution.
***

# Q1 2022 (updated Dec 2021, subject to change!)
## Tools

### GBFS dataset catalog
- Need: The reliability and completeness of systems.csv needs improvement for it to provide value for data consumers. 
- Feature: With the release of the GBFS validator, the validation of catalog listings can be automatically shown. To determine if systems.csv is the most effective tool for the community's use, MobilityData will conduct a needs assessment.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2022 Q1 | MobilityData | See validation results of datasets in dataset catalog.|
| 2022 Q1/Q2 | MobilityData | Needs analysis for wiki database.|

### GBFS validator
- Need: With the GBFS validator released and already in use by many community members, the validator (and the JSON schemas it is directly linked to) need to remain up-to-date and able to be better integrated into data pipelines. In addition, the benefits of the validator could be experienced more broadly with the direct connection to the system catalog.
- Feature: Update the JSON schemas and validator to reflect v2.3-RC2 and v3.0-RC. Link validation results directly to systems.csv. Allow the validator to be used as a command line tool.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2022 Q1 | MobilityData | JSON schema & validator updated to reflect v2.3-RC2 and v3.0-RC.|
| 2022 Q1 | MobilityData | See validation results of datasets in dataset catalog.|
| 2022 Q1 | MobilityData | Allow for validator to be used as a command line tool.|

## Specification
Planned improvements to the GBFS specification. After major extensions in 2020 and 2021, we anticipate 2022 to be more focused on simplifying and clarifying existing functionality, alongside a small number of specification enhancements.

### Geofencing
- Need: Current geofencing representation through `geofencing_zones.json` is not consistent across producers and consumers. The specification itself is insufficient to industry needs for geofencing, and the documentation is not sufficiently clear.
- Feature: A proposal for improved representation and documentation of geofencing.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q4 | MobilityData | Based on community feedback, MobilityData will document concerns and propose a potential solution. |
| 2022 Q1/Q2 | MobilityData | MobilityData will interview stakeholders to refine the proposal.|

### Internationalization of free-form text fields
- Need: A way to represent free-form text fields in a language-relevant manner with as little redundancy and overhead as possible for producers and consumers. See [Issue #262](https://github.com/NABSA/gbfs/issues/262).
- Feature: A method for internationalization of relevant fields without a need to publish full feeds in each language.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q4 | MobilityData | [Needs assessment](https://github.com/NABSA/gbfs/issues/262#issuecomment-967238345) for internationalization of free-form text fields. |
| 2022 Q1 | MobilityData | Develop proposal in issue.|

### Geographies endpoint
- Need: A simpler, more standardized way to discover GBFS datasets and catalog them for consumption. See [Issue #306](https://github.com/NABSA/gbfs/issues/306).
- Feature: A new GBFS endpoint that provides autos-discovery files for each system that a provider publishes GBFS for, by geography.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q4 | MobilityData | Needs assessment for geographies endpoint, including [proposed solution](https://github.com/NABSA/gbfs/issues/306#issuecomment-924282485).|
| 2022 Q1 | MobilityData | Open pull request with proposed solution.|

## Training & Resources
### Documentation overhaul
- Need: Documentation supporting improved understanding and implementation of GBFS is spread across several mediums (videos, articles, in-spec documentation, wikis, slide decks, guides) and locations (GitHub, Medium, MobilityData.org, gbfs.mobilitydata.org, publicly available Google folders, recording links on external sites), and current documentation and training is not comprehensive. 
- Feature: As MobilityData re-designs our existing GBFS resource center and brings our training resources up-to-date with the most recent versions, we will develop an integrated workplan for updating each resource/topic.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2022 Q1 | MobilityData | MobilityData will identify existing resources, gaps in the resources, and the most appropriate home for each resource.|
| 2022 Q1/Q2 | MobilityData | MobilityData will create workplans for individual documentation improvement projects.|


# Q4 2021
## Tools

### GBFS dataset catalog
- Need: The reliability and completeness of systems.csv needs improvement for it to provide value for data consumers.
- Feature: Field additions/revisions needed for validator and/or requested by community (see Issues [#306](https://github.com/NABSA/gbfs/issues/306) and [#309](https://github.com/NABSA/gbfs/issues/309)), move/duplication to wiki database, discoverability of private data sets, availability of archived datasets.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q4 | MobilityData | Needs assessment of catalog listing changes.|
| 2022 Q1/Q2 | MobilityData | Needs analysis for wiki database.|


### GBFS grading scheme roadmap (moved to 2022 to allow for user experience with validator)
- Need: Consumers & regulatory bodies have requirements beyond pure compliance with the GBFS spec. Producers want to test validity against these, too.
- Feature: Plan for future grading scheme.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q4 | MobilityData | Needs analysis for grading scheme.|
| 2022 Q1 | MobilityData | Develop grading scheme roadmap.|


## Specification
Planned improvements to the GBFS specification. The schedule roughly follows the order of: Q2 needs assessment, Q3 proposal, and Q4 voting; this would be followed by Q1 implementation and documentation in the following year. We are testing this structure to simplify the release schedule and streamline the process for stakeholder review and governance. If you have thoughts on the schedule, we would love to hear them!

### Opening/system hours (added in v3.0-RC)
- Need: A way to provide operating hours by station, move away from one-off hours representation to standard (OSM). See [Issue #289](https://github.com/NABSA/gbfs/issues/289). 
- Feature: Improved representation of operating rules, removal of two existing GBFS endpoints.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q1 | MobilityData | [Needs assessment](https://docs.google.com/document/d/1FN_7FnyqqK7g6unN70fqlMMhE3THIoM0jN_AlmSR4VY/edit?usp=sharing) for system/opening hours. |
| 2021 Q2 | MobilityData | Develop opening/system hours proposal in [issue](https://github.com/NABSA/gbfs/issues/289).|
| 2021 Q2 | MobilityData | Open [pull request with proposed solution](https://github.com/NABSA/gbfs/pull/328).|
| 2021 Q4 | MobilityData | Call for vote if supportive producer is identified. |

### Vehicle types & accessories (added in v2.3-RC2 and v3.0-RC)
- Need: A way to better represent the diverse shared mobility options available to travelers. See [Issue #319](https://github.com/NABSA/gbfs/issues/319).
- Feature: Improved representation of vehicle details and accessories.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q2 | MobilityData | [Needs assessment](https://bit.ly/vehicle-types-needs) for vehicle types & accessories. |
| 2021 Q3 | MobilityData | Develop vehicle types & accessories proposal in [issue](https://github.com/NABSA/gbfs/issues/319).|
| 2021 Q3 | MobilityData | Open [pull request with proposed solution](https://github.com/NABSA/gbfs/pull/370).|
| 2021 Q4 | MobilityData | Call for vote.|

### Carsharing extension (added in v2.3-RC2)
- Need: A way to better represent carsharing availability. Currently, 'car' is a vehicle type, and the v2.2 update to pricing was informed by carsharing pricing. But more fields will be needed to represent more complete carsharing information.
- Feature: Ability to represent carsharing vehicles, stations, and operating rules.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q2 | MobilityData | [Needs assessment](https://docs.google.com/document/d/1hYb24T1mEhUJWPpB3E8KTps8jB38C28A2kTqZzUHFfc/edit) for carsharing. |
| 2021 Q3 | MobilityData | Revise [initial carsharing approach](https://github.com/NABSA/gbfs/pull/255) in issue.|
| 2021 Q3 | Transport.data.gouv.fr | Open [pull request with proposed solution](https://github.com/NABSA/gbfs/pull/350).|
| 2021 Q4 | Transport.data.gouv.fr | Call for vote.|

### Internationalization of free-form text fields
- Need: A way to represent free-form text fields in a language-relevant manner with as little redundancy and overhead as possible for producers and consumers. See [Issue #262](https://github.com/NABSA/gbfs/issues/262).
- Feature: A method for internationalization of relevant fields without a need to publish full feeds in each language.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q4 | MobilityData | [Needs assessment](https://github.com/NABSA/gbfs/issues/262#issuecomment-967238345) for internationalization of free-form text fields. |
| 2022 Q1 | MobilityData | Develop proposal in issue.|
| 2022 Q1 | MobilityData | Open pull request with proposed solution.|
| 2022 Q2 | MobilityData | Call for vote.|

### Geographies endpoint
- Need: A simpler, more standardized way to discover GBFS datasets and catalog them for consumption. See [Issue #306](https://github.com/NABSA/gbfs/issues/306).
- Feature: A new GBFS endpoint that provides autos-discovery files for each system that a provider publishes GBFS for, by geography.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q4 | MobilityData | Needs assessment for geographies endpoint.|
| 2022 Q1 | MobilityData | Open pull request with proposed solution.|
| 2022 Q2 | MobilityData | Call for vote.|

### Geofencing clarification and improvement (added in v3.0-RC, further refinement needed)
- Need: Spec wording and supportive documentation for geofencing are insufficient for producers and consumers to implement the file with confidence. Rules related to parking, service areas, pricing, and other business rules cannot be adequately represented. See Issues [#364](https://github.com/NABSA/gbfs/issues/364), [#361](https://github.com/NABSA/gbfs/issues/361), and pull request [#349](https://github.com/NABSA/gbfs/pull/349).
- Feature: Improved documentation, new fields in the geofencing file, and changes to how rules are represented.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q4 | MobilityData | Needs assessment for geofencing improvements endpoint.|
| 2022 Q1 | MobilityData | Develop proposal(s) in issue(s).|
| 2022 Q1 | MobilityData | Open pull request with proposed solution.|
| 2022 Q2 | MobilityData | Call for vote.|

### v3.0 Clean-up (added in v3.0-RC)
- Need: There are several small improvements and clarifications to the specification, many of which are breaking. These will be proposed and voted on for inclusion in v3.0.
- Feature: Transition some 'should's to 'must's (including: all files MUST be valid JSON, all data MUST be UTF-8 encoded, line breaks MUST be represented by unix newline characters only (\n), and all endpoints must use https), require rotation of the vehicle identifier in deeplinks, remove ambiguity from `phone_number` and `price`, change 'bike' to 'vehicle' throughout the specification, and remove `bike_id` altogether from public feeds.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q3 | MobilityData | Develop relevant proposals: [remove price ambiguity](https://github.com/NABSA/gbfs/pull/352), [add phone number to field types](https://github.com/NABSA/gbfs/pull/351), and [rotate deeplink identifier](https://github.com/NABSA/gbfs/pull/247).|
| 2021 Q4 | MobilityData | Call for vote.|

## Governance

### GBFS name change
- Need: As GBFS has expanded to include more types of shared mobility, 'bikeshare' in the name has led to some confusion among existing and potential GBFS producers and consumers.
- Feature: Revised name for GBFS that maintains the same initials for consistency but is more inclusive. This change does not require a vote and will be determined by MobilityData & NABSA. Will follow on [Issue #354](https://github.com/NABSA/gbfs/pull/354) passing.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2022 Q1 | MobilityData | Share name proposal in an issue.|
| 2022 Q2 | MobilityData | Implement name change.|

### Designate long-term support branch (added in v2.3-RC2)
- Need: GBFS governance calls for the community to vote on a longterm support branch, or [LTS](https://github.com/NABSA/gbfs/blob/master/README.md#version-release-cycles). 
- Feature: LTS branch that producers and consumers can refer to in developing policy and planning GBFS version support.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q4 | MobilityData | Develop proposal.|
| 2022 Q4 | MobilityData | Call for vote. |

## Training & Resources


### Wiki updates (moved to Q1 2022 as part of documentation overhaul)
- Need: With increasing adoption of GBFS and momentum around improvement and clarification of the specification, there is an increasing need for training and resources. 
- Feature: The GBFS wiki will be updated to include: a calendar of GBFS trainings and workshops, a [list of release candidate fields and files for which MobilityData is seeking implementers](https://github.com/NABSA/gbfs/wiki/Release-candidate-file-and-field-implementation-needs), examples of how the data in different GBFS fields and files are used and presented to travelers, GBFS' relation to other specifications (including [MDS](https://github.com/openmobilityfoundation/mobility-data-specification), [CDS-M](https://github.com/TOMP-WG/CDS-M), [TOMP-API](https://github.com/TOMP-WG/TOMP-API), [NeTEx](https://github.com/NeTEx-CEN/NeTEx), and [SIRI](https://github.com/SIRI-CEN/SIRI)), and a style guide for the specification.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q4 | MobilityData | Wiki improvements drafted for community input.|

### GBFS guides (moved to Q1 2022 as part of documentation overhaul)
- Need: GBFS Stakeholders have requested audience-specific guidance related to various parts of the GBFS lifecycle (for example, requiring GBFS in policy or understanding the benefits of GBFS).
- Feature: MobilityData, in addition to ad-hoc articles to support understanding of new features, will create audience-specific documents to support the adoption of GBFS and to help improve the quality of GBFS data.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q4 | MobilityData | GBFS implementation guide for shared mobility operators.|

# Q3 2021
## Tools


### GBFS validator
- Need: Existing validators are not up-to-date with the most recent version. MobilityData is developing a canonical validator for versions 2.0 and later.
- Feature: Identify gaps between JSON schema and validator, revise spec & catalogue listing, identify gaps between existing validators and current needs, develop first phase of validator.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q2 | MobilityData | Develop validator wishlist.|
| 2021 Q2 | MobilityData | Identify needed specification or systems.csv changes.|
| 2021 Q2 | MobilityData | Develop validator roadmap.|
| 2021 Q3 | MobilityData & Fluctuo | [Release v1.0](https://github.com/MobilityData/gbfs-validator).|

## Specification
### Vehicle holds (added in [v2.3-RC](https://github.com/NABSA/gbfs/releases/tag/v2.3-RC))
- Need: A way to represent how long of a 'hold' a traveler can put on a vehicle that is currently available. This is distinct from a vehicle reservation for the future. See [Issue #322](https://github.com/NABSA/gbfs/issues/322).
- Feature: Hold time added to the specification.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q2 | MobilityData | [Needs assessment](http://bit.ly/GBFS-holds) for holds. |
| 2021 Q3 | MobilityData | Develop holds proposal in [issue](https://github.com/NABSA/gbfs/issues/322).|
| 2021 Q3 | MobilityData | Open [pull request with proposed solution](https://github.com/NABSA/gbfs/pull/331).|
| 2021 Q3 | MobilityData | Call for vote.|

### Icons & brand information (added in [v2.3-RC](https://github.com/NABSA/gbfs/releases/tag/v2.3-RC))
- Need: A way to represent brand and vehicle icons and color schemes. See [Issue #317](https://github.com/NABSA/gbfs/issues/317).
- Feature: Additions to system_information and vehicle_information to represent brand & vehicle identities.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q2 | MobilityData | Develop icons & brand proposal in [issue](https://github.com/NABSA/gbfs/issues/317).|
| 2021 Q3 | MobilityData | Open [pull request with proposed solution](https://github.com/NABSA/gbfs/pull/330).|
| 2021 Q3 | MobilityData | Call for vote.|

### Vehicle drop-off restrictions (added in [v2.3-RC](https://github.com/NABSA/gbfs/releases/tag/v2.3-RC))
- Need: A way to represent operating rules that require a shared vehicle to be dropped off at a specific location. See [Issue #270](https://github.com/NABSA/gbfs/issues/270). The solution for vehicle drop-off restrictions is connected to carsharing, so the vote will be opened earlier than most other changes.
- Feature: Ability to represent rules for free-floating, round-trip, station-based, and hybrid systems.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q2 | MobilityData | [Needs assessment](http://bit.ly/GBFS-drop-offs) for vehicle drop-off restrictions. |
| 2021 Q2 | MobilityData | Develop drop-off restrictions proposal in [issue](https://github.com/NABSA/gbfs/issues/270).|
| 2021 Q2 | MobilityData | Open [pull request with proposed solution](https://github.com/NABSA/gbfs/pull/329).|
| 2021 Q3 | MobilityData | Call for vote.|

### Station services and amenities (added in [v2.3-RC](https://github.com/NABSA/gbfs/releases/tag/v2.3-RC))
- Need: A way to represent more information about station characteristics and amenities. See [Issue #280](https://github.com/NABSA/gbfs/issues/280).
- Feature: Ability to represent information about stations, including if the station is a charging station, has a kiosk, etc.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q2 | MobilityData | [Needs assessment](http://bit.ly/GBFS-Station-Services) for station services. |
| 2021 Q3 | MobilityData | Develop station services proposal in [issue](https://github.com/NABSA/gbfs/issues/326).|
| 2021 Q3 | MobilityData | Open [pull request with proposed solution](https://github.com/NABSA/gbfs/pull/340).|
| 2021 Q3 | MobilityData | Call for vote.|

## Training & Resources

### GBFS guides
- Need: GBFS Stakeholders have requested audience-specific guidance related to various parts of the GBFS lifecycle (for example, requiring GBFS in policy or understanding the benefits of GBFS).
- Feature: MobilityData, in addition to ad-hoc articles to support understanding of new features, will create audience-specific documents to support the adoption of GBFS and to help improve the quality of GBFS data.

| 📅 | 👥 | 🛠️ |
| ------------- | ------------- | ------------- |
| 2021 Q2 | MobilityData | Guide for cities in the Americas on requiring GBFS (available in [English](https://bit.ly/gbfs-data-policy-guide-en), [Spanish](https://bit.ly/gbfa-data-policy-guide-sp), and [Portuguese](https://bit.ly/gbfs-data-policy-guide-pt)).|
| 2021 Q3 | MobilityData | Guide for cities in Europe on requiring GBFS (available in at least [English](https://bit.ly/gbfs-data-policy-guide-eur-en), [Spanish](https://bit.ly/gbfs-data-policy-guide-eur-es), [Portuguese](https://bit.ly/gbfs-data-policy-guide-eur-pt), and [French](https://bit.ly/gbfs-data-policy-guide-eur-fr)).|



