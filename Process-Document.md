# Welcome to the Eve wiki!

Here the process of Eve's creation will be documented. 

## Week 1
### Day 1: Monday June 1st
Started on the design proposal document.
Outlined the visual concept of the application.
Decided to use a collectionview for this. Is the best option for chosen layout.


### Day 2: Tuesday June 2nd
Finalized design proposal document. Design doc
Research how to get current date and calendar of the user's iphone.
Found tutorials explaining that one had to use a combination of NSDate, NSCalendar and NSComponents to work with dates in swift. 
Submitted first draft of README.

### Day 3: Wednesday June 3rd
**Research **
* frameworks to create dates and calculate with dates.
* frameworks to create calendar view that user can interact with. 
* frameworks to send notifications. 
* frameworks collectionView

### Day 4: Thursday June 4th
Made a prototype of the calendarview. 
Used a collectionView and hard coded the dates to show.  

### Day 5: Friday June 5th
Finalized the design document with new information from research. 
Submitted DesignDoc.


## Week 2
### Day 6: Monday June 8th
Tried to write a class that handles all the calendar information with 
NSDate, NSCalendar en NSDateComponents. Came to the conclusion that using 
a cocoapod with calendar methods and date structs would be beneficial.

Tried to install CVCalendarKit cocoapod (written in swift). 
Seems to work but can't access a few functions. 

### Day 7: Tuesday June 9th
Managed to import CVCalendarKit cocoapod in playground. Everything seems to work. 
Wrote a class to manage calendar information. This class will give the calendarView the 
information to display and receive from the view which dates have been selected. With this 
information the class can calculate the next menstruation. 
Class worked perfectly in playground but doesn't want to work in the project. 

### Day 8: Wednesday June 10th
Researched the problem with the cocoapod. Tried everything but can't seem to fix it. 
I tried to remove the pod and install another one. Seem to have broken my project. 
Made a new project and rebuild the old one in it. Then installed a new pod (written in C).
This pod works perfectly but doesn't have all the functionality the previous one had. Started 
rewriting the calendar class with the new pods functionality. 

### Day 9: Thursday June 11th
Started work on the calanderView and the communication with the calendarClass. 
The calendarView gets the dates of the current year from the calendarClass and 
display the dates in the cells. The view makes a section for every month then the 
amount of items in the sections. The calendarView gets the amount of days in the month 
from the calendarClass. For the sectionHeader it gets the names of the month from the 
calendarClass. The calendarClass produces the month names by asking the currentCalendar what 
months there are in the year.  

### Day 10: Friday June 12th
Reinstalled CVCalendarKit pod and it now works together with the other date pod. 
Rewriting the CalendarClass to write the necessary data in a different form, so that not the 
label in the sectionHeader indicates the month. Decided to load 3 years in the view initially. 

## Week 3
### Day 11: Monday June 15th
Research into how to work with the layout of a collectionView. When the user selects a date the cell fills the screen. When the dateCell is pressed again it goes back to its original size. The date cells can also change color when selected. This however seems to be buggy. The correct cell with the correct indexPath is selected but still other cells that are not selected also change color. Can't seem to figure out where it is going wrong. 

### Day 12: Tuesday June 16th
Almost finished rewriting the calendarClass. The calendarClass now writes NSDate objects of all days in the previous, current and next year into an array. The array is an array of month array with day dateObjects in them. The calendarView assigns each cell a the revelant dateObject as a property. When a user selects a cell the cells datesObject property is stored in an array in the calendar. When the cell is deselected the cells dateObject is removed from the array. With these date the CalendarClass can calculate when the next period is. The right dates are selected but still can't get the right cells to change color.


