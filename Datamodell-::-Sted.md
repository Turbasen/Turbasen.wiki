## Felter

| Navn        | Type     | [Tilgang](https://github.com/Turistforeningen/nasjonalturbase/wiki/Tilgangsstyring#feltkontroll) | Beskrivelse |
|-------------|----------|---------|-------------|
| id_         | ObjectId | 0b1010  | Unique MongoDB ObjectID (auto generated) |
| owner       | String   | 0b1010  | Owner of the Object (provider-key) |
| modified    | String   | 0b1010  | UTC Timestamp for last edit (auto updated) |
| license     | String   | 0b1110  | License applicable for 3rd party usage |
| name        | String   | 0b1110  | |
| geojson     | Object   | 0b1110  | 3D GeoJSON geometry of type "Point" | 
| description | String   | 0b1110  | |
| tags        | String[] | 0b1110  | |
| photos      | Object[] | 0b1110  | Attached photos |
| ┣.id        | Number   |||
| ┣.url       | String   |||
| ┣.title     | String   |||
| ┣.desc      | String   |||
| ┣.attribution | String |||
| ┗.license   | String   |||
| ﹤provider﹥ | Object   | 0b1111  | Private provider field |

## ﹤provider﹥

Providerfeltet er privat felt hvor hver innholdsleverandør kan legge inn sin egen objektstruktur – selv på objekter hvor de selv ikke er objekteier. NTB har ingen restriksjoner på hva dette feltet kan inneholder da det er opp til hver applikasjon å spesifisere. Feltet vises som `_private` når en innholdsleverandør henter objektet fra NTB. Hver innholdsleverandør kan bare se innholdet i sitt eget felt. Dette kan bli endret på sikt.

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
  ,"photos" : { […], […],…, […] }
  ,"_private" : { // <= eies av "bob"
    "id" : 4367
    ,"owner" : {
      "id": 4563
      ,"name": "Bjørn Bruker"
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
  ,"photos" : { […], […],…, […] }
  ,"_private" : { // <= eies av "ole"
    "alternative_name": "Solnedgangstoppen"
  }
}
```