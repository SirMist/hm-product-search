[Hm Product Search](https://apify.com/pintostudio/hm-product-search?fpr=data)

# H&M PRODUCT SEARCH Actor Documentation

## Overview

This Apify actor gets products result from search on h&m website, one of the world's largest retail digital platforms. It enables developers, and researchers to programmatically access to H&M's extensive products database through a simple API interface.

## Features

- Search through thousands of trending h&m products
- Support for pagination to handle large result sets
- Easy integration with other applications and workflows
- Efficient data extraction with rate limiting and error handling

## Input Parameters

- `query` (required): Search term
- `page` (optional): Page number (default: '1')
- `perPage` (optional): Items per page (default: '36')
- `countryCode` (optional): Market code (default: 'en_us')

## Usage Examples

### Basic Usage

```
const input = {
    "query": "jacket",
    "page": "1",
    "perPage": "12",
    "countryCode": "en_us",

   
};
```

## Output Format

The actor returns data in JSON format with the following structure:

```
{
  "requestDateTime": "2025-01-09T11:44:21.152Z",
  "pagination": {
    "currentPage": 1,
    "nextPageNum": 2,
    "totalPages": 37
  },
  "searchMeta": {
    "query": "16",
    "didYouMean": [],
    "relatedSearches": [],
    "blocked": false
  },
  "products": [
    {
      "id": "1107360001",
      "productName": "Wide-leg Twill Pants",
      "trackingId": "OzQ7IzsxMTA3MzYwMDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTs1MDsjOyM7_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1107360001.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "redPrice",
          "price": 10.99,
          "minPrice": 10.99,
          "maxPrice": 10.99,
          "formattedPrice": "$ 10.99"
        },
        {
          "priceType": "whitePrice",
          "price": 24.99,
          "minPrice": 24.99,
          "maxPrice": 24.99,
          "formattedPrice": "$ 24.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1107360001",
          "url": "https://www2.hm.com/en_us/productpage.1107360001.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzsxMTA3MzYwMDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/f2/3f/f23ff635b17ebb67292070c36e40cc8bfbb96665.jpg"
        },
        {
          "articleId": "1107360035",
          "url": "https://www2.hm.com/en_us/productpage.1107360035.html",
          "colorName": "Light beige",
          "colorCode": "D4D0C8",
          "trackingId": "OzQ7IzsxMTA3MzYwMDM1OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/a1/ed/a1ed258a0f57729237176f304d47b576c2320933.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "-56%",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/e6/88/e688056abc004ad774a601874da7c476590b8248.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/32/70/3270e29ab8dbcee1c9171b5560bd3f03ded74e29.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/7d/f5/7df5cf2fad57a55611b3a54f17edba92b2aacc35.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/47/3f/473f4540c6a71be8270aeef026f79506da2b6e82.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Black",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "272628",
      "colourShades": "Charcoal",
      "productImage": "https://image.hm.com/assets/hm/f2/3f/f23ff635b17ebb67292070c36e40cc8bfbb96665.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "black_000000",
      "mainCatCode": "ladies_plus_bottoms"
    },
    {
      "id": "1089839009",
      "productName": "Oversized Fleece Hoodie",
      "trackingId": "OzQ7IzsxMDg5ODM5MDA5OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Mjs1MDsjOyM7_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1089839009.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "redPrice",
          "price": 16.99,
          "minPrice": 16.99,
          "maxPrice": 16.99,
          "formattedPrice": "$ 16.99"
        },
        {
          "priceType": "whitePrice",
          "price": 34.99,
          "minPrice": 34.99,
          "maxPrice": 34.99,
          "formattedPrice": "$ 34.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1089839009",
          "url": "https://www2.hm.com/en_us/productpage.1089839009.html",
          "colorName": "Cream",
          "colorCode": "DFD8C9",
          "trackingId": "OzQ7IzsxMDg5ODM5MDA5OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Mjs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/44/a8/44a8bc8d25c694a46bc06355a8818d17a99e0b4c.jpg"
        },
        {
          "articleId": "1089839010",
          "url": "https://www2.hm.com/en_us/productpage.1089839010.html",
          "colorName": "Dark beige",
          "colorCode": "927156",
          "trackingId": "OzQ7IzsxMDg5ODM5MDEwOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Mjs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/0b/fe/0bfe0dd5139e48f42549b226578956b2d230dbe8.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "-51%",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/8f/be/8fbe2828cfdb260837aead86871bc4ce04002ca4.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/25/bd/25bd292a53893a3cf625106f93fce74bb69bf4f6.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/01/00/0100a3e66bf8b7a6cde74a47555e4cbc217c072d.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/92/d9/92d92170fb0fb7420f56d2d80f9de2e9135ddeb6.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Cream",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "DFD8C9",
      "colourShades": "Ecru|Ivory|Taupe|Wheat",
      "productImage": "https://image.hm.com/assets/hm/44/a8/44a8bc8d25c694a46bc06355a8818d17a99e0b4c.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "white_ffffff",
      "mainCatCode": "ladies_hoodiesswetshirts_hoodies"
    },
    {
      "id": "1236577001",
      "productName": "Cotton Sweatpant Joggers",
      "trackingId": "OzQ7IzsxMjM2NTc3MDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Mzs1MDsjOyM7_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1236577001.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 14.99,
          "minPrice": 14.99,
          "maxPrice": 14.99,
          "formattedPrice": "$ 14.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1236577001",
          "url": "https://www2.hm.com/en_us/productpage.1236577001.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzsxMjM2NTc3MDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Mzs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/0a/7d/0a7d7efcf394d87492016129ec2646ea6b3b51b9.jpg"
        },
        {
          "articleId": "1236577006",
          "url": "https://www2.hm.com/en_us/productpage.1236577006.html",
          "colorName": "Dark gray",
          "colorCode": "505050",
          "trackingId": "OzQ7IzsxMjM2NTc3MDA2OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Mzs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/73/5f/735f968dd6271471fa9effaecc8abc7c2c1ed394.jpg"
        },
        {
          "articleId": "1236577003",
          "url": "https://www2.hm.com/en_us/productpage.1236577003.html",
          "colorName": "Navy blue",
          "colorCode": "2D3244",
          "trackingId": "OzQ7IzsxMjM2NTc3MDAzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Mzs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/76/54/765451845fe159d63b29625e506fc58de086a9d4.jpg"
        },
        {
          "articleId": "1236577011",
          "url": "https://www2.hm.com/en_us/productpage.1236577011.html",
          "colorName": "Light beige",
          "colorCode": "C0BBAD",
          "trackingId": "OzQ7IzsxMjM2NTc3MDExOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Mzs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/5c/e1/5ce18e7a43deea17bed70ae37581cebc534b09b0.jpg"
        },
        {
          "articleId": "1236577015",
          "url": "https://www2.hm.com/en_us/productpage.1236577015.html",
          "colorName": "Light blue",
          "colorCode": "9EACBD",
          "trackingId": "OzQ7IzsxMjM2NTc3MDE1OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Mzs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/4f/30/4f30c292abb62ea867b3614b22404ecd2a9627d1.jpg"
        },
        {
          "articleId": "1236577004",
          "url": "https://www2.hm.com/en_us/productpage.1236577004.html",
          "colorName": "White",
          "colorCode": "EEEDE1",
          "trackingId": "OzQ7IzsxMjM2NTc3MDA0OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Mzs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/6e/c7/6ec7d22a56d1fe6d98fb2fc466a84c36868991e7.jpg"
        },
        {
          "articleId": "1236577002",
          "url": "https://www2.hm.com/en_us/productpage.1236577002.html",
          "colorName": "Light gray melange",
          "colorCode": "AAAAAA",
          "trackingId": "OzQ7IzsxMjM2NTc3MDAyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Mzs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/55/e2/55e23bfa1a0764a11bb6ee98ba2059a796a095c0.jpg"
        },
        {
          "articleId": "1236577007",
          "url": "https://www2.hm.com/en_us/productpage.1236577007.html",
          "colorName": "Green",
          "colorCode": "808E7E",
          "trackingId": "OzQ7IzsxMjM2NTc3MDA3OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Mzs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/61/a9/61a98a6ff6e98163c6178fb7fd20d4734c1b5ecf.jpg"
        },
        {
          "articleId": "1236577010",
          "url": "https://www2.hm.com/en_us/productpage.1236577010.html",
          "colorName": "Dark turquoise",
          "colorCode": "1D3E47",
          "trackingId": "OzQ7IzsxMjM2NTc3MDEwOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Mzs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/8e/a1/8ea120038171420160769979c3a2d25a09bcba87.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/99/94/9994c9847e5bfa9444783b02f2cad35746a2f2e9.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Black",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "272628",
      "colourShades": "Charcoal",
      "productImage": "https://image.hm.com/assets/hm/0a/7d/0a7d7efcf394d87492016129ec2646ea6b3b51b9.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "black_000000",
      "mainCatCode": "kids_olderboys_clothing_trousersjeans_joggerssweatpants"
    },
    {
      "id": "1165482018",
      "productName": "Wide Leg Jeans",
      "trackingId": "OzQ7IzsxMTY1NDgyMDE4OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7NDs1MDsjOyM7_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1165482018.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 24.99,
          "minPrice": 24.99,
          "maxPrice": 24.99,
          "formattedPrice": "$ 24.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1165482018",
          "url": "https://www2.hm.com/en_us/productpage.1165482018.html",
          "colorName": "Light denim blue",
          "colorCode": "8898AC",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE4OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7NDs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/5d/11/5d11f025090eeb93eff1f037878c519df080ff43.jpg"
        },
        {
          "articleId": "1165482016",
          "url": "https://www2.hm.com/en_us/productpage.1165482016.html",
          "colorName": "Denim blue",
          "colorCode": "79829D",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE2OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7NDs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/0e/60/0e60082366f04ebcc35c7574c42fb3fd434cbe45.jpg"
        },
        {
          "articleId": "1165482011",
          "url": "https://www2.hm.com/en_us/productpage.1165482011.html",
          "colorName": "Denim gray",
          "colorCode": "94989F",
          "trackingId": "OzQ7IzsxMTY1NDgyMDExOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7NDs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/bc/dc/bcdc8fc7f28d666b07170aff34ec7c053959aaea.jpg"
        },
        {
          "articleId": "1165482019",
          "url": "https://www2.hm.com/en_us/productpage.1165482019.html",
          "colorName": "Light gray",
          "colorCode": "94989F",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE5OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7NDs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/81/b4/81b4a54b9642c1d1522178bd6fa52831239501a9.jpg"
        },
        {
          "articleId": "1165482012",
          "url": "https://www2.hm.com/en_us/productpage.1165482012.html",
          "colorName": "Denim blue",
          "colorCode": "79829D",
          "trackingId": "OzQ7IzsxMTY1NDgyMDEyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7NDs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/85/bd/85bd310c6f0e46a83172e0445d07e9e4e1732071.jpg"
        },
        {
          "articleId": "1165482015",
          "url": "https://www2.hm.com/en_us/productpage.1165482015.html",
          "colorName": "Beige",
          "colorCode": "D0C2AA",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE1OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7NDs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/4b/0c/4b0c2c2f11e73d5e9073502325bf8ee35235a7a4.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/25/b0/25b0193acd50387da8aeb031d7868f75e04eea37.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/e7/64/e7642bb60df0923120549c22c19c06536d8a38fd.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/19/f4/19f4a46c1cb6df2361300922dd0566365fcd88b7.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/40/ed/40ede17e7aa64b0380741ce9f7a4c9419f99ce56.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Light denim blue",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "8898AC",
      "colourShades": "Baby blue|Light blue|Pastel blue",
      "productImage": "https://image.hm.com/assets/hm/5d/11/5d11f025090eeb93eff1f037878c519df080ff43.jpg",
      "newArrival": true,
      "isLiquidPixelUrl": false,
      "colorWithNames": "blue_0000ff",
      "mainCatCode": "kids_oldergirls_clothing_trousersjeans_jeans_relaxed"
    },
    {
      "id": "1165482016",
      "productName": "Wide Leg Jeans",
      "trackingId": "OzQ7IzsxMTY1NDgyMDE2OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7NTs1MDsjOyM7_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1165482016.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 24.99,
          "minPrice": 24.99,
          "maxPrice": 24.99,
          "formattedPrice": "$ 24.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1165482016",
          "url": "https://www2.hm.com/en_us/productpage.1165482016.html",
          "colorName": "Denim blue",
          "colorCode": "79829D",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE2OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7NTs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/0e/60/0e60082366f04ebcc35c7574c42fb3fd434cbe45.jpg"
        },
        {
          "articleId": "1165482018",
          "url": "https://www2.hm.com/en_us/productpage.1165482018.html",
          "colorName": "Light denim blue",
          "colorCode": "8898AC",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE4OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7NTs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/5d/11/5d11f025090eeb93eff1f037878c519df080ff43.jpg"
        },
        {
          "articleId": "1165482011",
          "url": "https://www2.hm.com/en_us/productpage.1165482011.html",
          "colorName": "Denim gray",
          "colorCode": "94989F",
          "trackingId": "OzQ7IzsxMTY1NDgyMDExOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7NTs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/bc/dc/bcdc8fc7f28d666b07170aff34ec7c053959aaea.jpg"
        },
        {
          "articleId": "1165482019",
          "url": "https://www2.hm.com/en_us/productpage.1165482019.html",
          "colorName": "Light gray",
          "colorCode": "94989F",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE5OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7NTs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/81/b4/81b4a54b9642c1d1522178bd6fa52831239501a9.jpg"
        },
        {
          "articleId": "1165482012",
          "url": "https://www2.hm.com/en_us/productpage.1165482012.html",
          "colorName": "Denim blue",
          "colorCode": "79829D",
          "trackingId": "OzQ7IzsxMTY1NDgyMDEyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7NTs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/85/bd/85bd310c6f0e46a83172e0445d07e9e4e1732071.jpg"
        },
        {
          "articleId": "1165482015",
          "url": "https://www2.hm.com/en_us/productpage.1165482015.html",
          "colorName": "Beige",
          "colorCode": "D0C2AA",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE1OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7NTs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/4b/0c/4b0c2c2f11e73d5e9073502325bf8ee35235a7a4.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/68/1f/681f022c3cf5b6c04c1369feeb00b3112477fbd0.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/03/a8/03a85c25f30545594f3e5e6ef77cfc588c347f95.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Denim blue",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "79829D",
      "colourShades": "Blue gray|Bright blue|Pastel blue|Royal blue",
      "productImage": "https://image.hm.com/assets/hm/0e/60/0e60082366f04ebcc35c7574c42fb3fd434cbe45.jpg",
      "newArrival": true,
      "isLiquidPixelUrl": false,
      "colorWithNames": "blue_0000ff",
      "mainCatCode": "kids_oldergirls_clothing_trousersjeans_jeans_relaxed"
    },
    {
      "id": "1233794003",
      "productName": "Parachute Pants",
      "trackingId": "OzQ7IzsxMjMzNzk0MDAzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Njs1MDsjOyM7_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1233794003.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "redPrice",
          "price": 9.99,
          "minPrice": 9.99,
          "maxPrice": 9.99,
          "formattedPrice": "$ 9.99"
        },
        {
          "priceType": "whitePrice",
          "price": 29.99,
          "minPrice": 29.99,
          "maxPrice": 29.99,
          "formattedPrice": "$ 29.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1233794003",
          "url": "https://www2.hm.com/en_us/productpage.1233794003.html",
          "colorName": "Khaki green",
          "colorCode": "686E59",
          "trackingId": "OzQ7IzsxMjMzNzk0MDAzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Njs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/34/4a/344a1ef4532faf65a00ce59c92f0fa34d30ac19b.jpg"
        },
        {
          "articleId": "1233794002",
          "url": "https://www2.hm.com/en_us/productpage.1233794002.html",
          "colorName": "Navy blue",
          "colorCode": "3B3D4B",
          "trackingId": "OzQ7IzsxMjMzNzk0MDAyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Njs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/ff/4a/ff4a3cf7551de03a0511f092849f8f49ee6dce7c.jpg"
        },
        {
          "articleId": "1233794001",
          "url": "https://www2.hm.com/en_us/productpage.1233794001.html",
          "colorName": "Light beige",
          "colorCode": "D4D0C8",
          "trackingId": "OzQ7IzsxMjMzNzk0MDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Njs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/d8/ff/d8ff4a505c09863dea040b77a16439c44af4d210.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "-67%",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/43/cf/43cfc3ac5eca7cd39bbd402585e7b86fb8e70a7d.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/ce/25/ce254d659b8f17ddd98889aec07ff3debccd7d5e.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/99/5e/995ed3da7dbcfbac047bbd663d84281bfd5edd11.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/fd/b0/fdb0374b0e87fc74efd9bd1dd46b2238748ebfd0.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Khaki green",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "686E59",
      "colourShades": "Khaki green",
      "productImage": "https://image.hm.com/assets/hm/34/4a/344a1ef4532faf65a00ce59c92f0fa34d30ac19b.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "green_008000",
      "mainCatCode": "kids_olderboys_clothing_trousersjeans_trousers_cargo"
    },
    {
      "id": "1259311002",
      "productName": "Embellished Cardigan",
      "trackingId": "OzQ7IzsxMjU5MzExMDAyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Nzs1MDsjOyM7_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1259311002.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "redPrice",
          "price": 16.99,
          "minPrice": 16.99,
          "maxPrice": 16.99,
          "formattedPrice": "$ 16.99"
        },
        {
          "priceType": "whitePrice",
          "price": 34.99,
          "minPrice": 34.99,
          "maxPrice": 34.99,
          "formattedPrice": "$ 34.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1259311002",
          "url": "https://www2.hm.com/en_us/productpage.1259311002.html",
          "colorName": "Cream",
          "colorCode": "E0D9C8",
          "trackingId": "OzQ7IzsxMjU5MzExMDAyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Nzs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/be/7c/be7cd25aa0af9f928320848f7986c17f2ede6592.jpg"
        },
        {
          "articleId": "1259311001",
          "url": "https://www2.hm.com/en_us/productpage.1259311001.html",
          "colorName": "Dark gray melange",
          "colorCode": "6E6E6E",
          "trackingId": "OzQ7IzsxMjU5MzExMDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Nzs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/e4/94/e49427aaddb4e3fee36ba4001e664149889b4518.jpg"
        },
        {
          "articleId": "1259311004",
          "url": "https://www2.hm.com/en_us/productpage.1259311004.html",
          "colorName": "Dark beige",
          "colorCode": "736A63",
          "trackingId": "OzQ7IzsxMjU5MzExMDA0OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7Nzs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/05/80/05800b2d2b0eff586a528ae402446ce7b79f7cc9.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "-51%",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/5a/c2/5ac21ea0b7d55e59f3a7b5783af2fb8740761aac.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/f2/29/f229e9d90a6f5b70ec3f96fc3990c5efc99546a4.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/23/d2/23d285969e1103c021feecbd7494789b182ebc46.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/05/60/0560259a5ca34492d0e4c64d06159887c032fd27.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Cream",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "E0D9C8",
      "colourShades": "Ecru|Ivory|Taupe|Wheat",
      "productImage": "https://image.hm.com/assets/hm/be/7c/be7cd25aa0af9f928320848f7986c17f2ede6592.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "beige_f5f5dc",
      "mainCatCode": "ladies_cardigansjumpers_cardigans"
    },
    {
      "id": "1257273001",
      "productName": "2-piece Embroidery-Detail Set",
      "trackingId": "OzQ7IzsxMjU3MjczMDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7ODs1MDsjOyM7_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1257273001.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 38.99,
          "minPrice": 38.99,
          "maxPrice": 38.99,
          "formattedPrice": "$ 38.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1257273001",
          "url": "https://www2.hm.com/en_us/productpage.1257273001.html",
          "colorName": "Dark beige/My Melody",
          "colorCode": "97897C",
          "trackingId": "OzQ7IzsxMjU3MjczMDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7ODs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/cb/a3/cba3b2661268f89e43f5dd9d0cd1691e1db861b2.jpg"
        }
      ],
      "productMarkers": [
        {
          "text": "H&M x Hello Kitty and Friends",
          "type": "collectionMarker"
        }
      ],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/e6/07/e60728460f1cd99549f2eeb232c269abe2fb278f.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/2d/5a/2d5a36429074bee6381b3ed040f8601d3168d7d0.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Dark beige/My Melody",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "97897C",
      "colourShades": "Ecru|Stone",
      "productImage": "https://image.hm.com/assets/hm/cb/a3/cba3b2661268f89e43f5dd9d0cd1691e1db861b2.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "beige_f5f5dc|multi_000000",
      "mainCatCode": "kids_oldergirls_clothing_jumperssweatshirts_hoodies_zipup"
    },
    {
      "id": "1165482011",
      "productName": "Wide Leg Jeans",
      "trackingId": "OzQ7IzsxMTY1NDgyMDExOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7OTs1MDsjOyM7_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1165482011.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 24.99,
          "minPrice": 24.99,
          "maxPrice": 24.99,
          "formattedPrice": "$ 24.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1165482011",
          "url": "https://www2.hm.com/en_us/productpage.1165482011.html",
          "colorName": "Denim gray",
          "colorCode": "94989F",
          "trackingId": "OzQ7IzsxMTY1NDgyMDExOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7OTs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/bc/dc/bcdc8fc7f28d666b07170aff34ec7c053959aaea.jpg"
        },
        {
          "articleId": "1165482018",
          "url": "https://www2.hm.com/en_us/productpage.1165482018.html",
          "colorName": "Light denim blue",
          "colorCode": "8898AC",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE4OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7OTs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/5d/11/5d11f025090eeb93eff1f037878c519df080ff43.jpg"
        },
        {
          "articleId": "1165482016",
          "url": "https://www2.hm.com/en_us/productpage.1165482016.html",
          "colorName": "Denim blue",
          "colorCode": "79829D",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE2OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7OTs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/0e/60/0e60082366f04ebcc35c7574c42fb3fd434cbe45.jpg"
        },
        {
          "articleId": "1165482019",
          "url": "https://www2.hm.com/en_us/productpage.1165482019.html",
          "colorName": "Light gray",
          "colorCode": "94989F",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE5OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7OTs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/81/b4/81b4a54b9642c1d1522178bd6fa52831239501a9.jpg"
        },
        {
          "articleId": "1165482012",
          "url": "https://www2.hm.com/en_us/productpage.1165482012.html",
          "colorName": "Denim blue",
          "colorCode": "79829D",
          "trackingId": "OzQ7IzsxMTY1NDgyMDEyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7OTs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/85/bd/85bd310c6f0e46a83172e0445d07e9e4e1732071.jpg"
        },
        {
          "articleId": "1165482015",
          "url": "https://www2.hm.com/en_us/productpage.1165482015.html",
          "colorName": "Beige",
          "colorCode": "D0C2AA",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE1OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7OTs1MDsjOyM7_e4",
          "productImage": "https://image.hm.com/assets/hm/4b/0c/4b0c2c2f11e73d5e9073502325bf8ee35235a7a4.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/80/c8/80c881d89d317f34028b7db70323ccc69532d6a2.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/73/9b/739bea3881b71f76a98777ec3bf5c9d52cfc6d17.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/de/b1/deb15641fda49d53dfa27834ec273e63f9710034.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/fc/bc/fcbc6ca8d053c2c54fcb03acba13b348e8e4846b.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Denim gray",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "94989F",
      "colourShades": "Gray silver|Gray white|Stone|White gray",
      "productImage": "https://image.hm.com/assets/hm/bc/dc/bcdc8fc7f28d666b07170aff34ec7c053959aaea.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "gray_808080",
      "mainCatCode": "kids_oldergirls_clothing_trousersjeans_jeans_relaxed"
    },
    {
      "id": "1165482019",
      "productName": "Wide Leg Jeans",
      "trackingId": "OzQ7IzsxMTY1NDgyMDE5OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTA7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1165482019.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 24.99,
          "minPrice": 24.99,
          "maxPrice": 24.99,
          "formattedPrice": "$ 24.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1165482019",
          "url": "https://www2.hm.com/en_us/productpage.1165482019.html",
          "colorName": "Light gray",
          "colorCode": "94989F",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE5OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTA7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/81/b4/81b4a54b9642c1d1522178bd6fa52831239501a9.jpg"
        },
        {
          "articleId": "1165482018",
          "url": "https://www2.hm.com/en_us/productpage.1165482018.html",
          "colorName": "Light denim blue",
          "colorCode": "8898AC",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE4OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTA7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/5d/11/5d11f025090eeb93eff1f037878c519df080ff43.jpg"
        },
        {
          "articleId": "1165482016",
          "url": "https://www2.hm.com/en_us/productpage.1165482016.html",
          "colorName": "Denim blue",
          "colorCode": "79829D",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE2OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTA7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/0e/60/0e60082366f04ebcc35c7574c42fb3fd434cbe45.jpg"
        },
        {
          "articleId": "1165482011",
          "url": "https://www2.hm.com/en_us/productpage.1165482011.html",
          "colorName": "Denim gray",
          "colorCode": "94989F",
          "trackingId": "OzQ7IzsxMTY1NDgyMDExOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTA7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/bc/dc/bcdc8fc7f28d666b07170aff34ec7c053959aaea.jpg"
        },
        {
          "articleId": "1165482012",
          "url": "https://www2.hm.com/en_us/productpage.1165482012.html",
          "colorName": "Denim blue",
          "colorCode": "79829D",
          "trackingId": "OzQ7IzsxMTY1NDgyMDEyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTA7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/85/bd/85bd310c6f0e46a83172e0445d07e9e4e1732071.jpg"
        },
        {
          "articleId": "1165482015",
          "url": "https://www2.hm.com/en_us/productpage.1165482015.html",
          "colorName": "Beige",
          "colorCode": "D0C2AA",
          "trackingId": "OzQ7IzsxMTY1NDgyMDE1OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTA7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/4b/0c/4b0c2c2f11e73d5e9073502325bf8ee35235a7a4.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/d2/39/d23965dbd000e83bc685138f57b930a6aaa4c446.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/a5/1e/a51e2c14fa506cce21c5192b9ee3a54aa6175a0a.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/83/b5/83b506e3e54d3fefbfff1d181e9c33f0620f66a5.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Light gray",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "94989F",
      "colourShades": "Gray silver|Gray white|Stone|White gray",
      "productImage": "https://image.hm.com/assets/hm/81/b4/81b4a54b9642c1d1522178bd6fa52831239501a9.jpg",
      "newArrival": true,
      "isLiquidPixelUrl": false,
      "colorWithNames": "gray_808080",
      "mainCatCode": "kids_oldergirls_clothing_trousersjeans_jeans_relaxed"
    },
    {
      "id": "1207748001",
      "productName": "Carpenter Joggers",
      "trackingId": "OzQ7IzsxMjA3NzQ4MDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTE7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1207748001.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "redPrice",
          "price": 8.99,
          "minPrice": 8.99,
          "maxPrice": 8.99,
          "formattedPrice": "$ 8.99"
        },
        {
          "priceType": "whitePrice",
          "price": 19.99,
          "minPrice": 19.99,
          "maxPrice": 19.99,
          "formattedPrice": "$ 19.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1207748001",
          "url": "https://www2.hm.com/en_us/productpage.1207748001.html",
          "colorName": "Dark khaki green",
          "colorCode": "5A583B",
          "trackingId": "OzQ7IzsxMjA3NzQ4MDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTE7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/ca/ad/caadc5c9588620359600536f451306f2e79933fc.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "-55%",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/63/87/63874a5b9ace255381e36f37390966716087e36e.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Dark khaki green",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "5A583B",
      "colourShades": "Dark green|Khaki green",
      "productImage": "https://image.hm.com/assets/hm/ca/ad/caadc5c9588620359600536f451306f2e79933fc.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "green_008000",
      "mainCatCode": "kids_olderboys_clothing_trousersjeans_joggerssweatpants"
    },
    {
      "id": "1267860004",
      "productName": "Wide-Leg Joggers",
      "trackingId": "OzQ7IzsxMjY3ODYwMDA0OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTI7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1267860004.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 14.99,
          "minPrice": 14.99,
          "maxPrice": 14.99,
          "formattedPrice": "$ 14.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1267860004",
          "url": "https://www2.hm.com/en_us/productpage.1267860004.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzsxMjY3ODYwMDA0OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTI7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/5e/0b/5e0b86e1a18baf49a95a4cb1250400e8f17c71ca.jpg"
        },
        {
          "articleId": "1267860001",
          "url": "https://www2.hm.com/en_us/productpage.1267860001.html",
          "colorName": "Light gray melange",
          "colorCode": "BEBEBE",
          "trackingId": "OzQ7IzsxMjY3ODYwMDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTI7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/21/60/21606d9ba27b88755651fc0005520de2fc935079.jpg"
        },
        {
          "articleId": "1267860003",
          "url": "https://www2.hm.com/en_us/productpage.1267860003.html",
          "colorName": "Gray",
          "colorCode": "7C8C87",
          "trackingId": "OzQ7IzsxMjY3ODYwMDAzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTI7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/bf/d0/bfd07a42200475a1a3369bff053e22b3b6ce0973.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/c1/a2/c1a2a8eef327f36de601d247e6e50032656fcebf.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Black",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "272628",
      "colourShades": "Charcoal",
      "productImage": "https://image.hm.com/assets/hm/5e/0b/5e0b86e1a18baf49a95a4cb1250400e8f17c71ca.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "black_000000",
      "mainCatCode": "kids_oldergirls_clothing_trousersjeans_joggerssweatpants"
    },
    {
      "id": "1236577006",
      "productName": "Cotton Sweatpant Joggers",
      "trackingId": "OzQ7IzsxMjM2NTc3MDA2OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTM7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1236577006.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 14.99,
          "minPrice": 14.99,
          "maxPrice": 14.99,
          "formattedPrice": "$ 14.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1236577006",
          "url": "https://www2.hm.com/en_us/productpage.1236577006.html",
          "colorName": "Dark gray",
          "colorCode": "505050",
          "trackingId": "OzQ7IzsxMjM2NTc3MDA2OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTM7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/73/5f/735f968dd6271471fa9effaecc8abc7c2c1ed394.jpg"
        },
        {
          "articleId": "1236577001",
          "url": "https://www2.hm.com/en_us/productpage.1236577001.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzsxMjM2NTc3MDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTM7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/0a/7d/0a7d7efcf394d87492016129ec2646ea6b3b51b9.jpg"
        },
        {
          "articleId": "1236577003",
          "url": "https://www2.hm.com/en_us/productpage.1236577003.html",
          "colorName": "Navy blue",
          "colorCode": "2D3244",
          "trackingId": "OzQ7IzsxMjM2NTc3MDAzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTM7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/76/54/765451845fe159d63b29625e506fc58de086a9d4.jpg"
        },
        {
          "articleId": "1236577011",
          "url": "https://www2.hm.com/en_us/productpage.1236577011.html",
          "colorName": "Light beige",
          "colorCode": "C0BBAD",
          "trackingId": "OzQ7IzsxMjM2NTc3MDExOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTM7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/5c/e1/5ce18e7a43deea17bed70ae37581cebc534b09b0.jpg"
        },
        {
          "articleId": "1236577015",
          "url": "https://www2.hm.com/en_us/productpage.1236577015.html",
          "colorName": "Light blue",
          "colorCode": "9EACBD",
          "trackingId": "OzQ7IzsxMjM2NTc3MDE1OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTM7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/4f/30/4f30c292abb62ea867b3614b22404ecd2a9627d1.jpg"
        },
        {
          "articleId": "1236577004",
          "url": "https://www2.hm.com/en_us/productpage.1236577004.html",
          "colorName": "White",
          "colorCode": "EEEDE1",
          "trackingId": "OzQ7IzsxMjM2NTc3MDA0OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTM7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/6e/c7/6ec7d22a56d1fe6d98fb2fc466a84c36868991e7.jpg"
        },
        {
          "articleId": "1236577002",
          "url": "https://www2.hm.com/en_us/productpage.1236577002.html",
          "colorName": "Light gray melange",
          "colorCode": "AAAAAA",
          "trackingId": "OzQ7IzsxMjM2NTc3MDAyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTM7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/55/e2/55e23bfa1a0764a11bb6ee98ba2059a796a095c0.jpg"
        },
        {
          "articleId": "1236577007",
          "url": "https://www2.hm.com/en_us/productpage.1236577007.html",
          "colorName": "Green",
          "colorCode": "808E7E",
          "trackingId": "OzQ7IzsxMjM2NTc3MDA3OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTM7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/61/a9/61a98a6ff6e98163c6178fb7fd20d4734c1b5ecf.jpg"
        },
        {
          "articleId": "1236577010",
          "url": "https://www2.hm.com/en_us/productpage.1236577010.html",
          "colorName": "Dark turquoise",
          "colorCode": "1D3E47",
          "trackingId": "OzQ7IzsxMjM2NTc3MDEwOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTM7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/8e/a1/8ea120038171420160769979c3a2d25a09bcba87.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/3d/ea/3deaf7123687e56f44afc4721ad6566578bad32f.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Dark gray",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "505050",
      "colourShades": "Charcoal|Dark gray",
      "productImage": "https://image.hm.com/assets/hm/73/5f/735f968dd6271471fa9effaecc8abc7c2c1ed394.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "gray_808080",
      "mainCatCode": "kids_olderboys_clothing_trousersjeans_joggerssweatpants"
    },
    {
      "id": "0751471102",
      "productName": "Slacks",
      "trackingId": "OzQ7IzswNzUxNDcxMTAyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTQ7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.0751471102.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 19.99,
          "minPrice": 19.99,
          "maxPrice": 19.99,
          "formattedPrice": "$ 19.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "0751471102",
          "url": "https://www2.hm.com/en_us/productpage.0751471102.html",
          "colorName": "Navy",
          "colorCode": "3C404C",
          "trackingId": "OzQ7IzswNzUxNDcxMTAyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTQ7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/bc/32/bc32043d4f83c49ee5def8d70e2b596e06ccc338.jpg"
        },
        {
          "articleId": "0751471001",
          "url": "https://www2.hm.com/en_us/productpage.0751471001.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzswNzUxNDcxMDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTQ7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/31/eb/31eb6532e61a8ae8d66b3a94f52ad73d612814cf.jpg"
        },
        {
          "articleId": "0751471127",
          "url": "https://www2.hm.com/en_us/productpage.0751471127.html",
          "colorName": "Gray/beige plaid",
          "colorCode": "949597",
          "trackingId": "OzQ7IzswNzUxNDcxMTI3OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTQ7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/7a/18/7a18dc5d8acfde61cac18b32be3c7b26ef1070c9.jpg"
        },
        {
          "articleId": "0751471093",
          "url": "https://www2.hm.com/en_us/productpage.0751471093.html",
          "colorName": "Beige",
          "colorCode": "B1A895",
          "trackingId": "OzQ7IzswNzUxNDcxMDkzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTQ7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/9e/3d/9e3d43992e6100204918f115dccb4c48bb35a4ee.jpg"
        },
        {
          "articleId": "0751471138",
          "url": "https://www2.hm.com/en_us/productpage.0751471138.html",
          "colorName": "Brown",
          "colorCode": "534737",
          "trackingId": "OzQ7IzswNzUxNDcxMTM4OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTQ7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/9f/a0/9fa0b6d8501c802b774a05a304d765e0f6af2a49.jpg"
        },
        {
          "articleId": "0751471137",
          "url": "https://www2.hm.com/en_us/productpage.0751471137.html",
          "colorName": "Light taupe",
          "colorCode": "9F9C96",
          "trackingId": "OzQ7IzswNzUxNDcxMTM3OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTQ7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/54/2c/542ca6efba1581fd593ca7cd6ef93853bdfc2de7.jpg"
        },
        {
          "articleId": "0751471133",
          "url": "https://www2.hm.com/en_us/productpage.0751471133.html",
          "colorName": "Beige",
          "colorCode": "B1A895",
          "trackingId": "OzQ7IzswNzUxNDcxMTMzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTQ7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/de/f5/def5f74cf1847e89a3ca4b90fec2c627496551f4.jpg"
        },
        {
          "articleId": "0751471125",
          "url": "https://www2.hm.com/en_us/productpage.0751471125.html",
          "colorName": "Gray melange",
          "colorCode": "303033",
          "trackingId": "OzQ7IzswNzUxNDcxMTI1OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTQ7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/41/67/4167ba4dfb9b64311b1b82b76b8e6e23788f7929.jpg"
        },
        {
          "articleId": "0751471130",
          "url": "https://www2.hm.com/en_us/productpage.0751471130.html",
          "colorName": "Dark khaki green",
          "colorCode": "514E43",
          "trackingId": "OzQ7IzswNzUxNDcxMTMwOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTQ7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/41/45/41452716610485ca5ced1c0a50558b31a03f18dc.jpg"
        },
        {
          "articleId": "0751471131",
          "url": "https://www2.hm.com/en_us/productpage.0751471131.html",
          "colorName": "Dark gray/plaid",
          "colorCode": "303033",
          "trackingId": "OzQ7IzswNzUxNDcxMTMxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTQ7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/fa/85/fa85293b94be52a2df5a2ce2ebecf1b35f14edbf.jpg"
        },
        {
          "articleId": "0751471142",
          "url": "https://www2.hm.com/en_us/productpage.0751471142.html",
          "colorName": "Dark khaki green",
          "colorCode": "5D5950",
          "trackingId": "OzQ7IzswNzUxNDcxMTQyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTQ7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/b8/02/b8025337b3f71e3962f9a1ce30859eb7f8497091.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/63/29/63292c2c614b26b150647a0ceaccd0525df153b0.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/37/1d/371d7e22e4fd4e66519542ba7db6785e72ba5f9e.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/02/d6/02d6ebc986156fbb77f434fec55aa7d0bdd16705.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/7c/13/7c13eb4082300c7ccdf69b6e66fb433882c39008.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Navy",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "3C404C",
      "colourShades": "Bright blue|Cobalt blue|Dark blue|Indigo|Navy blue|Royal blue",
      "productImage": "https://image.hm.com/assets/hm/bc/32/bc32043d4f83c49ee5def8d70e2b596e06ccc338.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "blue_0000ff",
      "mainCatCode": "ladies_trousers_chinosslacks"
    },
    {
      "id": "1236577003",
      "productName": "Cotton Sweatpant Joggers",
      "trackingId": "OzQ7IzsxMjM2NTc3MDAzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTU7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1236577003.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 14.99,
          "minPrice": 14.99,
          "maxPrice": 14.99,
          "formattedPrice": "$ 14.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1236577003",
          "url": "https://www2.hm.com/en_us/productpage.1236577003.html",
          "colorName": "Navy blue",
          "colorCode": "2D3244",
          "trackingId": "OzQ7IzsxMjM2NTc3MDAzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTU7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/76/54/765451845fe159d63b29625e506fc58de086a9d4.jpg"
        },
        {
          "articleId": "1236577001",
          "url": "https://www2.hm.com/en_us/productpage.1236577001.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzsxMjM2NTc3MDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTU7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/0a/7d/0a7d7efcf394d87492016129ec2646ea6b3b51b9.jpg"
        },
        {
          "articleId": "1236577006",
          "url": "https://www2.hm.com/en_us/productpage.1236577006.html",
          "colorName": "Dark gray",
          "colorCode": "505050",
          "trackingId": "OzQ7IzsxMjM2NTc3MDA2OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTU7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/73/5f/735f968dd6271471fa9effaecc8abc7c2c1ed394.jpg"
        },
        {
          "articleId": "1236577011",
          "url": "https://www2.hm.com/en_us/productpage.1236577011.html",
          "colorName": "Light beige",
          "colorCode": "C0BBAD",
          "trackingId": "OzQ7IzsxMjM2NTc3MDExOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTU7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/5c/e1/5ce18e7a43deea17bed70ae37581cebc534b09b0.jpg"
        },
        {
          "articleId": "1236577015",
          "url": "https://www2.hm.com/en_us/productpage.1236577015.html",
          "colorName": "Light blue",
          "colorCode": "9EACBD",
          "trackingId": "OzQ7IzsxMjM2NTc3MDE1OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTU7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/4f/30/4f30c292abb62ea867b3614b22404ecd2a9627d1.jpg"
        },
        {
          "articleId": "1236577004",
          "url": "https://www2.hm.com/en_us/productpage.1236577004.html",
          "colorName": "White",
          "colorCode": "EEEDE1",
          "trackingId": "OzQ7IzsxMjM2NTc3MDA0OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTU7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/6e/c7/6ec7d22a56d1fe6d98fb2fc466a84c36868991e7.jpg"
        },
        {
          "articleId": "1236577002",
          "url": "https://www2.hm.com/en_us/productpage.1236577002.html",
          "colorName": "Light gray melange",
          "colorCode": "AAAAAA",
          "trackingId": "OzQ7IzsxMjM2NTc3MDAyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTU7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/55/e2/55e23bfa1a0764a11bb6ee98ba2059a796a095c0.jpg"
        },
        {
          "articleId": "1236577007",
          "url": "https://www2.hm.com/en_us/productpage.1236577007.html",
          "colorName": "Green",
          "colorCode": "808E7E",
          "trackingId": "OzQ7IzsxMjM2NTc3MDA3OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTU7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/61/a9/61a98a6ff6e98163c6178fb7fd20d4734c1b5ecf.jpg"
        },
        {
          "articleId": "1236577010",
          "url": "https://www2.hm.com/en_us/productpage.1236577010.html",
          "colorName": "Dark turquoise",
          "colorCode": "1D3E47",
          "trackingId": "OzQ7IzsxMjM2NTc3MDEwOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTU7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/8e/a1/8ea120038171420160769979c3a2d25a09bcba87.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/db/71/db71a7a60d3abba1896832e4a421a3ee64810236.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/68/95/6895ff13437c7e6ce4425ffffb87e6da8b0173be.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/bf/3f/bf3f078db4802962888072194e6bfd2527e88f53.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Navy blue",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "2D3244",
      "colourShades": "Bright blue|Cobalt blue|Dark blue|Indigo|Navy blue|Royal blue",
      "productImage": "https://image.hm.com/assets/hm/76/54/765451845fe159d63b29625e506fc58de086a9d4.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "blue_0000ff",
      "mainCatCode": "kids_olderboys_clothing_trousersjeans_joggerssweatpants"
    },
    {
      "id": "1172763019",
      "productName": "Dress Pants",
      "trackingId": "OzQ7IzsxMTcyNzYzMDE5OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTY7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1172763019.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 24.99,
          "minPrice": 24.99,
          "maxPrice": 24.99,
          "formattedPrice": "$ 24.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1172763019",
          "url": "https://www2.hm.com/en_us/productpage.1172763019.html",
          "colorName": "Dark brown",
          "colorCode": "534737",
          "trackingId": "OzQ7IzsxMTcyNzYzMDE5OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTY7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/e4/4b/e44bbcac38e02f11ae708adc7d98912fa395964b.jpg"
        },
        {
          "articleId": "1172763006",
          "url": "https://www2.hm.com/en_us/productpage.1172763006.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzsxMTcyNzYzMDA2OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTY7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/8b/d9/8bd91f9c0b8d7a6b133a632ffc403d09fa405b47.jpg"
        },
        {
          "articleId": "1172763015",
          "url": "https://www2.hm.com/en_us/productpage.1172763015.html",
          "colorName": "Light gray melange",
          "colorCode": "94989F",
          "trackingId": "OzQ7IzsxMTcyNzYzMDE1OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTY7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/72/59/725972db77fb2d28b5fe2fb57a468d7a16e3a7f4.jpg"
        },
        {
          "articleId": "1172763014",
          "url": "https://www2.hm.com/en_us/productpage.1172763014.html",
          "colorName": "Taupe",
          "colorCode": "7C7772",
          "trackingId": "OzQ7IzsxMTcyNzYzMDE0OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTY7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/9c/73/9c739f5a119fe6f90a5dd476311f823556db0ea3.jpg"
        },
        {
          "articleId": "1172763023",
          "url": "https://www2.hm.com/en_us/productpage.1172763023.html",
          "colorName": "Light beige",
          "colorCode": "D4D0C8",
          "trackingId": "OzQ7IzsxMTcyNzYzMDIzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTY7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/16/ad/16ad7badd017398cdacfbc9c04846fd93cd96519.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/9e/5f/9e5f5ca9a340d4345eccc61d50f3fcd56709d765.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/54/ab/54ab34bb79148ed968142c2ba4e5fb19fb638fc9.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/03/3f/033f77ea9ef1d1c33d0a9649ce6f752df8b555fc.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/28/35/2835cbc6bb8fd93fda6eed489e2bebc354e058d7.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Dark brown",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "534737",
      "colourShades": "",
      "productImage": "https://image.hm.com/assets/hm/e4/4b/e44bbcac38e02f11ae708adc7d98912fa395964b.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "brown_a52a2a",
      "mainCatCode": "ladies_trousers_dressed"
    },
    {
      "id": "1267860001",
      "productName": "Wide-Leg Joggers",
      "trackingId": "OzQ7IzsxMjY3ODYwMDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTc7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1267860001.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 14.99,
          "minPrice": 14.99,
          "maxPrice": 14.99,
          "formattedPrice": "$ 14.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1267860001",
          "url": "https://www2.hm.com/en_us/productpage.1267860001.html",
          "colorName": "Light gray melange",
          "colorCode": "BEBEBE",
          "trackingId": "OzQ7IzsxMjY3ODYwMDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTc7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/21/60/21606d9ba27b88755651fc0005520de2fc935079.jpg"
        },
        {
          "articleId": "1267860004",
          "url": "https://www2.hm.com/en_us/productpage.1267860004.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzsxMjY3ODYwMDA0OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTc7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/5e/0b/5e0b86e1a18baf49a95a4cb1250400e8f17c71ca.jpg"
        },
        {
          "articleId": "1267860003",
          "url": "https://www2.hm.com/en_us/productpage.1267860003.html",
          "colorName": "Gray",
          "colorCode": "7C8C87",
          "trackingId": "OzQ7IzsxMjY3ODYwMDAzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTc7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/bf/d0/bfd07a42200475a1a3369bff053e22b3b6ce0973.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/40/fc/40fcdb4994a7c4f366e08f31190b190a46f6cf6d.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Light gray melange",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "BEBEBE",
      "colourShades": "",
      "productImage": "https://image.hm.com/assets/hm/21/60/21606d9ba27b88755651fc0005520de2fc935079.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "gray_808080",
      "mainCatCode": "kids_oldergirls_clothing_trousersjeans_joggerssweatpants"
    },
    {
      "id": "1224005018",
      "productName": "Flared Jersey Pants",
      "trackingId": "OzQ7IzsxMjI0MDA1MDE4OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTg7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1224005018.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 14.99,
          "minPrice": 14.99,
          "maxPrice": 14.99,
          "formattedPrice": "$ 14.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1224005018",
          "url": "https://www2.hm.com/en_us/productpage.1224005018.html",
          "colorName": "Dark denim blue",
          "colorCode": "8898AC",
          "trackingId": "OzQ7IzsxMjI0MDA1MDE4OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTg7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/51/5a/515adbcd5deb4fc61139a2101ff2290770519c4e.jpg"
        },
        {
          "articleId": "1224005020",
          "url": "https://www2.hm.com/en_us/productpage.1224005020.html",
          "colorName": "Gray",
          "colorCode": "949597",
          "trackingId": "OzQ7IzsxMjI0MDA1MDIwOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTg7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/a5/d3/a5d34625db2c45f2822ff0851f1e7b3df5903502.jpg"
        },
        {
          "articleId": "1224005009",
          "url": "https://www2.hm.com/en_us/productpage.1224005009.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzsxMjI0MDA1MDA5OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTg7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/68/ac/68acb13e2190f8e0568dafa37768fb5df46897a2.jpg"
        },
        {
          "articleId": "1224005010",
          "url": "https://www2.hm.com/en_us/productpage.1224005010.html",
          "colorName": "Denim blue",
          "colorCode": "303144",
          "trackingId": "OzQ7IzsxMjI0MDA1MDEwOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTg7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/34/ac/34ac1911f6135aff115da392e2882883cfb1a1db.jpg"
        },
        {
          "articleId": "1224005013",
          "url": "https://www2.hm.com/en_us/productpage.1224005013.html",
          "colorName": "Dark denim blue",
          "colorCode": "5B5E62",
          "trackingId": "OzQ7IzsxMjI0MDA1MDEzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTg7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/2a/45/2a45ed1bb5df32f4a4a208721515582a51c910ea.jpg"
        },
        {
          "articleId": "1224005017",
          "url": "https://www2.hm.com/en_us/productpage.1224005017.html",
          "colorName": "Dark gray",
          "colorCode": "3F4042",
          "trackingId": "OzQ7IzsxMjI0MDA1MDE3OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTg7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/fe/f6/fef6f734a37a53104bcfc94cd776a7186e589470.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/95/df/95dfd7195ce06fc377d3ba13f7c73ee6d7660b80.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Dark denim blue",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "8898AC",
      "colourShades": "Baby blue|Light blue|Pastel blue",
      "productImage": "https://image.hm.com/assets/hm/51/5a/515adbcd5deb4fc61139a2101ff2290770519c4e.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "blue_0000ff",
      "mainCatCode": "kids_oldergirls_clothing_trousersjeans_trousers"
    },
    {
      "id": "1214993003",
      "productName": "Short Textured-knit Cardigan",
      "trackingId": "OzQ7IzsxMjE0OTkzMDAzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTk7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1214993003.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "redPrice",
          "price": 16.99,
          "minPrice": 16.99,
          "maxPrice": 16.99,
          "formattedPrice": "$ 16.99"
        },
        {
          "priceType": "whitePrice",
          "price": 34.99,
          "minPrice": 34.99,
          "maxPrice": 34.99,
          "formattedPrice": "$ 34.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1214993003",
          "url": "https://www2.hm.com/en_us/productpage.1214993003.html",
          "colorName": "Cream",
          "colorCode": "DFD8C9",
          "trackingId": "OzQ7IzsxMjE0OTkzMDAzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTk7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/86/ae/86ae45b6f033fc5ce8e1be371c3eb79f90245fa8.jpg"
        },
        {
          "articleId": "1214993001",
          "url": "https://www2.hm.com/en_us/productpage.1214993001.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzsxMjE0OTkzMDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MTk7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/5a/f6/5af65134dcc794ddb2783b5b92021f6390b3a354.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "-51%",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/2a/48/2a48940e275a9a96b963f5c1ff93420a9c76be85.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/d6/d4/d6d41b07fc3c979512ea7c26bf7492d4f332e9e5.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/53/3f/533f89b554dca5360fcb5cbe7889e7815c9fe2fe.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/1c/0f/1c0f337176d9e51f0377900e59c9d0f08020276a.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Cream",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "DFD8C9",
      "colourShades": "Ecru|Ivory|Taupe|Wheat",
      "productImage": "https://image.hm.com/assets/hm/86/ae/86ae45b6f033fc5ce8e1be371c3eb79f90245fa8.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "beige_f5f5dc|white_ffffff",
      "mainCatCode": "ladies_cardigansjumpers_cardigans"
    },
    {
      "id": "1233794002",
      "productName": "Parachute Pants",
      "trackingId": "OzQ7IzsxMjMzNzk0MDAyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjA7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1233794002.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "redPrice",
          "price": 12.99,
          "minPrice": 12.99,
          "maxPrice": 12.99,
          "formattedPrice": "$ 12.99"
        },
        {
          "priceType": "whitePrice",
          "price": 29.99,
          "minPrice": 29.99,
          "maxPrice": 29.99,
          "formattedPrice": "$ 29.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1233794002",
          "url": "https://www2.hm.com/en_us/productpage.1233794002.html",
          "colorName": "Navy blue",
          "colorCode": "3B3D4B",
          "trackingId": "OzQ7IzsxMjMzNzk0MDAyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjA7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/ff/4a/ff4a3cf7551de03a0511f092849f8f49ee6dce7c.jpg"
        },
        {
          "articleId": "1233794003",
          "url": "https://www2.hm.com/en_us/productpage.1233794003.html",
          "colorName": "Khaki green",
          "colorCode": "686E59",
          "trackingId": "OzQ7IzsxMjMzNzk0MDAzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjA7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/34/4a/344a1ef4532faf65a00ce59c92f0fa34d30ac19b.jpg"
        },
        {
          "articleId": "1233794001",
          "url": "https://www2.hm.com/en_us/productpage.1233794001.html",
          "colorName": "Light beige",
          "colorCode": "D4D0C8",
          "trackingId": "OzQ7IzsxMjMzNzk0MDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjA7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/d8/ff/d8ff4a505c09863dea040b77a16439c44af4d210.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "-57%",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/da/79/da79b0f2cbab41b674f8796267bb46e46d96f193.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/19/95/1995ec32fb0db79487a4fe67d2f7f10f4e0f8c4c.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Navy blue",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "3B3D4B",
      "colourShades": "Dark blue|Navy blue",
      "productImage": "https://image.hm.com/assets/hm/ff/4a/ff4a3cf7551de03a0511f092849f8f49ee6dce7c.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "blue_0000ff",
      "mainCatCode": "kids_olderboys_clothing_trousersjeans_trousers_cargo"
    },
    {
      "id": "1267860003",
      "productName": "Wide-Leg Joggers",
      "trackingId": "OzQ7IzsxMjY3ODYwMDAzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjE7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1267860003.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 14.99,
          "minPrice": 14.99,
          "maxPrice": 14.99,
          "formattedPrice": "$ 14.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1267860003",
          "url": "https://www2.hm.com/en_us/productpage.1267860003.html",
          "colorName": "Gray",
          "colorCode": "7C8C87",
          "trackingId": "OzQ7IzsxMjY3ODYwMDAzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjE7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/bf/d0/bfd07a42200475a1a3369bff053e22b3b6ce0973.jpg"
        },
        {
          "articleId": "1267860004",
          "url": "https://www2.hm.com/en_us/productpage.1267860004.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzsxMjY3ODYwMDA0OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjE7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/5e/0b/5e0b86e1a18baf49a95a4cb1250400e8f17c71ca.jpg"
        },
        {
          "articleId": "1267860001",
          "url": "https://www2.hm.com/en_us/productpage.1267860001.html",
          "colorName": "Light gray melange",
          "colorCode": "BEBEBE",
          "trackingId": "OzQ7IzsxMjY3ODYwMDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjE7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/21/60/21606d9ba27b88755651fc0005520de2fc935079.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/5e/11/5e115b874bf6ff25a6bacd2d12d30faac808b772.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Gray",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "7C8C87",
      "colourShades": "Dark gray|Stone",
      "productImage": "https://image.hm.com/assets/hm/bf/d0/bfd07a42200475a1a3369bff053e22b3b6ce0973.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "gray_808080",
      "mainCatCode": "kids_oldergirls_clothing_trousersjeans_joggerssweatpants"
    },
    {
      "id": "0751471001",
      "productName": "Slacks",
      "trackingId": "OzQ7IzswNzUxNDcxMDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjI7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.0751471001.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 19.99,
          "minPrice": 19.99,
          "maxPrice": 19.99,
          "formattedPrice": "$ 19.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "0751471001",
          "url": "https://www2.hm.com/en_us/productpage.0751471001.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzswNzUxNDcxMDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjI7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/31/eb/31eb6532e61a8ae8d66b3a94f52ad73d612814cf.jpg"
        },
        {
          "articleId": "0751471102",
          "url": "https://www2.hm.com/en_us/productpage.0751471102.html",
          "colorName": "Navy",
          "colorCode": "3C404C",
          "trackingId": "OzQ7IzswNzUxNDcxMTAyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjI7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/bc/32/bc32043d4f83c49ee5def8d70e2b596e06ccc338.jpg"
        },
        {
          "articleId": "0751471127",
          "url": "https://www2.hm.com/en_us/productpage.0751471127.html",
          "colorName": "Gray/beige plaid",
          "colorCode": "949597",
          "trackingId": "OzQ7IzswNzUxNDcxMTI3OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjI7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/7a/18/7a18dc5d8acfde61cac18b32be3c7b26ef1070c9.jpg"
        },
        {
          "articleId": "0751471093",
          "url": "https://www2.hm.com/en_us/productpage.0751471093.html",
          "colorName": "Beige",
          "colorCode": "B1A895",
          "trackingId": "OzQ7IzswNzUxNDcxMDkzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjI7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/9e/3d/9e3d43992e6100204918f115dccb4c48bb35a4ee.jpg"
        },
        {
          "articleId": "0751471138",
          "url": "https://www2.hm.com/en_us/productpage.0751471138.html",
          "colorName": "Brown",
          "colorCode": "534737",
          "trackingId": "OzQ7IzswNzUxNDcxMTM4OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjI7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/9f/a0/9fa0b6d8501c802b774a05a304d765e0f6af2a49.jpg"
        },
        {
          "articleId": "0751471137",
          "url": "https://www2.hm.com/en_us/productpage.0751471137.html",
          "colorName": "Light taupe",
          "colorCode": "9F9C96",
          "trackingId": "OzQ7IzswNzUxNDcxMTM3OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjI7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/54/2c/542ca6efba1581fd593ca7cd6ef93853bdfc2de7.jpg"
        },
        {
          "articleId": "0751471133",
          "url": "https://www2.hm.com/en_us/productpage.0751471133.html",
          "colorName": "Beige",
          "colorCode": "B1A895",
          "trackingId": "OzQ7IzswNzUxNDcxMTMzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjI7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/de/f5/def5f74cf1847e89a3ca4b90fec2c627496551f4.jpg"
        },
        {
          "articleId": "0751471125",
          "url": "https://www2.hm.com/en_us/productpage.0751471125.html",
          "colorName": "Gray melange",
          "colorCode": "303033",
          "trackingId": "OzQ7IzswNzUxNDcxMTI1OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjI7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/41/67/4167ba4dfb9b64311b1b82b76b8e6e23788f7929.jpg"
        },
        {
          "articleId": "0751471130",
          "url": "https://www2.hm.com/en_us/productpage.0751471130.html",
          "colorName": "Dark khaki green",
          "colorCode": "514E43",
          "trackingId": "OzQ7IzswNzUxNDcxMTMwOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjI7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/41/45/41452716610485ca5ced1c0a50558b31a03f18dc.jpg"
        },
        {
          "articleId": "0751471131",
          "url": "https://www2.hm.com/en_us/productpage.0751471131.html",
          "colorName": "Dark gray/plaid",
          "colorCode": "303033",
          "trackingId": "OzQ7IzswNzUxNDcxMTMxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjI7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/fa/85/fa85293b94be52a2df5a2ce2ebecf1b35f14edbf.jpg"
        },
        {
          "articleId": "0751471142",
          "url": "https://www2.hm.com/en_us/productpage.0751471142.html",
          "colorName": "Dark khaki green",
          "colorCode": "5D5950",
          "trackingId": "OzQ7IzswNzUxNDcxMTQyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjI7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/b8/02/b8025337b3f71e3962f9a1ce30859eb7f8497091.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/08/9d/089ddf722298663f24f7ce98798139b029b397a9.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/f5/1c/f51cd64ecd4d601361d1893cd45a0d4a611d8393.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/f1/04/f1046b0702c99344170655cba2b4b7793ae1ce6b.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/1a/f6/1af62e995cd633bf49d380dcb477b232199b3fab.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Black",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "272628",
      "colourShades": "Charcoal",
      "productImage": "https://image.hm.com/assets/hm/31/eb/31eb6532e61a8ae8d66b3a94f52ad73d612814cf.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "black_000000",
      "mainCatCode": "ladies_trousers_chinosslacks"
    },
    {
      "id": "1232327011",
      "productName": "Cargo Joggers",
      "trackingId": "OzQ7IzsxMjMyMzI3MDExOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjM7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1232327011.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 19.99,
          "minPrice": 19.99,
          "maxPrice": 19.99,
          "formattedPrice": "$ 19.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1232327011",
          "url": "https://www2.hm.com/en_us/productpage.1232327011.html",
          "colorName": "Dark gray",
          "colorCode": "666B75",
          "trackingId": "OzQ7IzsxMjMyMzI3MDExOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjM7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/5a/9d/5a9d19e5069255b125afc684874def9ab931b1f4.jpg"
        },
        {
          "articleId": "1232327012",
          "url": "https://www2.hm.com/en_us/productpage.1232327012.html",
          "colorName": "Light beige",
          "colorCode": "C1AC93",
          "trackingId": "OzQ7IzsxMjMyMzI3MDEyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjM7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/b3/17/b317f7bf02182fa6032593a600c5d817416db7aa.jpg"
        },
        {
          "articleId": "1232327009",
          "url": "https://www2.hm.com/en_us/productpage.1232327009.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzsxMjMyMzI3MDA5OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjM7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/03/75/0375ea1b2d3c3e102b5807bda4ca0ae7ab8e8fa0.jpg"
        },
        {
          "articleId": "1232327010",
          "url": "https://www2.hm.com/en_us/productpage.1232327010.html",
          "colorName": "Dark khaki green",
          "colorCode": "45463B",
          "trackingId": "OzQ7IzsxMjMyMzI3MDEwOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjM7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/8c/ea/8cea565db2dc743e2c222da7d30379a0a0e79ba5.jpg"
        },
        {
          "articleId": "1232327013",
          "url": "https://www2.hm.com/en_us/productpage.1232327013.html",
          "colorName": "Dark gray",
          "colorCode": "272628",
          "trackingId": "OzQ7IzsxMjMyMzI3MDEzOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjM7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/bd/0b/bd0b71fe2b3179e56106c486aeed480f3e117f35.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/45/b0/45b0296aef97725e19b36c6c6e405fd9a54ea859.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/b3/35/b335aa79dc27cd21c4d1e1cebb194620e179d744.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Dark gray",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "666B75",
      "colourShades": "",
      "productImage": "https://image.hm.com/assets/hm/5a/9d/5a9d19e5069255b125afc684874def9ab931b1f4.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "gray_808080",
      "mainCatCode": "kids_olderboys_clothing_trousersjeans_trousers_cargo"
    },
    {
      "id": "1244602005",
      "productName": "Creased Pants",
      "trackingId": "OzQ7IzsxMjQ0NjAyMDA1OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjQ7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1244602005.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "redPrice",
          "price": 17.99,
          "minPrice": 17.99,
          "maxPrice": 17.99,
          "formattedPrice": "$ 17.99"
        },
        {
          "priceType": "whitePrice",
          "price": 39.99,
          "minPrice": 39.99,
          "maxPrice": 39.99,
          "formattedPrice": "$ 39.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1244602005",
          "url": "https://www2.hm.com/en_us/productpage.1244602005.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzsxMjQ0NjAyMDA1OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjQ7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/68/0d/680d7f273e7908326ec64930630e66b12db20aef.jpg"
        },
        {
          "articleId": "1244602007",
          "url": "https://www2.hm.com/en_us/productpage.1244602007.html",
          "colorName": "Brown",
          "colorCode": "534737",
          "trackingId": "OzQ7IzsxMjQ0NjAyMDA3OyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjQ7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/13/0c/130caf8d94bc8a4bc152fac14efb573e3c89d044.jpg"
        },
        {
          "articleId": "1244602001",
          "url": "https://www2.hm.com/en_us/productpage.1244602001.html",
          "colorName": "Dark gray melange",
          "colorCode": "323232",
          "trackingId": "OzQ7IzsxMjQ0NjAyMDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjQ7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/be/83/be837889067acc65ada8df954eda7df5cf1048c3.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "-55%",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/67/90/67901aba7045429625d934539e4e79f321c0d32c.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/90/20/90209616ecd95388c28fc051868fc611df771077.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/06/1a/061a49348f9916b6439713905a77db09da0ceba9.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/68/67/68671fd556fafb8bc5206b42a5583644ad6415da.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Black",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "272628",
      "colourShades": "Charcoal",
      "productImage": "https://image.hm.com/assets/hm/68/0d/680d7f273e7908326ec64930630e66b12db20aef.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "black_000000",
      "mainCatCode": "ladies_trousers_highwaisted"
    },
    {
      "id": "1241649001",
      "productName": "Suit Pants",
      "trackingId": "OzQ7IzsxMjQxNjQ5MDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjU7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1241649001.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 24.99,
          "minPrice": 24.99,
          "maxPrice": 24.99,
          "formattedPrice": "$ 24.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1241649001",
          "url": "https://www2.hm.com/en_us/productpage.1241649001.html",
          "colorName": "Black",
          "colorCode": "272628",
          "trackingId": "OzQ7IzsxMjQxNjQ5MDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjU7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/8d/b4/8db4ff96089b474527ed836d1e5a647935d3b98a.jpg"
        },
        {
          "articleId": "1241649002",
          "url": "https://www2.hm.com/en_us/productpage.1241649002.html",
          "colorName": "Dark blue",
          "colorCode": "393B47",
          "trackingId": "OzQ7IzsxMjQxNjQ5MDAyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjU7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/cd/24/cd24771f41f26f238cf9682e7253ce7c366708f0.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/07/82/078269697bc37435ca26cedea9ad694bb4c69371.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/d0/ec/d0ecf50d27e2c50726e95c466ede8bf2e468d44f.jpg"
        },
        {
          "url": "https://image.hm.com/assets/hm/fb/6b/fb6b651d6da94e09272b381e2f5af02a33b422b0.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Black",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "272628",
      "colourShades": "Charcoal",
      "productImage": "https://image.hm.com/assets/hm/8d/b4/8db4ff96089b474527ed836d1e5a647935d3b98a.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "black_000000",
      "mainCatCode": "kids_olderboys_clothing_trousersjeans_trousers_suittrousers"
    },
    {
      "id": "1266209002",
      "productName": "2-pack Sweatpant Joggers",
      "trackingId": "OzQ7IzsxMjY2MjA5MDAyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjY7NTA7IzsjOw_e4",
      "external": false,
      "brandName": "H&M",
      "url": "https://www2.hm.com/en_us/productpage.1266209002.html",
      "showPriceMarker": false,
      "prices": [
        {
          "priceType": "whitePrice",
          "price": 29.99,
          "minPrice": 29.99,
          "maxPrice": 29.99,
          "formattedPrice": "$ 29.99"
        }
      ],
      "availability": {
        "stockState": "Available",
        "comingSoon": false
      },
      "iswatches": [
        {
          "articleId": "1266209002",
          "url": "https://www2.hm.com/en_us/productpage.1266209002.html",
          "colorName": "Black/light gray",
          "colorCode": "BEBEBE",
          "trackingId": "OzQ7IzsxMjY2MjA5MDAyOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjY7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/51/b7/51b736ec9eff4cf26689a23a94c2315aef7da858.jpg"
        },
        {
          "articleId": "1266209001",
          "url": "https://www2.hm.com/en_us/productpage.1266209001.html",
          "colorName": "Gray/beige",
          "colorCode": "A9A39B",
          "trackingId": "OzQ7IzsxMjY2MjA5MDAxOyM7IzsvZmFzaGlvbi9ERVNLVE9QL1NFQVJDSF9QQUdFL1NFQVJDSF9SRVNVTFQ7IzsjO09CSkVDVElWRSQ7MjY7NTA7IzsjOw_e4",
          "productImage": "https://image.hm.com/assets/hm/a9/6b/a96bba29332cdcf8429975ba894855d798eced70.jpg"
        }
      ],
      "productMarkers": [],
      "percentageDiscount": "",
      "images": [
        {
          "url": "https://image.hm.com/assets/hm/6f/87/6f8782109d2c41f43a6fa2ad95170c929dac7593.jpg"
        }
      ],
      "hasVideo": false,
      "colorName": "Black/light gray",
      "isPreShopping": false,
      "isOnline": true,
      "colors": "BEBEBE",
      "colourShades": "",
      "productImage": "https://image.hm.com/assets/hm/51/b7/51b736ec9eff4cf26689a23a94c2315aef7da858.jpg",
      "newArrival": false,
      "isLiquidPixelUrl": false,
      "colorWithNames": "black_000000|gray_808080"
```