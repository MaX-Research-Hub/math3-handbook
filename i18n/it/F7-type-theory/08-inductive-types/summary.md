---
title: Riepilogo
source: content/F7-type-theory/08-inductive-types/summary.md
source_hash: "3cf9fd25"
translator: agent
reviewed_by: ""
---

- Il sistema T aggiunge al calcolo con tipi semplici i numeri e un ricursore $R_A$ per ogni tipo (@def:indt-system-t, @fig:indt-system-t). I suoi termini sono fortemente normalizzanti (@thm:indt-system-t-sn) e definiscono esattamente le funzioni che l'aritmetica di Peano dimostra essere totali (@thm:indt-system-t-pa).
- Una dichiarazione fornisce le regole di formazione, introduzione, eliminazione e calcolo (@def:indt-declaration, @fig:indt-opening). Il ricursore ha una premessa secondaria per ogni costruttore, un'ipotesi per ogni argomento ricorsivo e un motivo che può dipendere dal valore (@def:indt-recursor, @fig:indt-recursor). Le sue regole ι conservano il tipo (@thm:indt-recursor-type). Quando ogni argomento ricorsivo ha tipo $T\,\vec{p}$, un valore con $n$ costruttori richiede $n$ passi ι (@prop:indt-iota, @fig:indt-iota). In `Prop` il ricursore è l'induzione (@prop:indt-induction).
- Un costruttore negativo produce un termine senza forma normale, e in `Prop` una dimostrazione di `False` (@thm:indt-negative, @fig:indt-negative), quindi le dichiarazioni devono essere strettamente positive (@def:indt-positive).
- I tipi W sono tipi di alberi ben fondati (@def:indt-w-type, @fig:indt-w-tree). Contengono ℕ, le liste e gli alberi a meno dell'estensionalità funzionale (@prop:indt-nat-w), e sono algebre iniziali (@thm:indt-w-initial).
- Le famiglie hanno indici fissati dai costruttori (@def:indt-family, @fig:indt-families). Le strutture sono tipi con un solo costruttore, le cui proiezioni vengono dal ricursore (@prop:indt-projection).
- Lean traduce la ricorsione strutturale con `brecOn` (@prop:indt-compile, @fig:indt-compile) e la ricorsione ben fondata con `Acc` e `WellFounded.fix`, la cui equazione è un teorema (@prop:indt-acc, @fig:indt-acc).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $R_A$ | il ricursore del sistema T per il tipo $A$ | @sec:indt-system-t |
| $\underline{k}$ | il numerale di $k$ nel sistema T | @sec:indt-system-t |
| $T.\mathrm{rec}$ | il ricursore di un tipo induttivo $T$ | @sec:indt-recursor |
| $M_c$ | la premessa secondaria di un costruttore $c$ | @sec:indt-recursor |
| $\mathrm{W}_{a : A}\,B\,a$ | il tipo W di etichette $A$ e rami $B$ | @sec:indt-w-types |
| $\mathrm{sup}\,a\,f$ | il nodo con etichetta $a$ di un albero di tipo W | @sec:indt-w-types |
| $b_l$ | la tabella dei valori sulle code di $l$ | @sec:indt-compile |
