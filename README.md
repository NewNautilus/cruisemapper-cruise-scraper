[Cruisemapper Cruise Scraper](https://apify.com/louisdeconinck/cruisemapper-cruise-scraper?fpr=data)

This actor scrapes cruise data from CruiseMapper, providing detailed information about cruise itineraries, ships, and pricing. It's designed to help travel agencies, researchers, and cruise enthusiasts gather comprehensive cruise-related data efficiently.

## 👨‍💻 Features

- Scrapes detailed cruise itineraries
- Extracts ship information and specifications
- Collects pricing data for different cabin types
- Provides comprehensive port and destination details
- Handles pagination automatically
- Supports filtering by cruise line, destination, and date range

## 🛠️ Input Parameters

This actor only has 1 optional input parameter:

- `startUrls`: List of CruiseMapper search URLs to start scraping from

The startUrls parameter is optional and will accept any CruiseMapper search URL (starting with `https://www.cruisemapper.com/cruise-search`). If you don't provide a `startUrls` parameter, the actor will scrape all the cruise listings on CruiseMapper.

### Example input

```
{
    "startUrls": [
        "https://www.cruisemapper.com/cruise-search?portRegion=22&shipType=0&portDeparture=&portOfCall=&ship=&line=&departureFrom=09-Feb-2023&departureTo=27-Dec-2030&duration=0&type=24&price=0%2C2000&priceByNight=0%2C100"
    ]
}
```

## 📊 Output Format

The actor outputs data in JSON format with the following fields:

- `date`: The date of the cruise
- `cruiseLine`: The cruise line
- `shipName`: The name of the ship
- `itinerary`: The itinerary of the cruise
- `price`: The price of the cruise
- `cruiseType`: The type of the cruise
- `isFlyCruise`: Whether the cruise is a fly cruise

### Example output

```
{
	"date": "2026-04-04",
	"cruiseLine": "Holland America",
	"shipName": "ms Eurodam",
	"itinerary": "19 days, one-way from Fort Lauderdale to Vancouver",
	"price": 2944,
	"cruiseType": "Easter",
	"isFlyCruise": false
}
```