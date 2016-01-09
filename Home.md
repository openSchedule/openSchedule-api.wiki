# openSchedule-api

## Changelog

## Unsorted list of features
- Create date poll
	- Date characteristics
		- Title (required)
		- Description (optional)
		- Feature for adding custom characteristics?
- Usage of general service with or without registration
- Registration
	- comfortable view of all polls 
	- via
		- e-mail
		- openid 
- Initation 
	- uri
		- */events/<event_id>?participant=<participant_id>
		- Non-editable version withouth participant_id parameter
	- shipment
		- e-mail
		- messanger
		- e-mail / messanger id is used for clear participant id generation

## API
- events/
	- <event_id>/
		- ?participant=<participant_id>
		- participants/
			- <participant_id>
- users/
	- <user_id>/
		- events
		- settings
		- notifications

### Events

| Action | Path                      | Controller#Action | Description                                                      |
|--------|---------------------------|-------------------|------------------------------------------------------------------|
| GET    | events/                   | TBD               | Returns all events                                               |
| GET    | events/:id                | TBD               | Returns a specific event                                         |
| POST   | events/                   | TBD               | Creates new event                                                |
| PUT    | events/:id                | TBD               | Updates a specific event                                         |
| DELETE | events/:id                | TBD               | Deletes a specific event                                         |
| GET    | events/:id/users/         | TDB               | Returns all invited users                                        |
| POST   | events/:id/users/         | TDB               | Invites new user                                                 |
| DELETE | events/:id/users/         | TDB               | Removes an invited user                                          |
| GET    | events/:id/users/:user_id | TDB               | Returns selected options of a single user for the specific event |


#### Data definitions

##### Class: Event

###### Json

```json=
{
	"id" : 			"<id>"
	"title" :		"<title>",
	"type" :		"time_event",
	"description" :	"<description>",
	"options" : 	[
						"2007-08-31T16:00+00:00",
						"2008-08-31T16:00+00:00", 
						"2009-08-31T16:00+00:00"
					],
	"users" :		[
 						"<user_id>",
						"<user_id>",
						"<user_id>"
 					]
}
```

###### Members Summary

| Modifier and Type | Field and Description |
|-------------------|-----------------------|
| int               | mId                   |
| String            | mTitle                |
| Enum              | mType                 |
| String            | mDescription          |
| []                | mOptions              |
| []                | mUsers                |

###### Method Summary

| Modifier and Type | Method           | Description |
|-------------------|------------------|-------------|
| int               | getId()          |             |
| String            | getTitle()       |             |
| Enum              | getType()        |             |
| String            | getDescription() |             |
| []                | getOptions()     |             |
| []                | getUsers()       |             |


##### Class: User

###### Json

```json=
{
	"id" : 					"<id>"
	"email" : 				"<email>", 
	"first_name" : 			"<firstname>", 
	"last_name" : 			"<lastname>", 
	
	"email_notifications": 	"<yes/no>"
	
}
```

###### Members Summary

| Modifier and Type | Field and Description |
|-------------------|-----------------------|
| int               | mId                   |
| String            | mEmail                |
| String            | mFirstName            |
| String            | mLastName             |
| boolean           | mEmailNotifications   |

###### Method Summary

| Modifier and Type | Method                   | Description |
|-------------------|--------------------------|-------------|
| int               | getId()                  |             |
| String            | getEmail()               |             |
| String            | getFirstName()           |             |
| String            | getLastName()            |             |
| boolean           | sendEmailNotifications() |             |


#### Controller definitions

##### Controller: EventsController

###### Method Summary

| Modifier and Type | Method                   | Description |
|-------------------|--------------------------|-------------|
| Event[]           | getAllEvents()           |             |
| Event             | getEventById(int id)     |             |











