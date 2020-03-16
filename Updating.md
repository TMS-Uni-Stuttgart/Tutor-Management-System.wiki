To update an existing version of the TMS on your docker just follow the steps bellow. _Please note: Some commands rely on docker-compose._

1. Navigate to the folder which contains the `docker-compose.yml` file you used to start the server.

1. (_optional_) Stop the container running the TMS server by execting

   ```sh
   docker-compose stop tms-server
   ```

1. Update your image. This depends on if a version tag is used or not:

   1.1 If a version tag is used: Update the version tag of the `dudrie/tutor-management-system` image in the `docker-compose.yml` file OR

   1.2 If **no** version tag is used: Run the following command to update the local `latest` image:

   ```sh
   docker pull dudrie/tutor-management-system:latest
   ```

   > ⚠ If the release section of the selected version contains a `config-sample.zip` the config files have been updated (most likely some files were added). Adjust your `config/` folder according to the changes mentioned in the release notes.

1. Recreate and start the container with the new image by executing:

   ```sh
   docker-compose up -d tms-server
   ```

1. _(optional)_ If you want to clean your docker images you can run
   ```sh
   docker image prune
   ```
   > ⚠ This will clean **all unused** images not only the old TMS image!
