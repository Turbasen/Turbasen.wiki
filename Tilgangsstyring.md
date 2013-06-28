## API keys

## Feltkontroll (chmod-ish)

Tilgangssyring per felt er representert som en 4-bits integer.

* bit 0 - leserettigheter for objekteier (owner_read)
* bit 1 - skriverettigheter for objekteier (owner_write)
* bit 2 - leserettigheter for andre (others_read)
* bit 3 - skriverettigheter for andre (others_write)

### Eksempler

* `0b1111` (15) => read and write for owner and others
* `0b1100` (12) => read and write owner only
* `0b1010` (10) => read only for owner and others
* `0b1000` (8)  => read only for owner