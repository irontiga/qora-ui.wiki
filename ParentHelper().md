# ParentHelper (helpers.js)
Simple helper class to make it easy to interact with the parent window. This allows things like sending money and making api calls (plugins can't access the passphrase or the node urls)

```html
<script src="/client/js/helpers.js"></script>
```
```javascript
const parentWindow = new ParentHelper();
```
- **ParentWindow.request(request, data, callback)**
- **ParentWindow.changeUrl(url)**
- **ParentWindow.openStream()(identifier, listener)**
- **ParentWindow.syncStream()**

## ParentWindow.request(request, options, callback)
Sends a simple request to the parent window.
Request: See all the choices below
Options: Options for the specified request
callback: OPTIONAL. Can be emitted and a promise will be returned.
Example:
```javascript
parentWindow.request("qoraApiCall", {
	method: "GET",
	type: "explorer",
	data: {
		addr: address.address,
		txOnPage: 20
	}
}, response => {
	resolve(response);
});
```
### The built in functions available are:
- registerUrl

#### registerUrl
Registers a url to point to a plugin directory, for routing, and can create a link in the sidebar
For example...
```javascript
options: {
	url: "transactions", // The url...this will show as :3000/qora/transactions
	page: "transactions/index.html", // The page to display... this points to /client/plugins/transactions/index.html
	title: "Transactions", // The title...will show in the qora nav bar, be the page title, and be the sidebar menu item name
	menus: [], // Nothing yet
	parent : false // Also nothing yet
}
```

#### hello
Prints hi in the console. Awesome

#### qoraApiCall
Makes an apicall to the qora node.
```javascript
options: {
	
}