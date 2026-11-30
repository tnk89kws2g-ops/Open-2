WALLET APP (crypto wallet, built from mockup IMG_6359)
=======================================================

FILES
- index.html     App shell
- style.css      All styling (light theme, matches the Home screen)
- script.js      App logic, screens, live prices and logos
- manifest.json  Lets you install it on your phone's home screen
- README.txt     This file

HOW TO RUN
1. Keep all files together in one folder.
2. Open index.html in a browser (a phone-sized window looks best),
   or host the folder anywhere (GitHub Pages, Netlify, etc.).
3. You need an internet connection for real prices and logos.

INSTALL ON YOUR PHONE
- iPhone (Safari): Share > Add to Home Screen
- Android (Chrome): menu > Install app / Add to Home screen
Hosting the folder online works best for this.

SCREENS
- Wallet (home): exact copy of your mockup - balance, Top up, More,
  Copy trading card, Spot list.
- Discover (compass tab): searchable list of coins, live price + 24h change.
  Tap a coin for its page: price, chart (1H 1D 1W 1M 1Y ALL), your balance,
  Send / Receive, recent history, stats (market cap, volume, supply, etc.), links.
- Activity (chat bubble tab): your transaction history.
- Copy trading (bubble-with-plus tab): top traders, Copy / Copying toggle.
- Top up: keypad to add USD to your balance.
- More: Buy, Sell, Send, Receive (copyable deposit address), Swap (0.5% fee).
- Bell: Notifications.  Avatar: Profile (Receive, Currency, Reset wallet).

COINS
Ethereum, BONK, PEPE, Solana, Bitcoin, Tether, XRP, Dogecoin, BNB.
Logos, prices, 24h change and 7-day charts come from the CoinGecko
public API and refresh every minute. If you are offline, prices show
a dash and Buy / Sell / Swap are blocked until prices load.
To add a coin, add a line to the C list at the top of script.js
(CoinGecko id, symbol, name, logo path).

IMPORTANT
This is a demo. Balances, transactions and copy-trading choices are
simulated and saved only on your device (localStorage). Top up does not
take a real payment, Send does not move real coins, and the deposit
addresses and trader names are placeholders. A real product needs a
backend, wallet key management and a payment provider.
Reset wallet (Profile) clears all saved data.

NOTES
- The status bar (time, signal, battery) is your phone's own.
- Text uses the system font (SF Pro on iPhone). Money amounts use the
  Chime-style font. Chime's font is proprietary, so a close lookalike
  (Figtree) is loaded by default. To use the real one, put your licensed
  files in a fonts folder named fonts/ChimeSans-Medium.woff2 and
  fonts/ChimeSans-Bold.woff2 and it will be picked up automatically.
