(Very much preliminary.)
 
```
{
  entities: {
    teams: {
      1: {
        id: 1,
        name: "flurry",
        member_ids: [1, ],
      },
    },
    tasks: {
      1: {
        id: 1,
        title: "Learn more about target app",
        owner_id: 1,
        project_id: null
      },
      2: {
        id: 2,
        title: "Learn more about tasks in target app",
        owner_id: 1,
        project_id: 1
      },
    },
    users: {
      1: {
        id: 1,
        username: "vanden",
      }
    },
    projects: {
      1: {
        id: 1,
        name: "Sommat",
        team_id: 1,
      },
    },
  },
  ui: {
    // Stretch goals:
    sidebar_collapsed: true/false,
    sidebar_favs_collapsed: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    TaskForm: ["Task name cannot be blank"],
  },
  session: {
    id: 1,
    username: "vanden",
  }
}
```
