#### ID: N/A
The compound enforcer aggregates any combination of the available pedantic
enforcer rules. Besides that it is easier to configure than the single rules,
it is also more efficient because it has to parse the POM file of each Maven
module only once.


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

| Option | Default | Description |
|:-------|:--------|:------------|
| `pomSectionPriorities` | n/a | See [`sectionPriorities`](PedanticPomSectionOrderEnforcer). |
| `moduleOrderIgnores` | n/a | See [`ignoredModules`](PedanticModuleOrderEnforcer). |
| `dependenciesOrderBy` | n/a | See [`orderBy`](PedanticDependencyOrderEnforcer). |
| `dependenciesGroupIdPriorities` | n/a | See [`groupIdPriorities`](PedanticDependencyOrderEnforcer). |
| `dependenciesArtifactIdPriorities` | n/a | See [`artifactIdPriorities`](PedanticDependencyOrderEnforcer). |
| `dependenciesScopePriorities` | n/a | See [`scopePriorities`](PedanticDependencyOrderEnforcer). |
| `dependencyManagementOrderBy` | n/a | See [`orderBy`](PedanticDependencyManagementOrderEnforcer). |
| `dependencyManagementGroupIdPriorities` | n/a | See [`groupIdPriorities`](PedanticDependencyManagementOrderEnforcer). |
| `dependencyManagementArtifactIdPriorities` | n/a | See [`artifactIdPriorities`](PedanticDependencyManagementOrderEnforcer). |
| `dependencyManagementScopePriorities` | n/a | See [`scopePriorities`](PedanticDependencyManagementOrderEnforcer). |
| `manageDependencyVersions` | n/a | See [`manageVersions`](PedanticDependencyConfigurationEnforcer). |
| `allowUnmangedProjectVersions` | n/a | See [`allowUnmanagedProjectVersions`](PedanticDependencyConfigurationEnforcer). |
| `manageDependencyExclusions` | n/a | See [`manageExclusions`](PedanticDependencyConfigurationEnforcer). |
| `compileDependencies` | n/a | See [`compileDependencies`](PedanticDependencyScopeEnforcer). |
| `providedDependencies` | n/a | See [`providedDependencies`](PedanticDependencyScopeEnforcer). |
| `runtimeDependencies` | n/a | See [`runtimeDependencies`](PedanticDependencyScopeEnforcer). |
| `systemDependencies` | n/a | See [`systemDependencies`](PedanticDependencyScopeEnforcer). |
| `testDependencies` | n/a | See [`testDependencies`](PedanticDependencyScopeEnforcer). |
| `importDependencies` | n/a | See [`importDependencies`](PedanticDependencyScopeEnforcer). |
| `pluginManagementOrderBy` | n/a | See [`orderBy`](PedanticPluginManagementOrderEnforcer). |
| `pluginManagementGroupIdPriorities` | n/a | See [`groupIdPriorities`](PedanticPluginManagementOrderEnforcer). |
| `pluginManagementArtifactIdPriorities` | n/a | See [`artifactIdPriorities`](PedanticPluginManagementOrderEnforcer). |
| `pluginManagingPoms` | n/a | See [`pluginManagingPoms`](PedanticPluginManagementLocationEnforcer). |
| `managePluginVersions` | n/a | See [`managePluginVersions`](PedanticPluginConfigurationEnforcer). |
| `managePluginConfigurations` | n/a | See [`managePluginConfigurations`](PedanticPluginConfigurationEnforcer) |
| `managePluginDependencies` | n/a | See [`managePluginDependencies`](PedanticPluginConfigurationEnforcer) |

