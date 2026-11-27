# Draft: întrebare pentru Discord-ul Magic Lantern

Canal sugerat: cel de dezvoltare / camere noi. Completează versiunea de
firmware înainte să trimiți. Mesajul e scurt intenționat; adaugă tu ce
vrei despre experiența ta.

---

Hi all! I own an EOS R7 (firmware ___) and I'd like to help with research
towards ML on it. I've forked magiclantern_simplified, I have the build
environment working (R5.152 builds), and I'm reading through the DIGIC X
code (R5/R6, PR #62).

I checked and there's no R7 platform dir and no R7 model in qemu-eos, so
I'm assuming we're at step zero. A few questions before I touch the camera:

1. Is there any known way to run code on the R7 yet (Canon Basic, UART,
   anything), or to get a ROM dump?
2. Is anyone already working on R7 / R10 / other recent DIGIC X bodies
   that I should coordinate with?
3. What would be most useful from an R7 owner right now? Happy to run
   safe tests, or work on R6/qemu-eos in the meantime to learn.

I'm using an LLM (Claude) to help me navigate the codebase; per
LLM_POLICY.md I'll disclose that on anything I contribute.
