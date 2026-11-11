# Short Order

A 3D restaurant rush game built with [three.js](https://threejs.org/). Customers
walk in and line up at your counter, each with their order in a bubble over their
head. Cook, build and serve every order before they run out of patience, earn
coins and stars, upgrade your kitchen, and open new restaurants.

## Restaurants

Three restaurants, ten levels each. A new restaurant opens when you clear level 3
of the one before it.

| Restaurant | Plates | Cooking | Drink | Side |
| --- | --- | --- | --- | --- |
| **Burger Diner** | Hamburger, Cheeseburger, Garden Burger, Deluxe Burger | patties on the griddle | soda | fries from the fryer |
| **Pizzeria** | Margherita, Marinara, Pepperoni, Funghi, The Works | whole pizzas in the oven | lemonade | |
| **Sushi Bar** | Salmon Nigiri, Tuna Nigiri, Cucumber Roll, Sashimi Duo, Dragon Roll | rice in the rice cookers | green tea | |

Each level brings a fixed line of customers. New dishes show up as the levels go
on, orders get bigger, customers come faster and have less patience. Hit the coin
goal for one star; earn more for two or three.

## How to play

1. Read the bubble over each customer. The bar under it is their patience; their
   face changes as it runs out, and at zero they walk out.
2. Tap an ingredient tray to use it. Buns, dough and toppings go onto a plate (tap
   a plate first to choose which one). Patties go on the griddle, rice into a rice
   cooker, fries into the fryer.
3. Tap cooked food when it's ready to move it on: a patty onto a bun, rice onto a
   platter, fries into the rack. Leave it too long and it burns; tap burnt food to
   throw it away.
4. Tap a finished plate, drink or side to serve it to whoever ordered it. Pizzas
   go in the oven first: tap the tray to bake it, then tap the baked pizza to
   serve. Drinks fill up by themselves.
5. You can also drag: drag a topping onto a particular plate, a plate onto a
   particular customer, or anything onto the bin.
6. Fast service earns tips, and serving customers back to back earns combo coins.

Coins you earn go into your wallet. Spend them in **Upgrade kitchen**: more
griddle spots and oven decks, faster cooking, an extra plate, more cups, a second
fryer basket, decor that makes customers wait longer (plants, string lights, a
neon sign) and a tip jar. Your stars, coins and upgrades are saved in the browser.

The customers are a mix of everyone: every skin tone is equally likely, with a
wide range of hair (afros, puffs, braids, locs, buns, hijabs, turbans and more),
ages, builds and clothes.

## Versus

- **Couch versus**: the game plays on one screen (hook it up to a TV). Each
  player scans a QR code with their phone, and the phone becomes that cook's
  station pad, connected straight to the TV over your Wi-Fi.
- **Online versus**: send a link, and your rival runs their own restaurant from
  another computer, through the game server.

Pick the restaurant in the lobby. Both players get the same kitchen and the same
line of customers for a three-minute rush, and the bigger till wins.

## Running it

```
npm install
npm start
```

Then open http://localhost:6969. `server.js` serves the game and runs its
multiplayer rooms (Node, Express and socket.io).

- **Couch versus**: open the game on the computer hooked up to the TV and pick
  Couch versus. Both players scan the code. When the game is opened on
  localhost, the code uses the computer's Wi-Fi address so phones can reach it.
  Each phone then opens a direct WebRTC link to the TV over your own Wi-Fi, so
  pad taps don't make a round trip to a server; the pad's Link box shows
  "⚡ Direct". If that link can't open, taps go through the server instead.
- **Online versus**: send the link. Online matches run through the server, so
  for play over the internet host it somewhere public, such as Render.
- **Solo** needs no server; opening `index.html` directly still works.

The game still runs as a Claude artifact too: there, the versus modes use the
artifact's `room` capability instead of `server.js`.

## Hosting on Render

`render.yaml` describes the service. In the Render dashboard choose
New > Blueprint and pick this repository; Render installs it, runs
`node server.js`, and redeploys on every push to `main`. Anyone can then open
the game at its onrender.com address and play couch or online versus.
