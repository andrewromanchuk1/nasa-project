# NASA Mission Control

A full-stack app for scheduling space missions to potentially habitable exoplanets. You can plan a launch to a planet found by the Kepler telescope, view upcoming launches, abort them, and browse the launch history.

Built while taking the [Complete NodeJS Developer](https://zerotomastery.io/courses/learn-node-js/) course by Zero To Mastery.

## Tech stack

- **Server:** Node.js, Express 5, csv-parse, morgan, cors
- **Client:** React 17, React Router 5, [Arwes](https://arwes.dev/) (sci-fi UI framework), Create React App
- **Tooling:** ESLint, Prettier, nodemon

## Getting started

Requires Node.js 20 or newer.

```bash
git clone https://github.com/andrewromanchuk1/nasa-project.git
cd nasa-project
npm install
```

`npm install` in the root also installs the dependencies of `server/` and `client/`.

### Development

```bash
npm run watch
```

Starts the API on [http://localhost:8000](http://localhost:8000) with nodemon and the React dev server on [http://localhost:3000](http://localhost:3000). Open port 3000. Both reload on file changes.

### Production build

```bash
npm run deploy
```

Builds the client into `server/public/` and starts the server. The whole app, UI and API, is then served from [http://localhost:8000](http://localhost:8000).

### Scripts

| Script           | What it does                                  |
| ---------------- | --------------------------------------------- |
| `npm install`    | Installs root, server and client dependencies |
| `npm run watch`  | Runs server and client in development mode    |
| `npm run server` | Runs only the server (nodemon)                |
| `npm run client` | Runs only the client dev server               |
| `npm run deploy` | Builds the client and starts the server       |
| `npm run format` | Formats the code with Prettier                |

## API

| Method   | Endpoint        | Description                         |
| -------- | --------------- | ----------------------------------- |
| `GET`    | `/planets`      | List of habitable planets           |
| `GET`    | `/launches`     | All launches, upcoming and past     |
| `POST`   | `/launches`     | Schedule a new launch               |
| `DELETE` | `/launches/:id` | Abort a launch by its flight number |

### Schedule a launch

```http
POST /launches
Content-Type: application/json

{
  "mission": "Kepler Exploration X",
  "rocket": "Explorer IS1",
  "launchDate": "January 4, 2028",
  "target": "Kepler-442 b"
}
```

Returns `201` with the created launch, including the assigned `flightNumber`. Returns `400` if a field is missing or `launchDate` is not a valid date.

### Abort a launch

`DELETE /launches/101` marks the launch as aborted (`upcoming: false`, `success: false`), so it moves from Upcoming to History. Returns `404` if there is no launch with that flight number.

## How habitable planets are chosen

The server reads `server/data/kepler_data.csv` (Kepler Objects of Interest from the [NASA Exoplanet Archive](https://exoplanetarchive.ipac.caltech.edu/)) on startup and keeps planets that are:

- confirmed (`koi_disposition` is `CONFIRMED`),
- getting a similar amount of light from their star as Earth (`koi_insol` between 0.36 and 1.11),
- not much bigger than Earth (`koi_prad` under 1.6 Earth radii).

This leaves 8 planets.

## Project structure

```
nasa-project/
├── client/                 React app
│   └── src/
│       ├── hooks/          API requests and data hooks
│       ├── pages/          Launch, Upcoming, History
│       └── components/
└── server/
    ├── data/               Kepler CSV
    └── src/
        ├── app.js          Express app and middleware
        ├── server.js       HTTP server, loads data before listening
        ├── models/         Data access
        └── routes/         Routers and controllers
```

## Limitations

Launches are stored in memory, so they reset when the server restarts. Moving them to a database is the next step.
