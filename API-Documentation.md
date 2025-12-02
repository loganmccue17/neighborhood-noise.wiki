# Purpose
This page provides information regarding the API's our app uses and the required info each api needs to function. 
# API Endpoints

### **Google Maps API**

Geocoding

**Full Path**
https://maps.googleapis.com/maps/api/geocode/json?address=[add]&key=[keyinput]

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

- Pins