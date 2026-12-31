---
title: Riepilogo
source: content/D1-discrete-mathematics/09-graphs/summary.md
source_hash: "e6925a03"
translator: agent
reviewed_by: ""
---

- Un grafo è un modello: conserva gli oggetti e i legami tra essi e dimentica il resto. Un multigrafo può avere più archi tra due vertici, e il ragionamento di parità di Eulero risolve il problema dei ponti di Königsberg.
- Un grafo semplice $G = (V, E)$ è un insieme finito $V$ di vertici insieme a un insieme $E$ di 2-sottoinsiemi di $V$, gli archi (@def:simple-graph). Il grado di un vertice è il numero dei suoi vicini (@def:degree).
- Il lemma delle strette di mano: i gradi hanno somma $2m$ (@thm:handshake), quindi il numero di vertici di grado dispari è pari (@thm:odd-degree-even). Il criterio di Havel-Hakimi stabilisce se una lista è la sequenza dei gradi di un grafo (@thm:graph-havel-hakimi, @alg:havel-hakimi).
- I grafi speciali $K_n$, $P_n$, $C_n$, $K_{p,q}$, $Q_d$ e il grafo di Petersen servono come esempi e controesempi. Un grafo è bipartito quando i suoi vertici si dividono in due lati e ogni arco va da un lato all'altro (@def:bipartite-graph).
- Un sottografo conserva alcuni vertici e archi (@def:subgraph). Il sottografo indotto $G[S]$ conserva tutti gli archi interni a $S$ (@def:induced-subgraph). Il complementare $\overline{G}$ ha esattamente le coppie che $G$ non ha, quindi i gradi diventano $n - 1 - \deg v$ (@def:complement-graph).
- Un isomorfismo è una biiezione dei vertici che trasforma archi in archi e non archi in non archi (@def:graph-isomorphism). Per dimostrare che due grafi non sono isomorfi, trova un invariante che differisce (@prop:isomorphism-invariants). Esistono $2^{\binom{n}{2}}$ grafi etichettati su $n$ vertici.
- Un programma archivia un grafo mediante liste di adiacenza, con $n + 2m$ voci, oppure mediante una tabella con $n^2$ celle. Il tipo grafo di `examples/D1/graphs` usa liste (@alg:graph-type). In termini di A1, le potenze della tabella di adiacenza contano le passeggiate.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $V(G)$ | l'insieme dei vertici di un grafo $G$ | @sec:simple-graphs |
| $E(G)$ | l'insieme degli archi di un grafo $G$ | @sec:simple-graphs |
| $N(v)$ | l'intorno di un vertice $v$, l'insieme dei suoi vicini | @sec:simple-graphs |
| $\deg(v)$ | il grado di un vertice, il numero degli archi che lo contengono | @sec:simple-graphs |
| $\delta(G)$ | il grado minimo di un vertice di un grafo $G$ | @sec:simple-graphs |
| $\Delta(G)$ | il grado massimo di un vertice di un grafo $G$ | @sec:simple-graphs |
| $K_n$ | il grafo completo su $n$ vertici | @sec:special-graphs |
| $P_n$ | il grafo cammino con $n$ vertici | @sec:special-graphs |
| $C_n$ | il grafo ciclo con $n$ vertici | @sec:special-graphs |
| $K_{p,q}$ | il grafo bipartito completo con lati di $p$ e $q$ vertici | @sec:special-graphs |
| $Q_d$ | l'ipercubo di dimensione $d$, il grafo sulle parole binarie di lunghezza $d$ | @sec:special-graphs |
| $G[S]$ | il sottografo di $G$ indotto da un insieme $S$ di vertici | @sec:subgraphs-complements |
| $\overline{G}$ | il complementare di un grafo $G$ | @sec:subgraphs-complements |
| $G \cong H$ | due grafi sono isomorfi | @sec:isomorphism |
