## Pre-Requisites
1. Install [Node.js](https://nodejs.org/en/) on your system
   - You can type `node -v` into a terminal to check if you have it installed

## Cloning and Installing the repositories

1. Clone the frontend repo into a directory of your choice by typing `git clone https://github.com/orbital-skylab/skylab-frontend` into a terminal
2. Navigate to the 'skylab-frontend' directory by typing `cd skylab-frontend`
3. Install the packages by typing `npm install`
4. Create a new `.env.local` file and enter the following contents into it
```
NEXT_PUBLIC_BASE_DEV_API_URL=http://localhost:4000/api
```
5. Clone the backend repo into a directory of your choice by typing `git clone https://github.com/orbital-skylab/skylab-backend` into a terminal
6. Navigate to the 'skylab-backend' directory by typing `cd skylab-backend`
7. Install the packages by typing `npm install`
8. Create a new `.env` file and enter the following contents into it
```
DATABASE_URL=<Contact The Developers for the API Key>
SHADOW_DATABASE_URL =<Contact The Developers for the API Key>
```

## Start the full stack application

1. Create 2 terminal instances
2. In one of the instances, ensure that you are in the `skylab-frontend` directory
3. Type `npm run dev` into the terminal
4. In another instance, ensure that you are in the `skylab-backend` directory
5. Type `npm run dev` into the terminal
6. Navigate to http://localhost:3000 on your browser and you should see the front-end application running
7. Navigate to http://localhost:4000 on your browser to call API endpoints from the running server.

