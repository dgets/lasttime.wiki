The _**recadm**_ app handles the recording of substance administrations, as well as viewing and editing the details of specific administrations.  At this time the administrations are not available on a per-substance basis; this will be going into the issues as functionality to add for the next release version.

The following views are available:
* **index** - shows a paginated listing of administrations for the current user, sorted from the most recent to the latest; selecting any one of the administrations will redirect to the **detail** view for the particular administration
* **details** - shows all of the tabulated details regarding the particular administration; also provides a link to the **edit_admin** view if these details need to be changed
* **edit_admin** - brings up a form pre-populated with the existing administration's information and gives the ability to change fields and save those changes
* **add_entry** - handles recording the details of a new administration of whatever substance
