### Felter

Tilgang: {0} owner_read | {1} owner_write | {2} others_read | {3} others_write
eks: 1111 (15) => read and write for owner and others
eks: 1100 (12) => read and write owner only
eks: 1010 (10) => read only for owner and others
eks: 1000 (8)  => read only for owner

| Navn | Type     | Tilgang   | Oblig | Beskrivelse |
|------|----------|-----------|-------|-------------|
| id_  | ObjectId | 11-11-11  | JA    |             |
| eier | String   | NTB       | JA    |             |