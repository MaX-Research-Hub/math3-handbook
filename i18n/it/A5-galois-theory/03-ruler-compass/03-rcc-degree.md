---
title: Il criterio del grado
source: content/A5-galois-theory/03-ruler-compass/03-rcc-degree.md
source_hash: "94e19e9c"
translator: agent
reviewed_by: ""
---

Il @thm:rcc-tower descrive i numeri costruibili, ma per dimostrare che un numero non è costruibile serve un criterio che non esamini tutte le torri. Il grado su $\mathbb{Q}$ è un criterio di questo tipo.

## Teorema di Wantzel

::: theorem thm:rcc-wantzel (Teorema di Wantzel) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
Ogni numero costruibile $z$ è algebrico su $\mathbb{Q}$, e il suo grado $[\mathbb{Q}(z) : \mathbb{Q}]$ è una potenza di 2.
:::

::: proof
Per il @thm:rcc-tower esiste una torre di estensioni quadratiche $\mathbb{Q} = K_0 \subset \dots \subset K_n$ con $z \in K_n$. Per la legge della torre $[K_n : \mathbb{Q}] = 2^n$, che è finito. Quindi $z$ è algebrico, e $\mathbb{Q} \subset \mathbb{Q}(z) \subset K_n$. Per il @cor:fext-degree-divides, $[\mathbb{Q}(z) : \mathbb{Q}]$ divide $2^n$. I divisori di $2^n$ sono le potenze $2^k$ con $k \leq n$.
:::

Il teorema dà un criterio che guarda un solo numero, il grado. Per dimostrare che $z$ non è costruibile, trova il suo polinomio minimo su $\mathbb{Q}$ e verifica che il suo grado non è una potenza di 2. Serve quindi dimostrare l'irriducibilità, e in A4 abbiamo visto gli strumenti: radici razionali per il grado 2 e 3 (@thm:irrt-degree-three), il criterio di Eisenstein (@thm:irrt-eisenstein) e la riduzione modulo un primo.

## Raddoppio del cubo

::: theorem thm:rcc-cube (I polinomi di terzo grado e il cubo) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
(a) Sia $f \in \mathbb{Q}[x]$ di grado 3 senza radici in $\mathbb{Q}$. Allora nessuna radice di $f$ in $\mathbb{C}$ è costruibile.

(b) Il numero $\sqrt[3]{2}$ non è costruibile, quindi non si può raddoppiare il cubo con riga e compasso.
:::

::: proof
(a) Un polinomio di grado 3 senza radici nel proprio campo è irriducibile (@thm:irrt-degree-three). Quindi $f$, diviso per il suo coefficiente direttore, è il polinomio minimo di ciascuna delle sue radici, e ogni radice ha grado 3. Poiché 3 non è una potenza di 2, nessuna radice è costruibile per il @thm:rcc-wantzel.

(b) Il polinomio $x^3 - 2$ non ha radici razionali: per il teorema delle radici razionali una radice sarebbe una tra $\pm 1, \pm 2$, e nessuno dei loro cubi è 2. Per la (a), $\sqrt[3]{2}$ non è costruibile. Un cubo di volume 2 ha spigolo $\sqrt[3]{2}$ se il cubo dato ha spigolo 1.
:::

La @fig:rcc-cube mostra i due cubi. Lo spigolo unitario è dato, e il problema chiede di costruire lo spigolo del secondo cubo.

::: figure fig:rcc-cube {fig=a5-rcc-cube width=0.7}
Un cubo di spigolo 1 e un cubo di spigolo $\sqrt[3]{2} \approx 1{,}26$, con volume doppio. Lo spigolo $\sqrt[3]{2}$ ha grado 3 su $\mathbb{Q}$, quindi non si trova in cima a nessuna torre di estensioni quadratiche.
:::

È la dimostrazione annunciata in S16 per il @thm:cns-impossible (a). La parte (a) del @thm:rcc-cube è leggermente più forte, poiché ammette coefficienti razionali.

::: example ex:rcc-degree-examples (Quattro numeri verificati tramite il grado)
1. $\sqrt 2 + \sqrt 3$ ha grado 4 (@ex:fext-minpoly-sqrt23), una potenza di 2, ed è costruibile per la @prop:rcc-field.
2. $1 + \sqrt[3]{4}$ non è costruibile. Se lo fosse, anche $\sqrt[3]{4}$ e $\sqrt[3]{2} = \sqrt[3]{4}^2/2$ lo sarebbero.
3. $\sqrt[6]{2}$ ha come polinomio minimo $x^6 - 2$, irriducibile per il criterio di Eisenstein con $p = 2$. Il suo grado 6 non è una potenza di 2, quindi non è costruibile. Nota che 6 è pari: il criterio richiede una potenza di 2, non un numero pari.
4. La radice reale di $x^3 + x + 1$ non è costruibile, poiché il polinomio non ha radici razionali ($\pm 1$ danno 3 e $-1$).
:::

::: pitfall pit:rcc-power-not-enough (Una potenza di 2 è necessaria, non sufficiente)
Il @thm:rcc-wantzel dice che un numero costruibile ha per grado una potenza di 2. Non dice il viceversa. Esistono numeri di grado 4 che non sono costruibili, e la @sec:rcc-converse ne dà uno. Per dimostrare che un numero è costruibile, trova una torre, come nel @thm:rcc-tower.
:::

::: check chk:rcc-degree
1. $\sqrt[4]{3}$ è costruibile? E $\sqrt[5]{3}$?
2. La radice reale di $x^3 - 3x + 4$ è costruibile?
3. Un numero $z$ ha grado 12 su $\mathbb{Q}$. Può essere costruibile?
:::
