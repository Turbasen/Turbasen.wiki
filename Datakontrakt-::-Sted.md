## Felter

| Navn        | Type     | Tilgang | Beskrivelse |
|-------------|----------|---------|-------------|
| id_         | ObjectId | 0b1010  | Unik MongoDB ObjectID |
| owner       | String   | 0b1010  | Leverandør-eier av objektet |
| modified    | String   | 0b1010  | UTC Timestamp for siste endring |
| license     | String   | 0b1110  | Lisens for objektet |
| name        | String   | 0b1110  | Stedsnavn |
| geojson     | Object   | 0b1110  | Geometri for stedet | 
| description | String   | 0b1110  | Beskrivelse for stedet |
| tags        | String[] | 0b1110  | Tagger for stedet |
| ﹤provider﹥ | Object   | 0b1111  | Private felt |

## ﹤provider﹥ felt

Providerfelt er privat felt hvor hver innholdsleverandør kan legge inn sin egen objektstruktur – selv på objekter de selv ikke eier. Feltet vises som `_private` når en innholdsleverandør henter objektet fra NTB.

### Eks: api_key:bob

curl --header "api_key:bob;" "http://api.nasjonalturbase.no/sted/507f1f77bcf86cd799439011"
```JavaScript
{
  "id_": "507f1f77bcf86cd799439011"
  ,"owner": "bob"
  ,"modified": "2013-06-23 12:34:02"
  ,"license": "cc-by-nc-nd"
  ,"name": "Soltoppen"
  ,"geojson": {
    "type": "Point"
    ,"coordinates": [8.432, 52.233, 845]
  }
  ,"description": "En flott topp for å kunne se på solnedgangen"
  ,"tags" : ["Fjelltopp", "Utsikt", "Solnedgang"]
  ,"_private" : { // <= eies av "bob"
    "id" : 4367
    ,"owner" : {
      "id": 4563
      ,"name": "Ole Olsen"
    }
  }
}
```

### Eks: api_key:ole

curl --header "api_key:ole;" "http://api.nasjonalturbase.no/sted/507f1f77bcf86cd799439011"
```JavaScript
{
  "id_": "507f1f77bcf86cd799439011"
  ,"owner": "bob"
  ,"modified": "2013-06-23 12:34:02"
  ,"license": "cc-by-nc-nd"
  ,"name": "Soltoppen"
  ,"geojson": {
    "type": "Point"
    ,"coordinates": [8.432, 52.233, 845]
  }
  ,"description": "En flott topp for å kunne se på solnedgangen"
  ,"tags" : ["Fjelltopp", "Utsikt", "Solnedgang"]
  ,"_private" : {
    "alternative_name": "Solnedgangstoppen" // <= lagt inn av "ole"
  }
}
```

## Tilgangskontroll (chmod-ish)

Tilgangskontroll for felter er representert som en 4-bits integer.

* bit 0 - leserettigheter for objekteier (owner_read)
* bit 1 - skriverettigheter for objekteier (owner_write)
* bit 2 - leserettigheter for andre (others_read)
* bit 3 - skriverettigheter for andre (others_write)

### Eksempler

* `0b1111` (15) => read and write for owner and others
* `0b1100` (12) => read and write owner only
* `0b1010` (10) => read only for owner and others
* `0b1000` (8)  => read only for owner