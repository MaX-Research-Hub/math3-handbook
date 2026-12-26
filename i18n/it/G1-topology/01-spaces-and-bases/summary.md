---
title: Riepilogo
source: content/G1-topology/01-spaces-and-bases/summary.md
source_hash: "d910d490"
translator: agent
reviewed_by: ""
---

- Una topologia su $X$ è una famiglia di insiemi, gli insiemi aperti, che contiene $\varnothing$ e $X$ ed è chiusa per unioni e intersezioni finite (@def:tsp-topology). Gli insiemi aperti di uno spazio metrico formano una topologia. Le topologie discreta, indiscreta, cofinita e conumerabile e lo spazio di Sierpiński sono altri esempi, e molte non vengono da nessuna metrica.
- Un insieme è chiuso quando il suo complementare è aperto. La chiusura è il più piccolo insieme chiuso che contiene un insieme dato, l'interno è il più grande insieme aperto che ci sta dentro, e il bordo è la loro differenza. Un punto appartiene alla chiusura esattamente quando ogni intorno aperto lo incontra (@prop:tsp-closure-limit-points).
- La chiusura è un operatore di chiusura di Kuratowski, e ogni operatore di questo tipo viene da una sola topologia (@thm:tsp-closure-axioms). Chiusura e complementazione producono al più 14 insiemi a partire da uno (@thm:tsp-fourteen).
- Un insieme è aperto esattamente quando è un intorno di ognuno dei suoi punti. Il limite di una successione può non essere unico, e nella topologia conumerabile le successioni non bastano a trovare la chiusura (@prop:tsp-cocountable-sequences).
- Una base genera una topologia i cui insiemi aperti sono le unioni di insiemi della base (@thm:tsp-basis-criterion). Le basi confrontano le topologie (@prop:tsp-finer-bases): la retta di Sorgenfrey è strettamente più fine di $\mathbb{R}$.
- Una topologia finita è determinata dagli insiemi aperti minimi $U_x$. Un programma conta 209 527 topologie su sei punti (@alg:tsp-count).
- Ogni famiglia di insiemi è una sottobase di una topologia (@prop:tsp-subbasis-generates). Le semirette aperte di un ordine totale danno la topologia d'ordine, come su $\mathbb{R}$, sul quadrato ordinato e su $[0, \omega_1)$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{T}$ | una topologia su un insieme $X$, la famiglia dei suoi insiemi aperti | @sec:tsp-axioms |
| $\overline{A}$ | la chiusura di un insieme $A$ di uno spazio topologico | @sec:tsp-closed |
| $\operatorname{int} A$ | l'interno di un insieme $A$ di uno spazio topologico | @sec:tsp-closed |
| $\partial A$ | il bordo di un insieme $A$ di uno spazio topologico | @sec:tsp-closed |
| $\mathbb{R}_{\ell}$ | la retta di Sorgenfrey, la retta reale con gli intervalli semiaperti $[a, b)$ come base | @sec:tsp-bases |
