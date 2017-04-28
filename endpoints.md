## Users

This is a collection of endpoints that allows for fetching, creating, 
and manipulating things about users within the database.

    /api/v1/users/
    /api/v1/users/{id}/_change_password
    /api/v1/users/{id}/_status
    /api/v1/users/{id}/_login
    /api/v1/users/{id}/_logout
    /api/v1/users/{id}/_exists
    /api/v1/users/{id}


## Incidents

This is a collection of endpoints that allows for fetching, creating, 
and manipulating things about incidents within the database.  Additionally
the `_batch` endpoint is how the scraper(s) upload incident data from
the source to the database.

#### Endpoints

    /api/v1/incidents
    /api/v1/incidents/_batch
    /api/v1/incidents/{id}

#### Details

An incident will be issued a unique number from the dispatching entity. 
This unique number will stay with the incident, and will only exist for that
incident.  The status of the incident, however, may change over time ( see
"Incident Status Types" below ).

We record the change in status in a separate database table, and include that
information when a `GET` method is used on the `/api/v1/incidents` or on the
`/api/v1/incidents/{id}` end points.  An example response from a `GET` method
would look something like this:

    {
        "id": "",
        "creation_datetime": "",
        "scraped_datetime": "",
        "call_datetime": "",
        "last_update_datetime": "",
        "incident_type": "",
        "published_address": "",
        "decoded_address": {
            "valid": true,
            "address_1": "",
            "address_2": "",
            "city": "",
            "state": "",
            "zipcode": "",
            "lat": 47.123,
            "lng": -77.432,
        },
        "agency_long_name": "",
        "agency_short_name": "",
        "current_status": "ENROUTE",
        "status_changes: [
            {
                "datetime": "",
                "status": "DISPATCHED"
            },
            {
                "datetime": "",
                "status": "ENROUTE"
            }
        ]
    }


## Agencies

This is a collection of endpoints that allows for fetching, creating,
and manipulating things about agencies within the database.  Agencies are
the folks who get dispatched to a call.

    /api/v1/agencies
    /api/v1/agencies/{id}

#### Details

An agency has a few fields associated with it including name, location, 
type, and media files.  An example response from a `GET` method would 
look something like this:

    {
        "id": "",
        "name": "",
        "code": "",
        "address_1": "",
        "address_2": "",
        "city": "",
        "state": "",
        "zipcode": "",
        "description": "",
        "year_to_date_call_count": 0,
        "media": [
            {
                "name": "Audio Recording",
                "description": "",
                "type": "audio",
                "filename": "/media/{id}.mp3",
            },
            {
                "name": "Image",
                "type": "image",
                "filename": "/media/{id}.png",
            },
            {
                "name": "Video File",
                "type": "video",
                "filename": "/media/{id}.mp4",
            }
        ]
    }

## Incident Types

This is a collection of endpoints that allows for fetching, creating,
and manipulating things about incident types within the database.  Incident
types are the labels for the various incidents that are seen.  These include
things such as "Structure Fire" or "MVA - Roll over".

    /api/v1/incident_types
    /api/v1/incident_types/{id}

#### Description

Incident types are the different types of calls that come in.  Each incident will
have a unique ID, as well as a incident type.  We keep track of these different 
types of calls in their own table in the database, so statistics about incidents
are easier to produce.  An example response from a `GET` method would 
look something like this:
    
    {
        "id": "",
        "name": "",
        "description": "",
        "year_to_date_call_count": 0,
    }

## Incident Status Types

This is a collection of endpoints that allows for fetching, creating,
and manipulating things about incident types within the database.  This
is a collection of the possible status an incident can have.  This 
could include "DISPATCHED" or "ONSCENE".  These are updated periodically
depending on the status of the call.

    /api/v1/incident_statuses
    /api/v1/incident_statuses/{id}

#### Description

Incidents have their status change over time based on what is going on.
An incident may start at a status of "DISPATCHED", then move to "ENROUTE", and
finally "ONSCENE".  When a call is "CLOSED" it simply just doesn't show
up in the supply feed, so we set that manually.  An example response from 
a `GET` method would look something like this:

    {
        "id": "",
        "name": "",
        "description": "",
    }