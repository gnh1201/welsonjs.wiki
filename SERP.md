## WelsonJS for SERP(Search Engine Result Page)

As far as I know, the use case of SEO/SERP in the WelsonJS project is probably the most successful case in terms of securing funding. However, such clients often use keywords that, while legally permissible, raise moral concerns. Therefore, I cannot specify the exact nature of their business.

This project fully leaves such judgments to the users and does not engage in any way with the users' business activities.

This page provides guidance on the necessary procedures for those who wish to utilize SERP for their purposes.

### The SERP methodology supported by this project

#### 1. Use `lib/chrome.js`
This project can support SERP implementation in Chromium-based browsers using the [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/). The test file ([testloader.js](https://github.com/gnh1201/welsonjs/blob/master/testloader.js)) includes examples of such implementations.

#### 2. Use `lib/http.js` with Packet Reconstruction (Packet Replay)
A SERP method that involves reconstructing and transmitting packets (which looks similar to a replay) after analysis using network analysis tools is often observed. For example, in situations where a large amount of data needs to be labeled, this method is commonly used to avoid a bot detection when automating searches, especially when there is a need to search for a lot of information through search engines.

This project already has many use cases of this type, and it has recently started [experimental support for processing HAR (HTTP Archive) files](https://github.com/gnh1201/welsonjs/issues/129) to enable more efficient packet reconstruction.

#### 3. Use `lib/http.js` with SERP Presets
This is a method of performing SERP using third-party services:

- Use [LibreY (github.com)](https://github.com/Ahwxorg/LibreY). - Recommended Server: `serp.catswords.net`
- [Utilize commercial proxy or SERP services.](https://github.com/gnh1201/welsonjs/wiki/Partnerships)

This is the easiest and safest option among those previously presented.

When implementing in code, it looks like the following:

```javascript
var HTTP = require("lib/http");

var response = HTTP.create()
    .setVariables({
        "api_key": "YOUR_API_KEY"
    })
    .setProxy({
        "enabled": true,
        "provider": "YOUR_SERP_SERVICE",
        "type": "serp"
    })
    .open("GET", "https://example.org/?q=test")
    .send();

console.log("responseBody:", response.responseBody);
```

This example demonstrates how to set up an HTTP request with a SERP using an API key and a third-party service.

### On the Use Cases of SERP
Based on my personal research into the use of the WelsonJS project as a SERP tool, I found that its usage is overwhelmingly high among e-commerce companies (including live commerce). However, this project was not specifically designed for the e-commerce sector.

Nonetheless, if you have any questions during your use, feel free to ask, and I will do my best to help you find the optimal solution. Thank you.

## Related links
* https://www.google.com/search?q=seo+serp
* https://blog.naver.com/hju549/223519367266 (Korean)
* https://blog.naver.com/dovely1030/223613926329 (Korean)
* https://blog.naver.com/hl-story/223127886371 (Korean)
* https://blog.naver.com/jmstory2020/223153606889 (Korean)
* https://www.ascentkorea.com/seo-basic-what-is-serp/ (Korean)
* https://seo.tbwakorea.com/blog/what-is-serp/ (Korean)
* https://www.openads.co.kr/content/contentDetail?contsId=11997 (Korean)
* https://terg.kr/%ea%b5%ac%ea%b8%80-seo-sem-serp-%ec%b0%a8%ec%9d%b4%ec%a0%90%ec%97%90-%eb%8c%80%ed%95%9c-%ec%83%81%ec%84%b8-%ec%84%a4%eb%aa%85/ (Korean)
* https://marketology.co.kr/all-category/seo/serp-%EC%A0%9C%EB%AA%A9%EC%9D%98-%ED%82%A4%EC%9B%8C%EB%93%9C-%ED%8F%AC%ED%95%A8-%EC%97%AC%EB%B6%80-%EB%B0%8F-%EC%9C%84%EC%B9%98%EC%9D%98-%EC%98%81%ED%96%A5/ (Korean)
* https://www.next-t.co.kr/seo/seo-wiki/serp-%EA%B8%B0%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94/ (Korean)
* https://agphk.co.kr/project/view/?pj_no=24 (Korean)
* https://www.interad.com/insights/google-gary-illyes-answers-questions-about-google-seo (Korean)


## Report abuse
- [GitHub Security Advisories](https://github.com/gnh1201/welsonjs/security)
- abuse@catswords.net
- ActivityPub [@catswords_oss@catswords.social](https://catswords.social/@catswords_oss)
- XMPP [catswords@conference.xmpp.catswords.net](xmpp:catswords@conference.xmpp.catswords.net?join)
- [Join Catswords on Microsoft Teams](https://teams.live.com/l/community/FEACHncAhq8ldnojAI)
