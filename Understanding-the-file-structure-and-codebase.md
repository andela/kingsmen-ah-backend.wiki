## Getting Started
* Install the required packages via `npm install`
* To start the server, run `npm run start:dev`
* Rename the `.env.sample` to `.env` and update the field to your personal details
* Install Postgres of your computer.
* Install `sequelize-cli` globally by running `npm install -g sequelize-cli`
* Run `npm run migrate` to update migrations
* Run `npm run migrate:undo:all` to undo all migrations
* Run `npm run migrate:undo` to undo migrations
* Run `npm run refreshdb` to drop migrations and migrate again(refresh migrations)

***

#### Development
You can run `npm run start:dev` in development with [Nodemon](https://nodemon.io/)
Nodemon watches for changes and restarts your server.

***

#### Testing
**Prequisite**
[Postman](https://getpostman.com) - API Toolchain

#### Testing Endpoint with Postman
* After installing as shown above
* Navigate to localhost:3000 in Postman to gain access to the application
