### Compund Enforcer
Use the compound enforcer to aggregate any combination of the enforcer rules described below. The compound enforcer is more efficient because it parses the POM file of each Maven module only once and delegates it to the configured enforcer rules.
 * [CompoundPedanticEnforcer](CompoundPedanticEnforcer)

### Rules that keep your POM in order
* [PedanticPomSectionOrderEnforcer](PedanticPomSectionOrderEnforcer)
* [PedanticModuleOrderEnforcer](PedanticModuleOrderEnforcer)
* [PedanticDependencyManagementOrderEnforcer](PedanticDependencyManagementOrderEnforcer)
* [PedanticDependencyOrderEnforcer](PedanticDependencyOrderEnforcer)
* [PedanticPluginManagementOrderEnforcer](PedanticPluginManagementOrderEnforcer)