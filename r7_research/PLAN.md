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
Faza 2b (opțional) cameră ieftină bine suportată – sfatul maintainerului
Faza 3  Poarta R7: rulare cod / dump ROM   ← BLOCAT (confirmat 2026-11-27)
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
- [x] Discord: R7 blocat, confirmat (vezi `README.md`)
- [ ] Mesajele pe Discord / în issue-uri le scrie Darius cu cuvintele lui,
      scurt și concret. Echipa observă textul copiat din LLM și răspunde greu la el.

## Faza 1 – Primul PR mic (săptămânile 1–3)

**Revizuit 2026-11-27:** R6.150 NU e un PR mic. Cu `make -k` apar 33 de
constante lipsă (`GMT_FUNCTABLE`, `MALLOC_STRUCT_ADDR`, buffere YUV...),
headere lipsă (`state-object.h`, `mvr.h`, `property_whitelist.h`) și nici
nu ajunge la link (unde vor lipsi stub-uri). `consts.h` R6 are 27 de linii,
R5 are 157. E practic un port complet (ca commit-ul `0edfbe280 R5: full
build`) și cere ROM de R6, pe care nu îl avem. Rămâne material de studiu.

Candidați reali din issue-urile deschise (verificat 2026-11-27):

| Issue | Ce e | Mărime | Notă |
|---|---|---|---|
| #255 `menu_find_by_name()` creează meniu dacă nu-l găsește | refactor API meniu, design dat de maintainer | mediu | pur C, verificabil prin build pe toate camerele |
| #320 `TASK_LOOP`: warning GCC16 `k` nefolosit | 44 de utilizări | mic | maintainerul a respins suprimarea warning-ului (PR #288): vrea fix real, nu `__attribute__((unused))`. Propunem abordarea în issue înainte de cod |
| #248 FIO întoarce handle, nu pointer | bug de design vechi | mare | doar studiu deocamdată |

Pași pentru oricare:
1. Comentariu în issue: ce vrem să facem și cum, înainte de cod.
2. Branch din `upstream/dev`, cod scris de Darius, commit cu prefix (`menu: ...`).
3. `make FATAL_WARNINGS=y -j16` în `platform/` trece pentru toate camerele.
4. PR cu mențiunea folosirii LLM.

Atenție: echipa observă PR-urile generate de AI (vezi comentariile din #288).

## Faza 2 – Unelte: qemu-eos și Ghidra (săptămânile 2–6)

- [ ] Citit `developer_guide/` (01 DryOS, 03 arhitectură, 07 qemu)
- [ ] Compilat qemu-eos (branch `qemu-eos-v4.2.1`)
- [ ] Citit seria Airbus „QEMU internals”: machine, regions, devices, interrupts
- [ ] Ghidra instalat; exersat pe un ROM disponibil (întrebăm echipa ce ROM-uri
      se folosesc pentru învățat – ROM-urile Canon nu se distribuie liber)
- [ ] Exercițiu: găsit în ROM 2–3 funcții din `platform/R6.150/stubs.S`

## Faza 2b – Opțional: o cameră ieftină, bine suportată

Sfatul direct al maintainerului (Discord, 2026-11-27): cumpără o cameră
ieftină și bine suportată și învață pe ea. Cu ea poți face tot ce pe R7 nu
se poate: rulezi ML, faci dump de ROM, compari cod cu Ghidra, testezi PR-uri.

| Cameră | De ce | Notă |
|---|---|---|
| EOS M | mirrorless, ieftină second-hand, cea mai matură susținere | DIGIC 5, departe de R7 ca arhitectură |
| EOS RP / EOS R | mirrorless RF ca R7, DIGIC 8, în `ML_CAMS`, lucru activ (PR #279–#281, #329) | cea mai apropiată de R7 dintre cele accesibile |
| R5 | DIGIC X ca R7 | scumpă |

Înainte de cumpărare: confirmăm pe Discord că modelul și versiunea de
firmware respective pornesc ML azi.

## Faza 3 – Poarta R7

**Stare 2026-11-27: blocat.** Echipa confirmă că Canon a închis metodele
prin care rula `autoexec.bin` și nu există momentan o cale. Nu e ceva ce
putem forța noi; urmărim Discord/forum pentru noutăți.

Întrebarea centrală rămâne: **cum rulăm primul cod pe R7 / cum obținem ROM-ul?**

| Cale | Ce presupune | Risc |
|---|---|---|
| Metodă cunoscută de echipă | urmăm instrucțiunile lor | mic, dacă e validată |
| PTP (USB) | studiat ML PTP Ext / libpict / MLinstall, comenzi Canon disponibile pe R7 | citire = mic; scriere = NU fără echipă |
| Fișierul de update firmware Canon (.FIR) | analiză pe PC, dacă se poate decripta. Pistă: [d8_oracle](https://github.com/lclevy/d8_oracle) (Laurent Clévy, Hack.lu 2025) decriptează FIR DIGIC 8 folosind un dump existent; vezi issue #334. De aflat dacă există ceva similar pentru DIGIC X | zero pentru cameră |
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
