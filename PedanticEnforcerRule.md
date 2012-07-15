IDs of the available pedantic enforcer rules. Use the
{@link CompoundPedanticEnforcer} to aggregate any combination of the enforcer
rules described below. The compound enforcer is more efficient because it
parses the POM file of each Maven module only once and delegates it to the
configured enforcer rules.

| ID | Enforcer | Description |
|:---|:---------|:------------|
| POM_SECTION_ORDER | [PedanticPomSectionOrderEnforcer](PedanticPomSectionOrderEnforcer) | This enforcer makes sure that the sections in your POM files are in a defined order. |
| MODULE_ORDER | [PedanticModuleOrderEnforcer](PedanticModuleOrderEnforcer) | This enforcer makes sure that your `modules` section is sorted alphabetically. |
| DEPENDENCY_MANAGEMENT_ORDER | [PedanticDependencyManagementOrderEnforcer](PedanticDependencyManagementOrderEnforcer) | This enforcer makes sure that all artifacts in your dependency management are ordered. |
| DEPENDENCY_ORDER | [PedanticDependencyOrderEnforcer](PedanticDependencyOrderEnforcer) | This enforcer makes sure that all artifacts in your dependencies section are ordered. |
| DEPENDENCY_CONFIGURATION | [PedanticDependencyConfigurationEnforcer](PedanticDependencyConfigurationEnforcer) |  |
| DEPENDENCY_SCOPE | [PedanticDependencyScopeEnforcer](PedanticDependencyScopeEnforcer) | Enforces that the configured dependencies have to be defined within a specific scope. |
| PLUGIN_MANAGEMENT_ORDER | [PedanticPluginManagementOrderEnforcer](PedanticPluginManagementOrderEnforcer) | This enforcer makes sure that all plugins in your plugin management section are ordered. |
| PLUGIN_CONFIGURATION | [PedanticPluginConfigurationEnforcer](PedanticPluginConfigurationEnforcer) |  |
| PLUGIN_MANAGEMENT_LOCATION | [PedanticPluginManagementLocationEnforcer](PedanticPluginManagementLocationEnforcer) |  |

