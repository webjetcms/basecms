# BaseCMS – a WebJET CMS project template

Use `basecms` as the starting point for a customer website or application. Keep your code, templates and configuration here. Gradle downloads WebJET CMS through its Spring Boot starter, so you can upgrade the CMS independently of your customizations.

The project includes a local HTTPS server, PDF export with PD4ML and WAR packaging for Tomcat 11. You can deploy the full application or build a separate public site without the administration interface.

To try WebJET CMS in a fresh Spring Boot application, follow [Start a new project with Spring Initializr](#start-a-new-project-with-spring-initializr).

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

Copy your existing `poolman.xml` or `poolman-local.xml` to `src/main/resources/poolman-local.xml`. If you are starting from scratch, copy the [sample poolman.xml](src/main/resources/poolman.xml) to that location. Set the JDBC driver, URL, username and password for your database. Keep the connection name `iwcm`. For MariaDB, use `org.mariadb.jdbc.Driver` and a URL such as `jdbc:mariadb://localhost:3306/webjetcms`.

In BaseCMS, `./gradlew bootRun` already sets `webjetDbname=/poolman-local.xml` by default. Git ignores the local file and the WAR build excludes it.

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

## Start a new project with Spring Initializr

You can run WebJET CMS locally with just the starter and a project generated by Spring Initializr. The starter uses embedded Tomcat on [http://127.0.0.1:8080/](http://127.0.0.1:8080/). For WAR deployment to an external Tomcat, a separate public site or PDF export, use [the BaseCMS template](#get-started).

### 1. Generate the application

1. Open [Spring Initializr](https://start.spring.io/). Select **Gradle – Groovy**, **Java**, **Jar** packaging and **Java 17**. This example uses Spring Boot **4.2.1**.
2. Choose a group and artifact, for example `com.example` and `demo`. Leave **Dependencies** empty and click **Generate**.
3. Extract the ZIP and open the directory containing `build.gradle`. Keep the generated `@SpringBootApplication` class and `main` method unchanged. Run all commands from this directory. On Windows, use `.\gradlew.bat` instead of `./gradlew`.

### 2. Add the WebJET CMS starter

For `2026.0-boot-SNAPSHOT`, set `GPR_USER` to your GitHub username and `GPR_API_KEY` to a [GitHub personal access token (classic)](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-gradle-registry#authenticating-to-github-packages) with `read:packages` access. Alternatively, set `gpr.user` and `gpr.api-key` in `~/.gradle/gradle.properties`.

Replace the generated `repositories` block in `build.gradle` with the following block. It uses GitHub Packages for the WebJET snapshot and keeps Maven Central for the other dependencies.

```groovy
repositories {
    mavenCentral()
    maven {
        url = uri("https://maven.pkg.github.com/webjetcms/webjetcms")
        credentials {
            username = project.findProperty("gpr.user") ?: System.getenv("GPR_USER")
            password = project.findProperty("gpr.api-key") ?: System.getenv("GPR_API_KEY")
        }
        content {
            includeModule "com.webjetcms", "webjetcms"
            includeModule "com.webjetcms", "webjetcms-spring-boot-starter"
        }
    }
}
```

Add one line inside the existing `dependencies` block. The starter brings in WebJET CMS, the administration interface, embedded Tomcat and JSP support.

```groovy
implementation 'com.webjetcms:webjetcms-spring-boot-starter:2026.0-boot-SNAPSHOT'
```

### 3. Set the document root and check the first start

The starter uses `.webjet/` by default. To use the same web directory as BaseCMS, add this line to `src/main/resources/application.properties`.

```properties
webjet.starter.document-root=src/main/webapp
```

Omit the leading slash. WebJET resolves this path relative to the application's working directory. Run Gradle from the project root and use that same working directory in your IDE.

Add both database configuration files to the generated project's `.gitignore` before starting setup or copying credentials.

```gitignore
/src/main/webapp/WEB-INF/classes/poolman.xml
/src/main/resources/poolman-local.xml
```

Start the application.

```sh
./gradlew bootRun
```

Open [the home page](http://127.0.0.1:8080/). With no database configured, you should see **Connect your database**. The installer and administration interface are disabled. Stop the application with Ctrl+C.

If you already have a WebJET database and site files, skip to [Connect an existing installation](#connect-an-existing-installation).

### 4. Set up a new database

For a new installation, keep the document root from step 3 and leave `webjetDbname` unset. The installer will create the connection file.

1. Prepare an [empty database on a supported server](https://docs.webjetcms.sk/latest/en/install/setup/) and a database user who can create and populate tables. For example, use MariaDB 10.11 or later with a database named `webjetcms` and the `utf8mb4` character set.
2. Generate a temporary random token in your password manager. It must contain at least 16 characters and fit within 72 UTF-8 bytes. Keep it available for the installer login.
3. In Bash or Zsh, run the following command, paste the token and press Enter. The terminal hides your input. If you use an IDE, set `WEBJET_SETUP_ENABLED=true` and `WEBJET_SETUP_TOKEN` in the local run configuration, start the application and continue with step 5.

   ```sh
   read -rs WEBJET_SETUP_TOKEN
   ```

4. In the same terminal, enable setup and start the application.

   ```sh
   export WEBJET_SETUP_ENABLED=true WEBJET_SETUP_TOKEN
   ./gradlew bootRun
   ```

   On this first installation you may see a message about a missing `poolman.xml`. Wait for `WebJET setup is running`.

5. Open [WebJET setup](http://127.0.0.1:8080/wjerrorpages/setup/setup). Sign in as `setup` with the temporary token as the password.
6. Select the database type and enter the host, port, database name, database username and password. For the MariaDB example, use host `127.0.0.1`, port `3306` and database `webjetcms`. Use the credentials of the database user from step 1.
7. Choose an installation name such as `demo`, select the language and click **OK**. Wait for the installer to confirm that it has populated the database.

The installer saves the connection in `src/main/webapp/WEB-INF/classes/poolman.xml`. On subsequent starts, the starter finds it automatically. During setup, the starter also creates `src/main/webapp/templates/tmp_generic.jsp` if the template is missing. Back up your site files along with the database.

### 5. Restart in normal mode

Stop the server with Ctrl+C. Remove both setup variables and restart in the same terminal. If you used an IDE, remove the variables from the run configuration before restarting.

```sh
unset WEBJET_SETUP_ENABLED WEBJET_SETUP_TOKEN
./gradlew bootRun
```

Open [WebJET administration](http://127.0.0.1:8080/admin/) and sign in as `admin` with the initial password from the [installation guide](https://docs.webjetcms.sk/latest/en/install/setup/). Change the password when prompted. The temporary setup token is only for installation.

For the Slovak sample site, open [the public page](http://127.0.0.1:8080/sk/). If no published page or controller handles `/`, the starter redirects to `/admin/`. For subsequent starts, run `./gradlew bootRun` from the same directory.

### Connect an existing installation

Leave setup disabled. For a trial, use a copy of the database because WebJET can apply schema updates on startup.

1. Check that the generated project's `.gitignore` includes the database configuration files listed in step 3.
2. Copy your existing `poolman.xml` or `poolman-local.xml` to `src/main/resources/poolman-local.xml`, next to `application.properties`. Check that the copy points to the intended database.
3. Use these settings in `src/main/resources/application.properties`.

   ```properties
   webjet.starter.document-root=src/main/webapp
   webjetDbname=/poolman-local.xml
   webjet.starter.require-database=true
   ```

   The document root is a directory relative to the project root. Keep the leading slash in `/poolman-local.xml` because Gradle places the contents of `src/main/resources/` at the root of the application classpath. The `require-database` setting stops startup if the database configuration is missing.

4. Copy your site's templates, components and assets into `src/main/webapp/`, preserving the directory structure. For example, place `tmp_generic.jsp` in `src/main/webapp/templates/`.
5. Run `./gradlew bootRun` and open [WebJET administration](http://127.0.0.1:8080/admin/).

The generated Gradle project includes files from `src/main/resources/` in packaged JARs. Keep `poolman-local.xml` out of any archive you distribute.

Use `bootRun` or your IDE for local development. Running the full CMS with JSP pages from a packaged Spring Boot JAR via `java -jar` is currently unsupported.
