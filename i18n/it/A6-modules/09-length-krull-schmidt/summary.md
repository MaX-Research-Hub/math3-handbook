---
title: Riepilogo
source: content/A6-modules/09-length-krull-schmidt/summary.md
source_hash: "fa0df997"
translator: agent
reviewed_by: ""
---

- Un modulo è artiniano quando ogni catena discendente di sottomoduli si arresta (@def:flen-artinian-module). $\mathbb{Z}$ è noetheriano e non artiniano, e $\mathbb{Z}(p^\infty)$ è artiniano e non noetheriano (@prop:flen-prufer). Entrambe le condizioni passano a sottomoduli, quozienti ed estensioni (@prop:flen-extension).
- Un anello può essere noetheriano solo da un lato (@prop:flen-left-not-right). Le algebre di dimensione finita su un campo, e $M_n(D)$ su un anello a divisione, sono noetheriane e artiniane da entrambi i lati.
- Due serie di composizione qualsiasi di un modulo sono equivalenti (@thm:flen-jordan-holder). Un modulo ha lunghezza finita esattamente quando è noetheriano e artiniano (@thm:flen-finite-length).
- La lunghezza è additiva sulle successioni esatte brevi (@thm:flen-length-additive). Su un dominio a ideali principali, $\ell(R/(a))$ per $a \neq 0$ è il numero di fattori primi di $a$, contati con molteplicità (@prop:flen-zn-length), e $\ell(D^n) = n$ su un anello a divisione (@prop:flen-vector-space). L'@alg:flen-length calcola la lunghezza di un gruppo abeliano finito.
- Per un endomorfismo $f$ di un modulo di lunghezza finita, $M = \ker f^n \oplus f^n(M)$ per $n$ sufficientemente grande (@thm:flen-fitting), e l'@alg:flen-fitting trova la scomposizione di una matrice con i ranghi. Su un modulo indecomponibile di lunghezza finita ogni endomorfismo è nilpotente o invertibile (@cor:flen-nilpotent-or-unit).
- Un anello è locale quando i suoi elementi non invertibili sono chiusi per addizione (@def:flen-local-ring), e allora formano l'unico ideale sinistro massimale (@prop:flen-local-ideal). Un modulo di lunghezza finita è indecomponibile esattamente quando il suo anello degli endomorfismi è locale (@thm:flen-local-endomorphisms).
- Un modulo di lunghezza finita è somma diretta di moduli indecomponibili, unica a meno dell'ordine e di isomorfismi (@thm:flen-krull-schmidt). Su $k[x]$ gli addendi sono i $k[x]/(p^e)$ (@prop:flen-kx-indecomposable), e questo dà l'unicità della forma di Jordan. Senza lunghezza finita la scomposizione non è necessariamente unica: $I \oplus J \cong R \oplus R$ su $\mathbb{Z}[\sqrt{-5}]$ (@prop:flen-ks-fails).
