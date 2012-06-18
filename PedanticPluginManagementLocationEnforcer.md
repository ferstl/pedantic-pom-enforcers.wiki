#### ID: `PLUGIN_MANAGEMENT_LOCATION`
This enforcer allows only a set of specific POM files to declare `<pluginManagement>`. The POM files have to be defined in the format `groupId:artifactId`.

### Example
    <rules>
      <example implementation="com.github.ferstl.maven.pomenforcers.PedanticPluginManagementLocationEnforcer">
      <pluginManagingPoms>com.myproject:parent,com.myproject.subtree:parent</pluginManagingPoms>
    </rules>

### Configuration Options
#### `pluginManagingPoms`
Comma-separated list of POMs that may declare `<pluginManagement>`. Each entry has to be in the format `groupId:artifactId`.

##### Default
`n/a`
