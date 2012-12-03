Nasjonal Turbase (NTB) er kallenavnet på UT.no sin (etter hvert) åpne database for turer og steder. NTB skal ha et REST-inspirert api for CRUD og enkle søk.

APIet har adressering på formen:
api.nasjonalturbase.no/versjon/objekt-type-i-flertall/[id-på-objekt]?api_key=api_key[&andre paramtre]

data sendes som JSON, enten som get eller post.

## Eksempler (v0)
Liste ut turer:
api.nasjonalturbase.no/v0/turer/?api_key=dnt

###Vis tur med id 5085..
api.nasjonalturbase.no/v0/turer/508598979f938fd06740ee75?api_key=dnt

###Legg inn tur med data
api.nasjonalturbase.no/v0/turer/?api_key=dnt&method=post&data={%22Navn%22:%22Testtur%22,%22Beskrivelse%22:%22Dette%20er%20en%20test%22}

###Oppdatere tur med id 508e.. med (partial) data
api.nasjonalturbase.no/v0/turer/508ec09cd71b8f0000000001?api_key=dnt&method=put&data={%22Beskrivelse%22:%22N%C3%A5%20funker%20det%20som%20snuuuus%22}

###Slette tur med id 508e..
api.nasjonalturbase.no/v0/turer/508ec09cd71b8f0000000001?api_key=dnt&method=del