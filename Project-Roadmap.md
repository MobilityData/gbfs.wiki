<details>
  <summary>This page has been archived</summary>

👋 &nbsp; [MobilityData](https://mobilitydata.org/) created this space for you to share your big picture plans and to see ours.
## Get Involved
This road map has been developed based on feedback we have received from the GBFS community and shared mobility industry. If there are features or changes that you think should be part of this roadmap we'd like to hear about them.
**GBFS is an open project and we value your input.** <br />
If you would like to contribute to the project please get in touch with us at [sharedmobility@mobilitydata.org](mailto:sharedmobility@mobilitydata.org) to coordinate contribution.
***

### 2022 Roadmap 
(subject to change) - *Updated March 2022* <br />
This is meant to be a list of major features, changes and other work coming up in the near future. For past GBFS features, see the [Complete Version History](https://github.com/NABSA/gbfs/wiki/Complete-Version-History).

# Specification
Planned improvements to the GBFS specification. After major extensions in 2020 and 2021, we anticipate 2022 to be more focused on simplifying and clarifying existing functionality, alongside a small number of specification enhancements.

### Releases
| 📅 | 👥 | 🛠️ | 📝 |
| ------------- | ------------- | ------------- |------------- |
| 2022 Q1 | MobilityData | MINOR Release Candidate: [v2.3-RC2](https://github.com/NABSA/gbfs/releases/tag/v2.3-RC2) |  ✅ &nbsp; *Release candidate completed Jan 31, '22*. Under the terms of the [governance](https://github.com/NABSA/gbfs/blob/master/README.md#governance--overview-of-the-change-process), this release candidate will become the official current release when each of the changes have been implemented by at least 1 producer and 1 consumer. |
| 2022 Q2 | MobilityData | MINOR Release [v2.3](https://github.com/NABSA/gbfs/releases/tag/v2.3) |  ✅ &nbsp; *Official release, April 5, '22*.  |
| 2022 Q3 | MobilityData | MAJOR Release Candidate: v3.0 | A number of breaking changes have been approved via the voting process for this release. Additional proposals may be incorporated into v3.0 before a release candidate is completed. [List of v3.0 PRs](https://github.com/NABSA/gbfs/pulls?q=is%3Apr+label%3Av3.0-RC) |
***

### Extensions:
#### Geofencing
- Need: Current geofencing representation through `geofencing_zones.json` is not consistent across producers and consumers. The specification itself is insufficient to industry needs for geofencing, and the documentation is not sufficiently clear. See [Issue #404](https://github.com/NABSA/gbfs/issues/404)
- Feature: A proposal for improved representation and documentation of geofencing.

| 📅 | 👥 | 🛠️ |📝 |
| ------------- | ------------- | ------------- | ------------- |
| 2021 Q4 | MobilityData | Based on community feedback, MobilityData will document concerns and propose a potential solution. | Discussion in Issue [#404 ](https://github.com/NABSA/gbfs/issues/404)|
| 2022 Q2/Q3 | MobilityData | MobilityData will solicit additional feedback to refine the proposal.| *in progress*|

#### Internationalization of free-form text fields
- Need: A way to represent free-form text fields in a language-relevant manner with as little redundancy and overhead as possible for producers and consumers. See [Issue #262](https://github.com/NABSA/gbfs/issues/262).
- Feature: A method for internationalization of relevant fields without a need to publish full feeds in each language.

| 📅 | 👥 | 🛠️ |📝 |
| ------------- | ------------- | ------------- | :-----: |
| 2021 Q4 | MobilityData | [Needs assessment](https://github.com/NABSA/gbfs/issues/262#issuecomment-967238345) for internationalization of free-form text fields. | ✅ &nbsp;*completed* |
| 2022 Q3 | MobilityData | Develop proposal| *planned* |

#### Geographies endpoint
- Need: A simpler, more standardized way to discover GBFS datasets and catalog them for consumption. See [Issue #306](https://github.com/NABSA/gbfs/issues/306).
- Feature: A new GBFS endpoint that provides a comprehensive list of autos-discovery files for each system where a provider publishes GBFS.

| 📅 | 👥 | 🛠️ | 📝 |
| ------------- | ------------- | ------------- | :-----: | 
| 2021 Q4 | MobilityData | Needs assessment for geographies endpoint, including [proposed solution](https://github.com/NABSA/gbfs/issues/306#issuecomment-924282485).| ✅ &nbsp;*completed* |
| 2022 Q3 | MobilityData | Open pull request with proposed solution.| *planned* |
# Tools

### GBFS dataset catalog
- Need: The reliability and completeness of [systems.csv](https://github.com/NABSA/gbfs/blob/master/systems.csv) needs improvement for it to provide value for data consumers. 
- Feature: With the release of the GBFS validator, the validation of systems.csv catalog listings can be automatically shown. To determine if systems.csv is the most effective tool for the community's use, MobilityData will conduct a needs assessment.

| 📅 | 👥 | 🛠️ | 📝 |
| ------------- | ------------- | ------------- | ------------- |
| 2022 Q3 | MobilityData | See validation results of datasets in dataset catalog.| *planned* |
| 2022 Q3 | MobilityData | Needs analysis for future of systems.csv.| *planned* |

### GBFS validator
- Need: With the GBFS validator released and already in use by many community members, the validator (and the JSON schemas it is directly linked to) need to remain up-to-date and able to be better integrated into data pipelines. In addition, the benefits of the validator could be experienced more broadly with the direct connection to the system catalog.
- Feature: Update the JSON schemas and validator to reflect v2.3-RC2. Link validation results directly to systems listed in [systems.csv](https://github.com/NABSA/gbfs/blob/master/systems.csv). Allow the validator to be used as a command line tool.

| 📅 | 👥 | 🛠️ | 📝 |
| ------------- | ------------- | ------------- | ------------- |
| 2022 Q1 | MobilityData | JSON schema & validator updated to reflect v2.3-RC2.| ✅ &nbsp;*completed* |
| 2022 Q2 | MobilityData | JSON schema & validator updated to reflect v2.3.| ✅ &nbsp;*completed* |
| 2022 Q3 | MobilityData | Allow for validator to be used as a command line tool.| *planned* |



# Documentation, Training & Resources
### Documentation overhaul
- Need: Documentation supporting improved understanding and implementation of GBFS is spread across several mediums (videos, articles, in-spec documentation, wikis, slide decks, guides) and locations (GitHub, Medium, MobilityData.org, gbfs.mobilitydata.org, publicly available Google folders, recording links on external sites), and current documentation and training is not comprehensive. 
- Feature: As MobilityData re-designs our existing GBFS resource center and brings our training resources up-to-date with the most recent versions, we will develop an integrated workplan for updating each resource/topic.

| 📅 | 👥 | 🛠️ | 📝 |
| ------------- | ------------- | ------------- | ------------- |
| 2022 Q1 | MobilityData | MobilityData will identify existing resources, gaps in the resources, and the most appropriate home for each resource.| ✅ &nbsp;*completed*|
| 2022 Q1/Q2 | MobilityData | MobilityData will create workplans for individual documentation improvement projects.| *in progress* |

</details>

**The Project Roadmap is now available on [gbfs.org](https://gbfs.org/roadmap/)**.