Plugins are stored in `/client/plugins/[plugin folder]`. Create a folder here for your new plugin.

#### main.js
This is loaded at app startup, and runs at all times, and is used to run backend scripts for your plugin(WIP), and also to initialize it (such as registering the url).
Let's set up our plugin folder to look like this:
```
wallet
   - index.html
   - main.js
   - wallet.js
   - wallet-app.html
```
Here's an example of how to register a url:
```javascript
// helpers.js is already loaded for you
const parentWindow = new ParentHelper();

parentWindow.request("registerUrl", {
		url: "wallet",
		page: "wallet/index.html",
		title: "Wallet",
		menus: [],
		parent : false
	},
	function(response){
		//console.log(response); // Might be handy if  things go wrong ;)	
	}
);
```
This will create a sidebar link called "Wallet" which points to [qora/wallet](). At this url `/client/plugins/wallet/index.html` will be loaded (as specified by the page option). Because we're using Polymer, `index.html`, in our case, will load polymer and it's polyfills, as well as our `wallet-app.html`. This is where our plugin's code will live. This page then loads `helpers.js` and `wallet.js`. See the ParentHelper docs for more info on what `helpers.js` does. 

For now we'll start by finding out what our user's Qora addresses are(i'm doing this from inside polymer's ready function)
```javascript

parentWindow.request("getQoraAddresses", {}, function(addresses){
	// Now we store it somewhere
	this.addressStore = addresses;
}.bind(this)) // Get used to using .bind(this) for polymer
```

And you can figure it out yourself from there. Read some docs about polymer and parentHelper and you're all set. Just remember, your plugin is running inside of an iframe, so it can't access anything in it's parent - unless it asks nicely through the parentHelper class.