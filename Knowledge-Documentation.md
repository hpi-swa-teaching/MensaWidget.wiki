## API Endpoints

### Call Scheme:
The general API Endpoint is: `Endpoint: https://openmensa.org/api/v2`
For some calls you have to provide a date in the fromat: `YYYY-MM-DD`



### Api Calls 
**Get meals from a date and Outlet**: `GET https://openmensa.org/api/v2/canteens/OUTLET_ID/days/YYYY-MM-DD/meals`
That API call returns mulible JSON objekts with the following key schema: `id, name, category, notes, prices`. Prices is a list with the keys `students, employees, pupils, others` 


**Get Canteens in a Radius of Coordinates:**`GET /api/v2/canteens?near[lat]=52.393535&near[lng]=13.127814&near[dist]=5`
The API call returns all canteens in the radius of the geographical coordinates. The call returns the canteen in the following format:

```json
{
    "id": 62,
    "name": "Mensa Griebnitzsee",
    "city": "Potsdam",
    "address": "August-Bebel-Str. 89, 14482 Potsdam",
    "coordinates": [
        52.39353534469226,
        13.127814531326294
    ]
}
```

### Outlets
#### Mensa Griebnitzsee
	
	canteen_id = 62
	
alternate: https://swp.webspeiseplan.de/menu

#### Ulfs Cafe
	
	canteen_id = 112
	
alternate: https://www.ulfscafe.de/

#### Campus Kitchen One
	
	canteen_id = 1717

alternate: https://www.campus-kitchen-one.de/

#### Mensa Filmuni
	
	canteen_id = 1222

alternate: https://www.imensa.de/potsdam/mensa-filmuniversitaet/freitag.html

#### Schraders Bistro
	
	canteen_id = 1792

alternate: https://ein-anderes-mahl.de/bistro-babelsberg/

