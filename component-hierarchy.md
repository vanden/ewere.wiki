# Incomplete Rough Draft of Component Hierarchy

* Login / Signup Page
  * SessionFormContainer + SessionForm
    * Route: /#/login and /#/signup
    * State: errors.login
  * Footer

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

  Unsure what this will involve. Ran out of time to explore Asana

* Profile for each user

  Again, unsure what this will involve. Ran out of time to explore Asana

  Likely:

  * State: user data (email, organization, teams, etc), preferences (if implemented)