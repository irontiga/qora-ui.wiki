~~Promise / callback support for parentHelper() (helper.js) (mostly done)~~

Confirm only allows one at a time

~~rewrite as classes/polymer 2~~

~~reqrite wallet addres sort using array.sort based on index~~

~~Log out button~~

Server node status thing
(what's the current block height)

Wallet app: Disallow pressing send if amount is too high (also...progress and callback etc)

~~Server to pass on info about http errors etc.~~

~~For send money, fetch last reference from apu
*api~~

~~Fix all the server stuff, for proxying api calls~~

~~Convert messageHandler/qoraCAlls to classes extend whatever~~

qoraHelper....sendmoney/apicall, error handling...don't just reply with the error. Give 'em a code or something

~~REWRITE EVERYTHING AS POLYMER 2WOOOO~~

~~Sometimes when loading the page it says parent helper not defined in main.js....FIX IT
(make it wait till parent helper is loaded or whatever)~~

~~Create streams (plugin to plugin "websockets")~~

Write docsssss

Assets page...not really implemented in the current UI

~~Bind url hash to plugin frame~~

~~Rewrite all of vbcs's code for passphrase wallet in a nice wee class~~

~~Passphrase...should it be hashed a million times? Or is bcrypt possible? Or PBKDF2? Or Scrypt? Or passphrase + pin?~~
Okay, we're using sha256(passphrase + pin). Potentially use pbkdf2.

Require pin to confirm transactions

~~Top menu => Dialog frames~~
show-modal.html: Autosize the container to match the iframe contents

~~Only one address by default, but ability for more (probably with separate plugin to keep development easy)~~

~~Add a login option to login with a seed (for existing qora swing wallet users). Pin can still be used, but will not affect passphrase~~

Unconfirmed transactions in wallet plugin

Add warnings about frame redirect, and *try* make them impossible.

~~openModal message to open a modal plugin from any other plugin~~

~~helpers.js parentHelper.request => Add promise support~~

Modify APIs to match:
```json
{
  "success": true,
  "data": {
    /* Duh */
  }
}

{
  "success": false,
  "data": {
    /* Duh 2 */
  },
  "error": {
    "code": 123,
    "message": "An error occurred!"
  }
}
```

