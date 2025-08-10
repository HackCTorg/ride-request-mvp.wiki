## Welcome to the ride-request-mvp wiki!

We'll refer to the overall system being created as the "Ride Request MVP" or RRM. The [data model](https://github.com/HackCTorg/ride-request-mvp/blob/main/artifacts/EASTCONN-MVP-2025-Full-Data-Model.pdf) for the RRM is our primary guide, as it reflects the entity relationships and the process of entering a ride request, allocating resources for the ride, and monitoring status while fulfilling the ride request. The communities of stakeholders and the intersecting user groups they belong to are defined in the [communities diagram](https://github.com/HackCTorg/ride-request-mvp/blob/main/artifacts/EASTCONN-MVP-2025-Communities-Diagram.png).

In order to have a common language framework about rides in general, we created the "diagram of a ride" below. It primarily assumes the perspective of the transportation provider and driver.

![Diagram of driver path](https://github.com/HackCTorg/ride-request-mvp/blob/main/artifacts/EASTCONN-MVP-2025-Driver-Path-Map.png)

As you can see, the ride start (1) is at the transportation provider motor pool. The "pickup location" (2) is the origin of the rider. The "dropoff location" (3) is the destination of the rider. If for some reason this were a one-way trip, the ride would be completed and the driver would return to base (solid red line); however, the overwhelming majority of rides will be roundtrip, so at the return time "roundtrip return" begins (3a) at the dropoff location, and "roundtrip complete" happens (3b) at the pickup location. The ride then completes when the driver returns(4) to motor pool.

### RRM Web Application Pages / Screens

Multiple screens are not provided as wireframes as they only need to be framework / ORM generated CRUD pages (Create, Read, Update, Delete). The name list of these screens by function, as related to the tables in the data model, is below:

* Add/Edit Service User Roles
* Add/Edit Organizations
* Add/Edit Service Provider Roles
* Add/Edit Service Provider (Ride Request App User Table)
* Add/Edit Ride Status
* Add/Edit Ride Request Status
