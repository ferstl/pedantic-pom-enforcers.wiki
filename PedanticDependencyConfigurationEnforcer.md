#### ID: [PedanticEnforcerRule.DEPENDENCY_CONFIGURATION](PedanticEnforcerRule)
Since: 1.0.0

This enforcer makes sure that dependency versions and exclusions are declared in the
`<dependencyManagement>` section.

### Example
    <rules>
      <dependencConfiguration implementation="com.github.ferstl.maven.pomenforcers.PedanticDependencyConfigurationEnforcer">
        <!-- Manage dependency versions in dependency management -->
        <manageVersions>true</manageVersions>
        <!-- allow property references such as ${project.version} as versions outside dependency management -->
        <allowUnmanagedProjectVersions>true</allowUnmanagedProjectVersions>
        <!-- set the allowed property names for the allowUnmanagedProjectVersions option -->
        <allowedUnmanagedProjectVersionProperties>some-property.version,some-other.version</allowedUnmanagedProjectVersionProperties>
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
| `allowedUnmanagedProjectVersionProperties` | `project.version,version` | Comma-separated list of Maven property variable names (without the ${...} decorators) which are allowed to be used as version references outside dependency management. Has no effect if `allowUnmanagedProjectVersions` is set to `false`. Since: 2.2.0 |
| `manageExclusions` | `true` | If set to `true`, all dependency exclusions must be declared in the dependency management. Since: 1.0.0 |

