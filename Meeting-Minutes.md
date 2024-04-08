## Feb 1 2024
- For part 1 set up branch protection 
- Generic questions go to TA (Neel) (give a heads up) (not 12 in the morning) (free all day) (8am - 8pm)
- General questions and Client specific for Profs on eClass
- This whole class is a role playing game 
- Project is doable in 1 week (do not leave it to the end thought)
- All documentation goes to github (pages)
- Attendance is part of the mark (make sure to put in the effort to communicate with the team)
- Keep a workload balance
- 1 repo throughout the entirety of the project
- Start off with a complete blank template
- Watch the github videos
- Communication: Discord (create two channels)
- Email courtesy: send the name and CCID
- Add TA to organization
  

## Feb 8 2024
- Read part 2
- Make sure to read project parts
- Make sure to let neel know if we are going to miss the meeting
- Read project description 
- Read project part 2 
- Backlogs are in github (big to do list)
- User story are the requirements in english (what the user wants to do in the app)
  - In progress, if someone else is working on it
  - In review (done, just made a pull request yet to be reviewed)
  - All story boards should 

- Make a new project to make new backlog
- Tags
  - Risk Level: 
    - High Risk level is high priority
    - Med Risk is med priority
    - Low Risk is low priority
  - Story points are estimated time to complete ticket (always round up) (in ranges [1,3,5,8,12])
  - A tag that specifies when to have the log done by (halfway for example)
  - Stats tag is what process its in
  - (may have to make our own tags)

- Once done part 2 start part 3 (get started as early as possible)
- Use Figma to create a storyboard (required for pt. 2) https://www.figma.com/
  - Each page and a title, and purpose, and image

- Storyboard needs Sequence diagram
- CRC cards require: (they go in the wiki ) (can be images)
  - Title
- Methods (at least the bare minimum)
- Relationships (at least the bare minimum)
- Everything should be in the wiki (no external links)
- Take the time today to read description. Make sure we understand what is required by the end of the day.
- Have it done on the weekend so we can start on part 3 right away.
- Look into github projects and github wikis
- Wiki should explain any tags that are made
- Wiki should explain anything else that is ambiguous. 
  

## Feb 15 2024
- To fix storyboard
- Four parts: mockups, story boards
  - Mockups: explains page description (should be done separately with the story board) -> just copy paste.
  - Story board: explains how do I get one page from the other (navigation)
    - The Arrow: if the user clicks on the button, then … -> having the images (you should let the TA know how we do with it - click?) 
    - Put in big bold letters at the top (every arrow is a click)
    - This page is linked to another page using button

- CRC cards: 
  - The user class: should the user tracks the event or the event tracks the event? Am I tracking my event? 
    - User is an object -> to represent the user 
    - Tracking is technically should be in events
    - How do we know what users at what event if users have the responsibility to track their own events?
  - Should we delegate some of the responsibilities from the user class to the event class?

- Backlog:
  - In progress before block
  - Add one more column 
  - Create github issues as well. Go to projects -> repo -> add tags -> add risk level, 
    story points (figure out later) (modify issues)


- Wiki:
  - Make a new page called “part two release” and link everything for part two in there -> storyboard, mockup, backlog, crc cards, meeting minutes
  - Outline how we classified story points. (In units of days? hours?)
  - Outline how we define risk level. (what high, medium, low mean)

- General:
  - CRC Cards give a place to start coding. If you realize the class is unimplementable that when you change the CRC Cards to reflect something implementable. 
  - The boringest submission deadline is part 2

## Feb 22 2024:
UML:
Zane and Damon
Using figma

Storyboard and Mockup:
Update Storyboard and mockup based on updated specs 
Connor and Bennet
Done within a week

Backlog:
By today maybe late tomorrow (feb 23)

Coding: 
- Get started with navigation
- Event page
- Basic app
- User page
- API’s (qr code and maps)

## Feb 29 2024:
- Sprint: arbitrary time set up to check whether deadlines are met (meeting up some time) 
eg) sprint 1, sprint 2, etc.
- Keep an eye on the discussion forum 
- Instructor explains in the discussion form -> expect to follow what the instructor clarifies
- Neel mark about the general view instead of the specifics
- Make sure to stay on top of everything
- Individual marks will not be included other than in the peer review feedback
- For the half-way checkpoint, get as much as you can done -> don’t leave it all the way to the final 
- Make sure user stories are working properties. Think all of it through (error handling)
- User stories are often tied together
- Make sure classes are properly working by halfway checkpoint
- Test cases quality: not too big of the requirement for part 3 (think of edge cases)
- In a function (a>b), include all the three cases (less, greater, and equal)
- Don’t need them for opening the application

How to verify:
- Has Component method
Testing for different branches: 
- Big functions: merge
- Check the main branch to see whether it works 
- Check together if two people working on two components that interact together
- Github workflows make life easier. Runs tests and ensures the app is running correctly	
- Update the backlog before the deadline
- New story boards (make sure we have them)
- Focus on coding more than planning
- Better for learn new materials
- Can always update 
- Having a bug is better than having code

## March 7 2024:
- Mark the database as done
- Can push admin responsibilities to the back (full checkpoint)
- Unit testing and UI testing 
- Explored event:
- Break down into the subtasks
- Profile picture:
 Convert image to a long string (Bit-64) -> has been done for the image storage in Firestore
 To get a picture: add a functionality to upload a picture
 Implement the Git hub work flow
- Write down the weekly sprint 

## March 14 2024:
- The big tests are too general
- Go to this page and check 
- Break it down 
- The UML is not accurate -> not updated with increment
- Sending a notification -> it doesn’t go back.
- Either close the notification or …
- Export the QR code is supposed to happen 
- Meeting at 5 o’clock sharp!!!!

What did we work on?

What are we working on?

What are we going to work on?

## March 21 2024

Creating a white list vs black list

Don't worry about UML until checkpoint

## March 28 2024
Continuous integration 

Image may work better stored as a string in Firebase

We do not need to rotate the phone

By this next week thursday all user stories should be done

Follow up on using zip codes for geo-location

2-3 user stories to have done by next week

4 min max presentation (general overview)

Use page presenter to present phone

Use HDMI from laptop emulator (have a proper adapter)

Try having both available for failsafe 

- 4 min setup
- 3 min for Q and A
- Have audioless video in the case of technical failure

Have a week left

Test how we want to present

## April 4 2024
You can revert pull requests using version control

Pull request should not be open for more than a couple days

Review the files if you are going to accept a pull request

There should not be any open pull requests

Should come on time. All team members stay all three minutes

Show the app according to the scenarios rather than being too technical

Finish everything by Sunday

Sunday should be reserved for creating documents

Update the CRC cards, UML, and javadocs

CRC cards can be done last among the three 

Presentation is part of the grades

Have the backup video

A minimum of two questions and can be usually three 

One from the instructor

One from the TA

One from the audience

Fix the pull request tonight 

Split the big test case and into smaller tests

Images should be stored in the profileTable 

Delete the actual images 

