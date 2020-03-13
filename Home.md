
# Design thoughts

## Goal
An Octopus API client tool across the different platform to manage Octopus server: get, update, process, server migration
* An Octopus client tool running on all platform/OS, instead of just PowerShell/C#.
* Team has full control of the tool and can customize it based on the team's needs.
* An Octopus server/space migration tool is missing on the market and this tool is going to solve it. The existing import/export tool cannot do the job for space to space migration and does not work if the source server and destination server are the different versions.

## Current tools
* PowerShell
* C#
* For migration, here is the hacky way: [Octopus site/server migration](https://github.com/OctopusDeploy/Issues/issues/5451#issuecomment-533960659)

## The feature proposals for the tool
* Get and keep all server configurations/settings as a source of truth locally or in a repository
* Create new entities from local file
* Clone new entities from the server entities of the same type in the same space
* Modify/update the existing server entities
* Delete entities
* Migrate the server entities from space to space and also from server to server

### Get
* get all types
* get one type of entities
* get single entity by name
* get single entity by id
* get single entity with child entity
* get a project

### Create
* create a new entity by name using the local file
* create a new release
* create a new deployment

### Clone inside one space
* clone a new entity by name from the same type on the same Octopus server
* clone a project including deployment process
* clone a deployment process step from an existing step

### Update
* update an entity by name using the local file
* update an entity by id using the local file

### Delete
* delete an entity
* delete all entities of one type
* delete a project
* delete a deployment process step

### Child
* get a child entity by parent name and type
* clone a child entity of a parent entity from another parent
* update a child entity by parent name and type from a local file

### Migrate
* migrate types from one space to another space
* migrate types from one server to another server
* export the project to another Octopus server using Octopus import/export APIs
* import the project using Octopus import/export APIs

### Misc
* Merge an entity
* Update the variable sets for a project by adding or removing a suffix

# Technical details

## Migration
### Types analysis
Migrate the Octopus server from one space to another space can including these types:
* basic types which have no dependencies on other types: 'actiontemplates', 'artifacts', 'certificates', 'dashboardconfiguration', 'environments', 'feeds', 'interruptions', 'machinepolicies', 'machines', 'proxies', 'subscriptions', 'tagsets', 'teams', 'libraryvariablesets', 'workerpools' etc
* complex types which have dependencies on other types: 'workers', 'lifecycles', 'projectgroups', 'projects', 'tenants', 'channels', projecttriggers etc
* child types which must be migrated after parent types are migrated: tenantvariables, variables, deploymentprocesses
* other types which cannot be migrated easily or may not be necessary to migrate: accounts, events, machineroles/all, packages, useronboarding, dashboard, dashboard/dynamic, deployments, tasks, variables/names

