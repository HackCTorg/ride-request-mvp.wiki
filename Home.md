## Welcome to the ride-request-mvp wiki!

### Common concepts

We'll refer to the overall system being created as the "Ride Request MVP" or RRM. The [data model](https://github.com/HackCTorg/ride-request-mvp/blob/main/artifacts/EASTCONN-MVP-2025-Full-Data-Model.pdf) for the RRM is our primary guide, as it reflects the entity relationships and the process of entering a ride request, allocating resources for the ride, and monitoring status while fulfilling the ride request. The communities of stakeholders and the intersecting user groups they belong to are defined in the [communities diagram](https://github.com/HackCTorg/ride-request-mvp/blob/main/artifacts/EASTCONN-MVP-2025-Communities-Diagram.png).

In order to have a common language framework about rides in general, we created the "diagram of a ride" below. It primarily assumes the perspective of the transportation provider and driver.

![Diagram of driver path](https://github.com/HackCTorg/ride-request-mvp/blob/main/artifacts/EASTCONN-MVP-2025-Driver-Path-Map.png)

As you can see, the ride start (1) is at the transportation provider motor pool. The "pickup location" (2) is the origin of the rider. The "dropoff location" (3) is the destination of the rider. If for some reason this were a one-way trip, the ride would be completed and the driver would return to base (solid red line); however, the overwhelming majority of rides will be roundtrip, so at the return time "roundtrip return" begins (3a) at the dropoff location, and "roundtrip complete" happens (3b) at the pickup location. The ride then completes when the driver returns(4) to motor pool.

### RRM Web Application Pages / Screens

The most complex web app pages are defined as process wireframes, and some screen use a common "autocomplete" component which allows for a text search for a particular record in a table and displays a list of results that the user can select a record from. There is similar functionality with adding relationships between service users, however the dialog box for service user relationships will also need to include permissions settings such as whether they receive copies of rider notifications and whether they have the ability to reply to SMS on behalf of the rider (see "Service User Relationships" in the data model).

A selection of screens are not provided as wireframes as they only need to be framework / ORM generated CRUD pages (Create, Read, Update, Delete). The list of these screens, named by function and by how they relate to tables in the data model, is below:

* CRUD Service User Roles
* CRUD Organizations
* CRUD Service Provider Roles
* CRUD Service Provider (Ride Request App User Table)
* CRUD Ride Status
* CRUD Ride Request Status
* CRUD Accessibility Feature Types

The primary example of an autocomplete dialog box is for "Location search" and is shown in the upper right corner of the [data model](https://github.com/HackCTorg/ride-request-mvp/blob/main/artifacts/EASTCONN-MVP-2025-Full-Data-Model.pdf). When adding locations via a CRUD page, a user should be able to search for the location first to prevent double entry.

* CRUD Location (wireframe not provided)

In addition to being able to use an autocomplete dialog box to search for a particular vehicle by Fleet ID, vehicles will be able to have one or more Vehicle Accessibility features added to them (checkbox or multi-select).

* CRUD Vehicles (wireframe not provided)
