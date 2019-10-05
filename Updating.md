To update an existing version of the TMS on your docker just follow the steps bellow. _Please note: Some commands rely on docker-compose._

1. Navigate to the folder which contains the `docker-compose.yml` file you used to start the server.

1. Stop the container running the TMS server by execting
    ```sh
    docker-compose stop tms-server
    ```

1. Download the image from the [release page](https://github.com/Dudrie/Tutor-Management-System/releases) which you want to use. Afterwards, extract the zip to the same folder where your CLI is running (ie where the `docker-compose.yml` file is). 
    > ⚠ If the release section of the selected version contains a `config-sample.zip` the config files have been updated (most likely some files were added). Adjust your `config/` folder according to the changes mentioned in the release notes.

1. Add the image to Docker by executing:  
    ```sh
    docker load -i Tutor-Management-System.tar
    ```
    > ⚠ This will replace your current `Tutor-Management-System:latest` image. If you want to keep the old one just retag before loading the new one.

1. Recreate and start the container with the new image by executing:
    ```sh
    docker-compose up -d tms-server
    ```

1. _(optional)_ If you want to clean your docker images you can run
    ```sh
    docker image prune
    ```
    > ⚠ This will clean __all unused__ images not only the old TMS image!

