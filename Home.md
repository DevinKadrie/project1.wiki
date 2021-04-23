Welcome to the project1 wiki!
The Project structure is as follows:

The DAO is for accessing the DB directly and has little to no extra business logic.

The Services are for adding business logic to what the DAO returns, but there wasn't much to add to this for the purposes of this project.

The front controller in combination with the dispatcher is where we define the routes that the server has, as well as where we handle requests that come in to the server. 