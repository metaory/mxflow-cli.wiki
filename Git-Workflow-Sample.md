![mxflow v0.47.21](https://raw.githubusercontent.com/wiki/metaory/mxflow-cli/assets/gifcast_git-flow.gif)

# Sample config
<details>
  <summary>sample-generated-config-file</summary>


  ```yaml
version: 0.62.4
sleep: 1000
workflows:
    flight:
      description: flight example workflow
      args:
        - name: taskId
          type: string
          export: taskId
        - name: description
          type: string
          export: description
        - name: MXF_BUG_TRACKER_NAME
          type: env
          default: jira
          export: bugTrackerName
        - name: MXF_BUG_TRACKER_TENANT
          type: env
          default: metaory
          export: bugTrackerTenant
      steps:
        - git fetch origin
        - git checkout master
        - git merge origin/master
        - checkout-branch:
            base: master
        - git checkout -b flight/{description}
        - git status
        - confirm git push --set-upstream origin flight/{description}
        - list-logs:
            limit: 100
        - log-bugtracker:
            bugtracker: "{bugTrackerName}"
            tenant: "{bugTrackerTenant}"
    feature:
      description: feature example workflow
      args:
        - name: taskId
          type: string
          export: taskId
        - name: description
          type: string
          export: description
        - name: MXF_BUG_TRACKER_NAME
          type: env
          default: jira
          export: bugTrackerName
        - name: MXF_BUG_TRACKER_TENANT
          type: env
          default: metaory
          export: bugTrackerTenant
      steps:
        - git fetch origin
        - git checkout master
        - git merge origin/master
        - checkout-branch:
            base: flight
        - git checkout -b feature/{taskId}-{description}
        - git status
        - confirm git push --set-upstream origin feature/{taskId}-{description}
        - list-logs:
            limit: 100
        - log-bugtracker:
            bugtracker: "{bugTrackerName}"
            tenant: "{bugTrackerTenant}"
    bugfix:
      description: bugfix example workflow
      args:
        - name: taskId
          type: string
          export: taskId
        - name: description
          type: string
          export: description
        - name: MXF_BUG_TRACKER_NAME
          type: env
          default: jira
          export: bugTrackerName
        - name: MXF_BUG_TRACKER_TENANT
          type: env
          default: metaory
          export: bugTrackerTenant
      steps:
        - git fetch origin
        - git checkout master
        - git merge origin/master
        - checkout-branch:
            base: flight
        - git checkout -b bugfix/{taskId}-{description}
        - git status
        - confirm git push --set-upstream origin bugfix/{taskId}-{description}
        - list-logs:
            limit: 100
        - log-bugtracker:
            bugtracker: "{bugTrackerName}"
            tenant: "{bugTrackerTenant}"
    other:
      description: other example workflow
      args:
        - name: taskId
          type: string
          export: taskId
        - name: description
          type: string
          export: description
        - name: MXF_BUG_TRACKER_NAME
          type: env
          default: jira
          export: bugTrackerName
        - name: MXF_BUG_TRACKER_TENANT
          type: env
          default: metaory
          export: bugTrackerTenant
      steps:
        - git fetch origin
        - git checkout master
        - git merge origin/master
        - checkout-branch:
            base: flight
        - git checkout -b other/{taskId}-{description}
        - git status
        - confirm git push --set-upstream origin other/{taskId}-{description}
        - list-logs:
            limit: 100
        - log-bugtracker:
            bugtracker: "{bugTrackerName}"
            tenant: "{bugTrackerTenant}"
    hotfix:
      description: hotfix example workflow
      args:
        - name: taskId
          type: string
          export: taskId
        - name: description
          type: string
          export: description
        - name: MXF_BUG_TRACKER_NAME
          type: env
          default: jira
          export: bugTrackerName
        - name: MXF_BUG_TRACKER_TENANT
          type: env
          default: metaory
          export: bugTrackerTenant
      steps:
        - git fetch origin
        - git checkout master
        - git merge origin/master
        - checkout-branch:
            base: master
        - git checkout -b hotfix/{taskId}-{description}
        - git status
        - confirm git push --set-upstream origin hotfix/{taskId}-{description}
        - list-logs:
            limit: 100
        - log-bugtracker:
            bugtracker: "{bugTrackerName}"
            tenant: "{bugTrackerTenant}"
  ```
</details>


TL;DR
=====

## The Default configs

| branch  | create from | can sync from | branch name                      |
| ---     | ---         | ---           | ---                              |
| flight  | master      | master        | `flight/{description}`           |
| hotfix  | master      | master        | `hotfix/{taskId}-{description}`  |
| feature | flight      | parent flight | `feature/{taskId}-{description}` |
| bugfix  | flight      | parent flight | `bugfix/{taskId}-{description}`  |
| other   | flight      | parent flight | `other/{taskId}-{description}`   |


**Hotfix branch:**

- Can only be created from `master`
- While branch in active, can sync from `master`
- Cannot take pull from `dev`
- Should not take pull from another `feature / flight / hotfix` branch

**Flight branch:**

- Will only be created from `master`
- Can sync from `master`
- Cannot sync from `dev`

**feature/bugfix/other in Flight (Child branch -> Flight branch):**

- Task branches (feature/bugfix/other) should be created from the `Flight` branch
- Cannot take pull from any branch but `Flight` branch
- Can take pull from a sibling branch of the **same flight** if it depends on it

---

### Flights(trunk)
- **flight** is for the **features**, **bugs**, and **improvements** corresponding to the **flight** (epic) in the _`BugTracking system`_
- **Ticket branches** can be created from a **flight** branch.
- There are 3 **ticket branch** prefixes: **feature**, **bugfix**, and **other**. _These branches require a `BugTracking task ID` in their names._

1. `feature` is for the small packed **features** inside the flight.
2. `bugfix` is for the **fixes** and **issues** related to the flight.
3. `other` is used for **non-technical** issues like documentation or infrastructure improvements, etc.

### Hotfix
- **hotfix** is dedicated to fixes regarding **critical issues** in the production environment.
