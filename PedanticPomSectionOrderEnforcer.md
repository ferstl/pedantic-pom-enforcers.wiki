#### ID: `POM_SECTION_ORDER`
This enforcer makes sure that the sections in your POM files are in a defined order.

### Example
    <rules>
      <pomSectionOrder implementation="com.github.ferstl.maven.pomenforcer.PedanticPomSectionOrderEnforcer">
      <!-- Use project coordinates before parent declaration -->
      <sectionPriorities>groupId,artifactId,version,packaging</sectionPriorities>
    </rules>

### Configuration Options
#### `sectionPriorities`
Comma-separated list of POM sections that should occur first. All sections that are not defined in the list have to be ordered as shown below.

##### Default
The default section ordering is:

    <modelVersion>
    <prerequisites>
    <parent>
    <groupId>
    <artifactId>
    <version>
    <packaging>
    <name>
    <description>
    <url>
    <licenses>
    <organization>
    <inceptionYear>
    <ciManagement>
    <mailingLists>
    <issueManagement>
    <developers>
    <contributors>
    <scm>
    <repositories>
    <pluginRepositories>
    <distributionManagement>
    <modules>
    <properties>
    <dependencyManagement>
    <dependencies>
    <build>
    <profiles>
    <reporting>
    <reports>