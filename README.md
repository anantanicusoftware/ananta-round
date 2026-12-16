# ananta-round (launcher)

A small launcher page that opens the Ananta NICU / PICU Round app (Google Apps Script) and lets staff install it as an icon on a phone, tablet or computer.

No patient data is stored here. Do not add patient data, PINs or logins to this repository.

## Set up (once)
1. Open `config.js` and paste the Apps Script web-app link (ends with `/exec`) between the quotes. Commit the change.
2. Repository > Settings > Pages > Source: "Deploy from a branch" > Branch: `main`, folder `/ (root)` > Save.
3. After a minute the page link is: https://anantanicusoftware.github.io/ananta-round/

## Install the icon
- Android (Chrome): open the link > menu > Add to Home screen / Install app.
- iPhone or iPad (Safari): open the link > Share > Add to Home Screen.
- Windows (Chrome or Edge): open the link > menu > Install page as app.

If the link to the app ever changes (a new Apps Script deployment), edit only `config.js`.

## Install note
Install from the launcher page (the github.io link), not from the Apps Script page: Chrome cannot install Google's own page. In a normal browser tab the launcher stays open and shows "Install this app". Once installed, the icon opens the Apps Script app directly.
