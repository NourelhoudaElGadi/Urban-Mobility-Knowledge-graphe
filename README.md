
**Urban Mobility Knowledge Graph – Version 1.1.0**

The Urban Mobility Ontology is a modular OWL/RDF ontology designed to model urban mobility and public transport systems, with a particular focus on demand-responsive transport (DRT). It integrates passenger mobility demand, public transport supply (GTFS), urban infrastructure, and disruptive events within a unified semantic framework.

Version 1.1.0 provides instantiated data for the La Rochelle area, France.

**Simulated Data**

The booking data included in this release are simulated and were designed to reflect the characteristics of real-world demand-responsive transport data, which are confidential and therefore not included. All customers, passengers, drivers, shuttles, bookings, trips, and rides represented in the DRT module are fictional.

Disruptive events and their associated impacts are also simulated and do not correspond to actual incidents.

Public transport stops, the public transport network, and urban infrastructure are based on real-world data.

**Modules and Files**

**1. Demand-Responsive Transport (DRT) Module — DRT_instances_sim.rdf (simulated data)**

This core module represents passenger mobility demand and its relationship with the organization of demand-responsive transport services operated by autonomous shuttles. Each request is characterized by spatial, temporal, and individual constraints, including pickup and drop-off locations, departure and arrival time constraints, travel duration, and accessibility requirements. The module distinguishes between customers making bookings, associated passengers, individual trips, and operated rides.

**2. GTFS Service Module — GTFS_instances.rdf**

This module represents scheduled and flexible public transport services in accordance with the General Transit Feed Specification (GTFS). It includes the Yélo public transport network in La Rochelle, comprising 86 routes, 5,086 trips, 1,518 stops, and 133,993 stop times, as well as stops dedicated to demand-responsive transport services.

**3. Urban Infrastructure Module — Urban_Infrastructure_instances.rdf**

This module describes the urban environment in which transport services operate at three levels of spatial granularity: micro (street level), meso (neighborhood level), and macro (municipality level).

It includes 19,619 buildings, 8,124 road segments, 3,562 intersections, 2,385 streets, 24 neighborhoods, and 8 municipalities, as well as roundabouts, road markings, traffic signs, and parking areas.

**4. Events and Impacts Module — Events.rdf (simulated data)**

This module represents disruptive events that may affect urban transport services and their associated impacts. It includes simulated road closures, traffic accidents, roadworks, vehicle breakdowns, barriers, and security incidents, together with their impacts on road segments and public transport stops.

**5. Reused Ontologies**

Sem_Event.rdf — Simple Event Model (SEM)

transportdisruption.owl — Transport Disruption Ontology

geo.rdf — GeoSPARQL 1.1

owltime.rdf — OWL-Time

**License and Data Sources**

This dataset is distributed under the Open Database License (ODbL) 1.0.

It incorporates data derived from the following sources:

OpenStreetMap (© OpenStreetMap contributors, ODbL);

Yélo public transport network GTFS feed, available through transport.data.gouv.fr (ODbL);

IGN BD TOPO (Open Licence 2.0).

**The reused ontologies remain subject to their respective licensing terms:**

OWL-Time: CC BY 4.0;

GeoSPARQL: OGC License;

Transport Disruption Ontology: LGPL 2.1;

Simple Event Model: © 2009 VU Semantic Web Group.

**Documentation**

Ontology documentation: https://w3id.org/urbanmobility/
