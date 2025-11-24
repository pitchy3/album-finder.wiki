## Download the files

From your command line:

    # Create a new directory
    > mkdir album-finder
    > cd album-finder

    # Download the docker-compose and environment files from the repo
    > wget https://raw.githubusercontent.com/pitchy3/album-finder/main/docker-compose.example.yml
    > wget https://raw.githubusercontent.com/pitchy3/album-finder/main/.env.example

    # Create the .env from the example. Configure as required.
    > mv .env.example .env
    > nano .env

    # To scale up to three app instances for load distribution
    > wget https://raw.githubusercontent.com/pitchy3/album-finder/main/docker-compose.scale.example.yml
    > mv docker-compose.scale.example.yml docker-compose.scale.yml

## Running the application

To run the application run the following command:
`docker compose up -d`

To scale up the application, see the [Configuration](configuration) wiki page.

The docker container is now running; navigate to http://localhost:3001 to access the app.