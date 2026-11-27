# Canon EOS R7 – jurnal de cercetare

> Notă de transparență (vezi `LLM_POLICY.md`): structura acestui fișier și
> sumarul inițial au fost redactate cu ajutorul unui LLM (Claude). Codul
> propus pentru upstream trebuie scris de noi.

Branch: `r7-research` (fork: darius-vasilache/magiclantern_simplified).
Acesta e un caiet de lucru, NU e destinat unui PR în forma asta.

## Reguli de siguranță (nu se negociază)

1. Nu punem pe camera R7 niciun `autoexec.bin` construit pentru alt model.
   Adresele din `stubs.S` diferă între modele: cod de R6 pe R7 = apeluri
   către funcții greșite.
2. Nu încercăm să activăm boot flag-ul pe R7 decât cu o metodă confirmată de
   echipa ML (Discord / forum). Asta scrie în memoria internă a camerei.
3. Orice experiment rulează întâi în qemu-eos, pe un dump de ROM.
4. Codul riscant stă dezactivat implicit (vezi `CONTRIBUTING.md`).

## Ce știm (verificat în repo, 2026-11-27)

| Element | Stare |
|---|---|
| `platform/R7.*` în magiclantern_simplified | nu există |
| R7 în qemu-eos (`hw/eos/model_list.c`, branch `qemu-eos-v4.2.1`) | nu există; DIGIC X emulate: R5, R6, XF605 |
| Cea mai apropiată cameră cu cod în repo | R6 (`platform/R6.150`) – doar schelet experimental, nu e în `ML_CAMS`, nu compilează (3 erori) |
| DIGIC X cu suport oficial (`ML_CAMS`) | R5.152 |
| Lucru DIGIC X în curs | PR reticulatedpines/magiclantern_simplified#62 (nefinalizat) |

Valori DIGIC X comune din qemu-eos (probabil valabile și pentru R7, de verificat):
- `firmware_start = 0xE0100000`, `rom0_addr = 0xE0000000`, `rom1_addr = 0xF0000000`
- `bootflags_addr = 0xE3FF8000`
- 2 nuclee CPU

## Răspunsuri de pe Discord (2026-11-27)

- **WalterSchulz:** „R7 is more difficult because Canon locked down the
  methods we used to make autoexec.bin run on older cams. ATM we cannot
  offer a way to make it happen.” → **nu există metodă de a rula cod pe R7.**
- **names_are_hard** (maintainer), sfat pentru cineva fără cameră suportată:
  „The easiest way would be for you to buy a cheap, well supported cam,
  and learn from the code on that.”
- names_are_hard despre mesajele scrise de LLM: „You're mostly copying LLM
  output, and not all terms are defined, so it's difficult to answer your
  questions.” → **pe Discord scriem cu cuvintele noastre.**
- Tehnic (despre cât citește senzorul):
  - structurile EDMAC (transferuri DMA) codifică câte rânduri/coloane se copiază;
  - firmware-ul configurează timing-ul senzorului prin ADTG, care decide cât se
    citește; apoi se poate decupa;
  - documentația EDMAC e parțial greșită; maintainerul corectează comentariile
    din cod când demonstrează ceva.

## Ce nu știm (blocante)

- [ ] Versiunea de firmware de pe camera noastră: `_____`
- [x] Există o metodă de a rula cod pe R7? **Nu, confirmat de echipă 2026-11-27.**
- [ ] Există un dump de ROM pentru R7 la cineva din echipă?
- [ ] Cine mai lucrează la R7 / Digic X acum?

## Pași

Vezi `PLAN.md` (fazele 0–5).

## Resurse

| Resursă | Util pentru | Notă |
|---|---|---|
| [MLinstall](https://danielc.dev/mlinstall/) ([sursă](https://github.com/petabyt/mlinstall)) | cum se face camera „bootable” prin USB (PTP) | NU îl rulăm pe R7: activează boot flag-ul, vezi regula 2 |
| [What is PTP?](https://danielc.dev/ptp/), [ML PTP Ext](https://danielc.dev/ptp/ml/), [libpict](https://github.com/petabyt/libpict) | protocolul USB al camerei, comenzi Canon | de citit; PTP e o cale de comunicare fără card |
| [Fujihack](https://fujihack.org/) | exemplu complet de RE pe firmware de cameră | Fujifilm, dar metoda e aceeași |
| [QEMU internals (Airbus)](https://airbus-seclab.github.io/qemu_blog/) | machine, memory regions, devices, interrupts | pentru a adăuga R7 în qemu-eos (scris pe QEMU 4.2, ca qemu-eos) |
| [Teardown Kolari R7](https://kolarivision.com/canon-eos-r7-disassembly-and-teardown/) | poze cu placa | fără cipuri/pad-uri UART identificate |
| [w1ngs-77/canon-open-gate](https://github.com/w1ngs-77/canon-open-gate) | analiză offline RAW R5 C (rânduri stocate vs vizibile), scripturi Python | făcut cu ajutor AI (Codex), de verificat; R5 C nu e R7 |
| [Magic-Lantern-Tools](https://github.com/neetfrog/Magic-Lantern-Tools) | procesare MLV pe Windows | irelevant pentru port; conține binare terțe |

## Jurnal

- 2026-11-27: setup fork + upstream, toolchain arm-none-eabi 13.2.1,
  verificat starea R7 în repo și în qemu-eos.
- 2026-11-27: Discord confirmă că R7 e blocat (Canon a închis metodele de
  boot). R6.150 e port incomplet, nu PR mic. Plan revizuit.
