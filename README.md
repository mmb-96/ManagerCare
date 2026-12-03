# ManagerCare

ManagerCare es una aplicación web para gestionar objetivos por categorías y registrar los puntos que consiguen los usuarios. El proyecto nació sobre JHipster 6.8 y lo retomé para modernizar una aplicación existente sin reescribirla desde cero.

## Qué modernicé

- **Backend:** migré a Java 21 y Spring Boot 3.5.9, incluida la transición a Jakarta. Actualicé PostgreSQL a la versión 17.
- **Frontend:** llevé Angular a 15.2.10 por etapas y actualicé Jest a 29 para mantener las pruebas junto con los cambios de dependencias.
- **Validación:** incorporé comprobaciones del backend con Maven y GitHub Actions. En la última etapa publicada del frontend se registraron 84 suites y 316 pruebas Jest correctas, además de la compilación de producción. Esa validación fue local; no forma parte del flujo de CI del backend.

## Estado del proyecto

`master` conserva Angular 15.2.10. La etapa de Angular 16 se cerró sin publicar cambios. El repositorio queda como muestra del trabajo de modernización, no como una aplicación en mantenimiento activo.

- [Documentación de la modernización](docs/modernization)
- [Última etapa publicada del frontend y sus comprobaciones](https://github.com/mmb-96/ManagerCare/pull/51)
- [Flujo de CI del backend](.github/workflows/backend-ci.yml)

## Guía técnica de referencia

La guía original se conserva a continuación como referencia histórica. Algunas instrucciones proceden del proyecto generado con JHipster 6.8 y pueden no corresponder al entorno actual; no se ha vuelto a verificar el arranque desde cero para esta actualización del README.

This application was generated using JHipster 6.8.0, you can find documentation and help at [https://www.jhipster.tech/documentation-archive/v6.8.0](https://www.jhipster.tech/documentation-archive/v6.8.0).

## Development

Before you can build this project, you must install and configure the following dependencies on your machine:

1. [Node.js][]: We use Node to run a development web server and build the project.
   Depending on your system, you can install Node either from source or as a pre-packaged bundle.

After installing Node, you should be able to run the following command to install development tools.
You will only need to run this command when dependencies change in [package.json](package.json).

    npm install

We use npm scripts and [Webpack][] as our build system.

Run the following commands in two separate terminals to create a blissful development experience where your browser
auto-refreshes when files change on your hard drive.

    ./mvnw
    npm start

Npm is also used to manage CSS and JavaScript dependencies used in this application. You can upgrade dependencies by
specifying a newer version in [package.json](package.json). You can also run `npm update` and `npm install` to manage dependencies.
Add the `help` flag on any command to see how you can use it. For example, `npm help update`.

The `npm run` command will list all of the scripts available to run for this project.

### Configuration of secrets

Never commit credentials, JWT keys, or local configuration files. Development uses a local SMTP endpoint on `localhost:1025` by default and does not deliver mail unless `MANAGERCARE_MAIL_ENABLED=true`. Personal development settings may be placed in `src/main/resources/config/application-dev-local.yml`, which is ignored by Git and loaded through the `dev-local` profile, or supplied as environment variables. When development authentication is needed, that local file must provide `jhipster.security.authentication.jwt.base64-secret` as a newly generated Base64 value.

Production requires `JHIPSTER_SECURITY_AUTHENTICATION_JWT_BASE64_SECRET`. It must be a newly generated Base64 value that decodes to at least 64 bytes; the application stops during startup when it is absent, malformed, too short, or when the deprecated non-Base64 JWT property is set. Existing JWTs are intentionally invalid after rotation.

Real mail is disabled by default. To enable it in production, set `MANAGERCARE_MAIL_ENABLED=true` and provide `SPRING_MAIL_HOST`, `SPRING_MAIL_PORT`, `SPRING_MAIL_USERNAME`, and `SPRING_MAIL_PASSWORD`. Optional TLS and protocol settings use the standard Spring variables `SPRING_MAIL_PROTOCOL`, `SPRING_MAIL_TLS`, `SPRING_MAIL_PROPERTIES_MAIL_SMTP_AUTH`, and `SPRING_MAIL_PROPERTIES_MAIL_SMTP_STARTTLS_ENABLE`.

Docker deployments also require `JHIPSTER_REGISTRY_PASSWORD`; monitoring requires `GRAFANA_ADMIN_PASSWORD`. Supply these through the deployment environment, never through committed compose files. The test profile uses an independent, fixed synthetic JWT key and local SMTP configuration only.

To rotate, generate a new production JWT Base64 key outside the repository, update it in the deployment environment, restart every production instance together, and invalidate previously issued sessions. Rotate SMTP, Registry, and Grafana credentials in their providers and deployment environment in the same way. Do not place the new values in source files, documentation, issue trackers, or test fixtures.

### PWA Support

JHipster ships with PWA (Progressive Web App) support, and it's turned off by default. One of the main components of a PWA is a service worker.

The service worker initialization code is commented out by default. To enable it, uncomment the following code in `src/main/webapp/index.html`:

```html
<script>
  if ('serviceWorker' in navigator) {
    navigator.serviceWorker.register('./service-worker.js').then(function() {
      console.log('Service Worker Registered');
    });
  }
</script>
```

Note: [Workbox](https://developers.google.com/web/tools/workbox/) powers JHipster's service worker. It dynamically generates the `service-worker.js` file.

### Managing dependencies

For example, to add [Leaflet][] library as a runtime dependency of your application, you would run following command:

    npm install --save --save-exact leaflet

To benefit from TypeScript type definitions from [DefinitelyTyped][] repository in development, you would run following command:

    npm install --save-dev --save-exact @types/leaflet

Then you would import the JS and CSS files specified in library's installation instructions so that [Webpack][] knows about them:
Edit [src/main/webapp/app/vendor.ts](src/main/webapp/app/vendor.ts) file:

```
import 'leaflet/dist/leaflet.js';
```

Edit [src/main/webapp/content/scss/vendor.scss](src/main/webapp/content/scss/vendor.scss) file:

```
@import '~leaflet/dist/leaflet.css';
```

Note: There are still a few other things remaining to do for Leaflet that we won't detail here.

For further instructions on how to develop with JHipster, have a look at [Using JHipster in development][].

### Using Angular CLI

You can also use [Angular CLI][] to generate some custom client code.

For example, the following command:

    ng generate component my-component

will generate few files:

    create src/main/webapp/app/my-component/my-component.component.html
    create src/main/webapp/app/my-component/my-component.component.ts
    update src/main/webapp/app/app.module.ts

## Building for production

### Packaging as jar

To build the final jar and optimize the ManagerCare application for production, run:

    ./mvnw -Pprod clean verify

This will concatenate and minify the client CSS and JavaScript files. It will also modify `index.html` so it references these new files.
To ensure everything worked, run:

    java -jar target/*.jar

Then navigate to [http://localhost:8080](http://localhost:8080) in your browser.

Refer to [Using JHipster in production][] for more details.

### Packaging as war

To package your application as a war in order to deploy it to an application server, run:

    ./mvnw -Pprod,war clean verify

## Testing

To launch your application's tests, run:

    ./mvnw verify

### Client tests

Unit tests are run by [Jest][] and written with [Jasmine][]. They're located in [src/test/javascript/](src/test/javascript/) and can be run with:

    npm test

For more information, refer to the [Running tests page][].

### Code quality

Sonar is used to analyse code quality. You can start a local Sonar server (accessible on http://localhost:9001) with:

```
docker-compose -f src/main/docker/sonar.yml up -d
```

You can run a Sonar analysis with using the [sonar-scanner](https://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner) or by using the maven plugin.

Then, run a Sonar analysis:

```
./mvnw -Pprod clean verify sonar:sonar
```

If you need to re-run the Sonar phase, please be sure to specify at least the `initialize` phase since Sonar properties are loaded from the sonar-project.properties file.

```
./mvnw initialize sonar:sonar
```

or

For more information, refer to the [Code quality page][].

## Using Docker to simplify development (optional)

You can use Docker to improve your JHipster development experience. A number of docker-compose configuration are available in the [src/main/docker](src/main/docker) folder to launch required third party services.

For example, to start a postgresql database in a docker container, run:

    docker-compose -f src/main/docker/postgresql.yml up -d

To stop it and remove the container, run:

    docker-compose -f src/main/docker/postgresql.yml down

You can also fully dockerize your application and all the services that it depends on.
To achieve this, first build a docker image of your app by running:

    ./mvnw -Pprod verify jib:dockerBuild

Then run:

    docker-compose -f src/main/docker/app.yml up -d

For more information refer to [Using Docker and Docker-Compose][], this page also contains information on the docker-compose sub-generator (`jhipster docker-compose`), which is able to generate docker configurations for one or several JHipster applications.

## Continuous Integration (optional)

To configure CI for your project, run the ci-cd sub-generator (`jhipster ci-cd`), this will let you generate configuration files for a number of Continuous Integration systems. Consult the [Setting up Continuous Integration][] page for more information.

[jhipster homepage and latest documentation]: https://www.jhipster.tech
[jhipster 6.8.0 archive]: https://www.jhipster.tech/documentation-archive/v6.8.0
[using jhipster in development]: https://www.jhipster.tech/documentation-archive/v6.8.0/development/
[service discovery and configuration with the jhipster-registry]: https://www.jhipster.tech/documentation-archive/v6.8.0/microservices-architecture/#jhipster-registry
[using docker and docker-compose]: https://www.jhipster.tech/documentation-archive/v6.8.0/docker-compose
[using jhipster in production]: https://www.jhipster.tech/documentation-archive/v6.8.0/production/
[running tests page]: https://www.jhipster.tech/documentation-archive/v6.8.0/running-tests/
[code quality page]: https://www.jhipster.tech/documentation-archive/v6.8.0/code-quality/
[setting up continuous integration]: https://www.jhipster.tech/documentation-archive/v6.8.0/setting-up-ci/
[node.js]: https://nodejs.org/
[yarn]: https://yarnpkg.org/
[webpack]: https://webpack.github.io/
[angular cli]: https://cli.angular.io/
[browsersync]: https://www.browsersync.io/
[jest]: https://facebook.github.io/jest/
[jasmine]: https://jasmine.github.io/2.0/introduction.html
[protractor]: https://angular.github.io/protractor/
[leaflet]: https://leafletjs.com/
[definitelytyped]: https://definitelytyped.org/
