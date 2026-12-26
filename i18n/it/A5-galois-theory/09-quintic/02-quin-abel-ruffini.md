---
title: Il teorema di Abel-Ruffini
source: content/A5-galois-theory/09-quintic/02-quin-abel-ruffini.md
source_hash: "8a47256b"
translator: agent
reviewed_by: ""
---

Il gruppo del polinomio generale è $S_n$, e in A3 abbiamo dimostrato che $S_n$ è risolubile esattamente quando $n \leq 4$. Il criterio di Galois unisce i due fatti.

::: theorem thm:quin-abel-ruffini (Il teorema di Abel-Ruffini) {lean="none: Mathlib does not compute the Galois group of the general polynomial over the field of symmetric functions, and the computation is left to a later pass"}
Sia $K$ un campo di caratteristica 0 e sia $n \geq 5$. Allora il polinomio generale di grado $n$ su $K$ non è risolubile per radicali su $K(s_1, \dots, s_n)$.
:::

::: proof
Il campo $K(s_1, \dots, s_n)$ ha caratteristica 0, poiché contiene $K$. Per il @thm:quin-general-group e la discussione dopo la @def:quin-general-polynomial, il gruppo di Galois del polinomio generale su di esso è $S_n$. Per $n \geq 5$ il gruppo $S_n$ non è risolubile (@thm:solv-sn). Per il criterio di Galois (@thm:kumm-criterion), il polinomio non è risolubile per radicali.
:::

L'enunciato è il **teorema di Abel-Ruffini**. Per $n \leq 4$ lo stesso ragionamento funziona al contrario: $S_n$ è risolubile, quindi il polinomio generale è risolubile per radicali, e il Capitolo 8 ha trovato le formule.

La @fig:quin-tower-fails mostra dove una torre radicale si blocca. Una torre fornisce una catena di sottogruppi in cui ogni passo ha un quoziente abeliano. Il suo primo passo può arrivare ad $A_n$, il gruppo fisso di $\sqrt{\Delta}$, dove $\Delta = \delta^2$ con $\delta = \prod_{i<j} (t_i - t_j)$ (@exr:quin-general-discriminant). Sotto $A_n$ nessun passo è possibile. Per $n \geq 5$ il gruppo $A_n$ è semplice, quindi i suoi unici sottogruppi normali sono $1$ e $A_n$, e $A_n$ non è abeliano.

::: figure fig:quin-tower-fails {fig=a5-quin-tower-fails width=0.9}
L'equazione di quinto grado generale. A sinistra: la serie derivata di $S_5$ si ferma ad $A_5$, poiché $A_5' = A_5$; sui segmenti sono scritti gli indici. A destra: i campi corrispondenti. Il passo $E \subset E(\sqrt\Delta)$ aggiunge una radice quadrata. Il passo da $E(\sqrt\Delta)$ a $F$ ha il gruppo semplice $A_5$ di ordine 60, e nessun passo radicale corrisponde a questo gruppo.
:::

## Che cosa afferma il teorema

Una formula per radicali per l'equazione di quinto grado sarebbe un'espressione nei coefficienti $s_1, \dots, s_5$ costruita con operazioni di campo e radici. Darebbe una radice del polinomio generale di quinto grado in un'estensione radicale di $K(s_1, \dots, s_5)$. Il teorema di Abel-Ruffini afferma che un'espressione simile non esiste.

Il teorema non dice nulla, direttamente, su una singola equazione di quinto grado a coefficienti razionali. Il polinomio $x^5 - 2$ è risolubile per radicali, così come $x^5 - 5x + 12$, il cui gruppo è discusso nella @sec:quin-solvable. Il polinomio generale ha il gruppo più grande possibile, e sostituire le lettere con numeri può solo ridurlo (@pit:quin-specialize). Per dimostrare che una singola equazione di quinto grado non è risolubile, dobbiamo calcolare il suo gruppo, come fa la @sec:quin-example.

Il teorema non esclude altri metodi. Le radici di ogni polinomio a coefficienti razionali possono essere calcolate con precisione arbitraria, per esempio con il metodo di bisezione o con il metodo di Newton. Possono persino essere scritte in forma chiusa con funzioni diverse dalle radici, come spiega la @sec:quin-beyond. Il teorema riguarda un solo tipo di formula.

::: pitfall pit:quin-one-polynomial («Generale» non significa «ogni»)
«Non esiste una formula per l'equazione di quinto grado» non significa che ogni equazione di quinto grado non sia risolubile. Significa che nessuna singola espressione per radicali nei coefficienti funziona per tutte le equazioni di quinto grado. Molte equazioni di quinto grado, come $x^5 - 2$, sono risolubili per radicali.
:::

## Ruffini e Abel

Ruffini diede la prima dimostrazione nel 1799 [@ruffini1799], in un'opera di oltre 500 pagine. Contava i valori che le funzioni di cinque lettere assumono sotto le permutazioni, un ragionamento nello spirito di Lagrange. La sua dimostrazione aveva una lacuna: supponeva che ogni radicale in una formula fosse una funzione razionale delle radici (@exr:quin-ruffini1799). Abel diede una dimostrazione in un opuscolo del 1824 e colmò la lacuna nella dimostrazione completa del 1826 [@abel1826b]. Il criterio di Galois spiega entrambe le dimostrazioni, e arriva alle singole equazioni che esse non trattavano.

::: check chk:quin-abel-ruffini
1. Il polinomio generale di grado 4 su $\mathbb{Q}$ è risolubile per radicali? Quale risultato del Capitolo 8 lo afferma?
2. Indica un'equazione di quinto grado su $\mathbb{Q}$ che è risolubile per radicali, e il suo gruppo.
3. Nella @fig:quin-tower-fails, quale campo fisso appartiene ad $A_5$, e perché è un'estensione radicale di $E$?
:::
