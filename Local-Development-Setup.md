## Required installations
In order to work on this project locally it is required to install the following software:
* For Windows users: WSL2
* Docker

## Setup
1. Clone the repository
2. Setup environment variables
   * create file **.env** with content from **.env.example**
   * decide on values for all the variables (custom)

## Run the application
1. Run command `docker-compose up --build -d` in the root scope of the project
2. Access webserver via [`localhost:5000`](http://localhost:5000)

## Terminate the application
1. Run command `docker-compose down` in the root scope of the project

## Inspect database
1. While docker containers are running, access pgAdmin via [`localhost:5001`](http://localhost:5001)
2. Login with your custom credentials defined in **.env** file
3. Add a new server (database): use `db` as hostname, `5432` as port and your custom username and password defined in .env file

## Using the CI/CD Process to deploy application to [webserver](https://webeng.4kevr.me)  
1. Use new branches for the development of new features
2. Create pull request to main
3. Ensure that all tests pass
4. Merge pull request - deployment will happen via automatic trigger of GitHub Actions