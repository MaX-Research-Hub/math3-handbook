---
title: "Collegamento: equazione di Pell"
source: content/F5-computability/13-hilberts-tenth-problem/07-mrdp-link-t1.md
source_hash: "a2adbe99"
translator: agent
reviewed_by: ""
---

## L'equazione di Pell in T1 {#sec:mrdp-link-pell link=T1}

Questa sezione collega il capitolo all'[[pell-equation|equazione di Pell]] in T1 (@def:pell-equation), e il resto del volume non ne dipende. T1 risolve $x^2 - d y^2 = 1$ per ogni $d \ge 2$ che non è un quadrato perfetto. Per il @thm:pell-all-solutions, le soluzioni intere sono le coppie con $x + y \sqrt{d} = \pm \varepsilon^n$, $n \in \mathbb{Z}$, dove $\varepsilon = x_1 + y_1 \sqrt{d}$ è la soluzione fondamentale (@def:pell-fundamental), quella positiva con il minor $y_1$. Per $d = a^2 - 1$ quella soluzione è $(a, 1)$, poiché $y = 1$ dà già $x^2 = a^2$. Le soluzioni in $\mathbb{N}$ sono allora le $\varepsilon^n$ con $n \ge 0$, così il @thm:mrdp-pell-solutions è il caso $d = a^2 - 1$ del teorema di T1. Le formule di addizione della @sec:mrdp-pell con $m = 1$ sono la @prop:pell-recurrence con $(x_1, y_1) = (a, 1)$.

Il caso $d = a^2 - 1$ è adatto alla dimostrazione perché la soluzione fondamentale è un polinomio in $a$, e la parte 2 della @prop:mrdp-congruences può variare $a$ mantenendo i resti. Per un $d$ generale, T1 trova la soluzione fondamentale con le frazioni continue.

Il Capitolo 9 di T1 tratta le [[diophantine-equation|equazioni diofantee]] una famiglia alla volta, mediante scomposizione, congruenze, confronti di grandezza e discesa. Il @thm:mrdp-tenth afferma che questo è inevitabile, poiché nessun metodo unico le decide tutte.


## Altri anelli {#sec:mrdp-link-rings link=T1}

Su $\mathbb{Z}$ il problema è lo stesso che su $\mathbb{N}$, per la @sec:mrdp-problem. Su $\mathbb{Q}$, a dicembre 2026, non si conosce una risposta pubblicata dopo una revisione tra pari. Un preprint di OpenAI, datato 6 ottobre 2026, afferma che non esiste alcun algoritmo neppure su $\mathbb{Q}$ [@openai2026aa], ma questo capitolo non ne fa uso. Julia Robinson ha dimostrato che $\mathbb{Z}$ è definibile nel campo $\mathbb{Q}$ mediante una formula del primo ordine [@robinson1949], quindi la teoria del primo ordine completa di $\mathbb{Q}$ è indecidibile (@prop:ginc-robinson-q). La sua formula usa quantificatori universali, quindi non fornisce una definizione diofantea di $\mathbb{Z}$ in $\mathbb{Q}$. Sull'anello degli interi di un campo di numeri, Koymans e Pagano hanno dimostrato nel 2024 che non esiste alcun algoritmo, e ciò vale per ogni anello infinito finitamente generato su $\mathbb{Z}$ [@koymanspagano2024]. Alpöge, Bhargava, Ho e Shnidman hanno dato una dimostrazione indipendente per gli anelli degli interi [@alpogebhargavahoshnidman2025].
