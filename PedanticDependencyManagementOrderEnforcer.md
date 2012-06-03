#### ID: `DEPENDENCY_MANAGEMENT_ORDER`
This enforcer makes sure that all artifacts in your dependency management are ordered. The ordering can be defined by any combination of `scope`, `groupId` and `artifactId`. Each of these attributes may be given a priority.

### Example
    <rules>
      <dependencyManagementOrder implementation="com.github.ferstl.maven.pomenforcer.PedanticDependencyManagementOrderEnforcer">
      <!-- order by scope, groupId and artifactId (default) -->
      <orderBy>scope,groupId,artifactId</orderBy>
      <!-- runtime scope should occur before provided scope -->
      <scopePriorities>compile,runtime,provided</scopePriorities>
      <!-- all group IDs starting with com.myproject and com.mylibs should occur first -->
      <groupIdPriorities>com.myproject,com.mylibs</groupIdPriorities>
      <!-- all artifact IDs starting with commons- and utils- should occur first -->
      <artifactIdPriorities>commons-,utils-</artifactIdPriorities>
    </rules>

### Configuration Options
#### `orderBy`
Defines the general alphabetical ordering of the declared artifacts.

##### Default
`scope,groupId,artifactId`

***

#### `scopePriorities`
Comma-separated list of scopes that should occur first. All scopes that are not defined in the list have to be ordered alphabetically.

##### Default
n/a

***

#### `groupIdPriorities`
Comma-separated list of priorized group IDs. When this property is defined, all group IDs that **start with** one of the elements in the list have to occur first in the order in which they are defined. All group IDs that are not defined in the list have to be ordered alphabetically.

##### Default
n/a

***

#### `artifactIdPriorities`
Comma-separated list of priorized artifact IDs. When this property is defined, all artifact IDs that **start with** one of the elements in the list have to occur first in the order in which they are defined. All artifact IDs that are not defined in the list have to be ordered alphabetically.

##### Default
n/a
