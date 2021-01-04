# Installation

## Back-End
Install backend dependencies.

npm install

### Create .env file to the root with

DB_HOST=YOUR_IP_OR_DOMAIN
DB_NAME=YOUR_DATABASE_NAME
DB_USER=YOUR_DATABASE_USER
DB_PASSWORD=YOUR_DATABASE_USER_PASSWORD
JWT_SECRET=A_JWT_SECRET_A_RANDOM_STRING_OF_CHARACTERS

## API (Backend)
To develop just the API separately from the frontend run:

npm run dev-api

## Database
install mysql
install sequelize

## Front-end
Install frontend dependencies

In terminal -global
$ curl -o- -L https://yarnpkg.com/install.sh | bash

In client folder
$ yarn install --save
$ yarn add cross-env

Some of the dependencies for styling

### Install these at root directory: 

* $ npm i bootstrap
* $ npm i bootstrap-icons
* $ npm install react-icons --save 

Run: 
* $ yarn add react-bootstrap bootstrap

You might also need to install or run:
* sass/scc <insert command>
* ...


### To develop just the frontend separately from the API run:

npm run dev-client

## Full App
You can also develop the frontend and API in parallel by running:

npm run dev

