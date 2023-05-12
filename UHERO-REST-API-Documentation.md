
# UHERO REST-API Documentation
**Base Url:** `https://api.uhero.hawaii.edu`

For endpoints with parameters, the tables show the expected value with regular expression patterns.

## Category
### Get all categories

`GET /v1/category`  
This endpoint fetches the available UHERO categories (including the default regions and frequencies used for the Data Portal display) and the dates observations are available for series within a given category.
<details>

<summary>Expand for sample response</summary>  

```json
{
  "id": 43,
  "name": "At a Glance",
  "universe": "UHERO",
  "parentId": 42,
  "defaults": {
    "geo": {
      "fips": "15",
      "name": "State of Hawaii",
      "shortName": "State of Hawaii",
      "handle": "HI"
    },
    "freq": {
       "freq": "A",
      "label": "Annual"
    },
  "observationStart": "1940-01-01T00:00:00-10:30",
  "observationEnd": "2022-01-01T00:00:00-10:00"
  }
}
```

</details>

***

### Get category by Id, Geography, and Frequency

`GET /v1/category?id={id}&geo={geo}&freq={freq}`
|Parameter|Value Type|
|---|---|
|id|[0-9]+|
|geo|[A-Za-z0-9]+|
|freq|[ASQMWDasqmwd]|

This endpoint fetches a category of a particular id and returns data including observations dates for the specified geography and frequency, as well as, the other geographies and frequencies available for that category.

**Sample endpoint:** `https://api.uhero.hawaii.edu/v1/category?id=43&geo=HI&freq=A`

_Note: The geo and freq parameters may be left off, and the request will return data using the category's default region and frequency_

<details>
<summary>Expand for sample response</summary>  

```json
{
    "data": {
        "id": 43,
        "name": "At a Glance",
        "universe": "UHERO",
        "parentId": 42,
        "current": {
            "geo": "HI",
            "freq": "A",
            "observationStart": "1940-01-01T00:00:00-10:30",
            "observationEnd": "2022-01-01T00:00:00-10:00"
        },
        "geos": [
            {
                "fips": "15",
                "name": "State of Hawaii",
                "shortName": "State of Hawaii",
                "handle": "HI",
                "observationStart": "1940-01-01T00:00:00-10:30",
                "observationEnd": "2022-01-01T00:00:00-10:00"
            },
            {
                "fips": "15001",
                "name": "Hawaii County",
                "shortName": "Hawaii County",
                "handle": "HAW",
                "observationStart": "1959-01-01T00:00:00-10:00",
                "observationEnd": "2022-01-01T00:00:00-10:00"
            },
            {
                "fips": "15003",
                "name": "City and County of Honolulu",
                "shortName": "Honolulu County",
                "handle": "HON",
                "observationStart": "1959-01-01T00:00:00-10:00",
                "observationEnd": "2022-01-01T00:00:00-10:00"
            },
            {
                "fips": "15007",
                "name": "Kauai County",
                "shortName": "Kauai County",
                "handle": "KAU",
                "observationStart": "1959-01-01T00:00:00-10:00",
                "observationEnd": "2022-01-01T00:00:00-10:00"
            },
            {
                "name": "Lanai Island",
                "shortName": "Lanai Island",
                "handle": "LAN",
                "observationStart": "1990-01-01T00:00:00-10:00",
                "observationEnd": "2022-01-01T00:00:00-10:00"
            },
            {
                "fips": "15009",
                "name": "Maui County",
                "shortName": "Maui County",
                "handle": "MAU",
                "observationStart": "1959-01-01T00:00:00-10:00",
                "observationEnd": "2022-01-01T00:00:00-10:00"
            },
            {
                "name": "Maui Island",
                "shortName": "Maui Island",
                "handle": "MAUI",
                "observationStart": "1990-01-01T00:00:00-10:00",
                "observationEnd": "2022-01-01T00:00:00-10:00"
            },
            {
                "name": "Molokai Island",
                "shortName": "Molokai Island",
                "handle": "MOL",
                "observationStart": "1990-01-01T00:00:00-10:00",
                "observationEnd": "2022-01-01T00:00:00-10:00"
            },
            {
                "name": "United States of America",
                "shortName": "USA",
                "handle": "US",
                "observationStart": "1953-01-01T00:00:00-10:00",
                "observationEnd": "2022-01-01T00:00:00-10:00"
            }
        ],
        "freqs": [
            {
                "freq": "A",
                "label": "Annual",
                "observationStart": "1940-01-01T00:00:00-10:30",
                "observationEnd": "2022-01-01T00:00:00-10:00"
            },
            {
                "freq": "Q",
                "label": "Quarterly",
                "observationStart": "1939-10-01T00:00:00-10:30",
                "observationEnd": "2023-01-01T00:00:00-10:00"
            },
            {
                "freq": "M",
                "label": "Monthly",
                "observationStart": "1958-01-01T00:00:00-10:00",
                "observationEnd": "2023-03-01T00:00:00-10:00"
            }
        ],
        "observationStart": "1939-10-01T00:00:00-10:30",
        "observationEnd": "2023-04-01T00:00:00-10:00"
    }
}
```

</details>

***

### Get categories by Name

`GET /v1/category?search_text={search_text}`

|Parameter|Value Type|
|---|---|
|search_text|.+|

This endpoint fetches the available categories with names that include the search text value.

**Sample endpoint:** `https://api.uhero.hawaii.edu/v1/category?search_text=labor`

<details>

<summary>Expand for sample response</summary>  

```json
{
    "data": [
        {
            "id": 7955,
            "name": "Labor income",
            "universe": "NTA",
            "parentId": 7953
        },
        {
            "id": 18051,
            "name": "Labor Force/ Employed/ Unemployment Rate",
            "universe": "DBEDT",
            "parentId": 18050
        },
        {
            "id": 55,
            "name": "Labor Underutilization",
            "universe": "UHERO",
            "parentId": 13
        },
        {
            "id": 7932,
            "name": "Pension wealth/Total labor income",
            "universe": "NTA",
            "parentId": 7929
        },
        {
            "id": 7937,
            "name": "Mean age of labor income",
            "universe": "NTA",
            "parentId": 7933
        },
        {
            "id": 7964,
            "name": "Pension wealth/Total labor income",
            "universe": "NTA",
            "parentId": 7960
        },
        {
            "id": 7953,
            "name": "Consumption and labor income",
            "universe": "NTA",
            "parentId": 2487
        },
        {
            "id": 7958,
            "name": "Labor income per capita",
            "universe": "NTA",
            "parentId": 7953
        },
        {
            "id": 10012,
            "name": "Job Openings & Labor Turnover Survey",
            "universe": "UHERO",
            "parentId": 13
        }
    ]
}
```

</details>

***

### Get categories by Universe

`GET /v1/category?u={universe}`

|Parameter|Value Type|
|---|---|
|universe|.+|

This endpoint fetches the available categories for a given database "universe" (i.e. categories that belong to "UHERO").

**Sample endpoint:** `https://api.uhero.hawaii.edu/v1/category?u=uhero`

<details>

<summary>Expand for sample response</summary>  

```json
{
    "data": [
        {
            "id": 52,
            "name": "Summary",
            "universe": "UHERO",
            "parentId": 36,
            "defaults": {
                "geo": {
                    "fips": "15",
                    "name": "State of Hawaii",
                    "shortName": "State of Hawaii",
                    "handle": "HI"
                },
                "freq": {
                    "freq": "Q",
                    "label": "Quarterly"
                },
                "observationStart": "1951-01-01T00:00:00-10:00",
                "observationEnd": "2023-01-01T00:00:00-10:00"
            }
        },
  ]
}
```

</details>

***

### Get top level categories

`GET /v1/category?top_level={true | false}`

If top_level is set to `true`, this endpoint returns the root category for all data portals along with their corresponding universe. If set to false, it returns the categories set for the UHERO Data Portal.

**Sample endpoint:** `https://api.uhero.hawaii.edu/v1/category?top_level=true`

***

### Get Geographies available in a category

`GET /v1/category/geo?id={id}`  
This endpoint fetches all the geographies available for a particular category ID.


|Parameter|Value Type|
|---|---|
|id|[0-9]+|

**Sample endpoint:** `https://api.uhero.hawaii.edu/v1/category/geo?id=43`

<details>

<summary>Expand for sample response</summary>  

```json
{
    "data": [
        {
            "fips": "15",
            "name": "State of Hawaii",
            "shortName": "State of Hawaii",
            "handle": "HI"
        },
        {
            "fips": "15001",
            "name": "Hawaii County",
            "shortName": "Hawaii County",
            "handle": "HAW"
        },
        {
            "fips": "15003",
            "name": "City and County of Honolulu",
            "shortName": "Honolulu County",
            "handle": "HON"
        },
        {
            "fips": "15007",
            "name": "Kauai County",
            "shortName": "Kauai County",
            "handle": "KAU"
        },
        {
            "name": "Lanai Island",
            "shortName": "Lanai Island",
            "handle": "LAN"
        },
        {
            "fips": "15009",
            "name": "Maui County",
            "shortName": "Maui County",
            "handle": "MAU"
        },
        {
            "name": "Maui Island",
            "shortName": "Maui Island",
            "handle": "MAUI"
        },
        {
            "name": "Molokai Island",
            "shortName": "Molokai Island",
            "handle": "MOL"
        },
        {
            "name": "United States of America",
            "shortName": "USA",
            "handle": "US"
        }
    ]
}
```

</details>

***

### Get Frequencies available in a category

`GET /v1/category/freq?id={id}`

|Parameter|Value Type|
|---|---|
|id|[0-9]+|

This endpoint fetches the available frequencies for a particular category ID.

**Sample endpoint:** `https://api.uhero.hawaii.edu/v1/category/freq?id=43`

<details>

<summary>Expand for sample response</summary>  

```json
{
    "data": [
        {
            "freq": "A",
            "label": "Annual"
        },
        {
            "freq": "S",
            "label": "Semiannual"
        },
        {
            "freq": "Q",
            "label": "Quarterly"
        },
        {
            "freq": "M",
            "label": "Monthly"
        }
    ]
}
```

</details>

***

### Get Series for a given category

`GET /v1/category/series?id={id}&geo={geo}&freq={freq}&expand=true`

|Parameter|Value Type|
|---|---|
|id|[0-9]+|
|geo|[A-Za-z0-9]+|
|freq|[ASQMWDasqmwd]|


This endpoint fetches the available series for a given category. Parameters `geo`, `freq`, and `expand` may be left off. Including `expand=true` will also return the observation values for a series: level, year-over-year, year-to-date, annual change (NTA only)

**Sample endpoint:** `https://api.uhero.hawaii.edu/v1/category/series?id=43&geo=HI&freq=A&expand=true`


## Measurement

### Get series by measurement

`GET /v1/measurement/series?id={id}&geo={geo}&freq={freq}&expand=true`  
This endpoint fetches series belonging to a measurement (i.e. all series belonging to "Nonfarm Jobs"). Parameters `geo`, `freq`, and `expand` may be left off. Including `expand=true` will also return the observation values for a series: level, year-over-year, year-to-date, annual change (NTA only)

A measurement's ID can be obtained when searching for a particular series or for series in a category.

|Parameter|Value Type|
|---|---|
|id|[0-9]+|
|geo|[A-Za-z0-9]+|
|freq|[ASQMWDasqmwd]|

## Search

### Basic search

`GET /v1/search?q={search_text}&u={universe}`  
This endpoint returns the geographies, frequencies, and observation dates for a given search query.
_Note: universe parameter is optional_

|Parameter|Value Type|
|---|---|
|search_text|.+|
|universe|.+|

**Sample endpoint:** `https://api.uhero.hawaii.edu/v1/search?q=tax`


<details>

<summary>Expand for sample response</summary>  

```json
{
    "data": {
        "q": "tax",
        "defaultGeo": {
            "name": "State of Hawaii",
            "shortName": "State of Hawaii",
            "handle": "HI"
        },
        "defaultFreq": {
            "freq": "A",
            "label": "Annual"
        },
        "geos": [
            {
                "fips": "15001",
                "name": "Hawaii County",
                "shortName": "Hawaii County",
                "handle": "HAW"
            },
            {
                "fips": "15",
                "name": "State of Hawaii",
                "shortName": "State of Hawaii",
                "handle": "HI"
            },
            {
                "fips": "15003",
                "name": "City and County of Honolulu",
                "shortName": "Honolulu County",
                "handle": "HON"
            },
            {
                "fips": "15007",
                "name": "Kauai County",
                "shortName": "Kauai County",
                "handle": "KAU"
            },
            {
                "fips": "15009",
                "name": "Maui County",
                "shortName": "Maui County",
                "handle": "MAU"
            }
        ],
        "freqs": [
            {
                "freq": "A",
                "label": "Annual"
            },
            {
                "freq": "Q",
                "label": "Quarterly"
            },
            {
                "freq": "M",
                "label": "Monthly"
            }
        ],
        "observationStart": "1979-01-01T00:00:00-10:00",
        "observationEnd": "2023-03-01T00:00:00-10:00"
    }
}
```

</details>

***

### Get series by search term

`GET /v1/search/series?q={search_text}&geo={geo}&freq={freq}&u={universe}`  
This endpoint returns series based on the `search_text` provided. The results can be filtered by providing the additional, optional parameters for `geo`, `freq`, and `u`. Appending `expand=true` to the endpoint will return the observations with the series.

|Parameter|Value Type|
|---|---|
|search_text|.+|
|geo|[A-Za-z-0-9]+|
|freq|[ASQMWDasqmwd]|
|universe|.+|

**Sample endpoint:** `https://api.uhero.hawaii.edu/v1/search/series?q=income&geo=HON&freq=A&u=uhero&expand=true`

## Series

### Get series by id
`GET /v1/series?id={id}`

This endpoint returns the metadata associated with the series specified by the id.

|Parameter|Value Type|
|---|---|
|id|[0-9]+|

### Get series by name
`GET /v1/series?name={name}&u={universe}&expand=true`

This endpoint searches for series by name (i.e. `E_NF@HI.A`) and returns its metadata. Universe may be specified as an optional parameter; adding `&expand=true` will return observations with the series. 

|Parameter|Value Type|
|---|---|
|name|.+|
|universe|[A-Za-z0-9]+|


### Get series siblings
`GET /v1/series/siblings?id={id}&geo={geo}&freq={freq}`

This endpoint returns "siblings" of the series specified by the id. For example, for `id=150129`, where 150129 is annual Total Nonfarm Jobs for the State of Hawaii, the API will return Nonfarm Jobs for other regions and frequencies, as well as, seasonal and non seasonal series if available. Results may be filtered using the optional `geo` and `freq` parameters.

|Parameter|Value Type|
|---|---|
|id|[0-9]+|
|geo|[A-Za-z0-9]+|
|freq|[ASQMWDasqmwd]|

**Sample endpoint:** `https://api.UHERO.hawaii.edu/v1/series/siblings?id=150129&geo=MAU&freq=Q`

***

### Get sibling frequencies
`GET /v1/series/siblings/freq?id={id}`

Returns the frequencies for the available siblings for a series specified by id.

|Parameter|Value Type|
|---|---|
|id|[0-9]+|

**Sample endpoint:** `https://api.UHERO.hawaii.edu/v1/series/siblings/freq?id=150129`

***

### Get series observations

`GET /v1/series/observations?id={id}`

Returns the data for a series specified by id.

|Parameter|Value Type|
|---|---|
|id|[0-9]+|

**Sample endpoint:** `https://api.UHERO.hawaii.edu/v1/series/observations?id=150129`

## Package

### Get package series

`GET /v1/package/series?id={id}&u={universe}`

Returns the metadata, observations, and siblings for the specified series, and the categories for the given universe.

|Parameter|Value Type|
|---|---|
|id|[0-9]+|
|universe|.+|

**Sample endpoint:** `https://api.UHERO.hawaii.edu/v1/package/series?id=150129&u=uhero`

***

### Get package search

`GET /v1/package/search?q={search_text}&u={universe}`

Returns geographies, frequencies, and series (with observations) for a given search term and universe.

|Parameter|Value Type|
|---|---|
|id|[0-9]+|
|universe|.+|

**Sample endpoint:** `https://api.UHERO.hawaii.edu/v1/package/search?q=income&u=uhero`

***

### Get package category

`GET /v1/package/category?id={id}&geo={geo}&freq={freq}`

Returns child categories of the parent category specified by the `id` parameter and their series filtered by the given `geo` and `freq`.

|Parameter|Value Type|
|---|---|
|id|[0-9]+|
|geo|[A-Za-z0-9]+|
|freq|[ASQMWDasqmwd]|

**Sample endpoint:** `https://api.UHERO.hawaii.edu/v1/package/category?id=42&geo=MAU&freq=Q`

***

### Get package analyzer

`GET /v1/package/analyzer?ids={ids_list}&u={universe}`

Returns the categories of the specified universe and the metadata and observations of the series defined by the comma, separated list of series ids.

|Parameter|Value Type|
|---|---|
|id|[0-9,]+|
|universe|.+|

**Sample endpoint:** `https://api.UHERO.hawaii.edu/v1/package/analyzer?ids=149144,149143&u=uhero`

***

### Get package analyzer with month-over-month transformations.


`GET /v1/package/analyzermom?ids={ids_list}&u={universe}`

Same as `Get package analyzer` but includes month-over-month transformations with the series observations.

|Parameter|Value Type|
|---|---|
|id|[0-9,]+|
|universe|.+|

**Sample endpoint:** `https://api.UHERO.hawaii.edu/v1/package/analyzermom?ids=149144,149143&u=uhero`


