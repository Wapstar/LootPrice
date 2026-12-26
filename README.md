# LootPrice

Shows what loot is worth in Path of Exile 2 (only PoE 2). It runs on 64-bit Windows 10 and 11, with the game in English.

## Getting started

1. Download `LootPrice.exe` from the newest release: https://github.com/Wapstar/LootPrice/releases/latest
2. Put it into a folder of your own, for example `Desktop\LootPrice`, and start it.
3. The first time, Windows may say "Windows protected your PC", because LootPrice is not signed by a company. Click **More info**, then **Run anyway**.

The window can be closed: LootPrice then waits next to the clock. To quit, right-click its icon there and choose "Quit".

## Updates

LootPrice looks for a newer version a little after it starts and then twice a day. When there is one, a message appears next to the clock. Click it, or right-click the icon and choose "Update to LootPrice …". LootPrice downloads the new version, checks that it really comes from its maker, puts it in its own place and starts again. Your settings stay.

Nothing is installed without your click. The page "About" in the window shows what is new and has a button to look right away. The switch "Look for updates" in Settings turns the looking off.

## Using it

| What you want | What you do |
|---|---|
| Prices of the loot on the ground | Press **F2** in the game when item labels are on the screen |
| Prices of everything in the inventory or the stash | Open it and press **F2**. Every item with a list price shows it, a gold frame marks what is worth at least 1 chaos, and the list says what all of it is worth together. It also works in the windows of merchants, trades and rituals. In a trade the list says what the other player offers and what you offer. Their offer can change at any time, so its prices go after a few seconds: press the key again just before you accept |
| Price of one item | Point at it and press **Ctrl+C**. The button on the card opens the trade site with similar items. For uniques **Ctrl+Alt+C** makes that search more exact |
| What similar items cost: rare gear, jewels, waystones and everything else without a list price | Switch on "Show offers from the trade site" in Settings, but read the warning below first. Then press **Ctrl+C** on the item, also in a map. The card shows the cheapest offers and what was compared. Click a tick to leave something out or to add it, and LootPrice asks again |
| The game's own price check | **Shift+Alt+click** an item. That is not a part of LootPrice. It works in town and in your hideout, but not in a map |
| Prices in the window Runeshape Combinations | Open it and press **F2** or **Ctrl+C**. Every reward gets its price. The prices go away when you scroll, then press again |
| Hear the price when something drops | Open the page "Spoken prices" in the window and press "Turn on". When it says "On", type `/itemfilter LootPrice` in the game's chat. (Before that, the game says "Failed to load Item Filter", because there is none yet.) Later, `/reloaditemfilter` gives the game the newest prices; it also reads them when it starts |
| Back to your own loot filter | Choose it again in the game's options |
| Find the waystones that are safe to run | Open the page "Waystones" in the window and press **Copy**. In the game, open your stash or inventory, click its search box and press **Ctrl+V**. Waystones without the four worst modifiers light up: −% maximum Player Resistances, Monster Damage Penetrates % Elemental Resistances, Monsters deal % of Damage as Extra Chaos, and Players have % less Recovery Rate of Life and Energy Shield. You can change the search on that page, and LootPrice keeps your version |
| Suggest an idea or report a problem | Open the page "Suggestions" in the window, write it and press **Send**. Your browser opens the LootPrice page on GitHub with your text filled in: check it and press "Create" (a free GitHub account is needed). All suggestions: https://github.com/Wapstar/LootPrice/issues |

- `~` in front of a price: only a rough price, or a label that is hard to read. `?`: it can be sold, but nobody has a price for it.
- No tag: gear that is not unique, waystones (their bonuses make the price) and quest items (nobody can buy them). No price list has waystones: Ctrl+C on one shows its numbers for loot (item rarity, waystone drop chance, pack size, more monsters), and its button opens the trade site with waystones of the same tier, corrupted or not like it, that have nearly these numbers or better, cheapest first. Items that the game shows grey or faint (in a trade, at a merchant, or when they do not fit a search) and favours of a ritual that were put off are read too.
- In the inventory and the stash the prices stay up to 30 seconds. They go away when you walk, close the window, or click beside the items, because that can open another tab: then press the key again. The price of an item that you click goes away with it, and Ctrl+C on an item keeps them. While the mouse is on an item, only the frames stay, so that you can read its text. A key that was already held when you pressed F2 (for example to walk) only counts when you press it again. If you scroll, click or open a window while the picture is still being read, the list says that the window has changed: press the key again.
- An item that lies under the text of another one cannot be seen. So keep the mouse beside the items when you press the key. When the mouse is on an item, the game's key hint next to it ("Alt  Inspect") can cover numbers and levels there; those prices then get a `~` or a range. When the list says that cells could not be read or that something covers a part of the window, the sum is "at least". The stash tabs for uniques and for gems are not read yet.
- The key, how long the prices stay, the gold frame and the league can be changed in Settings.
- `1 ex – 359 div`: the label does not say which unique it is. The list at the side names the possible ones.
- Prices come about once an hour from the record of the in-game Currency Exchange (currency, runes, gems and so on) and from poe.ninja (uniques and tablets). Once a day the program also looks for new item names in the public item list of the RePoE project.
- A wrong or missing price: right-click the icon next to the clock and choose "Save the last picture for checking", and send that picture to whoever gave you LootPrice.

## Offers from the trade site: at your own risk

The switch "Show offers from the trade site" in Settings is off until you turn it on. Grinding Gear Games does not document this search, and its rules do not allow programs to use it (Terms of Use, 7i; see https://www.pathofexile.com/developer/docs#resources). Features against its rules "can result in account termination for you as well as your users" (https://www.pathofexile.com/developer/docs#policy), so also for players who only use the program.

With the switch on, LootPrice asks only when you press Ctrl+C on an item that has no list price or only a rough one, or when you change a tick on its card. It sends one search at a time, keeps to the speed limits that the site names, and uses no login and no cookies. It sends only what the item is, but the site sees your internet address, as with every page you open. When the site refuses, LootPrice leaves it alone for half an hour. While the switch is off, it never asks the trade site.

The price on the card is the middle of the three cheapest offers of items that are as good or better, sellers with an instant buyout only. These are asking prices: with only a few offers, the real price can be lower.

## What LootPrice does, and what it does not do

Grinding Gear Games allows tools to read the screen or the clipboard **once per key press** (https://www.pathofexile.com/developer/docs#policy). So LootPrice looks at the game only when you press its key: one press, one picture. After your own Ctrl+C in the game it reads the clipboard once, or takes one picture when nothing was copied. It never presses keys, never clicks and does not read the game's memory. It never changes your own loot filter. It asks the trade site only when you have switched that on; otherwise it only builds a link that you can click. Grinding Gear Games does not approve any tool, so nobody can promise that a tool is safe to use.

Nothing about you is sent anywhere. LootPrice downloads prices, item names and its own updates. With the switch for the trade site on, it also sends that site what the copied item is. A suggestion goes to GitHub only when you press "Create" there yourself, and everyone can read it.

## Removing it

Turn off spoken prices and "Start with Windows", quit LootPrice, then delete `LootPrice.exe` and the folder `%LOCALAPPDATA%\LootPrice` (settings, prices and the log).

This product isn't affiliated with or endorsed by Grinding Gear Games in any way.
