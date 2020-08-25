#### ID: [PedanticEnforcerRule.DEPENDENCY_CONFIGURATION](PedanticEnforcerRule)
Since: 1.0.0

This enforcer makes sure that dependency versions and exclusions are declared in the
`<dependencyManagement>` section.

### Example
    <rules>
      <dependencConfiguration implementation="com.github.ferstl.maven.pomenforcers.PedanticDependencyConfigurationEnforcer">
        <!-- Manage dependency versions in dependency management -->
        <manageVersions>true</manageVersions>
        <!-- allow ${project.version} outside dependency management -->
        <allowUnmanagedProjectVersions>true</allowUnmanagedProjectVersions>
        <!-- all dependency exclusions must be defined in dependency managment -->
        <manageExclusions>true</manageExclusions>
      </dependencyConfiguration>
    </rules>


### Configuration Options

| Option | Default | Description |
|:-------|:--------|:------------|
| `warnOnly` | false | If set to `true`, the enforcer rule will only issue a warning in the log and not fail the build. Enabling this option is a good way to start using the enforcer rules in an already existing project. Since: 2.0.0 |
| `manageVersions` | `true` | If set to `true`, all dependency versions have to be defined in the dependency management. Since: 1.0.0 |
| `allowUnmanagedProjectVersions` | `true` | If set to `true`, `<version>${project.version}</version>` may be used within the dependencies section. Since: 1.0.0 |
| `manageExclusions` | `true` | If set to `true`, all dependency exclusions must be declared in the dependency management. Since: 1.0.0 |

