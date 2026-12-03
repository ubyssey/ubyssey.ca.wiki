# Docker and VS Code Setup

These instructions assume you will be using Visual Studio Code. If you're using a different IDE, we assume you know what you're doing :)

1. Install [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git), [Docker](https://docs.docker.com/engine/), [Visual Studio Code](https://code.visualstudio.com/download), and the [Remote Development plugin for Visual Studio Code](https://code.visualstudio.com/docs/remote/remote-overview).

2. In Terminal/Command Line, within your preferred development folder:
    ``` bash
    git clone https://github.com/ubyssey/ubyssey.ca.git
    cd ubyssey.ca
    docker build . -t ubyssey/ubyssey.ca:latest
    ```
    *(Or replace `ubyssey/ubyssey.ca:latest` with a name of your choice. But you probably want to stick with what we have here.)*

3. Go back to your preferred directory and clone the below repo:
    ``` bash
    cd ..
    git clone https://github.com/ubyssey/ubyssey-dev.git
    ```
    *(If you changed the docker image's name, make sure to also change it in `docker-compose.yml` in `./ubyssey-dev/.devcontainer/`.)*

4. Set up a persistent Docker volume (this is used to persist the database contents between Docker containers, should you ever need to delete yours):
    ```bash
    docker volume create --name=ubyssey_db_volume
    ```

5. Use the [Remote Development plugin](https://code.visualstudio.com/docs/remote/remote-overview) to open the `ubyssey-dev` directory as a container by opening the directory in VS Code under File > Open Folder, opening the command palette with `ctrl+shift+p` (or `cmd+shift+p` on a Mac), running "Dev Containers: Reopen in Container," and selecting the directory if necessary.

6. You will have three _Ubyssey_ Docker containers: `db`, `django`, and `redis`. At this point, you will have a VS Code window open in the `django` container — most of your development work will happen here. However to set up the database, we need a terminal open in the `db` container, so run this in a command line running locally on your machine (_not_ in a container):

    ```bash
    docker exec -t -i ubyssey-dev_devcontainer-db-1 bash
    ```

   This container may be named something different. You can list all the containers on your computer by running `docker ps -a`.

7. Once connected, we need to make sure the local database is set up. In the container's terminal, run:

    ```bash
    mysql -u root -p
    ```

    It will ask for a password; type `ubyssey` and hit enter. **It won't show as you type!**

8. Now you're in a MySQL shell. To check if the database is set up properly, run

    ```bash
    SHOW DATABASES;
    ```
    There should be a `ubyssey` database listed. If not, run the following commands.

    ```bash
    create database ubyssey;
    # type the password; again, it won't show as you're typing.
    ```

9. Once you're done, exit the MySQL shell:

    ```bash
    quit;
    ```

    Then exit the `db` container:

    ```bash
    exit
    ```

9. Because of a quirk with how this setup, you have to reset your Git repo. Back in the `django` container terminal (which should still be open in a VS Code window), run:

    ```bash
    git reset --hard origin/develop
    ```

Congratulations! You have now finished setting up Docker and can develop inside the Docker container. However, we are not quite done with setup. Head over to [Wagtail setup and development](/installation/wagtail-setup.md) for the next steps.