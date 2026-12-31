---
title: Simmetrie e teorema di Noether
source: content/C8-classical-mechanics/05-symmetry-noether/index.md
source_hash: "985e72b5"
translator: agent
reviewed_by: ""
---

Un punto si muove in un campo di forza che non cambia quando si trasla l'intero campo lungo l'asse $z$. Allora $mz'$, la componente $z$ della quantità di moto, conserva il suo valore durante ogni moto. Se il campo non cambia sotto rotazioni attorno all'asse $z$, il momento angolare rispetto a questo asse è costante. La @fig:symn-opening mostra tutti e due i casi.

::: figure fig:symn-opening {fig=c8-symn-opening width=1.0}
(a) Un campo la cui energia potenziale dipende solo da $x$, disegnato con le sue linee di livello. Non cambia sotto traslazioni lungo $z$, e $mz'$ è la stessa in ogni punto del moto. (b) Un campo che non cambia sotto rotazioni attorno all'origine. Qui il momento angolare $M$ è costante. I punti indicano la partenza.
:::

Il Capitolo 1 ha dimostrato queste leggi una alla volta, ognuna con il suo calcolo. Questo capitolo presenta un unico teorema che le comprende tutte. Emmy Noether lo pubblicò nel 1918. Se un gruppo a un parametro di applicazioni dello spazio delle configurazioni lascia invariata la lagrangiana, allora una certa funzione su $TQ$ è costante lungo ogni moto. Il teorema dà una formula per questa funzione. Per un gruppo più grande, le costanti si raggruppano in un'unica applicazione, l'applicazione momento.

Una costante del moto non è solo una verifica di un calcolo: riduce un grado di libertà. Il pendolo sferico ha due coordinate e, dopo aver usato la sua simmetria, diventa un problema su una retta. Il capitolo mostra anche i limiti del metodo. Alcune simmetrie delle equazioni danno leggi di scala al posto di costanti. E nessuna simmetria dello spazio dà il vettore di Runge-Lenz.

## Obiettivi

Dopo questo capitolo potrai:

- trovare le coordinate cicliche di una lagrangiana e scegliere coordinate che ne rendano una ciclica;
- sollevare un'applicazione di $Q$ a $TQ$ e decidere se è una simmetria di un sistema lagrangiano;
- enunciare e dimostrare il teorema di Noether e calcolare l'integrale di una data simmetria;
- calcolare l'applicazione momento di un'azione di gruppo e spiegare perché è il momento angolare per il gruppo delle rotazioni;
- elencare le dieci costanti del problema di $N$ punti e indicare quale ipotesi le produce;
- vedere l'energia come l'integrale associato alle traslazioni nel tempo;
- ridurre un sistema mediante una coordinata ciclica con la funzione di Routh;
- trovare come i periodi cambiano con le dimensioni di un'orbita e usare il teorema del viriale.

## Prerequisiti

Da G4 ti servono il [[tangent-bundle|fibrato tangente]] (la @def:tgt-tangent-bundle), la regola della catena (il @thm:tgt-chain-rule), i flussi (il @thm:vff-integral-curves) e il Capitolo 12: [[smooth-group-action|azioni lisce]] (la @def:lgp-smooth-action), i sottogruppi a un parametro (la @def:lgp-one-parameter-subgroup), l'applicazione esponenziale (il @thm:lgp-exponential) e l'algebra di $SO(3)$ (la @prop:lgp-so3-cross). Da N4 ti servono i [[first-integral|primi integrali]] (la @def:exu-first-integral) e il metodo di Runge-Kutta (l'@alg:foe-rk4). Da questo volume ti servono la quantità di moto, il momento angolare e il problema di Keplero del Capitolo 1, e il Capitolo 2: i sistemi lagrangiani (la @def:lagm-lagrangian-system), la funzione energia (la @def:lagm-energy-function) e i sistemi di riferimento rotanti (la @prop:lagm-rotating-frame). Puoi leggere questo capitolo prima o dopo il Capitolo 3.
