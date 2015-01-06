#### ID: [PedanticEnforcerRule.DEPENDENCY_MANAGEMENT_LOCATION](PedanticEnforcerRule)
Since: 1.0.0

Enforces that only a well-defined set of POMs may declare dependency management.

### Example
    <rules>
      <dependencyManagementLocation implementation="com.github.ferstl.maven.pomenforcers.PedanticDependencyManagementLocationEnforcer">
        <!-- Only these POMs may declare dependency management -->
        <dependencyManagingPoms>com.example.myproject:parent,com.example.myproject:subparent</dependencyManagingPoms>
      </dependencyManagementLocation>
    </rules>


### Configuration Options

| Option | Default | Description |
|:-------|:--------|:------------|
| `allowParentPoms` | `false` | Indicates whether parent POMs are generally allowed to manage plugins. Since: 1.2.0 |
| `dependencyManagingPoms` | n/a | Comma separated list of POMs that may declare `<dependencyManagement>`. Each POM has to be defined in the format `groupId:artifactId`. Since: 1.0.0 |

