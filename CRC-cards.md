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

| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| Profile  | Edited by attendee  | User  |
|   |  Viewed by attendee | Administrator  |
|   | Viewed by administrator  |   |
|   | Removed by Administrator  |   |

| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| EventList  | Stores events  |  Event |
|   | gets events  | Administrator  |

| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| ProfileList  | Stores profiles  |  Profile |
|   | Gets profiles  | Administrator  |

| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| MainActivity  | View an event  | Event  |
|   | View list of events  | EventList  |
|   | View a user  | User  |
|   | View a list of profiles  | ProfileList  |
|   | View a profile  | Profile  |
|   | Display images  | ImageList  |
|   | View admin controls  | Administrator  |
|   | Store event content  | EventArrayAdapter  |
|   | Store user content  | UserArrayAdapter  |
|   | Store profile content  | ProfileArrayAdapter  |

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

