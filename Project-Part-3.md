Project Part 3

## Storyboard
![Storyboard](https://github.com/CMPUT301W24T24/402-Payment-Required/assets/99700833/c9ab0a72-0560-404c-a0b6-7b69632d75a1)

## Mockup
![Mockup](https://github.com/CMPUT301W24T24/402-Payment-Required/assets/99700833/8a19be1d-dff3-4260-8ebe-bf309e335c03)

## UML

## CRC Cards

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| User  | Is fetched by Database  | Database  |
|   | Stored in UserList  | UserList  |
|   | Is stored globally  | QRCheckInApplication  |
|   | Interacts with the app  | MainActivity  |
|   | Checks into an event  | Event  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| UserList  | Stores users  | User  |
|   | Contained by an event  | Event  |


| Name  | Responsibilities  | Collaborators |
|---|---|---|
| QRCheckInApplication  | Stores current user globally  | User  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| Database  | Fetches users  | User  |
|   | Interacted with by MainActivity  | MainActivity  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| MainActivity  | Navigate to other fragments using the sidebar  | AllImagesFragment  |
|   |   | AllEventsFragment  |
|   |   | AllProfilesFragment  |
|   |   | HomeFragement  |
|   |   | BrowseEventFragment  |
|   |   | HostedEventFragment  |
|   |   | EventFragment  |
|   |   | NotificationsFragment  |
|   |   | ProfileFragment  |
|   | Interacts with the database to fetch user  | Database  |
|   | The current user using the app  | User  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| Event  | The people attending the event  | UserList  |
|   | Belongs to a list of all events  | EventList  |
|   | For displaying event information to the UI  | EventArrayAdaptor  |
|   | Is viewed in ViewEventFragment  | ViewEventFragment  |
|   | For generating QR Codes  | QRCodeGenerator  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EventList  | Contains all events  | Event  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EventArrayAdaptor  | Connects event informationt to the UI  | Event  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllImagesFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | AllImagesViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllImagesViewModel  | Works with Fragment  | AllImagesFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllEventsFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | AllEventsViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllEventsViewModel  | Works with Fragment  | AllEventsFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllProfilesFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | AllProfilesViewModel  |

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
| BrowseEventFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | BrowseEventViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| BrowseEventViewModel  | Works with fragment  | BrowseEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| HostedEventFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | HostedEventViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| HostedEventViewModel  | Works with Fragment  | HostedEventFragment  |
|   |   | IncrementableInt  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EventFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | EventViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EventViewModel  | Works with fragment  | EventFragment  |
|   |    | IncrementableInt  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| NotificationsFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | NotificationsViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| NotificationsViewModel  | Works with Fragment  | NotificationsFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ProfileFragment  | Navigated to from MainActivity  | MainActivity  |
|   | Works with Viewmodel  | ProfileViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ProfileViewModel | Works with Fragment  | ProfileFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| CreateEventFragment  | Works with Viewmodel  | CreateEventViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| CreateEventViewModel  | Works with Fragment  | CreateEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ExploreEventFragment  | Works with Viewmodel  | ExploreEventViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ExploreEventViewModel  | Works with Fragment  | ExploreEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ViewEventFragment  | Works with Viewmodel  | ViewEventViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ViewEventViewModel  | Works with Fragment  | ViewEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| IncrementableInt  | Connect 2 different Async function counters  | EventViewModel  |
|  |   | HostedEventViewModel  |


| Name  | Responsibilities  | Collaborators |
|---|---|---|
| QRCodeGenerator  | Generates a QR code for an event  | Event  |

