As described in the [GBFS governance process](https://github.com/NABSA/gbfs#governance--overview-of-the-change-process):
When a vote passes, the change is placed into Release Candidate (RC) status. The change remains in RC status pending implementation.
* Implementation requirements are that at least 1 producer and 1 consumer implement the changes.
* The implementors MUST be stakeholders other than The Advocate.
* Once implemented successfully, the change is merged into an official current release.

To support this process and ensure it is as timely as possible, MobilityData tracks implementation through one-on-one discussions and other stakeholder events and by examining GBFS datasets. To improve this tracking process, GBFS data producers and consumers are encouraged to add their organization here if they have implemented or are planning on implementing any of these release candidate changes. After votes are called, MobilityData will update this list to reflect organizations that included an implementation note in their vote.

Please [✏️  edit this page](https://github.com/NABSA/gbfs/wiki/Release-candidate-file-and-field-implementation-needs/_edit) to add your organization.

List of main point of contacts for the product roadmap:
| Release candidate field or file | Organization | Product owner | Notes |
| ------------- | ------------- | ------------- | ------------- |
| [Vehicle drop-off restrictions](https://github.com/NABSA/gbfs/pull/329) | [Entur](https://entur.no/) | [@testower](https://github.com/testower) | [Entur noted](https://github.com/NABSA/gbfs/pull/329#issuecomment-904502170) they would consume this data in their aggregation services|
| [Vehicle drop-off restrictions](https://github.com/NABSA/gbfs/pull/329) | [Communauto](https://communauto.com/) | [@NicholasFrasie](https://github.com/NicolasFrasie) | [Communauto noted](https://github.com/NABSA/gbfs/pull/329#issuecomment-907075777) they would need to produce this data to support another proposal they have opened to [extend GBFS to support carsharing](https://github.com/NABSA/gbfs/pull/350)| 
| [Vehicle drop-off restrictions](https://github.com/NABSA/gbfs/pull/329) | [Dott](https://ridedott.com/) | [@viestat](https://github.com/viestat) | [Dott noted](https://github.com/NABSA/gbfs/pull/329#issuecomment-907262592) that they will not implement until a solution for ['parking spots for free-floating operators'](https://github.com/NABSA/gbfs/issues/332) by [adding new geofencing rules](https://github.com/NABSA/gbfs/pull/349) or via another solution.|
| [Vehicle drop-off restrictions](https://github.com/NABSA/gbfs/pull/329) | [Superpedestrian](https://www.superpedestrian.com/) | [@ezmckinn](https://github.com/ezmckinn) | [Superpedestrian noted](https://github.com/NABSA/gbfs/pull/329#issuecomment-910862316) that, like Dott, they will not implement until a solution for ['parking spots for free-floating operators'](https://github.com/NABSA/gbfs/issues/332) by [adding new geofencing rules](https://github.com/NABSA/gbfs/pull/349) or via another solution.|