#### ID: [PedanticEnforcerRule.DEPENDENCY_SCOPE](PedanticEnforcerRule)
Since: 1.0.0

Enforces that the configured dependencies have to be defined within a specific scope.
Wildcards are supported in the following formats (see example below):
- Full wildcard: "*", matches everything
- Leading wildcard: "*foo", matches everything that ends with "foo"
- Trailing wildcard: "foo*", matches everything that starts with "foo"
- Containing wildcard: "\*foo\*", matches everything that contains with "foo"

### Example
    <rules>
      <dependencyScope implementation="com.github.ferstl.maven.pomenforcers.PedanticDependencyScopeEnforcer">
        <!-- These dependencies can only be defined in test scope -->
        <testDependencies>junit:junit,org.hamcrest:*,org.mockito:mockito-core</testDependencies>
        <!-- These dependencies can only be defined in provided scope -->
        <providedDependencies>javax.servlet:servlet-api</providedDependencies>
      </dependencyScope>
    </rules>


### Configuration Options

| Option | Default | Description |
|:-------|:--------|:------------|
| `warnOnly` | false | If set to `true`, the enforcer rule will only issue a warning in the log and not fail the build. Enabling this option is a good way to start using the enforcer rules in an already existing project. Since: 2.0.0 |
| `compileDependencies` | n/a | Comma-separated list of `compile` scope dependencies in the format `groupId:artifactId`. Since: 1.0.0 |
| `providedDependencies` | n/a | Comma-separated list of `provided` scope dependencies in the format `groupId:artifactId`. Since: 1.0.0 |
| `runtimeDependencies` | n/a | Comma-separated list of `runtime` scope dependencies in the format `groupId:artifactId`. Since: 1.0.0 |
| `systemDependencies` | n/a | Comma-separated list of `system` scope dependencies in the format `groupId:artifactId`. Since: 1.0.0 |
| `testDependencies` | n/a | Comma-separated list of `test` scope dependencies in the format `groupId:artifactId`. Since: 1.0.0 |
| `importDependencies` | n/a | Comma-separated list of `import` scope dependencies in the format `groupId:artifactId`. Since: 1.0.0 |

