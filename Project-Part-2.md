## Backlog
Found in the "Issues" tab and the .

## Mockups
![Storyboard](https://github.com/CMPUT301W24T24/402-Payment-Required/assets/99107346/8ef3de1f-be0f-4d8b-89a8-91ba44c48b96)

## Storyboard
![Storyboard](https://github.com/CMPUT301W24T24/402-Payment-Required/assets/99107346/ca1676b5-8f3e-4820-89c6-6cd8dc18ee80)

## CRC cards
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
|   | Share a generator QR code to other apps for updating information |   |
|   | Enable/disable geolocation for event  |   |


Description: The event shows the details of a specific event, which users interact with. 
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| Event  | Store QR code for check-in  | User  |
|   |  Store QR code for event description | EventList  |
|   | Contain the event description and/or poster (represent itself)  |   |
|   | Access different pages  | SidebarFragment  |
|   | Create a new event  |   |
|   | View attendees who have checked in  |   |
|   | Generate a unique QR code for attendee check-ins |   |
|   | Send notifications to all attendees  |   |
|   | Upload an event poster  |   |
|   | Reuse an existing QR code  |   |
|   | Track real-time attendance   |   |
|   | Receive alerts for important milestones |   |
|   | See how many times an attendee has checked into an event |   |
|   | Generate a unique promotion QR code linking to the event description and event poster |   |


Description: The ImageList is a storages class for all images. Its purpose is to store and retrieve images for users and administrators. It is an array list of Images. 
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| ImageList  | Stores images  | Administrator  |
|   | Gets images  | User  |
  

Description: The Administrator class represents an administrator. It is an extension of the User class. In addition to the responsibilities of the User class, they can access different pages and remove all profiles, events, images.
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| Administrator  | Views all profiles  | ImageList  |
|   | Views all events  | ProfileList  |
|   | Views all images  |  EventList |
|   | Removes profiles  |   |
|   |  Removes events |   |
|   |  Removes images |   |
|   | Access different pages  | SidebarFragment  |
  

Description: The Profile, a page that contains customized data that a user inputs, represents a user's profile. 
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
|   | View notifications | NotificationList  |
|   | The attendee  | User  |
  

Description: The MainScreen represents the main screen, the page that contains the QR scanner and views a recent event, which users access first in the app.  
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| MainScreen  | View events  | EventList  |
|   | Sign into event  | Event  |
|   | Who is accessing  | User  |
|   | Access different pages  | SidebarFragment  |
  

Description: The EventArrayAdapter has the responsibility to connect between event XML and the event class.
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| EventArrayAdapter  | Connects event XML with event class  | Event  |
|   | Data of each event stored in event list  | EventList  |
  

Description: The UserArrayAdapter has the responsibility to connect between user XML and the user class.
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| UserArrayAdapter  | Connects user XML with user class  | User  |
  

Description: The ProfileArrayAdapter has the responsibility to connect between profile XML and the profile class.
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| ProfileArrayAdapter  | Connects profile XML with profile class  | Profile  |
|   | Data of each profile stored in the profile list  | ProfileList  |
  

Description: The ImageArrayAdapter has the responsibility to connect between image XML and the image class.
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| ImageArrayAdapter  | Connects image XML with image class  | ImageList  |
|   | Data of each image stored in the image list  |   |
  

Description: The page which contains the data for a notification received by a user or sent out by an organizer.
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| Notification  | Stores notifications  | NotificationList  |
|   | The attendee receiving notification  | User  |
|   | Access different pages  | SidebarFragment  |
  

Description: The page which contains a list of all the notifications a user receives. 
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| NotificationList  | Stores notifications  | Notification  |
|   | The attendee receiving notifications  | User  |
|   | Access different pages  | SidebarFragment  |
  

Description: The NotificationArrayAdapter has the responsibility to connect between Notification XML and the Notification class.
| Name  | Responsibilities  |  Collaborators |
|---|---|---|
| NotificationArrayAdapter  | Data of each notification stored in a notification list  | NotificationList  |
|   | Connects Notification XML with Notification class  | Notification  |
  


