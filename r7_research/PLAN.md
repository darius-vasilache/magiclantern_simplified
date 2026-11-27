# Plan de contribuție – Magic Lantern pe EOS R7

> Redactat cu ajutorul unui LLM (Claude), vezi `LLM_POLICY.md`.
> Codul trimis în PR-uri îl scrie Darius; Claude explică, caută, revizuiește.

Ideea de bază: R7 e blocat la „pasul zero” (nu putem rula cod pe el, nu
avem ROM). Până se deblochează asta, construim experiență și credibilitate
în proiect cu contribuții mici, reale, pe care echipa le poate accepta.

```
Faza 0  Setup + contact echipă      ──┐
Faza 1  Primul PR (R6 build)          ├─ în paralel, nu depind de R7
Faza 2  Învățat qemu-eos + Ghidra   ──┘
Faza 3  Poarta R7: rulare cod / dump ROM   ← depinde de echipă
Faza 4  R7 în qemu-eos + platform/R7 minimal
Faza 5  Test pe camera reală (doar cu echipa)
```

---

## Faza 0 – Setup și contact (săptămâna 1)

- [x] Fork, remotes (`origin` = fork, `upstream` = oficial)
- [x] Toolchain `arm-none-eabi-gcc` 13.2.1
- [ ] `sudo apt install python3-docutils` → build complet R5.152 (`magiclantern.zip`)
- [ ] `git config --global user.name / user.email`
- [ ] Personal Access Token GitHub pentru `git push`
- [ ] Versiunea firmware R7: `_____`
- [ ] Intrat pe Discord, trimis `discord_question.md`

**Rezultat:** știm dacă cineva lucrează deja la R7 și ce le-ar fi util.

## Faza 1 – Primul PR: build-ul R6.150 (săptămânile 1–3)

R6 e cea mai apropiată cameră de R7 cu cod în repo și nu compilează (3 erori):

| Eroare | Unde e folosită | Probabil se definește în |
|---|---|---|
| `PLAY_MODE` | `src/gui-common.h:231` | `platform/R6.150/` (consts / internals) |
| `Q_BTN_NAME` | `src/module.c:1497` | `platform/R6.150/gui.h` |
| `DISPLAY_IS_ON` | `src/fio-ml.c:203` | `platform/R6.150/consts.h` |

Pași:
1. Întrebăm pe Discord dacă e dorit (să nu ne suprapunem cu PR #62).
2. Pentru fiecare: vezi cum e definit la R5.152 → înțelegi ce înseamnă →
   decizi dacă valoarea e la fel pe R6 sau trebuie căutată în ROM.
   Valorile necunoscute NU se inventează: se lasă dezactivat cu comentariu.
3. `make FATAL_WARNINGS=y` în `platform/R6.150` trece, `make` în `platform/` trece.
4. Branch `r6-fix-build` din `dev`, commit-uri cu prefix `R6: ...`, PR.

**Ce înveți:** structura unui `platform/`, ce e un stub, `consts.h`,
`features.h`, fluxul de PR al proiectului. Exact ce trebuie pentru R7.

## Faza 2 – Unelte: qemu-eos și Ghidra (săptămânile 2–6)

- [ ] Citit `developer_guide/` (01 DryOS, 03 arhitectură, 07 qemu)
- [ ] Compilat qemu-eos (branch `qemu-eos-v4.2.1`)
- [ ] Citit seria Airbus „QEMU internals”: machine, regions, devices, interrupts
- [ ] Ghidra instalat; exersat pe un ROM disponibil (întrebăm echipa ce ROM-uri
      se folosesc pentru învățat – ROM-urile Canon nu se distribuie liber)
- [ ] Exercițiu: găsit în ROM 2–3 funcții din `platform/R6.150/stubs.S`

## Faza 3 – Poarta R7 (depinde de răspunsul echipei)

Întrebarea centrală: **cum rulăm primul cod pe R7 / cum obținem ROM-ul?**

| Cale | Ce presupune | Risc |
|---|---|---|
| Metodă cunoscută de echipă | urmăm instrucțiunile lor | mic, dacă e validată |
| PTP (USB) | studiat ML PTP Ext / libpict / MLinstall, comenzi Canon disponibile pe R7 | citire = mic; scriere = NU fără echipă |
| Fișierul de update firmware Canon (.FIR) | analiză pe PC, dacă se poate decripta | zero pentru cameră |
| UART hardware | deschis camera, pad-uri neidentificate | mare, nu facem |

**Nu activăm boot flag-ul și nu rulăm MLinstall pe R7 în faza asta.**

## Faza 4 – R7 în emulator și port minimal (după ce există ROM)

1. PR în qemu-eos: intrare `R7` în `hw/eos/model_list.c` (dimensiuni ROM,
   RAM, LED card, întreruperi) – modelul R5/R6 ca referință.
2. ROM R7 în Ghidra: găsim stub-urile comparând cu R6.150 / R5.152.
3. `platform/R7.xxx` minimal: boot + meniul ML, fără funcții, testat doar în qemu.

## Faza 5 – Camera reală

Doar cu build validat în qemu și cu acordul / ghidajul echipei.
Prima rulare: build minimal, nimic care scrie setări în cameră.

---

## Regula de lucru cu AI

- Claude: explică cod, caută în repo/ROM, revizuiește, propune modificări mici (< ~15 linii).
- Darius: scrie codul din PR-uri, menționează în PR că a folosit un LLM și unde.
