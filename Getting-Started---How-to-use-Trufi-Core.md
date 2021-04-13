# Getting Started
The Trufi Core is an Open Source Public Transport Application created and maintained by the [Trufi Association e.V.](https://www.trufi-association.org/). The Trufi Core uses as a standard MapTiler and OpenStreetMap. 

## Prerequirements
- MapTiler Cloud Key / MapTiler Self Hosted

## Configuration
There are two possible ways to set up your application. The first one is to add an app_config.json file into your assets/cfg folder. Here are a lot of relevant Links and Information included. The other way is the `TrufiConfiguration` singleton. It is used in the example to overwrite specific values.

### Example app_config.json
```json
{
    "emailFeedback": "feedback@trufi.app",
    "emailInfo": "info@trufi.app",
    "urlOtpEndpoint": "https://api.trufi.app/otp/routers/default",
    "urlAdsEndpoint": "",
    "urlRouteFeedback": "https://trufifeedback.z15.web.core.windows.net/route.html",
    "urlDonate": "http://www.trufi.app/donate-inapp",
    "urlWebsite": "https://www.trufi.app/blog/",
    "urlFacebook": "https://www.facebook.com/trufiapp",
    "urlTwitter": "https://twitter.com/TrufiAssoc",
    "urlInstagram": "https://www.instagram.com/trufi.app",
    "urlShare": "https://appurl.io/BOPP7QnKX",
    "urlTilesStreetsEndpoint": "https://api.maptiler.com/maps/streets", // Replace by your own maptiler server URL
    "urlTilesSatelliteEndpoint": "https://api.maptiler.com/maps/hybrid", // Replace by your own maptiler server URL
    "urlTilesTerrainEndpoint": "https://api.maptiler.com/maps/topo", // Replace by your own maptiler server URL
    "mapTilerKey": "<Your-Map-Tiler-Key>" // Only needed for Cloud application
}
```
