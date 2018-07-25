# Runner
An app for runners to draw out and save custom routes and keep track of their running escapades.
​
## Audience
This app is for people who want to keep track of all their running and distance.

Users will be able to draw out routes and calculate distance and information about that route, such as miles, kilometers, and incline. Also, they will be able to keep track of statistics like distance for a total week or month. Users can save routes to view/edit later, and update themselves with reminders and weekly goals. 
​
## Experience
A user is greeted with a login or sign up screen. After logging in, they will notice there are two tab bars. One is the "account details" tab, where information is displayed, such as a name and username, a profile picture, and total, weekly, and monthly distance ran, as well as the number of runs too. The second tab is a table view displaying all of the runner's saved routes. They can create a new route, by clicking on the starting position and clicking on the next points of the route. The user then enters the name and location and saves the route. The route cell will contain the name of the route, distance, location, and an image of the mapped route. Clicking on any cell will bring them to a full screen version of the map, where the user clicks the "run" button to add the distance to their statistics.
​
# Technical
## Models
* Route model - has array of locations/coordinates where each turn or point is.
​
## Views
* Login View
* Account Statistics
* Routes Table View
* Route Map View
* Create Route Map View
* Route Details View

## Controllers
* Login View Controller
* Account View Controller
* Table View Controller
* Map View Controller
* Route Detail View Controller
* Route Creation View Controller
​
## Other
* Route Service - creates routes and writes them to firebase
​
# Weekly Milestone
## Week 4 - Usable Build
* Paper prototype
* Planning UI and Framework
* Main Views and Flow
​
## Week 5 - Finish Features
* Draw out routes
* Save routes
* Keep track of daily, weekly, and monthly statistics
* Personal Goals
* Implement way of tracking if they run

## Week 6 - Polish
* Color, better interface, aesthetic, app icon
* View other user’s routes
* Bookmark other user’s routes
* News feed
* Reminders

