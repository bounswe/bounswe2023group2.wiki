# Purpose
This document puts forward a proposed use of annotations in our system.
Once we decide on the structure, the requirements document will be updated accordingly.
# Use of Annotations 
We will have annotations produced by 
- user entry
- automatic data definition

## Annotations by user entry
### User functionality perspective
The system will support users to annotate on activities. Any user shall be able to "annotate on" activities (i.e. needs, resources, actions, events, emergencies)
Annotations will be of type:
- URLs
- Image/photo uploads
- Text notes

The user interface will provide a pop-up like functionality so that the user will be able to type and enter the values. 
From the user perspective annotating any event will be one step (optionally including URL, image end text note) but the system will store 3 annotation records.
### Data perspective
Annotations will persist on the system database in records of:
- Data fields referencing the system records
- Resulting annotation in json format string.

The backend will serve URLs in given structure with json structured annotation content.
The URL structure will be
\<root server address\>/Annotation/\<system-record-id>
eg. https://disasterresponse.org/Annotation/6564b3db342a6600d56d3ad2

### Backend APIs

API functions will be:

**/POST/annotations/need/6564b3db342a6600d56d3ad2**

Creates annotations for need for given ID, body providing annotation data. (URL, note, image)

**/DELETE/annotations/need/6564b3db342a6600d56d3ad2**

Deletes the annotations for the need for given ID.

**/DELETE/annotations/b3db342a6600d56d3eb26564**

Deletes the annotation record with given ID (ID is the system \_id for the annotation). Will only delete the specific annotation other annotations for the related activity will perceive.

**/GET/annotations/need/6564b3db342a6600d56d3ad2**

Retreives the annotations for need for given ID (URL, note, image URL)

**/GET/annotations/b3db342a6600d56d3eb26564**

Retreives the annotation with given ID (URL, note, image URL)

**/PATCH/annotations/b3db342a6600d56d3eb26564**

Updates the annotation with given ID. Body providing the annotation data (The annotation's type should be same as the provided data)

#### User details
Users and guests shall be able to annotate

Authorized users shall be able to delete the annotations created by themselves.

Users with specific roles shall be able to delete or update the annotations. (Update will change the username of the annotation to the updating user)

Authorized users shall be able to see the annotations.

### To be clear: UI functionalities

On the mobile and frontend, all UI about activities should provide "annotate on" and "see annotations" functions.

Annotations should not be embedded in the activity record screens.

## Automatic annotations

For needs and resources, on creation and update of specific fields the system will create automatic annotations for the activity.
- When a need or resource is created, wikidata will be used to provide terms relating to the item type. These will build the body of the automatic annotation.
- When the item type of a need or resource is updated, the automatic annotation process will be refreshed.

### User functionality perspective
Need and resource screens will provide the automatic annotations (like tags).

Users will not be able to update or delete these.
### Data perspective
Automatic annotations will be stored in a data domain different from the user annotations.
### Backend APIs

**/GET/annotations/auto/need/6564b3db342a6600d56d3ad2**

**/GET/annotations/auto/resource/6564b3db342a6600d56d3ad2**

Retrieves the automatic annotation for the given need (or resource )

### These APIs will be modified accordingly
CRUD functions about needs and resources will be modified to support the automatic annotation behaviour.

(Ürkmeyin genşler bu kısmı (da) bende)

### To be clear: UI functionalities

UI elements for needs and resources shall be modified/updated to include the automatic annotations (as tag like information fields)