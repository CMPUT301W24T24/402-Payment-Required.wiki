| Name  | Responsibilities  |  Collaborators |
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

| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| Event  | Store QR code for check-in  | User  |
|   |  Store QR code for event description | EventList  |
|   | Contain the event description and/or poster (represent itself)  |   |
|   | Access different pages  | SidebarFragment  |


| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| ImageList  | Stores images  | Administrator  |
|   | Gets images  | User  |
|   |   |   |

| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| Administrator  | Views all profiles  | ImageList  |
|   | Views all events  | ProfileList  |
|   | Vies all images  |  EventList |
|   | Removes profiles  |   |
|   |  Removes events |   |
|   |  Removes images |   |
|   | Access different pages  | SidebarFragment  |


| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| Profile  | Edited by attendee  | User  |
|   |  Viewed by attendee | Administrator  |
|   | Viewed by administrator  |   |
|   | Removed by Administrator  |   |
|   | Access different pages  | SidebarFragment  |


| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| EventList  | Stores events  |  Event |
|   | gets events  | Administrator  |
|   | Access different pages  | SidebarFragment  |


| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| ProfileList  | Stores profiles  |  Profile |
|   | Gets profiles  | Administrator  |

| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| SidebarFragment  | Access the scanner  | MainScreen  |
|   | Access user profile  | Profile  |
|   | Access an event  | Event  |
|   | View events  | EventList  |
|   | Access admin controls  | Administrator  |
|   | The attendee  | User  |


| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| MainScreen  | View events  | EventList  |
|   | Sign into event  | Event  |
|   | Who is accessing  | User  |
|   | Access different pages  | SidebarFragment  |


| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| EventArrayAdapter  | Connects event XML with event class  | Event  |
|   | Connects the event data with the UI  | MainActivity  |
|   | Data of each event stored in event list  | EventList  |

| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| UserArrayAdapter  | Connects user XML with user class  | User  |
|   | Connects the user data with the UI  | MainActivity  |
|   |   |   |

| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| ProfileArrayAdapter  | Connects profile XML with profile class  | Profile  |
|   | Connects the profile data with the UI  | MainActivity  |
|   | Data of each profile stored in the profile list  | ProfileList  |

