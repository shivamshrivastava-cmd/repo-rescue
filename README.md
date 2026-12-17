# Campus Notice Board

A small Node.js HTTP API for displaying campus club notices.

## Requirements

- Node.js 18 or later
- npm (included with Node.js)

## Setup

Clone this repository and install dependencies:

```bash
git clone https://github.com/shivamshrivastava-cmd/repo-rescue-shivamshrivastava-cmd.git
cd repo-rescue-shivamshrivastava-cmd
npm install
```

The application reads its port from the `PORT` environment variable and defaults to `3000`. For local configuration, copy `.env.example` to `.env` and set only the values needed for your environment. Never commit `.env`.

## Run

```bash
npm start
```

The server starts at `http://localhost:3000` by default.

## Test

```bash
npm test
```

The test command uses Node.js's built-in test runner.

## Endpoints

- `GET /health` — returns a JSON health status.
- `GET /notices` — returns the current club notices.
