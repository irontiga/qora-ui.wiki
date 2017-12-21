Simple helper class to make it easy to interact with the parent window. This allows things like sending money and making api calls (plugins can't access the passphrase or the node urls)

```html
<script src="/client/js/helpers.js"></script>
```
```javascript
const parentWindow = new ParentHelper();
```
- **[ParentWindow.request(request, data[, callback])](#parentwindowrequestrequest-options-callback)**
- **ParentWindow.changeUrl(url)**
- **ParentWindow.createStream(identifier, options)**
- **ParentWindow.openStream(identifier, listener)**
- **ParentWindow.syncStream**

## ParentWindow.request(request, options[, callback])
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
	console.log(response);
});
```
#### The built in requests available are:
- [registerUrl](#registerurl)
#### Qora requests:
- [hello](#hello)
- [qoraApiCall](#qoraapicall)
- [getQoraAddresses](#getqoraaddresses)
- [sendMoney](#sendmoney)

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
	method: "GET", // Can be GET or POST, depending on the request
	type: "explorer", // Can be explorer or api, explorer will point to /index/blockexplorer.json and api to what is documented here http://api.qora.org
	data: { // POST data or will be converted into a query string
		addr: address.address,
		txOnPage: 20
	}
}
```
#### getQoraAddresses
No options - pass an empty object (`{}`)

Returns an array of the user's addresses

```javascript
[
	{"address":"QiMUkBeBisp5MMdU4hzGWyN1qrCY8EqC9F","color":"#4caf50","index":0},
	{"address":"QXL6XtQqc1V8kzgPjrVXfYCc6qzkvxevxG","color":"#3f51b5","index":1},
	{"address":"QTbxdDMWYw8rUU7CwVRXHs69TzK1yZYSTM","color":"#e91e63","index":2}
]
```
**Index:** Important: Keep them in order for the user - it can be hard to distinguish between addresses, much easier to distinguish between the top address vs. the second top address

**Color:** Colour assigned to this address - always the same - make use of it

#### sendMoney
This is a handy one. It creates a qora transaction. Will prompt the user for confirmation before sending.
```javascript
options: {
	address: "QRHPTW4YknkuEvyuAabQqzv9cQycrCDPzM", // Sender address
	amount: 100, // Duh
	recipient: "QTbxdDMWYw8rUU7CwVRXHs69TzK1yZYSTM", // Recipient address
	fee: 1 // 1
}
```

## ParentWindow.createStream(identifier, options)
**Please note that streams are not secure. Anyone can send data to or listen to your stream.**
Simply returns a Stream object with identifier. This allows you to then use this object to send data to all stream listeners.
```javascript
const myStream = ParentWindow.createStream("my-stream")
```
### myStream.send(data, callback)
If no callback is specified it will return a promise. Sends data to all listeners connected to a stream