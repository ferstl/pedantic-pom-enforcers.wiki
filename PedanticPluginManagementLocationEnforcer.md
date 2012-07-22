#### ID: [`PLUGIN_CONFIGURATION`](PedanticEnforcerRule)
Enforces that only a well-defined set of POMs may declare plugin management.

### Example
    <rules>
      <pluginConfiguration implementation="com.github.ferstl.maven.pomenforcers.PedanticPluginManagementLocationEnforcer">
        <!-- Only these POMs may declare plugin management -->
        <pluginManagingPoms>com.example.myproject:parent,com.example.myproject:subparent</pluginManagingPoms>
      </pluginConfiguration>
    </rules>



