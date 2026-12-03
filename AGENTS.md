# Wildborn: notes for AI coding agents

Wildborn is a 3D browser game (three.js r128) where you play as a creature: hatch, hunt, grow up, and play together with friends.
The owner is Petra. These are her standing rules and the facts an agent needs before changing anything here.

## Petra's rules

- **Don't publish without Petra's word.** Changing the live website (`main` → GitHub Pages) or the live server (`production` → Railway) needs Petra to say "publish" (or "merge"/"deploy" for that change). Branches and pull requests are fine.
- **Ask before big design decisions.** Small fixes are fine; new game rules, prices, or features get a short question first, with a recommendation.
- **Quality over speed.** Test before handing over. Petra tests in a private test copy before anything goes live.
- **Original work only.** Creatures, names, and art are our own designs, even when inspired by other games.
- **Secrets never go in the repo or in chat**: no `ADMIN_KEY`, passwords, Railway login, or tokens. Only public values (like the server's domain) may be written down.
- **No scams in trading** (Petra: "I don't want scamming like in Adopt Me"). Player-to-player trades warn whoever gives more, and both players must lock in. Market stalls may ask any price on purpose.
- Petra often uses speech-to-text, so an odd word in a request is probably a misheard word.

## Security rules (Petra, 2026-11-28)

- **An account is required for everything.** On the website the game is covered by a sign-in screen until you're signed in, and every server feature (rooms, chat, trading, the Market) needs a signed-in account. Accounts are a username and a password only: no email and no verification.
- **Sign-up is invite only.** You can't make an account without an invite. The admin page has an invite-only switch for later, but keep it on unless Petra says otherwise.
- **Every player gets 3 invites.** They're single-use links, `https://petradavis.github.io/Wildborn/?invite=WILD-XXXXX`, made automatically when the account is created and listed in the player's Play together panel. A link makes exactly one account. The admin page can make extra invite links (Copy link).
- **Petra's own account** is made with an invite link copied from the admin page, like anyone else's. Nobody else ever needs the admin key.
- The sign-in screen is a gate in the game's code, and the game files are public (GitHub Pages and this repo). So real protection lives on the server: never add a server feature that works without a signed-in account.

## What's in this repo

| Path | What it is |
| --- | --- |
| `index.html` | The whole game as one built file. GitHub Pages serves it from `main`. |
| `previews/` | Stand-alone creature previews (not in the game yet). |
| `server/` | The multiplayer server: accounts, invite codes, play-together rooms and the admin page. |

`index.html` is **built**, not hand-edited. The game's source pieces (game, creatures, lands, magic, godhood, and the multiplayer files `mp.js`, `mpchat.js`, `mpnet.js`, `mptrade.js`, `mpfamily.js`, `mpmarket.js`) are put together by a build script into one file. Change the source piece and rebuild; don't patch the built file by hand.

## The server runs on Railway and deploys from `production`

- Hosted on **Railway** (a project on Petra's dad's account, budget $20/month: usage alert at $10, hard limit at $20).
- **Railway deploys from the `production` branch**, not `main`. Every push to `production` that touches `server/` redeploys the server, as long as auto-deploy is on in Railway (it was off until 2026-11-30; turning it on does not deploy past pushes).
- Settings live in `server/railway.json` (Railpack build, `npm start`, health check `GET /health`, restart on failure, **exactly 1 replica**, never sleeps).
- In the Railway service: Root Directory `/server`, Railway Config File `/server/railway.json`, and the variables `ADMIN_KEY` (secret), `ALLOWED_ORIGINS=https://petradavis.github.io` and `DATABASE_URL=${{Postgres.DATABASE_URL}}`.
- **Data lives in a Railway Postgres service** (Petra's choice, 2026-11-28): accounts, invite codes, sign-ins (hashed) and settings. It survives rebuilds and redeploys. The game server has no volume and keeps nothing on its own disk. Without `DATABASE_URL` it refuses to start. No bucket.
- Keep **exactly 1 replica**: play-together rooms live in the server's memory, so two copies would split players apart.
- **To release server changes:** merge them into `main` through a pull request, then merge `main` into `production`. Only do the `production` step when Petra says so.
- The game connects to `wss://<railway domain>/ws`; the website build sets `WB_SERVER` to that address.
- Live server: `https://wildborn.up.railway.app` (`WB_SERVER = "wss://wildborn.up.railway.app"`). Its home page redirects to the game website, `https://petradavis.github.io/Wildborn/`.
- Admin page: `https://<railway domain>/admin` (asks for `ADMIN_KEY`). Never ask Petra to send the key.

More detail: `server/README.md`.

## Working on the server

- Node 20 or newer, with the `pg` and `ws` packages. Run locally against a local Postgres: `cd server && npm install && DATABASE_URL=postgres://user@localhost/wildborn ADMIN_KEY=some-long-test-key npm start`, then open `http://localhost:8080/admin`. Tables are created on start (`CREATE TABLE IF NOT EXISTS`); add new columns the same safe way.
- `server/filter.js` is **generated** from the chat filter in `mpchat.js`, so the game and the server block the same words. Regenerate it when the filter changes; don't edit it by hand.
- **Every browser must connect.** Keep WebSocket compression optional: never set `clientMaxWindowBits` (Safari and Firefox offer plain `permessage-deflate`, and asking for it made `ws` refuse them with HTTP 400). Test a handshake with `Sec-WebSocket-Extensions: permessage-deflate` after touching the WebSocket setup.
- The server checks what players send: it forces names to the account's username, filters chat and room titles, rate-limits, and caps room sizes. Keep those checks when changing the protocol.

## Persona creatures (Petra, 2026-11-29)

- Fyraetia is Petra's own persona: a one-of-a-kind creature. Only the admin page can gift her ("Gift Fyraetia" next to a player), and only one account can have her at a time ("Take back" frees her).
- She arrives as an Adult with THREE magics: Worldroot, Supernova and Soul (Petra, 2026-11-30). Everyone else has at most 2: game rolls never give more, and trades, Market items, nest hatching and the server's presence check (`mg`) cap at 2. Only a player showing their own persona creature may show 3 under the name tag. Her third magic's spells use the keys 8, 9 and 0 (`KEYS_TXT` in `magic.js`). Her title: "Eternal and Eclipsed Twilight Goddess of Root, Star, and Soul" (`wbTitle` in `unlit.js`). She is the only full halfling: Eternal on the god path AND Eclipsed on the Unlit (demon) path (`PERSONAS.fyraetia` in `server/server.js`: `stage: 2`, `god: 5`, `unlit: 5`, `path: "god"`). Normal halflings can reach step 4 on both paths, but never have both secret steps (Eternal and Eclipsed) together; only Fyraetia does.
- The gift waits on the server (`gifts` table) until that player signs in; the game puts her in an empty creature slot and claims the gift, so it arrives once.
- The server hides a persona creature from everyone else's view unless the account owns it (`PERSONAS` and `cleanPatch` in `server/server.js`), and shows the persona's name ("Fyraetia") on the name tag while the owner plays her.
- Persona usernames (Petra, 2026-11-29): nobody can sign up as a persona or a lookalike (`personaOfName` in `server/server.js`: `fyraetia`, `fyra3tia`, `xx_fyraetla` ...). Only the admin page can give the persona's owner that username ("Use name Fyraetia"; same password, the change reaches them live). "Take back" gives the old name back (`users.old_name`).
- In the game, persona creatures (`WB_PERSONA_KINDS` in `mp.js`) can never be traded, sold, auctioned or hatched from a friend's nest.

## Multiplayer design notes

- Rooms mimic the Claude room API: each player has a "presence" object, merged per field. Trades, market sales, Wanted posts and auctions all work by players' games reading each other's presence. There is no server-side game logic.
- Anything that moves coins or creatures between players must be safe if a player leaves halfway: hold the payment first, and give it back if the other side never answers.
- Save slots are in `localStorage` (`slotKey(n)`, plus `-magic`, `-god` and `-unlit` keys). When a creature moves between players, write or remove all four keys. The Unlit path is saved like godhood: slot field `unlit = { step, quest }`, and `path` ("god" or "unlit") says which path came first. Market items carry it as `ud` and `pa`.

## Families and clans (Petra, 2026-12-01)

- Source piece `mpfamily.js` is built from five parts: `famflag.js famcore.js famworld.js famui.js famwar.js` (copies in the project files `creature-game/family-src/`, with the Playwright tests `t1.js`/`t2.js`). Chat bubbles live in `mpchat.js`.
- A family lives in the room: leaving the room leaves it, dying or the menu doesn't. No server logic: the founder's presence `fr` is the roster, members send `fam`, built pieces travel in `fb`. A player is only in a family if a founder's roster lists them. Max 12 members.
- The founder names the clan like a last name; the game adds " clan". Flags are presets (16 designs, 32 emblems, 16 colours). Roles are labels on the name tag: Mom, Dad, Parent, Child, Big/Little sibling, Grandparent, Aunt, Uncle, Cousin.
- Jobs (one each; founder can change): Second-in-command (max 1, invites and removes), Elder (approves requests, writes letters), Guard (+10% attack), Scout (faster, more stamina), Healer (max 2, hold X), Forager (extra food), Spellcaster (title, magic creatures only), Messenger (carries letters; can't be bitten or bite while on duty, except in a duel).
- Building (` key): walls, doors, banners, beds; 40 pieces each; size follows the builder's height; no building in the Market hall. Walls block everyone but family and allowed players. Home banner = 60 m land, extra banners 30 m each (touch own land, no overlap, max 8, min 12x founder height, none within 80 m of the Market hall).
- Raids knock down banners (never the home banner). Duels happen in an arena off the map; nobody dies (15% health loses); the winner takes all the loser's land.

## Titles (Petra, 2026-11-29)

- A player's godhood / Unlit / halfling title shows as a gold line under their name tag for other players (presence field `tt`).
- The game's path code provides the title through `self.WB_TITLE()` (a short string, `""` when there is none). `mp.js` only sends it while the player's switch is on.
- The switch ("Show my title to other players") is in the Play together panel and saved on that computer (`wildborn-title-show`). It is on by default, except for persona creatures (Fyraetia, `wildborn-title-show-persona`): her title is a secret, so it stays hidden until her owner turns it on.
- The server filters titles like chat (max 64 letters) and drops any title naming both Eternal and Eclipsed unless the player is showing their own persona creature.

## Mutations (Petra, 2026-11-29)

- Source piece `mutations.js`, built in right after `status.js`. A creature's mutations live in its look: `look.m = { l, x, s }` (`l` = colour look 0-9, `x` = extra `"pie"`/`"odd"`/`""`, `s` = up to 3 stat ids). Because it rides inside the look, saves, trades, Market stalls, auctions and Wanted posts carry it with no new storage key.
- Only brand-new hatches and babies roll. Creatures that already existed never get a roll. No wild or herd mutations, and no hatch popup.
- Look mutations change only looks. Stat mutations (Swift, Giant, Sunkissed, Moonborn ...) never change looks; they show as green chips in the status bar. Every stat roll has the same odds (Petra: no escalating odds). Sunkissed and Moonborn never go together.
- Patterns are pinned to the creature's rest pose (vertex attribute `aMP`, or `aR0-3` on instanced parts) so they don't slide when it moves. Busy instanced parts (more than 4 attributes, like Lumivuu's fur) use each copy's own spot instead, because extra attributes pass the GPU's 16-attribute limit.
- When adding a creature, check every kind still compiles with a mutation on (build it, `__MUT.mutApply(api, {l:6, x:"odd", s:[]})`, render, look for shader errors).

## Subspecies (Petra, 2026-11-30)

- Source piece `subspecies.js`, built in right after `mutations.js`. A creature's subspecies rides in its look: `look.ss` (`gilded`/`frost` = Dispa, `tide` = Dejink).
- Unlocked by owner-only missions (localStorage `wildborn-subspecies`), picked with Customize on slot cards. Never wild, never on exclusive shop creatures or starters.

## Speed notes (2026-11-30)

- `head.html` gives every 2D canvas `willReadFrequently`, because reading pixels back from painted skins used to freeze the game when some creatures first appeared.
- Fast graphics (`window.VLOW`, Graphics button) must really lighten the game on slow computers: `perf.js` `modeTick` turns shadows off by wiping the shadow map (no shader rebuild), draws a third of the grass, lowers the pixel ratio and culls far scenery sooner. Petra wants Fast to have no shadows. The paused game redraws only twice a second.
- Burrows are built only when the player comes within 170 m (`buildBurrow` in game.js). They keep their old random numbers through the constants `BUR_IN`, `BUR_OUT` and `BUR_SEEDS`; if world code before the burrows changes, the game falls back to building them all at load. Re-record the constants with `?test&burrowsnow` and `self.__BUR_SEEDS`. Fast mode also adds 35% more fog, and menus before play redraw at 10 fps.
- While the sign-in screen (`#netGate`) is showing, `mpnet.js` draws one picture of the world and then skips every game frame until sign-in, so typing and buttons answer at once (Petra, 2026-12-03).
- Loading screen (Petra, 2026-12-03): `head.html` holds an overlay `#wbLoad` with a loading bar and a 2D Petirretti drawn in SVG (made by `ld/gen_pet.py` in the source folder). It animates only CSS transforms and opacity, so it keeps moving while the game script blocks. `build.py` puts `dbase_block.html` at the `<!--WB_DBASE-->` marker, after the loading screen. `perf.js` calls `WB_LOAD_DONE()` after the first frame; the bar's length comes from the last load time (`wildborn-loadms`).
- `perf.js` keeps every three.js shader program for the whole visit (`keepPrograms`), and `magic.js` prebuilds the spell programs a few seconds into play (`MG_WARM`). Spell effects throw their materials away, so without this every cast rebuilt its shaders.

## Painted fur (Petra, 2026-12-03)

- Furry creatures use painted fur instead of tufts: the fur is drawn into the skin's colour and shape (no separate strands), which cuts triangles a lot (Sibure about 1.9M to 0.2M). `?tufts` in the URL shows the old tufts.
- It is applied to the built file by `creature-game/fur-src/patch.py` in the project files (run after `build.py`: `python3 patch.py index.html out.html`). Until it is moved into the source pieces, every rebuild of `index.html` must run it again, or the fur goes back to tufts.
- Per-creature shagginess / fur length: `FT_STYLE` (ftstyle.js). Myntisa keeps simplified old tufts. The six feather-fur creatures (Yfiku, Aphivi, Yxiyna, Lilivaba, Dispa, Heratitha) keep their own feathers as very simple shapes (Petra's choice).

## Keeping this file up to date

When you learn something a future agent would otherwise have to ask Petra again (a new rule, a deploy step, a gotcha), add it here in the same pull request, or suggest the addition to Petra.
