# Incomplete Rough Draft of Component Hierarchy

* Root
  * App
    * Top Nav Bar
    * Sidebar
    * Main Conent (hold all others)

* Session
  * SessionFormContainer + SessionForm
    * Route: /#/login and /#/signup
    * State: errors.login

* App (once logged in)
  * SideBar
  * Header
  * MainPage (all other Components are rendered inside here)

* SideBar
  * State: visibility and the State for the subcomponents 
  * Components:
    * ProjectsListContainer + ProjectList + ProjectItems
      * State: projects
    * FavouritesListContainer + FavouritesList + FavouriteItems (may not include)
      * State: favouriteItems
    * RecentListContainer + RecentList + RecentItems (may not include)
      * State: recentItems

* TaskList
  * State: tasks
  * Components:
     * TaskListContainer + TaskList + TaskItems
     * AddTaskContainer + AddTaskForm

* Teams
  
  Unsure what this will involve. Likely a new Team page, a show Team page, and an edit Team page

* Profile for each user

  * User settings form 

  Likely:

  * State: user data (email, organization, teams, etc), preferences (if implemented)