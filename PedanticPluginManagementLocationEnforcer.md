#### ID: [PedanticEnforcerRule.PLUGIN_MANAGEMENT_LOCATION](PedanticEnforcerRule)
Since: 1.0.0

Enforces that only a well-defined set of POMs may declare plugin management.

### Example
    <rules>
      <pluginManagemenLocation implementation="com.github.ferstl.maven.pomenforcers.PedanticPluginManagementLocationEnforcer">
        <!-- Only these POMs may declare plugin management -->
        <pluginManagingPoms>com.example.myproject:parent,com.example.myproject:subparent</pluginManagingPoms>
      </pluginManagemenLocation>
    </rules>


### Configuration Options

| Option | Default | Description |
|:-------|:--------|:------------|
| `allowParentPoms` | `false` | Indicates whether parent POMs are generally allowed to manage plugins. Since: 1.2.0 |
| `pluginManagingPoms` | n/a | Comma separated list of POMs that may declare `<pluginManagement>`. Each POM has to be defined in the format `groupId:artifactId`. Since: 1.0.0 |

