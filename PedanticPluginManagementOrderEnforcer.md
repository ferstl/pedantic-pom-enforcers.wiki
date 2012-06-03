#### ID: `PLUGIN_MANAGEMENT_ORDER`
This enforcer makes sure that all plugins in your plugin management section are ordered. The ordering can be defined by any combination of `groupId` and `artifactId`. Each of these attributes may be given a priority.

### Example
    <rules>
      <pluginManagementOrder implementation="com.github.ferstl.maven.pomenforcer.PedanticPluginManagementOrderEnforcer">
      <!-- order by groupId and artifactId (default) -->
      <orderBy>groupId,artifactId</orderBy>
      <!-- all group IDs starting with com.myproject.plugins and com.myproject.testplugins should occur first -->
      <groupIdPriorities>com.myproject.plugins,com.myproject.testplugins</groupIdPriorities>
      <!-- all artifact IDs starting with mytest and myintegrationtest should occur first -->
      <artifactIdPriorities>mytest-,myintegrationtest-</artifactIdPriorities>
    </rules>

### Configuration Options
#### `orderBy`
Defines the general alphabetical ordering of the declared artifacts.

##### Default
`groupId,artifactId`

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
