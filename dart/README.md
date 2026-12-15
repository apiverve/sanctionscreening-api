# Sanctions Screening API - Dart/Flutter Client

Sanctions Screening is an OFAC API that checks a person, company or vessel name against the US Treasury OFAC SDN and Consolidated lists, the UN Security Council Consolidated List, the EU consolidated financial sanctions list and the UK Sanctions List. It returns scored JSON matches with the list each hit came from, aliases, dates of birth, addresses and sanctions programs so you can decide whether to block or review. Automated matching, not a compliance determination.

[![pub package](https://img.shields.io/pub/v/apiverve_sanctionscreening.svg)](https://pub.dev/packages/apiverve_sanctionscreening)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This is the Dart/Flutter client for the [Sanctions Screening API](https://apiverve.com/marketplace/sanctionscreening?utm_source=dart&utm_medium=referral&utm_content=readme).

## Installation

Add this to your `pubspec.yaml`:

```yaml
dependencies:
  apiverve_sanctionscreening: ^1.2.8
```

Then run:

```bash
dart pub get
# or for Flutter
flutter pub get
```

## Usage

```dart
import 'package:apiverve_sanctionscreening/apiverve_sanctionscreening.dart';

void main() async {
  final client = SanctionscreeningClient('YOUR_API_KEY');

  try {
    final response = await client.execute({
      'name': 'Banco Nacional de Cuba',
      'threshold': 0.85,
      'limit': 10,
      'type': 'individual',
      'lists': 'ofac_sdn,un,eu,uk'
    });

    print('Status: ${response.status}');
    print('Data: ${response.data}');
  } catch (e) {
    print('Error: $e');
  }
}
```

## Response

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

## API Reference

- **API Home:** [Sanctions Screening API](https://apiverve.com/marketplace/sanctionscreening?utm_source=dart&utm_medium=referral&utm_content=readme)
- **Documentation:** [docs.apiverve.com/ref/sanctionscreening](https://docs.apiverve.com/ref/sanctionscreening?utm_source=dart&utm_medium=referral&utm_content=readme)

## Authentication

All requests require an API key. Get yours at [apiverve.com](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme).

## License

MIT License - see [LICENSE](LICENSE) for details.

---

Built with Dart for [APIVerve](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme)
