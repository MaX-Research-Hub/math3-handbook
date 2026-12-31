---
title: Riepilogo
source: content/G13-schemes/05-properties-of-morphisms/summary.md
source_hash: "fd1b76e9"
translator: agent
reviewed_by: ""
---

- Le proprietà di questo capitolo sono locali sul codominio, quindi un solo ricoprimento affine basta per verificarle (@lem:mph-communication, @thm:mph-affine-local). Sono preservate dalla composizione e per tutte tranne quasifinito dimostriamo che sono preservate dal cambio di base.
- Di tipo finito significa quasicompatto e con un numero finito di generatori sui pezzi affini (@def:mph-finite-type). Su uno schema noetheriano questo coincide con di presentazione finita.
- L'immagine di un insieme costruibile mediante un morfismo di tipo finito verso uno schema noetheriano è costruibile (@thm:mph-chevalley). Se la fibra generica non è vuota, l'immagine contiene un aperto non vuoto (@cor:mph-generic-image).
- Finito significa finitamente generato come modulo. Un morfismo finito è chiuso e le sue fibre sono finite (@prop:mph-finite-closed). Finito è intero insieme a di tipo finito.
- Su uno schema di tipo finito su un campo o su $\mathbb{Z}$, un punto è chiuso esattamente quando il suo campo residuo è un'estensione finita del campo, oppure è un campo finito. I punti chiusi sono densi in ogni chiuso (@prop:mph-closed-points).
- Su un campo, $\dim X$ è il grado di trascendenza del campo delle funzioni, e $\dim Z + \operatorname{codim}(Z, X) = \dim X$ per $X$ irriducibile (@prop:mph-dimension).
- La dimensione della fibra per $x$ può aumentare solo su un chiuso del dominio (@thm:mph-fibre-dimension).
- La suriettività, la finitezza e l'essere isomorfismo si propagano dalla fibra generica a un aperto della base (@prop:mph-spreading).
- Ogni schema integro ammette una normalizzazione. È finita per gli schemi di tipo finito su un campo e per gli ordini nei campi di numeri (@thm:mph-normalization).
- Un morfismo separato e quasifinito verso uno schema noetheriano è la composizione di un'immersione aperta seguita da un morfismo finito (@thm:mph-zariski, non dimostrato qui).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $f^{-1}(V) \to V$ | la restrizione di $f$ a un aperto $V$ del codominio | @sec:mph-permanence |
| $N_d$ | il numero di punti chiusi di grado $d$ su un campo finito | @sec:mph-closed-points |
| $\dim X$ | la dimensione di uno schema | @sec:mph-dimension |
| $\operatorname{codim}(Z, X)$ | la codimensione di un sottoinsieme chiuso irriducibile | @sec:mph-dimension |
| $\dim_x X$ | la massima dimensione di una componente che contiene $x$ | @sec:mph-dimension |
| $X_\eta$ | la fibra generica di uno schema $X$ su uno schema integro con punto generico $\eta$ | @sec:mph-spreading |
| $f_\eta$ | il morfismo che $f$ induce sulle fibre generiche | @sec:mph-spreading |
| $X_V$ | la controimmagine di un aperto $V$ della base in $X$ | @sec:mph-spreading |
| $f_V$ | la restrizione di $f$ alle controimmagini di un aperto $V$ della base | @sec:mph-spreading |
