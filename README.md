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

## Playing together

Up to **four people on one screen**, in two shapes:

- **Couch co-op**: everybody works the same counter and shares one till. More
  cooks means a busier door, and the star goal is worked out from the queue that
  actually walks in, so four hands have four hands' worth to do. The results
  screen shows who finished what.
- **Couch versus**: a kitchen each, split screen — side by side for two, four
  quarters for three or four (with three, the spare quarter keeps the running
  standings). Everyone gets the same kitchen and the same line of customers for a
  three-minute rush, and the biggest till wins.
- **Online versus**: send a link, and your rival runs their own restaurant from
  another computer, through the game server.

### Joining

Players join the lobby one at a time, in whatever way suits them:

- **A controller.** Plug it in and press any button. The left stick or the D-pad
  walks a cursor along the worktop — left and right along a row, up and down
  between the back row and the front — and **A** uses whatever it is pointing at.
  Controllers need no server at all, so couch play works on a plain static host.
- **A phone.** Scan the code in **Join with a phone**; every station becomes a
  button, and the phone connects straight to the TV over your Wi-Fi.
- **This screen.** One player can take the keyboard: arrow keys or WASD to move,
  space to use. In co-op the mouse works too, drag and all.
- **A computer cook.** **Add a computer cook** fills a place with one. It plays
  against you in versus and alongside you in co-op, and the chip on its card
  cycles **Relaxed / Steady / Sharp**.

### How the computer cook plays

It presses the same buttons everyone else does. Each time it is ready to act it
scores every station on the counter and goes for the best one: food seconds from
burning first, then a finished plate somebody is waiting for, then a drink or a
side, then the next topping. That last one comes from a plan rather than a guess
— it picks a plate and an order that plate could still become, and adds only what
that order needs, so it doesn't end up holding a dish nobody asked for. Several
of them on one counter leave alone whatever another cook is already reaching for.

Nothing in it knows a burger from a pizza: it reads the recipes and the queue the
restaurant was built from, so a new restaurant needs no new computer player. The
level changes how fast it acts and how often it takes the second-best job instead
of the best; over a fifty-second rush, Sharp took about $90 to Steady's $25.

### The cooks

Once at least two cooks are in — people, computers, or a mix — everyone picks a
cook on the character select screen, each with their own look and one perk:

| Cook | | Perk |
| --- | --- | --- |
| **Rosa** | Charms the regulars | Tips +25% |
| **Dez** | Quick hands on the line | Cooks 25% faster |
| **Pop** | Nobody rushes Pop | Customers wait 20% longer |
| **Yuki** | Never takes an eye off the pass | Food takes 70% longer to burn |
| **Marco** | Plays to the crowd | Double combo bonus |
| **Nel** | Knows what everything is worth | Every dish sells for 12% more |
| **Bram** | Steady through any rush | Tips +12% and 10% more patience |
| **Kit** | Grew up behind this counter | Cooks 12% faster, tips +12% |

No two cooks can wear the same hat. In co-op the whole counter gets the best of
everyone's perks, so a second cook helps without four of them running away with
it. Controllers move with left and right and lock in with **A**; phones get the
same picker as a grid; the keyboard uses the arrows and space.

## Running it

```
npm install
npm start
```

Then open http://localhost:6969. `server.js` serves the game and runs its
multiplayer rooms (Node, Express and socket.io).

- **Controllers** need nothing from the server: couch co-op and couch versus
  with controllers work on any static host, `index.html` opened straight off
  disk included.
- **Phones** do need the server. Open the game on the computer hooked up to the
  TV and scan the code. When the game is opened on localhost the code uses the
  computer's Wi-Fi address so phones can reach it. Each phone then opens a
  direct WebRTC link to the TV over your own Wi-Fi, so taps don't make a round
  trip to a server; the pad's Link box shows "⚡ Direct". If that link can't
  open, taps go through the server instead.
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
