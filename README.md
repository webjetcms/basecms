# BaseCMS – a WebJET CMS project template

Use `basecms` as the starting point for a customer website or application. Keep your code, templates and configuration here. Gradle downloads WebJET CMS through its Spring Boot starter, so you can upgrade the CMS independently of your customizations.

The project includes a local HTTPS server, PDF export with PD4ML and WAR packaging for Tomcat 11. You can deploy the full application or build a separate public site without the administration interface.

## Get started

Start with a copy of this project and **JDK 17**. Run the included Gradle wrapper from the project root. On Windows, use `.\gradlew.bat` instead of `./gradlew`.

### 1. Choose the WebJET CMS version

Set `webjetVersion` in the `ext` block of [build.gradle](build.gradle). This one setting controls the starter, the CMS core and the `admin`, `components` and `libs` libraries.

```groovy
webjetVersion = '2026.0-boot-SNAPSHOT'
```

This branch uses a development build from GitHub Packages. Set `GPR_USER` to your GitHub username and `GPR_API_KEY` to a token with package read access. Alternatively, set `gpr.user` and `gpr.api-key` in your personal `~/.gradle/gradle.properties` file. Keep credentials out of version control.

A `SNAPSHOT` can change without a new version number. For production, choose a [release](https://docs.webjetcms.sk/latest/en/install/versions) that includes the starter. Review the [changelog](https://docs.webjetcms.sk/latest/en/CHANGELOG) before upgrading.

To upgrade or fetch a newer snapshot, run `./gradlew verifyBootWar --refresh-dependencies` and reload the Gradle project in your IDE.

### 2. Configure the database

Copy [poolman.xml](src/main/resources/poolman.xml) to `src/main/resources/poolman-local.xml`. Set the JDBC driver, URL, username and password for your database. Keep the connection name `iwcm`. For MariaDB, use `org.mariadb.jdbc.Driver` and a URL such as `jdbc:mariadb://localhost:3306/webjetcms`.

Git ignores `poolman-local.xml`, and the WAR build excludes it. To use a configuration file outside the project, set the `webjetDbname` environment variable to its absolute path.

### 3. Start WebJET CMS

The local server uses HTTPS port `443`, HTTP port `80` and debugger port `5005`. Gradle generates a self-signed certificate in `build/certificates`. Stop the server with Ctrl+C or `./app-stop.sh`.

#### Existing installation

Start the application and open [the administration interface](https://localhost/admin/).

```sh
./gradlew bootRun
```

#### New installation

Start with an [empty database](https://docs.webjetcms.sk/latest/en/install/setup/) and a random setup token of at least 16 characters and at most 72 UTF-8 bytes.

1. In VS Code, select **Run SETUP** and enter the token. If you prefer the terminal, set the environment variable `WEBJET_SETUP_ENABLED` to `true` and `WEBJET_SETUP_TOKEN` to your token, then run `./gradlew bootRun`.
2. Open the [setup page](https://localhost/wjerrorpages/setup/setup). Sign in as `setup` with the token as the password and complete the wizard.
3. Stop the server, remove both setup variables if you set them, and restart with `./gradlew bootRun` or the **Debug** configuration. Open [the administration interface](https://localhost/admin/).

## Customize your installation

| Location | What to change |
| --- | --- |
| [src/main/java](src/main/java) | Add controllers, services and repositories. See the [contact application](src/main/java/sk/iway/basecms/contact) for an example. |
| [src/main/webapp](src/main/webapp) | Add site templates in `templates/`, application views in `apps/` and custom JSP components in `components/`. |
| [src/main/resources](src/main/resources) | Configure Spring Boot in `application.properties` and logging in `logback-spring.xml`. |

WebJET looks for `SpringConfig` in `sk.iway.<installName>`. The sample uses `installName=basecms`. If your installation has a different name, move the sample code to the matching package and update the packages scanned in [SpringConfig.java](src/main/java/sk/iway/basecms/SpringConfig.java) and [JpaDBConfig.java](src/main/java/sk/iway/basecms/JpaDBConfig.java).

## Build and deploy

Build and check both the standard and Spring Boot WAR files with the Gradle wrapper.

```sh
./gradlew verifyBootWar
```

| Archive in `build/libs/` | Use |
| --- | --- |
| `basecms-plain.war` | Recommended for Tomcat 11. Includes the public site and administration. Use `./gradlew war` to build this archive alone. |
| `basecms.war` | Spring Boot WAR with embedded Tomcat libraries isolated in `WEB-INF/lib-provided`. Can also be deployed to external Tomcat. |
| `basecms-public.war` | Public site without administration. Run `./gradlew buildAllArtifacts` to build this archive and `basecms-plain.war` together. |

Deploy `basecms-plain.war` to Tomcat 11 with WAR unpacking enabled. To serve the site at `/`, deploy it as `ROOT.war`. Configure the [database connection on the server](https://docs.webjetcms.sk/latest/en/install/external-configuration). The local database settings and development certificate are excluded from the WAR.

WebJET CMS needs an unpacked web directory for file access. Running the packaged WAR directly with `java -jar` is currently unsupported.

## Optional local containers

- **Database** — Set `WEBJET_DB_PASS` and follow the [database container guide](.devcontainer/db/README.md). VS Code includes a **Debug Docker** configuration for each supported database.
- **Tomcat 11** — Run the VS Code task **Docker Tomcat 11 Start** or **Docker Tomcat 11 SETUP Start** for a new installation. Use `host.docker.internal` in `poolman-local.xml` to reach a database on the host. Run **Docker Tomcat 11 Stop** when finished.
- **Keycloak** — Set `CODECEPT_DEFAULT_PASSWORD` for the example users and run **Docker Keycloak Start** in VS Code. See the [OAuth2 guide](.devcontainer/keycloak/README.md) for configuration.
