shopping cart!
===================================================

# Testing

## Setup

Clone and install dependencies:

```
npm install
cp .env.example .env
```

## For Docker fans

Start a MongoDB development server:

```
docker run --name dev-mongo -p 27017:27017 -d mongo
```

Once created, you can start and stop the container like this:

```
docker stop dev-mongo
docker start dev-mongo
```

## Execute

```
npm test
```

To execute a single test file, be sure to set the `NODE_ENV` variable:

```
NODE_ENV=test npx jasmine spec/features/checkoutSpec.js
```

# Development

## Setup

Clone and install dependencies:

```
npm install
cp .env.example .env
```

To start a Dockerized Mongo container, see above...

Seed database:

```
node db/seed.js
```

Start `maildev`:

```
docker run -d --name maildev -p 1080:80 -p 25:25 -p 587:587 djfarrelly/maildev
```

Run server:

```
npm start
```

## Seed

```
docker-compose -f docker-compose.prod.yml run --rm node node db/seed.js NODE_ENV=production
```
