## Partnerships
Partnerships for the WelsonJS project primarily consist of commercial services or products that have existing integration cases with this project.

If commercial services or products arise through these partnerships, the proceeds will be used to support this project.

### [ScrapeOps Proxy Aggregator](https://scrapeops.io/?fpr=namhyeon75)
In the use cases of the WelsonJS project, the utilization of commercial proxy APIs is very common. Among them, ScrapeOps can be used in this project without complex integration tasks.

Below is an example code for integration:

```js
var HTTP = require("lib/http");

var response = HTTP.create("CURL")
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

If you sign up now, you can receive credits of **1,000 free calls + 0.5GB free per month**. Additionally, a **10% discount coupon** is available.

[Sign up](https://scrapeops.io/?fpr=namhyeon75) and apply the discount coupon `gnh10`.

## Contact us
- ActivityPub [@catswords_oss@catswords.social](https://catswords.social/@catswords_oss)
- abuse@catswords.net
- [Join Catswords on Microsoft Teams](https://teams.live.com/l/community/FEACHncAhq8ldnojAI)