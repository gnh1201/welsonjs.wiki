## Partnerships
Partnerships for the WelsonJS project primarily consist of commercial services or products that have existing integration cases with this project.

If commercial services or products arise through these partnerships, the proceeds will be used to support this project.

### [ScrapeOps Proxy Aggregator](https://scrapeops.io/?fpr=namhyeon75)
In the use cases of the WelsonJS project, the utilization of commercial proxy APIs is very common. Among them, [ScrapeOps](https://scrapeops.io/?fpr=namhyeon75) can be used in this project without complex integration tasks.

The example code for integration:

```js
var HTTP = require("lib/http");

var response = HTTP.create()
    .setVariables({
        "api_key": "YOUR_API_KEY",
        "render_js": "false",
        "residential": "false",
        "country": "us",
        "keep_headers": "false"
    })
    .setProxy({
        "enabled": true,
        "provider": "scrapeops",
        "type": "stateless"
    })
    .open("GET", "https://example.org")
    .send();

console.log("responseBody:", response.responseBody);
```

If you [sign up](https://scrapeops.io/?fpr=namhyeon75) now, you can receive credits of **1,000 free calls + 0.5GB free per month**.

Additionally, a **10% discount coupon** is available `gnh10`.

### [SearchApi](https://www.searchapi.io/?via=namhyeon)
[SearchApi](https://www.searchapi.io/?via=namhyeon) can retrieve data from public search engines like Google, Bing, Baidu, and websites like YouTube, Amazon.

The example code for integration:

```js
var HTTP = require("lib/http");

var response = HTTP.create()
    .setVariables({
        "api_key": "YOUR_API_KEY"
    })
    .setProxy({
        "enabled": true,
        "provider": "searchapi",
        "type": "serp"
    })
    .open("GET", "https://www.google.com/search?q=test")
    .send();

console.log("responseBody:", response.responseBody);
```

If you [sign up](https://www.searchapi.io/?via=namhyeon) now, you can receive credits of **100 free calls per month**.

For more detailed information, please refer to the [SERP](https://github.com/gnh1201/welsonjs/wiki/SERP) page.

### Collaboration with us!
- [GitHub Security Advisories](https://github.com/gnh1201/welsonjs/security)
- abuse@catswords.net
- ActivityPub [@catswords_oss@catswords.social](https://catswords.social/@catswords_oss)
- XMPP [catswords@conference.xmpp.catswords.net](xmpp:catswords@conference.xmpp.catswords.net?join)
- [Join Catswords on Microsoft Teams](https://teams.live.com/l/community/FEACHncAhq8ldnojAI)
