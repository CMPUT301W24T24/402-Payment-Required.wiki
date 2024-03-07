Project Part 3

## Storyboard
![Storyboard](https://github.com/CMPUT301W24T24/402-Payment-Required/assets/99700833/c9ab0a72-0560-404c-a0b6-7b69632d75a1)

## Mockup
![Mockup](https://github.com/CMPUT301W24T24/402-Payment-Required/assets/99700833/8a19be1d-dff3-4260-8ebe-bf309e335c03)

## UML

## CRC Cards

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| User  |   | Database  |
|   |   | UserList  |
|   |   | QRCheckInApplication  |
|   |   | MainActivity  |
|   |   | Event  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| UserList  |   | User  |
|   |   | Event  |


| Name  | Responsibilities  | Collaborators |
|---|---|---|
| QRCheckInApplication  |   | User  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| Database  |   | User  |
|   |   | MainActivity  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| MainActivity  |   | AllImagesFragment  |
|   |   | AllEventsFragment  |
|   |   | AllProfilesFragment  |
|   |   | HomeFragement  |
|   |   | BrowseEventFragment  |
|   |   | HostedEventFragment  |
|   |   | EventFragment  |
|   |   | NotificationsFragment  |
|   |   | ProfileFragment  |
|   |   | Database  |
|   |   | User  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| Event  |   | UserList  |
|   |   | EventList  |
|   |   | EventArrayAdaptor  |
|   |   | ViewEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EventList  |   | Event  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EventArrayAdaptor  |   | Event  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllImagesFragment  |   | MainActivity  |
|   |   | AllImagesViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllImagesViewModel  |   | AllImagesFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllEventsFragment  |   | MainActivity  |
|   |   | AllEventsViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllEventsViewModel  |   | AllEventsFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllProfilesFragment  |   | MainActivity  |
|   |   | AllProfilesViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| AllProfilesViewModel  |   | AllProfilesFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| HomeFragment  |   | MainActivity  |
|   |   | HomeViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| HomeViewModel  |   | HomeFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| BrowseEventFragment  |   | MainActivity  |
|   |   | BrowseEventViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| BrowseEventViewModel  |   | BrowseEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| HostedEventFragment  |   | MainActivity  |
|   |   | HostedEventViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| HostedEventViewModel  |   | HostedEventFragment  |
|   |   | IncrementableInt  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EventFragment  |   | MainActivity  |
|   |   | EventViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| EventViewModel  |   | EventFragment  |
|   |   | IncrementableInt  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| NotificationsFragment  |   | MainActivity  |
|   |   | NotificationsViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| NotificationsViewModel  |   | NotificationsFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ProfileFragment  |   | MainActivity  |
|   |   | ProfileViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| CreateEventFragment  |   | CreateEventViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| CreateEventViewModel  |   | CreateEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ExploreEventFragment  |   | ExploreEventViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ExploreEventViewModel  |   | ExploreEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ViewEventFragment  |   | ViewEventViewModel  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| ViewEventViewModel  |   | ViewEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| IncrementableInt  |   | ViewEventFragment  |

| Name  | Responsibilities  | Collaborators |
|---|---|---|
| QRCodeGenerator  |   |   |

