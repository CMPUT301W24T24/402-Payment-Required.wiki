Project Part 3

## Addressing TA Feedback
Pushed some of the User stories to the final checkpoint instead of mid-way

## Javadoc
https://github.com/CMPUT301W24T24/402-Payment-Required/blob/main/doc/index.html

## Backlog
Found in "Issues" tab

## Sprint Planning + Review
[Weekly Sprint](https://github.com/CMPUT301W24T24/402-Payment-Required/wiki/Project-Planning#weekly-sprint)

## Storyboard
![Storyboard (2)](https://github.com/CMPUT301W24T24/402-Payment-Required/assets/99107346/968f079f-fe10-4c26-bb59-93d205dbc6ff)


## Mockup
![Storyboard (1)](https://github.com/CMPUT301W24T24/402-Payment-Required/assets/99107346/696e109b-721d-4946-ad44-7ef89d40edc8)


## UML
![UML](https://github.com/CMPUT301W24T24/402-Payment-Required/assets/118462413/5a7f1e9f-3354-4aaa-a6f5-01dfabf45261)


## CRC Cards

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| User  | Is fetched by Database  | Database  |
|   | Stored in UserList  | UserList  |
|   | Is stored globally  | QRCheckInApplication  |
|   | Interacts with the app  | MainActivity  |
|   | Checks into an event  | Event  |
|   | Can enable/disable geolocation tracking  |   |
|   | Can hold admin privileges  |   |
|   | Can update their profile picture  |   |
|   | Can update their personal information  |   |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| UserList  | Stores users  | User  |
|   | Contained by an event  | Event  |
|   | Can pass a notification to all users in the list  |   |
|   | Can add/remove users  |   |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| QRCheckInApplication  | Stores current user globally  | User  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| Database  | Fetches users  | User  |
|   | Interacted with by MainActivity  | MainActivity  |
|   | Stores all data in relation to events, users, profiles, etc..  |   |
|   | Fetches events | Event |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| MainActivity  | Navigate to other fragments using the sidebar  | AllImagesFragment  |
|   |   | AllEventsFragment  |
|   |   | AllProfilesFragment  |
|   |   | HomeFragement  |
|   |   | ExploreEventFragment  |
|   |   | HostedEventFragment  |
|   |   | EventFragment  |
|   |   | NotificationsFragment  |
|   |   | ProfileFragment  |
|   | Interacts with the database to fetch user  | Database  |
|   | The current user using the app  | User  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| Event  | Contains a list of attendees | UserList  |
|   | Belongs to a list of all events  | EventList  |
|   | For displaying event information to the UI  | EventArrayAdaptor  |
|   | Is viewed in ViewEventFragment  | ViewEventFragment  |
|   | For generating QR Codes  | QRCodeGenerator  |
|   | Contains a description, poster  |   |
|   | Attendance tracked in realtime  |   |
|   | Can limit max number of attendees  |   |
|   | Contains location of the event  |   |
|   | Has a time of creation  |   |
|   | Has a name  |   |
|   | Properties can be altered  |   |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EventList  | Contains all events  | Event  |
|   | Can add/remove events  |   |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EventArrayAdaptor  | Connects event data to the UI  | Event  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllImagesFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | AllImagesViewModel  |
|   | For an admin to view all profile images  |   |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllImagesViewModel  | Works with Fragment  | AllImagesFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllEventsFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | AllEventsViewModel  |
|   | For an admin to view every event  |   |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllEventsViewModel  | Works with Fragment  | AllEventsFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllProfilesFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | AllProfilesViewModel  |
|   | For an admin to view all profiles  |   |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllProfilesViewModel  | Works with Fragment  | AllProfilesFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| HomeFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | HomeViewModel  |
|   | Contains the QR Code Scanner  |  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| HomeViewModel  | Works with Fragment  | HomeFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| HostedEventFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | HostedEventViewModel  |
|   | Contains a view of all the events a user is hosting  |   |
|   | Navigates when an event is clicked on  | ViewEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| HostedEventViewModel  | Works with Fragment  | HostedEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EventFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | EventViewModel  |
|   | Contains a list of all the events a user has signed up for  |   |
|   | Navigates when an event is clicked on  | ViewEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EventViewModel  | Works with fragment  | EventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| NotificationsFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | NotificationsViewModel  |
|   | Contains a list of notifications a user has recieved  |   |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| NotificationsViewModel  | Works with Fragment  | NotificationsFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ProfileFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | ProfileViewModel  |
|   | Where a user can edit their profile and information  |   |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ProfileViewModel | Works with Fragment  | ProfileFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| CreateEventFragment  | Works with Viewmodel  | CreateEventViewModel  |
|   | Where an event can be created by a host  | HostedEventFragment  |
|   | Accessed from the HostedEventFragment  |   |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| CreateEventViewModel  | Works with Fragment  | CreateEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ExploreEventFragment  | Works with Viewmodel  | ExploreEventViewModel  |
|   | Contains events that are listed publicly for a user to join  |   |
|   | Navigates when an event is clicked on  | ViewEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ExploreEventViewModel  | Works with Fragment  | ExploreEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ViewEventFragment  | Works with Viewmodel  | ViewEventViewModel  |
|   | Accessed when a user clicks on event  | ExploreEventFragment  |
|   | Displays the information relating to an event  | EventFragment  |
|   |   | HostedEventFragment  |
|  | The event being displayed | Event |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ViewEventViewModel  | Works with Fragment  | ViewEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| QRCodeGenerator  | Generates a QR code for an event  | Event  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EditEventFragment | Navigated to from hosted events | HostedEventFragment |
|  | Works with view model | EditEventViewModel |
|  | For editing the details of an event |  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EditEventFragment | Works with fragment | EditEventFragment |




