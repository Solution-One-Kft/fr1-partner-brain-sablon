# Partner-brain — szabályok Claude-nak

Ez a repó a(z) <partner neve> FR1-partneri munkájának tartós emlékezete: ügyfelek (bevezetett szervezetek), döntések,
teendők, sablonok. A munkamódot a Claude-projekt instrukciója írja le (`PROJEKT_INSTRUKCIO.md` minta); ez a fájl a repó
mechanikája.

## Mi hol van

| Hely | Mit tart |
|---|---|
| `partner.md` | A partner profilja: ki ő, kikkel dolgozik, miben erős, milyen hangon ír, mire nem vállalkozik |
| `ugyfelek/<szervezet>.md` | Szervezetenként egy fájl: alapadatok, szint, a bevezetés 12 lépése státusszal és dátummal, kapcsolattartók szerepkörrel, napló |
| `dontesek/D-NNN-<cim>.md` | A partner saját döntései (díjazás, szolgáltatási kör, sablonok); a törzs elfogadás után nem változik, csak a státusza |
| `teendok.md` | Teendők: `T-NNN`, státusz, határidő, szervezet |
| `sablonok/` | Bevezetési terv, adatbekérő levél, első kampány, heti státusz |
| `fr1/FORRAS.md` | Hol érhető el az FR1 Szolgáltatásleírása és változásnaplója (hivatkozás, nem másolat) |

## Szabályok

1. Minden érdemi válasz előtt a repó aktuális állapotából dolgozz.
2. Írás (új fájl, módosítás) csak a partner jóváhagyása („mehet”) után; egy jóváhagyás egy commit.
3. Egy szervezet egy fájl. Döntés-fájlt nem törlünk, és a törzsét nem írjuk át; leváltáskor csak a státusz változik.
4. Az FR1 funkcióiról csak a Szolgáltatásleírás alapján állítunk; amit nem tartalmaz, azt nem ígérjük.

## Tilos

- Támogatói (donor) személyes adat (név, e-mail, összeg magánszemélyről): az az FR1-ben marad, nem a repóban.
- Hitelesítő adat (jelszó, API-kulcs, token) bármilyen formában.
- A Solution One belső anyagai (ügyféllisták, belső adatbázisok).
