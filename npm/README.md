# Sanctions Screening API

Sanctions Screening is an OFAC API that checks a person, company or vessel name against the US Treasury OFAC SDN and Consolidated lists, the UN Security Council Consolidated List, the EU consolidated financial sanctions list and the UK Sanctions List. It returns scored JSON matches with the list each hit came from, aliases, dates of birth, addresses and sanctions programs so you can decide whether to block or review. Automated matching, not a compliance determination.

[![npm version](https://img.shields.io/npm/v/@apiverve/sanctionscreening.svg)](https://www.npmjs.com/package/@apiverve/sanctionscreening)

This is a JavaScript wrapper for the [Sanctions Screening API](https://apiverve.com/marketplace/sanctionscreening?utm_source=npm&utm_medium=referral&utm_content=readme)

---

## Installation

Using npm:
```shell
npm install @apiverve/sanctionscreening
```

Using yarn:
```shell
yarn add @apiverve/sanctionscreening
```

---

## Configuration

Before using the Sanctions Screening API client, you have to setup your account and obtain your API Key.
You can get it by signing up at [https://apiverve.com](https://apiverve.com?utm_source=npm&utm_medium=referral&utm_content=readme)

---

## Quick Start

[Get started with the Quick Start Guide](https://docs.apiverve.com/quickstart?utm_source=npm&utm_medium=referral&utm_content=readme)

The Sanctions Screening API documentation is found here: [https://docs.apiverve.com/ref/sanctionscreening](https://docs.apiverve.com/ref/sanctionscreening?utm_source=npm&utm_medium=referral&utm_content=readme).
You can find parameters, example responses, and status codes documented here.

### Setup

```javascript
const sanctionscreeningAPI = require('@apiverve/sanctionscreening');
const api = new sanctionscreeningAPI({
    api_key: '[YOUR_API_KEY]'
});
```

---

## Usage

---

### Perform Request

Using the API is simple. All you have to do is make a request. The API will return a response with the data you requested.

```javascript
var query = {
  name: "Banco Nacional de Cuba",
  threshold: 0.85,
  limit: 10,
  type: "individual",
  lists: "ofac_sdn,un,eu,uk"
};

api.execute(query, function (error, data) {
    if (error) {
        return console.error(error);
    } else {
        console.log(data);
    }
});
```

---

### Using Promises

You can also use promises to make requests. The API returns a promise that you can use to handle the response.

```javascript
var query = {
  name: "Banco Nacional de Cuba",
  threshold: 0.85,
  limit: 10,
  type: "individual",
  lists: "ofac_sdn,un,eu,uk"
};

api.execute(query)
    .then(data => {
        console.log(data);
    })
    .catch(error => {
        console.error(error);
    });
```

---

### Using Async/Await

You can also use async/await to make requests. The API returns a promise that you can use to handle the response.

```javascript
async function makeRequest() {
    var query = {
  name: "Banco Nacional de Cuba",
  threshold: 0.85,
  limit: 10,
  type: "individual",
  lists: "ofac_sdn,un,eu,uk"
};

    try {
        const data = await api.execute(query);
        console.log(data);
    } catch (error) {
        console.error(error);
    }
}
```

---

## Example Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "query": "Banco Nacional de Cuba",
    "queryTransliterated": null,
    "matched": true,
    "matchCount": 1,
    "verdict": "exact",
    "topScore": 1,
    "results": [
      {
        "uid": 306,
        "name": "BANCO NACIONAL DE CUBA",
        "type": "entity",
        "score": 1,
        "confidence": "exact",
        "matchedOn": "BANCO NACIONAL DE CUBA",
        "matchedVia": "primary",
        "isWeakAlias": false,
        "programs": [
          "CUBA"
        ],
        "title": null,
        "aka": [
          {
            "name": "BNC",
            "type": "aka",
            "strength": "weak"
          },
          {
            "name": "NATIONAL BANK OF CUBA",
            "type": "aka",
            "strength": "strong"
          }
        ],
        "dateOfBirth": [],
        "placeOfBirth": [],
        "nationalities": [],
        "citizenships": [],
        "addresses": [
          {
            "address1": "Zweierstrasse 35",
            "city": "Zurich",
            "postalCode": "CH-8022",
            "country": "Switzerland"
          },
          {
            "address1": "Avenida de Concha Espina 8",
            "city": "Madrid",
            "postalCode": "E-28036",
            "country": "Spain"
          },
          {
            "address1": "Dai-Ichi Bldg. 6th Floor, 10-2 Nihombashi, 2-chome, Chuo-ku",
            "city": "Tokyo",
            "postalCode": "103",
            "country": "Japan"
          },
          {
            "address1": "Federico Boyd Avenue & 51 Street",
            "city": "Panama City",
            "country": "Panama"
          }
        ],
        "ids": [],
        "remarks": null,
        "source": "ofac_sdn",
        "sourceId": "306",
        "listedOn": null
      }
    ],
    "matchedLists": [
      "ofac_sdn"
    ],
    "list": {
      "source": "OFAC SDN",
      "authority": "US Department of the Treasury, Office of Foreign Assets Control",
      "publishDate": "12/08/2026",
      "recordCount": 19600,
      "lastUpdated": "2026-12-09T11:00:49.227Z"
    },
    "lists": [
      {
        "code": "ofac_sdn",
        "source": "OFAC SDN",
        "authority": "US Department of the Treasury, Office of Foreign Assets Control",
        "publishDate": "12/08/2026",
        "recordCount": 19600,
        "lastUpdated": "2026-12-09T11:00:49.227Z"
      },
      {
        "code": "ofac_cons",
        "source": "OFAC Consolidated (non-SDN)",
        "authority": "US Department of the Treasury, Office of Foreign Assets Control",
        "publishDate": "11/04/2026",
        "recordCount": 486,
        "lastUpdated": "2026-11-05T11:01:05.556Z"
      },
      {
        "code": "un",
        "source": "UN Security Council Consolidated List",
        "authority": "United Nations Security Council",
        "publishDate": "2026-12-09",
        "recordCount": 1008,
        "lastUpdated": "2026-12-09T11:00:56.141Z"
      },
      {
        "code": "eu",
        "source": "EU Consolidated Financial Sanctions List",
        "authority": "European Union (European Commission, Financial Sanctions Files)",
        "publishDate": "2026-12-07",
        "recordCount": 6447,
        "lastUpdated": "2026-12-08T11:01:04.761Z"
      },
      {
        "code": "uk",
        "source": "UK Sanctions List",
        "authority": "UK Foreign, Commonwealth & Development Office",
        "publishDate": "2026-12-07",
        "recordCount": 6475,
        "lastUpdated": "2026-12-07T11:01:03.237Z"
      }
    ]
  }
}
```

---

## Customer Support

Need any assistance? [Get in touch with Customer Support](https://apiverve.com/contact?utm_source=npm&utm_medium=referral&utm_content=readme).

---

## Updates

Stay up to date by following [@apiverveHQ](https://twitter.com/apiverveHQ) on Twitter.

---

## Legal

All usage of the APIVerve website, API, and services is subject to the [APIVerve Terms of Service](https://apiverve.com/terms?utm_source=npm&utm_medium=referral&utm_content=readme) and [Privacy Policy](https://apiverve.com/privacy?utm_source=npm&utm_medium=referral&utm_content=readme).

---

## License
Licensed under the MIT License (MIT)

Copyright (&copy;) 2026 APIVerve, and EvlarSoft LLC

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
