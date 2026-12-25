---
title: "Collegamento: teorie degli insiemi e teorie dei tipi"
source: content/F7-type-theory/13-strength/06-tstr-sets-types.md
source_hash: "8c19f1f9"
translator: agent
reviewed_by: ""
---

Questa sezione confronta la teoria degli insiemi di F3 con la teoria dei tipi. Il resto del volume non ne dipende.

## Teorie degli insiemi e teorie dei tipi {#sec:tstr-link-f3 link=F3}

F3 enunciava gli assiomi di [[zfc|ZFC]] e costruiva la gerarchia cumulativa, gli stadi $V_\alpha$ che contengono ogni insieme (@def:cum-stage). Definiva i [[inaccessible-cardinal|cardinali inaccessibili]] (@def:cum-inaccessible) e dimostrava che $V_\kappa$ è un modello di ZFC quando $\kappa$ è inaccessibile (@thm:cum-inaccessible-model). Quindi se ZFC è coerente non può dimostrare che esiste un inaccessibile, per il @thm:inc-second, e ogni inaccessibile aggiunge forza di coerenza.

Gli universi di Lean corrispondono agli stadi con indice inaccessibile, come diceva la @sec:univ-sizes, ma solo in parte. In ZFC, l'appartenenza è una relazione tra due insiemi qualsiasi, e l'enunciato $x \in y$ può essere falso. In Lean, $a : A$ è un giudizio che il kernel verifica, e ogni termine ha un solo tipo a meno dell'uguaglianza definizionale. Un insieme può essere elemento di molti insiemi, ma un termine di `Nat` non è un termine di `Int`, e serve una coercione che ce lo porti. La gerarchia di ZFC è cumulativa per definizione, poiché $V_\alpha \subseteq V_\beta$ per $\alpha < \beta$. In Lean, `Type u` non è un sottotipo di `Type (u + 1)`, e `ULift` solleva un tipo di un livello.

Per i teoremi di Werner, il suo Teorema 20 annunciato e l'affermazione di Carneiro nella @sec:tstr-strength, i due fondamenti si intrecciano: ogni $\mathsf{ZFC}_n$ è sotto qualche $\mathrm{CIC}_m$, e ogni $\mathrm{CIC}_m$ sotto qualche $\mathsf{ZFC}_n$. Quindi nessuna delle due gerarchie, presa tutta insieme, è più forte dell'altra, e la scelta riguarda soprattutto la forma del lavoro.

La teoria degli insiemi è adatta allo studio dell'universo degli insiemi: grandi cardinali, forcing e i risultati di indipendenza di F3. La teoria dei tipi è adatta alle dimostrazioni che una macchina verifica. Mathlib usa entrambe: è scritta in teoria dei tipi, e `ZFSet` dà al suo interno un modello della teoria degli insiemi.

::: check chk:tstr-link-f3
1. Perché la gerarchia degli universi di Lean non è cumulativa nel senso di F3?
2. Una dimostrazione in ZFC usa un cardinale inaccessibile. Si può scrivere in Lean senza un nuovo assioma?
:::
