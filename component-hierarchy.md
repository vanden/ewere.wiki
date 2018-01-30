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
    * ProjectsListContainer + ProjectList + ProjectItems + NewProjectPage/ModalContainer + NewProjectPage/Modal
      * State: projects
    * TeamListContainer + TeamList + TeamItems + NewTeamPage/ModalContainer + NewTeamPage/Modal
      * State: teams

* TaskList
  * State: tasks
  * Components:
     * TaskListContainer + TaskList + TaskItems
     * AddTaskContainer + AddTaskForm

* Teams
  
  Show Team page, and an Edit Team page (new Team is to be located in the sidebar)

* Profile for each user

  * User settings form 

  Likely:

  * State: user data (email, organization, teams, etc)

* Stretch Goals

  * Sidebar components
    * FavouritesListContainer + FavouritesList + FavouriteItems (may not include)
      * State: favouriteItems
    * RecentListContainer + RecentList + RecentItems (may not include)
      * State: recentItems
  * User preferences
