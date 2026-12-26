---
title: Riepilogo
source: content/A7-commutative-algebra/05-integral-extensions/summary.md
source_hash: "20cda901"
translator: agent
reviewed_by: ""
---

- Un elemento $b \in B$ è intero su $A$ quando è radice di un polinomio monico su $A$. Questo equivale a dire che $A[b]$ è un $A$-modulo finito, o anche che $b$ agisce su un $A[b]$-modulo fedele finito su $A$ (@thm:intx-integral-criteria). La dimostrazione usa il trucco del determinante (@lem:intx-determinant-trick).
- Somme e prodotti di elementi interi sono interi, e l'integralità passa alle torri di estensioni (@prop:intx-tower). Quindi la chiusura integrale di $A$ in $B$ è un sottoanello.
- Un dominio a fattorizzazione unica è integralmente chiuso (@prop:intx-ufd-normal). La chiusura integrale di $\mathbb{Z}$ in $\mathbb{Q}(\sqrt d)$ è $\mathbb{Z}[\sqrt d]$ per $d \equiv 2, 3 \pmod 4$ e $\mathbb{Z}[(1 + \sqrt d)/2]$ per $d \equiv 1 \pmod 4$ (@prop:intx-quadratic).
- La chiusura integrale commuta con la localizzazione, ed essere integralmente chiuso è una proprietà locale (@prop:intx-normal-local).
- In un'estensione intera di domini, $A$ è un campo esattamente quando lo è $B$ (@prop:intx-field). Lying over, incomparabilità e going up valgono per ogni estensione intera (@thm:intx-lying-over, @prop:intx-incomparability, @thm:intx-going-up), quindi $\dim B = \dim A$ (@cor:intx-dimension).
- Il going down vale per un'estensione intera $A \subseteq B$ quando $B$ è un dominio e $A$ è integralmente chiuso (@thm:intx-going-down). Senza la seconda condizione può non valere (@exr:intx-going-down-fails).
- Per un primo $p$, $\mathbb{Z}[i]$ ha un primo quando $p = 2$, due quando $p \equiv 1 \pmod 4$ e uno quando $p \equiv 3 \pmod 4$. La fibra si legge da $x^2 + 1$ modulo $p$, e $efg = 2$ (@prop:intx-gaussian-fibres).
- Sia $A$ un dominio noetheriano integralmente chiuso e $L$ un'estensione separabile finita del suo campo delle frazioni. La chiusura integrale di $A$ in $L$ è un $A$-modulo finito (@thm:intx-finite-closure). La dimostrazione usa la forma traccia, che è non degenere (@lem:intx-trace-form).
- Il discriminante di $\mathbb{Z}[\sqrt d]$ è $4d$, e quello di $\mathbb{Z}[(1 + \sqrt d)/2]$ è $d$. Un sottoanello di indice $m$ ha discriminante $m^2$ volte maggiore (@prop:intx-discriminant).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\overline{A}$ | la chiusura integrale di un dominio $A$ nel suo campo delle frazioni | @sec:intx-closure |
| $\mathcal{O}$ | la chiusura integrale di $\mathbb{Z}$ in $\mathbb{Q}(\sqrt d)$ | @sec:intx-closure |
| $\operatorname{disc}(w_1, \dots, w_n)$ | il discriminante di una base, $\det(\operatorname{Tr}(w_i w_j))$ | @sec:intx-finite |
| $\mathcal{O}_L$ | l'anello degli interi di un campo numerico $L$ | @sec:intx-closure |
