# Purpose
This page provides information regarding the API's our app uses and the required info each api needs to function. 
# API Endpoints

## **Google Maps API**

### Geocoding

**Full Path**
```https://maps.googleapis.com/maps/api/geocode/json?address=[add]&key=[keyinput]```

**Request Method**
GET

**Purpose**
To fill in the correct address according to a location string a user provides. It also is used to get the lat and long of the address. 

**Request Format**

- Headers: None
- Footers: None

**Response Format**

- Body
  - The API returns a JSON object containing the latitude and longitude and also all the potential locations according to the address you sent it

Example Output
```
{
  "results": [
    {
      "address_components": [
        {
          "long_name": "Kingston",
          "short_name": "Kingston",
          "types": [
            "locality",
            "political"
          ]
        },
        {
          "long_name": "Frontenac County",
          "short_name": "Frontenac County",
          "types": [
            "administrative_area_level_2",
            "political"
          ]
        },
        {
          "long_name": "Ontario",
          "short_name": "ON",
          "types": [
            "administrative_area_level_1",
            "political"
          ]
        },
        {
          "long_name": "Canada",
          "short_name": "CA",
          "types": [
            "country",
            "political"
          ]
        }
      ],
      "formatted_address": "Kingston, ON, Canada",
      "geometry": {
        "bounds": {
          "northeast": {
            "lat": 44.4802019,
            "lng": -76.23352299999999
          },
          "southwest": {
            "lat": 44.199518,
            "lng": -76.71286599999999
          }
        },
        "location": {
          "lat": 44.2334401,
          "lng": -76.49302949999999
        },
        "location_type": "APPROXIMATE",
        "viewport": {
          "northeast": {
            "lat": 44.4802019,
            "lng": -76.23352299999999
          },
          "southwest": {
            "lat": 44.199518,
            "lng": -76.71286599999999
          }
        }
      },
      "place_id": "ChIJqY5AdAar0kwR6tnWFXdJpXY",
      "types": [
        "locality",
        "political"
      ]
    },
    {
      "address_components": [
        {
          "long_name": "Kingston",
          "short_name": "Kingston",
          "types": [
            "locality",
            "political"
          ]
        },
        {
          "long_name": "St. Andrew Parish",
          "short_name": "St. Andrew Parish",
          "types": [
            "administrative_area_level_1",
            "political"
          ]
        },
        {
          "long_name": "Jamaica",
          "short_name": "JM",
          "types": [
            "country",
            "political"
          ]
        }
      ],
      "formatted_address": "Kingston, Jamaica",
      "geometry": {
        "bounds": {
          "northeast": {
            "lat": 18.0724068,
            "lng": -76.7293739
          },
          "southwest": {
            "lat": 17.9634658,
            "lng": -76.8719387
          }
        },
        "location": {
          "lat": 18.0178743,
          "lng": -76.8099041
        },
        "location_type": "APPROXIMATE",
        "viewport": {
          "northeast": {
            "lat": 18.0724068,
            "lng": -76.7293739
          },
          "southwest": {
            "lat": 17.9634658,
            "lng": -76.8719387
          }
        }
      },
      "place_id": "ChIJodLehJc_244RQK-3q78h8yQ",
      "types": [
        "locality",
        "political"
      ]
    }
  ],
  "status": "OK"
}
```

### Pins

**Full Path**
```https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&libraries=maps,marker```

**Request Method**
GET

**Purpose**
To show a map of the nearby gigs that bands are hosting, it is also used to show pins on the map to make the gigs viewable by the user

**Request Format**

- Headers: None
- Footers: None

**Response Format**

- Body
  - It returns a map html object that is stored in a container on flutterflow



