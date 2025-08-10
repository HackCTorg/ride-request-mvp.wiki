### Explanation Of Wireframes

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