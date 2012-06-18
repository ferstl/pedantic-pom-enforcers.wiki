#### ID: `n/a`
The compund enforcer aggregates any combination of the available pedantic enforcer rules. Besides that it is easier to configure than the single rules, it is also more efficient because it has to parse the POM file of each Maven module only once.

### Example
    <rules>
      <enforcers>POM_SECTION_ORDER,MODULE_ORDER,DEPENDENCY_MANAGEMENT_ORDER,DEPENDENCY_ORDER,PLUGIN_MANAGEMENT_ORDER,PLUGIN_VERSION,PLUGIN_MANAGEMENT_LOCATION</enforcers>
      <pomSectionPriorities>roupId,artifactId,version,packaging</pomSectionPriorities>

      <moduleOrderIgnores>>dist-deb,dist-rpm</moduleOrderIgnores>

      <dependenciesOrderBy>scope,groupId,artifactId</dependenciesOrderBy>
      <dependenciesScopePriorities>compile,runtime,provided</dependenciesScopePriorities>
      <dependenciesGroupIdPriorities>com.myproject,com.mylibs</dependenciesGroupIdPriorities>
      <dependenciesArtifactIdPriorities>commons-,utils-</dependenciesArtifactIdPriorities>

      <dependencyManagementOrderBy>scope,groupId,artifactId</dependencyManagementOrderBy>
      <dependencyManagementScopePriorities>compile,runtime,provided</dependencyManagementScopePriorities>
      <dependencyManagementGroupIdPriorities>com.myproject,com.mylibs</dependencyManagementGroupIdPriorities>
      <dependencyManagementArtifactIdPriorities>commons-,utils-</dependencyManagementArtifactIdPriorities>

      <pluginManagementOrderBy>groupId,artifactId</pluginManagementOrderBy>
      <pluginManagementGroupIdPriorities>com.myproject.plugins,com.myproject.testplugins</pluginManagementGroupIdPriorities>
      <pluginManagementArtifactIdPriorities>mytest-,myintegrationtest-</pluginManagementArtifactIdPriorities>

      <pluginManagingPoms>com.myproject:parent-pom</pluginManagingPoms>
    </rules>

### Configuration Options
#### `enforcers`
Comma-separated list of IDs of the pedantic enforcer rules to apply. The enforcer rules will be applied in the order in which they are defined.

##### Default
`n/a`

***

#### `pomSectionPriorities`
See [PedanticPomSectionOrderEnforcer](PedanticPomSectionOrderEnforcer)

***

#### `moduleOrderIgnores`
See [PedanticModuleOrderEnforcer](PedanticModuleOrderEnforcer)

***

#### `dependenciesOrderBy`
See [PedanticDependencyOrderEnforcer](PedanticDependencyOrderEnforcer)

***

#### `dependenciesScopePriorities`
See [PedanticDependencyOrderEnforcer](PedanticDependencyOrderEnforcer)

***

#### `dependenciesGroupIdPriorities`
See [PedanticDependencyOrderEnforcer](PedanticDependencyOrderEnforcer)

***

#### `dependenciesArtifactIdPriorities`
See [PedanticDependencyOrderEnforcer](PedanticDependencyOrderEnforcer)

***

#### `dependencyManagementOrderBy`
See [PedanticDependencyManagementOrderEnforcer](PedanticDependencyManagementOrderEnforcer)

***

#### `dependencyManagementScopePriorities`
See [PedanticDependencyManagementOrderEnforcer](PedanticDependencyManagementOrderEnforcer)

***

#### `dependencyManagementGroupIdPriorities`
See [PedanticDependencyManagementOrderEnforcer](PedanticDependencyManagementOrderEnforcer)

***

#### `dependencyManagementArtifactIdPriorities`
See [PedanticDependencyManagementOrderEnforcer](PedanticDependencyManagementOrderEnforcer)

***

#### `pluginManagementOrderBy`
See [PedanticPluginManagementOrderEnforcer](PedanticPluginManagementOrderEnforcer)

***

#### `pluginManagementGroupIdPriorities`
See [PedanticPluginManagementOrderEnforcer](PedanticPluginManagementOrderEnforcer)

***

#### `pluginManagementArtifactIdPriorities`
See [PedanticPluginManagementOrderEnforcer](PedanticDependencyManagementOrderEnforcer)

#### `pluginManagingPoms`
See [PedanticPluginManagementLocationEnforcer](PedanticPluginManagementLocationEnforcer)
