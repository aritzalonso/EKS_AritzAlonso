# 5.1 ariketa (akademia): lanaren egoera

> Saio berri bat hastean (edo `/clear` ondoren), Claude-k fitxategi hau irakurri behar du lehenik.
> Pauso bakoitza amaitzean eguneratzen da.

**Azken eguneraketa:** 2026-12-10

## Lan egiteko modua

- `docs/Odoo19_tutore_prompt.md` jarraitzen da: Claude-k idazten du kodea, pauso BAT aldiko, eta pauso bakoitzean hau azaltzen du:
  - a) zein fitxategi aldatu diren;
  - b) 2–4 lerro garrantzitsu;
  - c) kontzeptua eta dokumentuko atala.
  Gero Odoo-n zer ikusten den galdetzen du, eta **gelditu** egiten da "jarraitu" entzun arte.
- Bloke bakoitzaren hasieran: *Zer ikasten da* eta teoria laburbilduta. Ez da praktikara pasatzen baietz esan arte.
- Blokearen amaieran: dokumentuko galderak, banan-banan, eta erantzuna ebaluatu (okerra bada, pista bat eman).
- **Git: Claude-k EZ du inoiz commit edo push egiten.** Aritzek kudeatzen du.
- Erreferentzia: `docs/Odoo19_moduluak_teoria.md`. Odoo 19ko sintaxia bakarrik.
- Euskaraz, erantzun laburrak.

## Non gaude

| Blokea | Pausoak | Egoera |
|---|---|---|
| 0. Ingurunea | — | ✅ eginda, galderak barne |
| 1. Modulu bat sortu | P1 (a–f) | ✅ eginda, galderak barne. `egiaztatu.py P1` → OK |
| 2. Eredua eta segurtasuna | P2 | ⏳ **HEMEN**: 2.1 eta 2.2 teoria aurkeztuta; Aritzek "bai" esatearen zain, P2 egiteko |
| 3. Datu-fitxategiak | P3 | — |
| 4. Ekintzak eta menuak | P4 | — |
| 5. Bistak | P5–P7 | — |
| 6. Saioa eredua (errepasoa) | P8 | — |
| 7. Erlazioak | P9–P11 | — |
| 8. Herentzia | P12 | — |
| 9. Domeinuak | P13–P14 | — |
| 10. Compute eta default | P15–P16 | — |
| 11. Egoerak eta botoiak | P17 | — |
| 12. Kontrolatzaileak (aukerakoa) | P18–P20 | — |

**Hurrengo urratsa:** P2, `akademia.ikastaroa` eredua.
- `models/akademia_ikastaroa.py`: `name` (Char, required) eta `deskribapena` (Text).
- CSVa ordezkatu: `access_akademia_ikastaroa` lerroa.
- Manifestuko `data`: `['security/ir.model.access.csv']`.
- `restart`, eta `egiaztatu.py P2`.

**Egutegia:**
- Abenduak 10: P1–P2.
- Abenduak 15: P3–P5.
- Abenduak 17: P6–P11.
- Urtarrilak 7: P12–P17.

## Ingurunea

- `odoo-compose/docker-compose.yml`:
  - `command: -- -d akademia -u akademia` aktibatuta (datu-basea `akademia` da, eta modulua ere `akademia`).
  - Edukiontziak: `odoo-compose-web-1` (Odoo 19.0, 8069 portua) eta `odoo-compose-db-odoo-1` (PostgreSQL 15, 5434 portua).
- `akademia` datu-basea Demo data gabe sortuta.
- `akademia` modulua instalatuta dago.
- Edukiontzi zaharrak:
  - `odoo19` eta `db` (eskuz sortuak, `docker run`): geldituta. **Ez abiarazi** `odoo19`, 8069 portua erabiltzen baitu.
  - `odoo` (v18) ezabatuta.
- Datu-basean `akademia_akademia` taula umezurtza geratu da (scaffold-aren adibidea, "Proba" erregistroarekin). Kalterik gabekoa da.

## Moduluaren egitura orain (P1 ondoren)

```
odoo-compose/addons/akademia/
├── __init__.py                    from . import models
├── __manifest__.py                Akademia, 19.0.1.0.0, LGPL-3, application=True, 'data': []
├── models/
│   ├── __init__.py                from . import akademia_ikastaroa
│   └── akademia_ikastaroa.py      (hutsik)
├── security/ir.model.access.csv   (oraindik scaffold-arena: akademia.akademia; P2-n ordezkatu)
└── views/views.xml                (scaffold-arena, manifestutik kanpo; P4-n ezabatu)
```

## Git

- Remote-ak:
  - `origin`: irakaslearena.
  - `nirea`: https://github.com/aritzalonso/EKS_AritzAlonso.git
- Commit-ik ez oraindik, hasierakoaz gain. Aldaketa hauek commit egiteke daude: `docker-compose.yml`, `addons/akademia/`, `docs/Odoo19_tutore_prompt.md` eta fitxategi hau.

## Komando erabilgarriak (`odoo-compose` karpetatik)

```bash
docker compose restart web                       # Python edo manifestua aldatzean
docker compose logs --tail 50 web                # erroreak
docker compose exec web python3 /mnt/extra-addons/egiaztatu.py P2
```

Claude-ren Git Bash-etik: `MSYS_NO_PATHCONV=1` aurretik jarri, edukiontziko bideak (`/mnt/...`) ez itzultzeko Windows bide gisa.
