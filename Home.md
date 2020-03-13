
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

## Technical details

### Migration types analysis
Migrate the Octopus server from one space to another space can including these types:
* basic types which have no dependencies on other types: 'actiontemplates', 'artifacts', 'certificates', 'dashboardconfiguration', 'environments', 'feeds', 'interruptions', 'machinepolicies', 'machines', 'proxies', 'subscriptions', 'tagsets', 'teams', 'libraryvariablesets', 'workerpools' etc
* complex types which have dependencies on other types: 'workers', 'lifecycles', 'projectgroups', 'projects', 'tenants', 'channels', projecttriggers etc
* child types which must be migrated after parent types are migrated: tenantvariables, variables, deploymentprocesses
* other types which cannot be migrated easily or may not be necessary to migrate: accounts, events, machineroles/all, packages, useronboarding, dashboard, dashboard/dynamic, deployments, tasks, variables/names

#### Basic types
Octopus server types/entities are represented as a tree. The leaves are basic types that have no dependencies on other types. When migrating these types from space to space, we do not have to worry about the links, dependencies or references among them. We can just create them into a new space from a local file by calling the "POST" API. Below is an example of a basic type:
```yaml
Id: Environments-21
Name: alpha
Description: ''
SortOrder: 3
UseGuidedFailure: false
AllowDynamicInfrastructure: false
SpaceId: Spaces-1
ExtensionSettings: []
Links:
  Self: /api/Spaces-1/environments/Environments-21
  Machines: /api/Spaces-1/environments/Environments-21/machines{?skip,take,partialName,roles,isDisabled,healthStatuses,commStyles,tenantIds,tenantTags,shellNames}
  SinglyScopedVariableDetails: /api/Spaces-1/environments/Environments-21/singlyScopedVariableDetails
  Metadata: /api/Spaces-1/environments/Environments-21/metadata
```
#### Complex types
Some other types have references/links/dependencies to the other types. So when we creating them into the new space, we need to rebuild the links to the existing types in the new space. We must strictly follow the dependencies hierarchy and creating the new types one by one from children to parents. In the old space, the links/references/dependencies are mostly like:
```yaml
- Id: Tenants-34
  Name: abc
  TenantTags:
  - FeatureFlags/DEF
  ProjectEnvironments:
    Projects-48:
    - Environments-1
    - Environments-2
    Projects-5:
    - Environments-2
  SpaceId: Spaces-1
  ClonedFromTenantId: null
  Description: null
  Links:
    Self: /api/Spaces-1/tenants/Tenants-34
    Variables: /api/Spaces-1/tenants/Tenants-34/variables
    Web: /app#/Spaces-1/tenants/Tenants-34
    Logo: /api/Spaces-1/tenants/Tenants-34/logo?cb=2019.10.4
```
In order to migrate Tenants-34 to the new space, we need to find the names of Projects-48, Environments-1, Environments-2, and Projects-5 in the old space. Through these names, we can find their new ids in the new space, and replace these old ids in the YAML payload with the new ids in the new space.

#### Child types
Child types need post-processing, such as deploymentprocesses, variables, and tenant variables.
```yaml
Id: variableset-LibraryVariableSets-481
OwnerId: LibraryVariableSets-481
Version: 1
Variables:
- Id: 918aba37-212d-7faa-729c-d4e6bc6e5148
  Name: ssd
  Value: null
  Description: null
  Scope: {}
  IsEditable: true
  Prompt: null
  Type: String
  IsSensitive: false
ScopeValues:
  Environments:
  - Id: Environments-4
    Name: Dev
  Machines:
  - Id: Machines-282
    Name: DWeb02
  Actions: []
  Roles:
  - Id: EShopOnContainers
    Name: EShopOnContainers
  - Id: K8S Admin
    Name: K8S Admin
  Channels: []
  TenantTags:
  - Id: Hosting/Dedicated
    Name: Dedicated
  - Id: Hosting/Shared
    Name: Shared
SpaceId: Spaces-1
Links:
  Self: /api/Spaces-1/variables/variableset-LibraryVariableSets-481
```

### Migration code analysis
#### Map the same item in the old space to the new space
Initially, I investigated each complex type which has links to other types and developed the code to aim for the dictionary locations which contain links and replace the links with the new links. The code is lengthy and error-prone. Later, I came up with a new idea and improved the migration script dramatically: Build an id_to_id_map while creating types in the new space. For the same entity of a type, the key is the old id in the old space and the value is the new id in the new space. For the types to be cloned, I store the id as the key and item payload as the value in another map, id_payload_map.
```yaml
ActionTemplates-1: ActionTemplates-195
Channels-10: Channels-265
Environments-1: Environments-121
LibraryVariableSets-1: LibraryVariableSets-159
Lifecycles-1: Lifecycles-125
MachinePolicies-1: MachinePolicies-84
ProjectGroups-1: ProjectGroups-186
Projects-2: Projects-206
TagSets-1: TagSets-184
Tenants-10: Tenants-318
WorkerPools-1: WorkerPools-145
Workers-2: Workers-171
feeds-builtin: Feeds-1108
teams-spacemanagers-Spaces-1: teams-spacemanagers-Spaces-144
```
Treat any type blindly as a python dictionary, run a recursive search. Whenever a string is found, search the string as the key in the id_to_id_map, if the string is a key in the id_to_id_map, replace the string with the value in the map. If the string is a key in id_payload_map, replace all ids in the payload with the new id and post the payload to the new space. It is a recursive call and it will run until all child types are created. In some special payload, the key in the payload dictionary could be an id too, like the above tenant type example. Replacing keys in the dictionary while iterating the dictionary is dangerous and should be treated carefully. Please see methods __replace_ids() and __clone_item_to_space. The new idea reduced the code complex and reduced the code by hundreds of lines. One minor issue: if someone names an Environment as id style like "Environments-100", not "Beta", "Gamma", it could break the replacing id logic.

#### special mapping not by names
The type of channels is a bit special. the name is not unique: channel "Default" could be in different projects, so we use both channel names and project id to find the match. The type of releases is similar. "releases" has no name and is unique by "Version" and "ProjectId".


#### Pre-processing
For some types, minor preparation processing is needed. Tenant Tags (tagsets) __prepare_tag_set (a bit complicate); __prepare_project and __prepare_library_variable_set (we do not want to clone the child items first; child items will be created automatically when the parent item is created)

#### Post-processing
Child types need post-processing, such as deploymentprocesses, variables, and tenant variables. Migrating projects, tenants, and libraryvariablesets will create empty deploymentprocesses, variables, and tenantvariables. The migration tool needs to run post-processing to "PUT" the child types after migrating the parent types.

#### Tenant Tags (tagsets)
Recursively clone only required tags wherever the tags referenced in other items;  use tag's canonical name as the key and value in the src_id_vs_dst_id_map. Now we do not need to clone all tags first before cloning other items. The tenant tags are created on the fly with any entities linking to the tenant tags. Because tenant tags do not follow the style of the rest Octopus entities. The most Octopus entities generally have id/name, and when they are referenced, they are referenced by id like Channels-1. However, when tenant tags are referenced by other entities, they are referenced as the actual canonical name like Pod/TenantSun, so you do not have to know the id to find the link and you can directly create the tenant tags when you see the link. If the destination space already has the same tagset, each tag of each tagset must use the destination Tag ID not the source Tag ID, so we have to replace each tag id with the destination ones, otherwise, it shows"Tag Id is in invalid format." What about additional Tag ID in the source space? Do we need to remove the ID from the source tag? Yes!!!

## Authentication
You can use user_name/password instead of API-KEY to log in and call Octopus APIs. You do need to explicitly put user_name/password or api_key in the configuration file shown below. These values should be specified in the command line.
```json
{
  "octopus_endpoint": "https://demo.octopusdeploy.com/api/",
  "octopus_name": "octopus_demo_server",
  "user_name": "guest",
  "password": "guest",
  "api_key": null
}
```

## Other notes
* The code does not clone interruptions.
* The code does not clone artifacts.
* add workaround for variables/all (504 Gateway Time-out) and clone variables; TODO: remove the workaround after fixing https://help.octopus.com/t/504-gateway-time-out-on-getting-all-variables/24732
* LibraryVariableSets-100 has many versions, so need to sort and write versions one by one; but it seems not very useful for the destination space to keep all versions; so just put the last version.
* Wherever "Version" is seen in the payload, it must match "Version" from the new space by calling "GET" first before running a "PUT" operation
* clone_child can handle both deploymentprocesses and variables
* Octopus bug: PUT variables does not return ScopeValues
* TODO: For replace_ids, what if a key is a dict?
* Why replace_ids had a glitch: when the input is 10 items, only 9 of them are replaced with the new ids; Reason: when key is an id, we pop the value and assign the value to the new key. This could cause an unexpected result while iterating the dict. The solution is to iterate the deep copy of dict.keys() not dict.items()
