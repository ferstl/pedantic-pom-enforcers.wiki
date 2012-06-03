This enforcer makes sure that your `<modules>` section is sorted alphabetically. Modules that should occur at a specific position in the `<modules>` section can be ignored.

### Configuration Options
#### `ignoredModules`
Comma-separated list of modules that should be ignored. These modules may occur at any place in the `<modules>` section.

##### ID
`MODULE_ORDER`

##### Default
n/a

##### Example
    <rules>
      <moduleOrder implementation="ch.sferstl.maven.pomenforcer.PedanticModuleOrderEnforcer">
      <!-- These modules may occur at any place in the modules section -->
      <ignoredModules>dist-deb,dist-rpm</ignoredModules>
    </rules