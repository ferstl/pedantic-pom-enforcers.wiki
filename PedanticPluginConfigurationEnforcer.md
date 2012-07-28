#### ID: [PedanticEnforcerRule.PLUGIN_CONFIGURATION](PedanticEnforcerRule)
Enforces that plugins are configured in the `pluginManagement` section.

### Example
    <rules>
      <pluginConfiguration implementation="com.github.ferstl.maven.pomenforcers.PedanticPluginConfigurationEnforcer">
        <!-- all plugin versions have to be defined in plugin managment -->
        <manageVersions>true</manageVersions>
        <!-- plugin configuration (except execution configuration) has to be defined in plugin management. -->
        <manageConfigurations>true</anageConfigurations>
      </pluginConfiguration>
    </rules>


### Configuration Options

| Option | Default | Description |
|:-------|:--------|:------------|
| `manageVersions` | `true` | Enforces plugin versions to be defined in `<pluginManagement>`. |
| `manageConfigurations` | `true` | Enforces plugin `configuration` to be defined in `<pluginManagement>`. |
| `manageDependencies` | `true` | Enforces plugin dependencies to be defined in `<pluginManagement>`. |

