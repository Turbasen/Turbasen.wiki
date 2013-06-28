## Felter

| Navn | Type     | Tilgang | Oblig | Beskrivelse |
|------|----------|---------|-------|-------------|
| id_  | ObjectId | 0b1010  | JA    |             |
| eier | String   | 0b1010  | JA    |             |
| endret | String | 0b1010  | 

## Tilgangskontroll (chmod-ish)

{0} owner_read | {1} owner_write | {2} others_read | {3} others_write

### Eksempler

* `0b1111` (15) => read and write for owner and others
* `0b1100` (12) => read and write owner only
* `0b1010` (10) => read only for owner and others
* `0b1000` (8)  => read only for owner