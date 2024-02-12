Description: The User class represents both organizers and attendees who can create their own events and also able to attend other users' events.
| Name  | Responsibilities  | Collaborators |
|---|---|---| 
| User  | Check-in  | Profile  |
|   | Upload a profile picture  | ProfileList  |
|   | Remove a profile picture  | Event  |
|   | Update personal information on your own profile  | EventList  |
|   | Receive information from event organizers  |   |
|   | Receive announcements  |   |
|   | Enable/disable geolocation tracking  |   |
|   | Create a new event  |   |
|   | Generate a unique QR code for attendee check-ins |   |
|   | Reuse an existing QR code for attendee check-ins  |   |
|   | View attendees who have checked in  |   |
|   | Send notifications to all attendees  |   |
|   | Upload an event poster  |   |
|   | Reuse an existing QR code  |   |
|   | Track real-time attendance   |   |
|   | Receive alerts for important milestones |   |
|   | See how many times an attendee has checked into an event |   |
|   | Generate a unique promotion QR code linking to the event description and event poster |   |
|   | Share a generator QR code to other apps for updating information |   |
|   | Enable/disable geolocation for event  |   |

Description: The event shows the details of a specific event, which users interact with. 
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| Event  | Store QR code for check-in  | User  |
|   |  Store QR code for event description | EventList  |
|   | Contain the event description and/or poster (represent itself)  |   |
|   | Access different pages  | SidebarFragment  |

Description: The ImageList is a storages class for all images. Its purpose is to store and retrieve images for users and administrators. It is an array list of Images. 
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| ImageList  | Stores images  | Administrator  |
|   | Gets images  | User  |

Description: The Administrator class represents an administrator. It is an extension of the User class. In addition to the responsibilities of the User class, they can access different pages, view and remove all profiles, events, images.
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| Administrator  | Views all profiles  | ImageList  |
|   | Views all events  | ProfileList  |
|   | Vies all images  |  EventList |
|   | Removes profiles  |   |
|   |  Removes events |   |
|   |  Removes images |   |
|   | Access different pages  | SidebarFragment  |

Description: The Profile, a page which contains customized data that a user inputs, represents a user's profile. 
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| Profile  | Edited by attendee  | User  |
|   |  Viewed by attendee | Administrator  |
|   | Viewed by administrator  |   |
|   | Removed by Administrator  |   |
|   | Access different pages  | SidebarFragment  |

Description: The EventList, a page that displays events, is a storage class allowing events to be stored and retrieved. It's an array list of events.
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| EventList  | Stores events  |  Event |
|   | gets events  | Administrator  |
|   | Access different pages  | SidebarFragment  |

Description: The ProfileList, page which displays profiles, is a storage class for all profiles to be stored and retrieved. It's an array list of Profiles. 
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| ProfileList  | Stores profiles  |  Profile |
|   | Gets profiles  | Administrator  |

Description: The SidebarFragment represents a sidebar that provides access to various pages, and features and allows navigation within the app. 
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| SidebarFragment  | Access the scanner  | MainScreen  |
|   | Access user profile  | Profile  |
|   | Access an event  | Event  |
|   | View events  | EventList  |
|   | Access admin controls  | Administrator  |
|   | The attendee  | User  |

Description: The page that contains the QR scanner and view a recent event.
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| MainScreen  | View events  | EventList  |
|   | Sign into event  | Event  |
|   | Who is accessing  | User  |
|   | Access different pages  | SidebarFragment  |

| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| EventArrayAdapter  | Connects event XML with event class  | Event  |
|   | Data of each event stored in event list  | EventList  |

| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| UserArrayAdapter  | Connects user XML with user class  | User  |

| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| ProfileArrayAdapter  | Connects profile XML with profile class  | Profile  |
|   | Data of each profile stored in the profile list  | ProfileList  |

