## Explanation Of Wireframes

The most complex web app pages are defined as process wireframes, and some screens use a common "autocomplete" component which allows for a text search for a particular record in a table and displays a list of results that the user can select a record from. There is similar functionality with adding parent/child record relationships between service users, however the dialog box for service user relationships will also need to include permissions settings such as whether the child users receive copies of parent rider notifications and whether child users have the ability to reply to SMS on behalf of the parent rider user (see "Service User Relationships" in the data model). In the context of this application and the data model, "service users" should be considered end users who primarily interact with the system via SMS; "service providers" are effectively the users (user table) of the web application and are the ones who would interact with wireframes / web app screens - people such as "EASTCONN Staffer" and "Dispatcher".

### [Service User Flow](https://github.com/HackCTorg/ride-request-mvp/blob/main/artifacts/EASTCONN-MVP-2025-Wireframe-Service-User-Forms-Flow.pdf)

This flow follows the high level process of an EASTCONN staffer receiving a phone call from a service user and entering in all the necessary information about that user including relationships to other service users and permissions needed.

### [Ride Request Flow](https://github.com/HackCTorg/ride-request-mvp/blob/main/artifacts/EASTCONN-MVP-2025-Wireframe-Ride-Request-Flow.pdf)

This flow follows the high level process of an EASTCONN staffer receiving a phone call from a service user and creating a ride request for them in the system.

### [Service Provider (Ride Management) Flow](https://github.com/HackCTorg/ride-request-mvp/blob/main/artifacts/EASTCONN-MVP-2025-Wireframe-Full-Service-Provider-Flow.pdf)

This is the most complex of all flows as it follows the full journey of fulfilling a ride request. The Dispatcher user has a dashboard, can assign driver and vehicle to the ride request, and can monitor ride status as the ride progresses. A middleware component called the "DispatchBot" handles scheduled and responsive automated notifications sent via SMS and uses also some hardcoded timing logic to prompt for confirmations from users.

***

### Additional Screens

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