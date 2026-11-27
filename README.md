# FoodOrderingApp

FoodOrderingApp is the Angular frontend for a food ordering experience. Browse
and search menu items, view item details, choose quantities, and build a cart.
Menu data comes from [Menu_API](https://github.com/matthewtrefusis/Menu_API), a
MERN stack REST API built with Node.js and Express.

## Features

- Browse and search menu items.
- View item details and select a quantity to add to the cart.
- Change cart quantities or remove items.
- Sign up and log in using the frontend's local demo authentication.

Checkout/order submission is not yet connected in this frontend. Authentication
is for demonstration only; it is not backed by a secure authentication service
and should not be used with real credentials.

## Requirements

- Node.js and npm.
- The [Menu_API](https://github.com/matthewtrefusis/Menu_API) backend running at
  `http://localhost:8080` to load menu data.

## Getting started

1. Install the frontend dependencies:

   ```bash
   npm install
   ```

2. Set up and start the backend by following the instructions in the
   [Menu_API repository](https://github.com/matthewtrefusis/Menu_API). It must
   listen on port `8080`.

3. Start the frontend development server:

   ```bash
   npm start
   ```

4. Open [http://localhost:4200](http://localhost:4200).

The development server uses [`proxy.conf.json`](./proxy.conf.json) to forward
`/api` requests to `http://localhost:8080` and strip the `/api` prefix. For
example, `/api/menu` is forwarded to `http://localhost:8080/menu`. If the
terminal reports `ECONNREFUSED`, verify that the backend is running on port
`8080`.

The app requests `/api/menu`, then retries `/api/menuItems` if the first
endpoint returns `404`. The response can be an array of menu items or an object
containing an array in `menuItems`, `items`, `data`, `menu`, or `content`. Each
item has `name`, `description`, `price`, `category`, and `imageUrl`, plus an
`id` or `_id` identifier.

## Available commands

| Command | Description |
| --- | --- |
| `npm start` | Run the development server at `http://localhost:4200`. |
| `npm run build` | Build the frontend for production into `dist/`. |
| `npm run watch` | Rebuild the frontend when source files change. |
| `npm test` | Run the unit tests with Vitest. |

## Project structure

```text
src/app/
  components/   Menu, item details, cart, header, login, and signup views
  model/        Menu item type
  pipes/        Menu filtering
  service/      Menu API, cart, search, and demo authentication state
proxy.conf.json Development API proxy
```
