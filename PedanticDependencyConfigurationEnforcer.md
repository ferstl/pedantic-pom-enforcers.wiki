#### ID: [PedanticEnforcerRule.DEPENDENCY_ORDER](PedanticEnforcerRule)
This enforcer makes sure that all artifacts in your dependencies section are
ordered. The ordering can be defined by any combination of `scope`, `groupId`
and `artifactId`. Each of these attributes may be given a priority.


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
| `manageVersions` | `true` | If set to `true`, all dependency versions have to be defined in the dependency management. |
| `allowUnmanagedProjectVersions` | `true` | If set to `true`, `<version>${project.version}</version>` may be used within the dependencies section. |
| `manageExclusions` | `true` | If set to `true`, all dependency exclusions must be declared in the dependency management. |

