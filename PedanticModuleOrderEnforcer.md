#### ID: `MODULE_ORDER`
This enforcer makes sure that your `<modules>` section is sorted alphabetically. Modules that should occur at a specific position in the `<modules>` section can be ignored.

### Example
    <rules>
      <moduleOrder implementation="com.github.ferstl.maven.pomenforcer.PedanticModuleOrderEnforcer">
      <!-- These modules may occur at any place in the modules section -->
      <ignoredModules>dist-deb,dist-rpm</ignoredModules>
    </rules>

### Configuration Options
#### `ignoredModules`
Comma-separated list of modules that should be ignored. These modules may occur at any place in the `<modules>` section.

##### Default
n/a
