# Requirements

- [Docker](https://docs.docker.com/install/): The provided image from the [release section](https://github.com/Dudrie/Tutor-Management-System/releases) is a docker image for Linux containers therefore you need Docker to be able to run it.
- [Docker-Compose](https://docs.docker.com/compose/install/): While technically not required it helps you to get up the container(s) more easily.

# Installation

1. Download the image from the [release section](https://github.com/Dudrie/Tutor-Management-System/releases).

2. Download the [sample configuration][sample-config-file]. See [Sample config](#sample-config) below for more information.

3. Unzip both downloaded files into the same folder. Open a command shell in that folder afterwards.

4. Adjust the `docker-compose.yml` by removing all services you don't want to use.

5. Adjust the server's configuration in `config/production.yml`:

   - `databaseURL`: This needs to point to a MongoDB database which the server should use.
   - `secret`: Secret to use for encryption.
   - `config`: Contains the configuration for the MongoDB - mainly the `user` and `password` which the server should use to authenticate.
     > While the most important configuration changes will be described here please have a look at the [configuration documentation][config-doc] for a complete overview.

   > If you want to use environment variables instead have a look at the [environment variables section][config-doc-env-vars] of the configuration documentation.

6. Start the server (and all of the other wanted services) with

   ```sh
   docker-compose up -d
   ```

7. The container listens (if you did not omit the `ports` property) to the port `8443`. It should be available if the start up was successful.

# docker-compose file

<details>
   <summary>docker-compose.yml</summary>

    version: '3.1'
    services:
      nginx:
         container_name: nginx
         hostname: nginx
         image: nginx
         depends_on:
            - tms-server
         ports:
            - 80:80
            - 443:443
         networks:
            - proxy_network
         volumes:
            - ./nginx:/etc/nginx

      tms-server:
         image: dudrie/tutor-management-system:<version>
         container_name: tms-server
         restart: on-failure:1
         depends_on:
            - mongo
         ports:
            - '8080:8080'
         networks:
            - tms_db
         volumes:
            - <path-to-config>/tms/server/config
            - <path-to-save-logs>:/tms/server/logs

      mongo:
         image: mongo
         container_name: mongo
         restart: always
         ports:
            - 27017:27017
         networks:
            - tms_db
         environment:
            MONGO_INITDB_ROOT_USERNAME: root
            MONGO_INITDB_ROOT_PASSWORD: example
         volumes:
            - <path-to-db-data>:/data/db

      mongo-express:
         container_name: mongo_express
         image: mongo-express
         depends_on:
            - mongo
         restart: always
         networks:
            - tms_db
         ports:
            - 8081:8081
         environment:
            ME_CONFIG_MONGODB_ADMINUSERNAME: root
            ME_CONFIG_MONGODB_ADMINPASSWORD: example

    volumes:
      db_data:

    networks:
      tms_db:

</details>

This is a sample docker-compose file. It includes four services. However if you don't need all of them you can remove the not needed ones:

### `tms-server`

**Required**

This is the container which the TMS will run in. Please replace `<version>` with the version tag you want to use. You can omit the tag (including the `:` after the name of the image), however, [updating][update-doc] the image will be easier if a tag is provided.

There are two possible volumes:

- `<path-to-config>:/tms/server/config`: (**required**) The complete configuration folder has to be put in `/tms/server/config` for the server to be able to use it. It must contain a `production.yml` next to other files. For more information see the [configuration documentation][config-doc]. A sample configuration can be found as specified in the [release notes][release-notes] of the used version.

- `<path-to-save-logs>:/tms/server/logs`: (_optional_) All produces logs will be saved in `/tms/server/logs`. If you want to have them outside the container just add a volume linking to this folder.

If you are using a proxy like nginx you can omit the `ports` property from the service.

### `nginx`

_Required for TLS/HTTPS and if no other proxy is being used._

If you want to use [`nginx`][nginx] but you don't have a nginx instance running you can use this service as a baseline. For more information see the [Setup with nginx][setup-with-nginx] guide.

### `mongo`

_Required only if no other MongoDB instance is available_

Container running a MongoDB inside. This is only needed if you don't provide an other MongoDB instance. It should be in the same network as the `tms-server` container. Make sure to change `MONGO_INITDB_ROOT_USERNAME` and `MONGO_INITDB_ROOT_PASSWORD`.

### `mongo-express`

_Not required_

Container running an administrative webinterface for a MongoDB. Make sure this container is in the same network as `mongo`. You have to set the values of `ME_CONFIG_MONGODB_ADMINUSERNAME` and `ME_CONFIG_MONGODB_ADMINPASSWORD` to the same value as the `MONGO_INITDB_ROOT_` values specified in `mongo`.

# TLS / HTTPS

The TMS server itself does NOT support TLS / HTTPS. The reason why TLS did not (and still does not) have a high priority is simple: Most servers already use a proxy (like [nginx][nginx]) which handle SSL for all services running on the server. Furthermore, using a proxy is the recommended way of using an express server according to the [express documentation](http://expressjs.com/en/advanced/best-practice-security.html#use-tls).

If your server does not already use a proxy you should consider adding one. For more information on how to setup TMS with nginx see the [Setup with Nginx guide][setup-with-nginx].

However if you cannot (or don't want to) use a proxy on your server you can add the TLS support for the NestJS in a forked version of the repository following the [NestJS HTTPS guide][nestjs-https-guide].

<!-- References -->

[config-doc]: https://github.com/Dudrie/Tutor-Management-System/wiki/Configuration
[update-doc]: https://github.com/Dudrie/Tutor-Management-System/wiki/Updating
[config-doc-env-vars]: https://github.com/Dudrie/Tutor-Management-System/wiki/Configuration#Environment-variables
[release-notes]: https://github.com/Dudrie/Tutor-Management-System/releases
[sample-config-file]: https://github.com/Dudrie/Tutor-Management-System/releases/download/v1.3.0/config-sample.zip
[setup-with-nginx]: https://github.com/Dudrie/Tutor-Management-System/wiki/Setup-with-Nginx
[nginx]: https://www.nginx.com/
[nestjs-https-guide]: https://docs.nestjs.com/faq/multiple-servers#https
