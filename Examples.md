# Examples of WelsonJS

* HTTP Request
* WMI Query
* XML Parse

## HTTP Request

### POST request with headers

```javascript
var HTTP = require("lib/http");

var credential = {
    "email": document.getElementById("txt_email").value,
    "password": document.getElementById("txt_password").value
};

HTTP.create()
    .setContentType("application/json")
    .setRequestBody(credential)
    .post(apiUrl + "myproject/auth/authenticate", function(res) {
        if ("error" in res) {
            console.error(res.error.message);
        } else if ("data" in res) {
            console.log(res.name);
        }
    })
;
```

### GET request with headers
```javascript
var HTTP = require("lib/http");

HTTP.create()
    .setContentType("application/x-www-form-urlencoded")
    .setBearerAuth(token)
    .setUseCache(false)
    .get(apiUrl + "myproject/items/mycollection", function(res) {
        if ("error" in res) {
            console.error(res.error.message);
        } else if ("data" in res) {
            console.log(res.name);
        }
    })
;
```

## WMI Query

### Get list of processes
```javascript
var WMI = require("lib/wmi");

var getProcesses = function() {
    return WMI.execQuery("Select * From Win32_Process").fetchAll();
};
```

### Test network ping
```javascript
var WMI = require("lib/wmi");

var ping = function(address) {
    return WMI.execQuery("Select * From Win32_PingStatus where address='" + address + "'").fetch().get("ResponseTime");
};
console.log(ping("1.1.1.1"));
```

## XML Parse

### Get value

```javascript
var XML = require("lib/xml");

var getAppName = function() {
    return XML.load("config.xml").select("/Config/AppName").first().getText();
}
console.log(getAppName());
```