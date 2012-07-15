IDs of the available pedantic enforcer rules. Use the
{@link CompoundPedanticEnforcer} to aggregate any combination of the enforcer
rules described below. The compound enforcer is more efficient because it
parses the POM file of each Maven module only once and delegates it to the
configured enforcer rules.

| Enforcer | ID | Description |
|:---------|:---|:------------|
| [PedanticPomSectionOrderEnforcer](PedanticPomSectionOrderEnforcer) | POM_SECTION_ORDER | This enforcer makes sure that the sections in your POM files are in a defined order. |
| [PedanticModuleOrderEnforcer](PedanticModuleOrderEnforcer) | MODULE_ORDER | This enforcer makes sure that your `modules` section is sorted alphabetically. |
| [PedanticDependencyManagementOrderEnforcer](PedanticDependencyManagementOrderEnforcer) | DEPENDENCY_MANAGEMENT_ORDER | This enforcer makes sure that all artifacts in your dependency management are ordered. |
| [PedanticDependencyOrderEnforcer](PedanticDependencyOrderEnforcer) | DEPENDENCY_ORDER | This enforcer makes sure that all artifacts in your dependencies section are ordered. |
| [PedanticDependencyConfigurationEnforcer](PedanticDependencyConfigurationEnforcer) | DEPENDENCY_CONFIGURATION |  |
| [PedanticDependencyScopeEnforcer](PedanticDependencyScopeEnforcer) | DEPENDENCY_SCOPE | Enforces that the configured dependencies have to be defined within a specific scope. |
| [PedanticPluginManagementOrderEnforcer](PedanticPluginManagementOrderEnforcer) | PLUGIN_MANAGEMENT_ORDER | This enforcer makes sure that all plugins in your plugin management section are ordered. |
| [PedanticPluginConfigurationEnforcer](PedanticPluginConfigurationEnforcer) | PLUGIN_CONFIGURATION | Enforces that plugins are configured in the `pluginManagement` section. |
| [PedanticPluginManagementLocationEnforcer](PedanticPluginManagementLocationEnforcer) | PLUGIN_MANAGEMENT_LOCATION |  |

