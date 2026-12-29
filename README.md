# Rick and Morty App

Full stack app to look up Rick and Morty characters and save your favorites. Character data comes from [The Rick and Morty API](https://rickandmortyapi.com).

Academic project built in 2023 for the Henry full stack bootcamp.

## Features

- Add characters by ID or at random
- Character detail page
- Save and remove favorites, stored in PostgreSQL
- Filter favorites by gender and sort them by ID

## Tech stack

- **Front:** React, Redux, React Router, Axios
- **Back:** Node.js, Express, Sequelize, PostgreSQL

## Run it locally

You need Node.js and a PostgreSQL database called `rickandmorty`. Set your own connection string in `back/src/DB_connection.js`.

```bash
cd back
npm install
npm start
```

In another terminal:

```bash
cd front
npm install
npm start
```

The login is a demo with fixed credentials: `rick@mail.com` / `morty123`.
