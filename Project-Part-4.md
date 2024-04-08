Project Part 4

## Addressing TA Feedback

User stories have all been completed.

More tests were added that are smaller and fixed the "big test" so that it ends with a check

We fixed the Codebase to be in sync with the UML. Unused classes were deleted from Codebase and removed from UML and UML was added for previously UML-less objects.

## Javadoc

## Backlog

Found in "Issues" tab

## Sprint Planning + Review
[Weekly Sprint](https://github.com/CMPUT301W24T24/402-Payment-Required/wiki/Project-Planning#weekly-sprint)

## Storyboard

![Storyboard (1)](https://github.com/CMPUT301W24T24/402-Payment-Required/assets/99107346/735d1174-5622-4c24-b1b3-c3015bc833c2)

## Mockup

![Storyboard](https://github.com/CMPUT301W24T24/402-Payment-Required/assets/99107346/0a35ab9b-c806-4f1b-9163-5dbee3c7ee26)

## UML
![row-1-column-1](https://github.com/CMPUT301W24T24/402-Payment-Required/assets/118462413/b99cf4c7-4d8b-4eda-81e7-3695dd605295)
![row-2-column-1](https://github.com/CMPUT301W24T24/402-Payment-Required/assets/118462413/7cbf9e63-1ae9-4084-b859-55cae89a73ab)

<img width="16384" alt="Project UML Diagram (1)" src="https://github.com/CMPUT301W24T24/402-Payment-Required/assets/99107346/120e30f4-c186-489c-855a-a259e794a48d">


## CRC Cards

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| User  | Is fetched by Database  | Database  |
|   | Stored in UserList  | UserList  |
|   | Is stored globally  | QRCheckInApplication  |
|   | Interacts with the app  | MainActivity  |
|   | Checks into an event  | Event  |
|   | Can enable/disable geolocation tracking  | ProfileArrayAdaptor  |
|   | Can hold admin privileges  | UserArrayAdaptor  |
|   | Can update their profile picture  | ImageUserArrayAdaptor  |
|   | Can update their personal information  | DeleteImageFragment  |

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
|   |   | AllImagesFragment  |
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
|   | Contains a description, poster  | DeleteEventFragment  |
|   | Attendance tracked in realtime  | ImageEventArrayAdaptor  |
|   | Can limit max number of attendees  | DeleteEventFragment  |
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

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| CreateNotificationsFragment  | Navigated to from EditEvent  | EditEventFragment  |
|   | Works with Viewmodel  | CreateNotificationsViewModel  |
|   | For sending notifications to attendees  |   |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| CreateNotificationsViewModel  | Works with Fragment  | CreateNotificationsFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AttendeesSignedUpFragment  | Navigated to from EditEvent  | EditEventFragment  |
|   | Works with Viewmodel  | AttendeesSignedUpViewModel  |
|   | For viewing the attendees who are signed up to an event  |   |
|   | Navigate to ViewProfile | ViewProfileFragment  |


| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AttendeesSignedUpViewModel  | Works with Fragment  | AttendeesSignedUpFragment  |
|   |  | User  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AttendeesCheckedInFragment  | Navigated to from EditEvent  | EditEventFragment  |
|   | Works with Viewmodel  | AttendeesCheckedInViewModel  |
|   | For viewing who has checked into an event  |   |
|   | Navigate to ViewProfile | ViewProfileFragment  |


| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AttendeesCheckedInViewModel  | Works with Fragment  | AttendeesCheckedInFragment  |
|   |   | User  |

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
|   | For an admin to view all profiles  | Database  |
|   |  | ProfileArrayAdaptor  |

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
|   |   | Notification  |
|   | Contains a list of notifications a user has recieved  | NotificationArrayAdapter  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| Notification  | Contains message and time properties  | NotificationArrayAdapter  |
|   | Relates to a specific event | NotificationsFragment  |
|   | Get delivered to users attending the event  |   |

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
|  | For editing the details of an event | CreateNotificationsFragment |
|  | Navigates to attendee information | AttendeesSignedUpFragment |
|  | Navigates to creating notifications | AttendeesCheckedInFragment |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EditEventFragment | Works with fragment | EditEventFragment |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| NotificationArrayAdaptor  | Connects notification data to the UI  | Notification  |
|   |  | NotificationsFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ImageUserArrayAdaptor  | Connects user image data to the UI  | User  |
|   |  | DeleteImageFragment  |


| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ImageEventArrayAdaptor  | Connects event image data to the UI  | Event |
|   |  | DeleteImageFragment  |


| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ProfileArrayAdaptor  | Connects user profile data to the UI  | User  |
|   |  | AllProfilesFragment  |


| Name  | Responsibilities  | Collaborators |
|---|---|---|
| UserArrayAdaptor  | Connects user data to the UI  | User  |
|   |  | AttendeesCheckedInViewModel  |
|   |  | AttendeesSignedUpViewModel  |



| Name  | Responsibilities  | Collaborators |
|---|---|---|
| DeleteEventFragment  | The event being deleted  | Event  |
|   | For deleting events |   |
|   | Navigated to from all events  | AllEventsFragment  |


| Name  | Responsibilities  | Collaborators |
|---|---|---|
| DeleteImageFragment  | For deleting images | User  |
|   | Can delete a User or Event image | Event   |
|   |  | ImagesEventArrayAdaptor  |
|   |  | ImagesUserArrayAdaptor  |
|   | Navigated to from all images | AllImagesFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ViewProfileFragment  |   | User  |
|   | For a user to view another user's profile |   |
|   | Navigated to from all attendee information  | AttendeesSignedUpFragment  |   |   | AttendeesCheckedInFragment  |








