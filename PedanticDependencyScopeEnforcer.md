#### ID: [PedanticEnforcerRule.DEPENDENCY_SCOPE](PedanticEnforcerRule)
Enforces that the configured dependencies have to be defined within a specific scope.

### Example
    <rules>
      <dependencyScope implementation="com.github.ferstl.maven.pomenforcers.PedanticDependencyScopeEnforcer">
        <!-- These dependencies can only be defined in test scope -->
        <testDependencies>junit:junit,org.hamcrest:hamcrest-library,org.mockito:mockito-core</testDependencies>

        <!-- These dependencies can only be defined in provided scope -->
        <providedDependencies>javax.servlet:servlet-api</providedDependencies>
      </dependencyScope>
    </rules>


### Configuration Options

| Option | Default | Description |
|:-------|:--------|:------------|
| `compileDependencies` | n/a | Comma-separated list of `compile` scope dependencies in the format `groupId:artifactId`. |
| `providedDependencies` | n/a | Comma-separated list of `provided` scope dependencies in the format `groupId:artifactId`. |
| `runtimeDependencies` | n/a | Comma-separated list of `runtime` scope dependencies in the format `groupId:artifactId`. |
| `systemDependencies` | n/a | Comma-separated list of `system` scope dependencies in the format `groupId:artifactId`. |
| `testDependencies` | n/a | Comma-separated list of `test` scope dependencies in the format `groupId:artifactId`. |
| `importDependencies` | n/a | Comma-separated list of `import` scope dependencies in the format `groupId:artifactId`. |

