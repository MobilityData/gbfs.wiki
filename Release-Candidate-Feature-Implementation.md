As described in the [GBFS governance](https://github.com/NABSA/gbfs#governance--overview-of-the-change-process),
when changes are made to the specification, the changes are placed into Release Candidate (RC) status. The changes remain in RC status pending implementation.
* **Implementation requirements are that at least 1 producer and 1 consumer implement the changes.**
* **The implementors MUST be stakeholders other than The Advocate (who opened the PR).**
* **Once implemented successfully, the change is merged into an official current release.**

To support this process and ensure it is as timely as possible, [MobilityData](https://www.mobilitydata.org) tracks implementation through one-on-one discussions and other stakeholder events and by examining GBFS datasets. To improve this tracking process, GBFS data producers and consumers are encouraged to add their organization here if they have implemented or are planning on implementing any of these release candidate changes. After votes are called, MobilityData will update this list to reflect organizations that included an implementation note in their vote.

Please [✏️  edit this page](https://github.com/NABSA/gbfs/wiki/Release-Candidate-Feature-Implementation/_edit) to add your organization.

## Release Candidate: [v2.3-RC2](https://github.com/NABSA/gbfs/blob/v2.3-RC2/gbfs.md)


### Feature: [v2.3-RC2 - Vehicle drop-off restrictions](https://github.com/NABSA/gbfs/pull/329)
Note: Revisions to this feature were passed in [Changes to return_types field #400](https://github.com/NABSA/gbfs/pull/400)

**Implementation Status:**
 
| Producer | Consumer |
| :----: | :----: |
|  ✅   |  ✅  |

**Potential Implementors** 
| Organization  | Product owner | Producer / Consumer | Notes | Implementation URL | 
| ------------- | ------------- | -------------  |------------- | ------------- |
| [Entur](https://entur.no/) |  [@testower](https://github.com/testower) | Producer & Consumer |Entur has implemented all fields as part of their aggregation service|[Consuming](https://api.entur.io/graphql-explorer/mobility) - [Producing](https://api.entur.io/mobility/v2/gbfs)| 
| [Communauto](https://communauto.com/) |  [@NicholasFrasie](https://github.com/NicolasFrasie) |Producer | [Communauto noted](https://github.com/NABSA/gbfs/pull/329#issuecomment-907075777) they would need to produce this data to support another proposal they have opened to [extend GBFS to support carsharing](https://github.com/NABSA/gbfs/pull/350).| |
| [Dott](https://ridedott.com/) | [@viestat](https://github.com/viestat) |  Producer| [Dott noted](https://github.com/NABSA/gbfs/pull/329#issuecomment-907262592) that they will not implement until a solution for ['parking spots for free-floating operators'](https://github.com/NABSA/gbfs/issues/332) by [adding new geofencing rules](https://github.com/NABSA/gbfs/pull/349) or via another solution.| |
| [Superpedestrian](https://www.superpedestrian.com/)  | [@ezmckinn](https://github.com/ezmckinn) | Producer | [Superpedestrian noted](https://github.com/NABSA/gbfs/pull/329#issuecomment-910862316) that, like Dott, they will not implement until a solution for ['parking spots for free-floating operators'](https://github.com/NABSA/gbfs/issues/332) by [adding new geofencing rules](https://github.com/NABSA/gbfs/pull/349) or via another solution.| |
| Your organization here? | | | | |




###  Feature: [v2.3-RC2 - Vehicle icons and brand information](https://github.com/NABSA/gbfs/pull/330) 

**Implementation Status:**

| Producer | Consumer |
| :----: | :----: |
|  ✅   |  ✅  |

**Potential Implementors** 
| Organization  | Product owner| Producer / Consumer | Notes | Implementation URL | 
| ------------- | -------------  | ------------- | ------------- | ------------- |
|[Google](https://developers.google.com/maps/) |[@kanagy](https://github.com/kanagy)| Consumer | [Google noted](https://github.com/NABSA/gbfs/pull/330#issuecomment-904196003) an intention to consume the new fields. | | 
| [Dott](https://ridedott.com/)|[@viestat](https://github.com/viestat)|Producer  |  [Dott noted](https://github.com/NABSA/gbfs/pull/330#issuecomment-907262537) they might implement in the future.| |
| [Entur](https://entur.no/) |  [@testower](https://github.com/testower) | Producer & Consumer |Entur has implemented all fields as part of their aggregation service|[Consuming](https://api.entur.io/graphql-explorer/mobility) - [Producing](https://api.entur.io/mobility/v2/gbfs)|
| [Spin](https://www.spin.app/)|[@ncancelliere](https://github.com/ncancelliere) |Producer |  [Spin noted](https://github.com/NABSA/gbfs/pull/330#issuecomment-910466395) they currently advertise some assets so will likely implement and updated feeds to match the change.| |
| [Superpedestrian](https://www.superpedestrian.com/) |[@ezmckinn](https://github.com/ezmckinn)| Producer |[Superpedestrian noted](https://github.com/NABSA/gbfs/pull/330#issuecomment-910854182) that they will implement the change. | |
| Your organization here? | | | | |


### Feature: [v2.3-RC2 Reserve time for vehicle types](https://github.com/NABSA/gbfs/pull/331)

**Implementation Status:**
 
| Producer | Consumer |
| :----: | :----: |
|  ✅   |  ✅  |

**Potential Implementors** 
| Organization  | Product owner | Producer / Consumer | Notes | Implementation URL | 
| ------------- | ------------- | -------------  |------------- | ------------- |
| [Nextbike](https://www.nextbike.net/) |[@nbdh](https://github.com/nbdh) |Producer  | [Nextbike noted](https://github.com/NABSA/gbfs/pull/331#issuecomment-906411430) that they will likely implement the change while implementing `vehicle_types.json`.  | |
| [Entur](https://entur.no/) |  [@testower](https://github.com/testower) | Producer & Consumer |Entur has implemented all fields as part of their aggregation service|[Consuming](https://api.entur.io/graphql-explorer/mobility) - [Producing](https://api.entur.io/mobility/v2/gbfs)|
| Your organization here? |  |  |  | |

### Feature: [v2.3-RC2 - Add pricing plans to vehicle types](https://github.com/NABSA/gbfs/pull/335)

**Implementation Status:**
 
| Producer | Consumer |
| :----: | :----: |
|  ✅   |  ✅  |

**Potential Implementors** 
| Organization  | Product owner | Producer / Consumer | Notes | Implementation URL | 
| ------------- | ------------- | -------------  |------------- | ------------- |
|[Google](https://developers.google.com/maps/) |[@kanagy](https://github.com/kanagy) | Consumer |[Google noted](https://github.com/NABSA/gbfs/pull/335#issuecomment-904194484) they will implement it for docked systems where `free_bike_status.json` is otherwise unnecessary.| |
| [Entur](https://entur.no/) |  [@testower](https://github.com/testower) | Producer & Consumer |Entur has implemented all fields as part of their aggregation service|[Consuming](https://api.entur.io/graphql-explorer/mobility) - [Producing](https://api.entur.io/mobility/v2/gbfs)|
|[Donkey Republic](https://www.donkey.bike/) | |Producer | Donkey Republic has added implemented this change. | [Donkey Republic vehicle_types ](https://stables.donkey.bike/api/public/gbfs/2/donkey_ge/fr/vehicle_types.json)|
| [PBSC](https://www.pbsc.com/)| |Producer| PBSC has implmented `default_pricing_plan_id | [PBSC vehicle_types](https://saguenay.publicbikesystem.net/operation/customer/gbfs/v2/en/vehicle_types)|
| Your organization here? |  |  |  | |

### Feature: [v2.3-RC2 - Fields for terms and privacy policy](https://github.com/NABSA/gbfs/pull/336)

**Implementation Status:**
 
| Producer | Consumer |
| :----: | :----: |
|  ✅   |  ✅  |

**Potential Implementors** 
| Organization  | Product owner | Producer / Consumer | Notes | Implementation URL | 
| ------------- | ------------- | -------------  |------------- | ------------- |
|[Nextbike](https://www.nextbike.net/)|[@nbdh](https://github.com/nbdh) | Producer | [Nextbike noted](https://github.com/NABSA/gbfs/pull/336#issuecomment-906403287) that they will add the fields to their feeds.| |
| [BCycle]()|[@cait32](https://github.com/cait32) | Producer |  [BCycle noted](https://github.com/NABSA/gbfs/pull/336#issuecomment-910447586) they will the field to their feeds.| |
| [Spin](https://www.spin.app/)|[@ncancelliere](https://github.com/ncancelliere) | Producer |  [Spin noted](https://github.com/NABSA/gbfs/pull/336#issuecomment-910477560) they will likely add the fields to their feeds.| |
| [Superpedestrian](https://www.superpedestrian.com/)|[@ezmckinn](https://github.com/ezmckinn) | Producer | [Superpedestrian noted](https://github.com/NABSA/gbfs/pull/336#issuecomment-910842590) that they will add the fields to their feeds. | |
| [Dott](https://ridedott.com/)|[@viestat](https://github.com/viestat) | Producer |  [Dott noted](https://github.com/NABSA/gbfs/pull/336#issuecomment-907262365) they could implement in the future.| |
| [Entur](https://entur.no/) |  [@testower](https://github.com/testower) | Producer & Consumer |Entur has implemented all fields as part of their aggregation service|[Consuming](https://api.entur.io/graphql-explorer/mobility) - [Producing](https://api.entur.io/mobility/v2/gbfs)|
 | Your organization here?| | | | |


### Feature: [v2.3-RC2 - Designate stations that support vehicle charging](https://github.com/NABSA/gbfs/pull/340)

**Implementation Status:**
 
| Producer | Consumer |
| :----: | :----: |
|   ✅  |   ✅  |

**Potential Implementors** 
| Organization  | Product owner | Producer / Consumer | Notes | Implementation URL | 
| ------------- | ------------- | -------------  |------------- | ------------- |
|[Nextbike](https://www.nextbike.net/)|[@nbdh](https://github.com/nbdh) | Producer | [Nextbike noted](https://github.com/NABSA/gbfs/pull/340#issuecomment-906432077) that they will add the field to their feeds.| |
| [Entur](https://entur.no/) |  [@testower](https://github.com/testower) | Producer & Consumer |Entur has implemented all fields as part of their aggregation service|[Consuming](https://api.entur.io/graphql-explorer/mobility) - [Producing](https://api.entur.io/mobility/v2/gbfs)| 
| Your organization here?| | | | |

Extending vehicle_types.json
### Feature: [v2.3-RC2 - Extending vehicle_types.json](https://github.com/NABSA/gbfs/pull/370)

**Implementation Status:**
 
| Producer | Consumer |
| :----: | :----: |
|  ✅   |  ✅  |

**Potential Implementors** 
| Organization  | Product owner | Producer / Consumer | Notes | Implementation URL | 
| ------------- | ------------- | -------------  |------------- | ------------- |
| [Superpedestrian](https://www.link.city/) | [ezmckinn](https://github.com/ezmckinn) | Producer | [Superpedestrian](https://www.link.city/) has added `scooter_seated` and `scooter_standing`| [vehicle_types.json](https://mds.linkyour.city/gbfs/us_md_baltimore/vehicle_types.json)|
| [Entur](https://entur.no/) |  [@testower](https://github.com/testower) | Producer & Consumer |Entur has implemented all fields as part of their aggregation service|[Consuming](https://api.entur.io/graphql-explorer/mobility) - [Producing](https://api.entur.io/mobility/v2/gbfs)|
| Your organization here?| | | | |

### Feature: [v2.3-RC2 - Carsharing extension](https://github.com/NABSA/gbfs/pull/350)

**Implementation Status:**
 
| Producer | Consumer |
| :----: | :----: |
|  ✅   |  ✅  |

**Potential Implementors** 
| Organization  | Product owner | Producer / Consumer | Notes | Implementation URL | 
| ------------- | ------------- | -------------  |------------- | ------------- |
| [Entur](https://entur.no/) |  [@testower](https://github.com/testower) | Producer & Consumer |Entur has implemented all fields as part of their aggregation service|[Consuming](https://api.entur.io/graphql-explorer/mobility) - [Producing](https://api.entur.io/mobility/v2/gbfs)|
| Your organization here?| | | | |



### Feature: [v2.3-RC2 - Add optional station_parking rule to geofencing_zones.json ](https://github.com/NABSA/gbfs/pull/349)

**Implementation Status:**
 
| Producer | Consumer |
| :----: | :----: |
|  ✅   |  ✅  |

**Potential Implementors** 
| Organization  | Product owner | Producer / Consumer | Notes | Implementation URL | 
| ------------- | ------------- | -------------  |------------- | ------------- |
| [Tier](https://www.tier.app/en/) | [tadam313](https://github.com/tadam313) | Producer | Tier [expressed interest](https://github.com/NABSA/gbfs/pull/349#issuecomment-947656620) in implementing. | |
| [Entur](https://entur.no/) |  [@testower](https://github.com/testower) | Producer & Consumer |Entur has implemented all fields as part of their aggregation service|[Consuming](https://api.entur.io/graphql-explorer/mobility) - [Producing](https://api.entur.io/mobility/v2/gbfs)|
| Your organization here?| | | | |
<hr />

##  [ v3.0-Draft (future version)](https://github.com/NABSA/gbfs/gbfs.md)
The following items have passed through the voting process and will be included in the next MAJOR version.

### Feature: [v3.0-Draft - Change to OSM opening_hours format for times and dates](https://github.com/NABSA/gbfs/pull/328)

**Implementation Status:**
 
| Producer | Consumer |
| :----: | :----: |
|  ❌  |  ❌  |

**Potential Implementors** 
| Organization  | Product owner | Producer / Consumer | Notes | Implementation URL | 
| ------------- | ------------- | -------------  |------------- | ------------- |
| Your organization here?| | | | |

### Feature: [v3.0-Draft - Required rotation of deeplinks vehicle identifier](https://github.com/NABSA/gbfs/pull/247)

**Implementation Status:**
 
| Producer | Consumer |
| :----: | :----: |
|  ❌  |  ❌  |

**Potential Implementors** 
| Organization  | Product owner | Producer / Consumer | Notes | Implementation URL | 
| ------------- | ------------- | -------------  |------------- | ------------- |
|[Google](https://developers.google.com/maps/) |[@kanagy](https://github.com/kanagy) | Consumer |[Google noted](https://github.com/NABSA/gbfs/pull/247#issuecomment-982157074) they will use whatever links are present in the feed.| |
| Your organization here?| | | | |
<!---
Feature Template
### Feature: [vx.x]()

**Implementation Status:**
 
| Producer | Consumer |
| :----: | :----: |
|  ❌  |  ❌  |

**Potential Implementors** 
| Organization  | Product owner | Producer / Consumer | Notes | Implementation URL | 
| ------------- | ------------- | -------------  |------------- | ------------- |

--->