---
title: Aritmetica degli ordinali e forma normale di Cantor
source: content/F3-set-theory/05-ordinal-arithmetic/index.md
source_hash: "9ed41bf4"
translator: agent
reviewed_by: ""
---

Parti dal numero 4 e scrivilo in base 2, come $2^2$. Ora sostituisci ogni 2 con un 3: ottieni $3^3 = 27$, e sottrai 1. Ottieni 26. Scrivi 26 in base 3, sostituisci ogni 3 con un 4 e sottrai di nuovo 1. I numeri crescono rapidamente: 4, 26, 41, 60, 83, 109 e così via. Eppure alla fine la successione raggiunge 0. La dimostrazione di questo fatto associa un ordinale a ogni numero, e gli ordinali decrescono a ogni passo. La @fig:oar-opening mostra i primi termini.

::: figure fig:oar-opening {fig=f3-oar-opening width=0.95}
La successione di Goodstein che parte da 4. Il pannello sinistro dà i primi valori, su scala logaritmica; crescono molto a lungo. Il pannello destro dà l'ordinale di ogni termine, letto dalla stessa notazione con $\omega$ al posto della base. Gli ordinali decrescono a ogni passo, e una successione discendente di ordinali è finita.
:::

Per far funzionare questa dimostrazione, devi sapere sommare, moltiplicare ed elevare a potenza ordinali. Questo capitolo definisce le tre operazioni per ricorsione transfinita e mostra che ciascuna ha anche un significato in termini di ordini. Una somma mette un buon ordinamento dopo un altro, e un prodotto mette in fila copie di un buon ordinamento. Valgono molte delle leggi dei numeri naturali, ma non tutte: $1 + \omega = \omega$, mentre $\omega + 1$ è più grande di $\omega$. Poi il capitolo scrive ogni ordinale in una forma normale, la forma normale di Cantor, che è una notazione in base $\omega$. Gli ordinali minori di $\varepsilon_0$ hanno forme normali che sono alberi finiti, e un programma può confrontarli, sommarli e moltiplicarli. Le ultime sezioni dimostrano il teorema di Goodstein ed enunciano gli stessi fatti in Lean.

## Obiettivi

Dopo questo capitolo saprai:

- sommare, moltiplicare ed elevare a potenza ordinali, sia tramite la ricorsione sia come tipi d'ordine;
- riconoscere quali leggi dell'aritmetica valgono per gli ordinali, e fornire un controesempio per ogni legge che non vale;
- dividere un ordinale per un ordinale non nullo con resto;
- scrivere un ordinale in forma normale di Cantor, e confrontare, sommare e moltiplicare ordinali in quella forma, a mano e con l'@alg:oar-compare, l'@alg:oar-add e l'@alg:oar-mul;
- descrivere $\varepsilon_0$ come il più piccolo ordinale $\varepsilon$ tale che $\omega^\varepsilon = \varepsilon$;
- dimostrare che ogni successione di Goodstein raggiunge 0;
- leggere gli enunciati di Mathlib `Ordinal.one_add_omega0`, `Ordinal.div_add_mod` e `Ordinal.CNF`.

## Prerequisiti

Ti servono gli ordinali del Capitolo 3: i buoni ordinamenti e i loro tipi d'ordine (@def:wo-order-type), l'ordine degli ordinali e l'estremo superiore di un insieme di ordinali (@prop:wo-sup), e gli ordinali successori e limite (@prop:wo-three-kinds). Ti servono l'induzione e la ricorsione transfinita del Capitolo 4 (@thm:tfr-induction, @thm:tfr-recursion), con le funzioni normali e i loro punti fissi (@def:tfr-normal, @thm:tfr-fixed-point). La Sezione 5.8 usa il Lean del Capitolo 12 di F1 e della Sezione 3.8.
