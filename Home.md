Welcome to the Immerse wiki!
## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
[explain the goal of the app]
	The goal of the app is to introduce thought-provoking, engrossing concepts to users that are eager to learn. It will summarize a new topic to the user and if they are interested they will be able to look at supplemental materials about it -- documentaries, articles, podcasts -- or they can move to the next topic. Users will also be able to contribute by publishing their own content.
#### Audience
[who is this app targeting?]
	It is targeting people that enjoy learning new things.
#### Experience
[how will your users interact with this app?]
	As someone who is always eager to learn, I scavenge to find and collect various material about an interesting thing to temporarily satiate myself, however, the troublesome aspect of these spurts of obsession is the formidable task to gather as much information about the topic before I lose interest. On the home page there will be a feed of content: summaries of various topics. If they are interested in it they will be able to press a button to reveal supplemental material about it such as a list of documentaries, podcasts, articles, or anything with information about it. The app is meant to be a way for users to learn about various content and topics quickly. Users can also contribute their own content by using a set format to fill in information they want to share with its corresponding supplemental materials. Users will also be able to select a profile and see all the content that user published.

[Back to top ^](#)

---

### Technical

#### Screens
* [list the different screens used in the app]
Register/Log In Screen
Create username and password
Main screen with a tab bar on the bottom
Home screen: feed of all the topics
Drafts: users can create new pages and save drafts and publish them when ready
Profile: number of contributions, list of contributions, profile picture


#### External services
* [list which APIs or external services will your app use?]
 Hero, RichEditorView, XLPagerTabStrip, Google, Firebase
#### Views, View Controllers, and other Classes
* Views
  * [list all views you will need]
ListDraftTableViewCell, AddCollectionViewCell
* View Controllers
  * [list all view controllers you will need]
Login View Controller, Create Username View Controller, Create Draft View Controller, Main Tab Bar Controller, Profile View Controller, Home View Controller, Follow View Controller, List Draft View Controller, Display Draft View Controller
* Other Classes
  * [list any other classes you will need]

#### Data models
* [list all Parse data models your app will need]
User, Draft, Add
[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your app_
* [goals for the week]
  * create skeleton of app
  * Create login flow (follow Makestagram steps 6-9)
  * connect with Firebase authentication
  * create UI
  * add in corresponding code
  * Read documentation for APIs; figure out how to use them and specifically what to use
  * Create tab bar swipe for home page, start on creating draft view controller
#### Week 2
_finishing a usable build_
* [goals for the week, should be finishing a usable app]
  * create table view that lists draft (similar to notes)
  * create view controller where the user fills in a summary of their topic
  * create another view controller where the user fills in a form of their additional information such as a documentary
  * create a publish feature so that the user can publish their contribution
  * end of the week should finish create draft and be able to publish to home 
#### Week 3
* [goals for the week]
  * use collection view for delve and follow view controllers in home page
  * make it a feed that scrolls vertically
  * when press on post summary appears and when press on down arrow supplemental materials show
  * make delve feature all posts while follow consists of post only from those the user follows
  * create basic profile: allow users to follow other users

#### Week 4
* [goals for the week, should be finishing all core features]
finish all core elements, polish
#### Week 5
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)
 
 
 
 
 
 
 
 
 
 
 
 
 
 
 