#### ID: n/a
The compound enforcer aggregates any combination of the available pedantic
enforcer rules. Besides that it is easier to configure than the single rules,
it is also more efficient because it has to parse the POM file of each Maven
module only once.


### Example
    <rules>
      <compound implementation="com.github.ferstl.maven.pomenforcers.CompoundPedanticEnforcer">
        <enforcers>POM_SECTION_ORDER,MODULE_ORDER,DEPENDENCY_MANAGEMENT_ORDER,DEPENDENCY_ORDER,DEPENDENCY_CONFIGURATION,DEPENDENCY_SCOPE,DEPENDENCY_MANAGEMENT_LOCATION,PLUGIN_MANAGEMENT_ORDER,PLUGIN_CONFIGURATION,PLUGIN_MANAGEMENT_LOCATION</enforcers>

        <!-- POM_SECTION configuration -->
        <pomSectionPriorities>roupId,artifactId,version,packaging</pomSectionPriorities>

        <!-- MODULE_ORDER configuration -->
        <moduleOrderIgnores>>dist-deb,dist-rpm</moduleOrderIgnores>

        <!-- DEPENDENCY_ORDER configuration -->
        <dependenciesOrderBy>scope,groupId,artifactId</dependenciesOrderBy>
        <dependenciesScopePriorities>compile,runtime,provided</dependenciesScopePriorities>
        <dependenciesGroupIdPriorities>com.myproject,com.mylibs</dependenciesGroupIdPriorities>
        <dependenciesArtifactIdPriorities>commons-,utils-</dependenciesArtifactIdPriorities>

        <!-- DEPENDENCY_MANAGEMENT_ORDER configuration -->
        <dependencyManagementOrderBy>scope,groupId,artifactId</dependencyManagementOrderBy>
        <dependencyManagementScopePriorities>compile,runtime,provided</dependencyManagementScopePriorities>
        <dependencyManagementGroupIdPriorities>com.myproject,com.mylibs</dependencyManagementGroupIdPriorities>
        <dependencyManagementArtifactIdPriorities>commons-,utils-</dependencyManagementArtifactIdPriorities>

        <!-- DEPENDENCY_CONFIGURATION configuration -->
        <manageDependencyVersions>true</manageDependencyVersions>
        <allowUnmangedProjectVersions>true</allowUnmangedProjectVersions>
        <manageDependencyExclusions>true</manageDependencyExclusions>

        <!-- DEPENDENCY_SCOPE configuration -->
        <compileDependencies>com.example:mylib1,com.example:mylib2</compileDependencies>
        <providedDependencies>javax.servlet:servlet-api</providedDependencies>
        <runtimeDependencies>com.example:myruntimelib</runtimeDependencies>
        <systemDependencies>com.sun:tools</systemDependencies>
        <testDependencies>org.junit:junit,org.hamcrest:hamcrest-library</testDependencies>
        <importDependencies>org.jboss:jboss-as-client</importDependencies>

        <!-- DEPENDENCY_MANAGEMENT_LOCATION configuration -->
        <dependencyManagingPoms>com.example.myproject:parent,com.example.myproject:subparent</dependencyManagingPoms>

        <!-- PLUGIN_MANAGEMENT_ORDER configuration -->
        <pluginManagementOrderBy>groupId,artifactId</pluginManagementOrderBy>
        <pluginManagementGroupIdPriorities>com.myproject.plugins,com.myproject.testplugins</pluginManagementGroupIdPriorities>
        <pluginManagementArtifactIdPriorities>mytest-,myintegrationtest-</pluginManagementArtifactIdPriorities>

        <!-- PLUGIN_CONFIGURATION configuration -->
        <managePluginVersions>true</managePluginVersions>
        <managePluginConfigurations>true</managePluginConfigurations>
        <managePluginDependencies>true</managePluginDependencies>

        <!-- PLUGIN_MANAGEMENT_LOCATION configuration -->
        <pluginManagingPoms>com.myproject:parent-pom</pluginManagingPoms>
      </compound>
    </rules>

### Configuration Options

| Option | Default | Description |
|:-------|:--------|:------------|
| `pomSectionPriorities` | n/a | See [PedanticPomSectionOrderEnforcer.sectionPriorities](PedanticPomSectionOrderEnforcer). |
| `moduleOrderIgnores` | n/a | See [PedanticModuleOrderEnforcer.ignoredModules](PedanticModuleOrderEnforcer). |
| `dependenciesOrderBy` | n/a | See [PedanticDependencyOrderEnforcer.orderBy](PedanticDependencyOrderEnforcer). |
| `dependenciesGroupIdPriorities` | n/a | See [PedanticDependencyOrderEnforcer.groupIdPriorities](PedanticDependencyOrderEnforcer). |
| `dependenciesArtifactIdPriorities` | n/a | See [PedanticDependencyOrderEnforcer.artifactIdPriorities](PedanticDependencyOrderEnforcer). |
| `dependenciesScopePriorities` | n/a | See [PedanticDependencyOrderEnforcer.scopePriorities](PedanticDependencyOrderEnforcer). |
| `dependencyManagementOrderBy` | n/a | See [PedanticDependencyManagementOrderEnforcer.orderBy](PedanticDependencyManagementOrderEnforcer). |
| `dependencyManagementGroupIdPriorities` | n/a | See [PedanticDependencyManagementOrderEnforcer.groupIdPriorities](PedanticDependencyManagementOrderEnforcer). |
| `dependencyManagementArtifactIdPriorities` | n/a | See [PedanticDependencyManagementOrderEnforcer.artifactIdPriorities](PedanticDependencyManagementOrderEnforcer). |
| `dependencyManagementScopePriorities` | n/a | See [PedanticDependencyManagementOrderEnforcer.scopePriorities](PedanticDependencyManagementOrderEnforcer). |
| `dependencyManagingPoms` | n/a | See [PedanticDependencyManagementLocationEnforcer.dependencyManagingPoms](PedanticDependencyManagementLocationEnforcer). |
| `manageDependencyVersions` | n/a | See [PedanticDependencyConfigurationEnforcer.manageVersions](PedanticDependencyConfigurationEnforcer). |
| `allowUnmangedProjectVersions` | n/a | See [PedanticDependencyConfigurationEnforcer.allowUnmanagedProjectVersions](PedanticDependencyConfigurationEnforcer). |
| `manageDependencyExclusions` | n/a | See [PedanticDependencyConfigurationEnforcer.manageExclusions](PedanticDependencyConfigurationEnforcer). |
| `compileDependencies` | n/a | See [PedanticDependencyScopeEnforcer.compileDependencies](PedanticDependencyScopeEnforcer). |
| `providedDependencies` | n/a | See [PedanticDependencyScopeEnforcer.providedDependencies](PedanticDependencyScopeEnforcer). |
| `runtimeDependencies` | n/a | See [PedanticDependencyScopeEnforcer.runtimeDependencies](PedanticDependencyScopeEnforcer). |
| `systemDependencies` | n/a | See [PedanticDependencyScopeEnforcer.systemDependencies](PedanticDependencyScopeEnforcer). |
| `testDependencies` | n/a | See [PedanticDependencyScopeEnforcer.testDependencies](PedanticDependencyScopeEnforcer). |
| `importDependencies` | n/a | See [PedanticDependencyScopeEnforcer.importDependencies](PedanticDependencyScopeEnforcer). |
| `pluginManagementOrderBy` | n/a | See [PedanticPluginManagementOrderEnforcer.orderBy](PedanticPluginManagementOrderEnforcer). |
| `pluginManagementGroupIdPriorities` | n/a | See [PedanticPluginManagementOrderEnforcer.groupIdPriorities](PedanticPluginManagementOrderEnforcer). |
| `pluginManagementArtifactIdPriorities` | n/a | See [PedanticPluginManagementOrderEnforcer.artifactIdPriorities](PedanticPluginManagementOrderEnforcer). |
| `pluginManagingPoms` | n/a | See [PedanticPluginManagementLocationEnforcer.pluginManagingPoms](PedanticPluginManagementLocationEnforcer). |
| `managePluginVersions` | n/a | See [PedanticPluginConfigurationEnforcer.managePluginVersions](PedanticPluginConfigurationEnforcer). |
| `managePluginConfigurations` | n/a | See [PedanticPluginConfigurationEnforcer.managePluginConfigurations](PedanticPluginConfigurationEnforcer) |
| `managePluginDependencies` | n/a | See [PedanticPluginConfigurationEnforcer.managePluginDependencies](PedanticPluginConfigurationEnforcer) |

