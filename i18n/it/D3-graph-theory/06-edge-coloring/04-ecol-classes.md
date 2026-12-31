---
title: Classe uno e classe due
source: content/D3-graph-theory/06-edge-coloring/04-ecol-classes.md
source_hash: "6af33fe2"
translator: agent
reviewed_by: ""
---

Per il teorema di Vizing, $\chi'(G)$ assume uno di due valori. Questo suddivide i grafi semplici in due classi.

::: definition def:ecol-class (Classe uno e classe due)
Un grafo semplice $G$ con almeno un arco è di **classe uno** se $\chi'(G) = \Delta(G)$, e di **classe due** se $\chi'(G) = \Delta(G) + 1$.
:::

::: lean def:ecol-class
:::

I grafi bipartiti sono di classe uno per il @thm:ecol-konig. Per la @prop:col-round-robin, $K_n$ è di classe uno per $n$ pari e di classe due per $n$ dispari. I cicli dispari sono di classe due. Un grafo $r$-regolare è di classe uno se e solo se ha una 1-fattorizzazione, poiché ogni classe di colore di una colorazione propria con $r$ colori è allora un accoppiamento perfetto.

## Troppi archi

Il motivo più semplice per la classe due è un conteggio. Un accoppiamento in un grafo con $n$ vertici ha al più $\lfloor n/2 \rfloor$ archi.

::: definition def:ecol-overfull (Grafo sovraccarico)
Un grafo $G$ con $n$ vertici e $m$ archi è un **grafo sovraccarico** se $m > \Delta(G) \lfloor n/2 \rfloor$.
:::

::: lean def:ecol-overfull
:::

Un grafo sovraccarico ha un numero dispari di vertici, poiché per $n$ pari la somma dei gradi dà $2m \le \Delta n$.

::: theorem thm:ecol-overfull (I grafi sovraccarichi sono di classe due) {lean="none: needs the chromatic index and a count of color classes; the proof is long"}
Sia $G$ un grafo semplice. Se $G$ ha un sottografo $H$ con $\Delta(H) = \Delta(G)$ che è sovraccarico, allora $G$ è di classe due. In particolare ogni grafo regolare con un numero dispari di vertici è di classe due.
:::

::: proof
Una colorazione propria di $G$ con $\Delta(G)$ colori si restringe a una di $H$ con $\Delta(H)$ colori. Le sue classi di colore sono $\Delta(H)$ accoppiamenti di $H$, ciascuno con al più $\lfloor n_H/2 \rfloor$ archi. Non possono coprire più di $\Delta(H) \lfloor n_H/2 \rfloor$ archi, che è meno degli archi di $H$. Per la seconda affermazione, un grafo $r$-regolare con $n$ vertici, $n$ dispari, ha $rn/2 > r(n-1)/2$ archi, quindi è sovraccarico.
:::

La @fig:ecol-overfull mostra due grafi sovraccarichi. Il secondo non è regolare.

::: figure fig:ecol-overfull {fig=d3-ecol-overfull width=0.65}
Due grafi sovraccarichi con cinque vertici, quindi gli accoppiamenti hanno al più due archi. $K_5$ ha $\Delta = 4$ e 10 archi. $K_4$ con un arco suddiviso ha $\Delta = 3$ e 7 archi.
:::

Molti grafi di classe due sono sovraccarichi o contengono un sottografo sovraccarico con lo stesso grado massimo. Il grafo di Petersen non è sovraccarico: ha $n = 10$, $\Delta = 3$ e $15 = 3 \cdot 5$ archi. Serve un argomento diverso.

## Il grafo di Petersen

Nel Capitolo 3 abbiamo promesso di dimostrare che il grafo di Petersen non ha una 1-fattorizzazione. Un grafo cubico è di classe uno se e solo se ha una 1-fattorizzazione.

::: theorem thm:ecol-petersen-class-two (Il grafo di Petersen è di classe due) {lean="none: D1 has the Petersen graph, but a check of all edge colorings with three colors by decide is too slow"}
Il grafo di Petersen $P$ ha $\chi'(P) = 4$.
:::

::: proof
Supponi che $P$ abbia una colorazione propria con tre colori. Ogni classe di colore è un accoppiamento. Ogni vertice ha grado 3 e incontra tutti e tre i colori, quindi ogni classe è un accoppiamento perfetto. L'unione di due classi è un sottografo ricoprente 2-regolare i cui cicli alternano i due colori, quindi questi cicli sono pari.

Ora prendi un sottografo ricoprente 2-regolare $Q$ di $P$. È un'unione di cicli disgiunti con 10 vertici in tutto. Il grafo di Petersen non ha cicli di lunghezza 3 o 4, poiché il suo calibro è 5 (@exr:vcol-petersen-girth). Non ha un ciclo di lunghezza 10, poiché non è hamiltoniano (@thm:ham-petersen). Un ciclo di lunghezza 6 o più lascerebbe al più 4 vertici per gli altri cicli, troppo pochi. Quindi $Q$ è formato da due cicli di lunghezza 5, che sono dispari. Ciò contraddice il primo capoverso.
:::

L'@exr:ecol-petersen-parity dà una seconda dimostrazione con un conteggio di parità. La ricerca in `examples/D3/edgecolor` conferma il risultato: `ChromaticIndex` prova tutte le colorazioni proprie dei 15 archi con tre colori e non ne trova nessuna.

## Snark

Un grafo cubico con un ponte non ha 1-fattorizzazione (@prop:fctr-bridge-no-matching), quindi è di classe due per un motivo banale. I grafi cubici di classe due senza ponti sono rari e hanno un nome.

::: definition def:ecol-snark (Snark)
Uno **snark** è un grafo cubico senza ponti che è di classe due.
:::

::: lean def:ecol-snark
:::

Il grafo di Petersen è lo snark più piccolo. Alcuni autori richiedono inoltre calibro almeno 5 e una connettività maggiore, per escludere snark costruiti in modo ovvio a partire da snark più piccoli. J. Petersen trovò il suo grafo nel 1898 a questo scopo [@petersen1898]. Mostrò che un grafo cubico senza ponti può non avere tre accoppiamenti perfetti disgiunti, benché ne abbia uno per il suo teorema (@thm:match-petersen). Per decenni si conobbero pochi snark. R. Isaacs costruì famiglie infinite nel 1975 [@isaacs1975], e M. Gardner diede agli snark questo nome nel 1976, dal mostro introvabile di una poesia di Lewis Carroll.

Per la @sec:ecol-tait, il teorema dei quattro colori afferma che nessuno snark è planare. Gli snark sono anche difficili da riconoscere.

::: theorem thm:ecol-holyer (Holyer) {lean="none: NP-completeness needs a model of computation and reductions, which Mathlib does not have"}
Il problema di decidere se un grafo cubico ha una colorazione propria con tre colori è NP-completo.
:::

I. Holyer lo dimostrò nel 1981 con una riduzione dalla soddisfacibilità [@holyer1981]. Quindi non si conosce alcun algoritmo che determini la classe di un grafo in tempo polinomiale, e non ne esiste nessuno, a meno che $P = NP$. Il teorema di Vizing dà una colorazione che usa al più un colore di troppo, e l'algoritmo di Misra-Gries la trova rapidamente. Il difficile è decidere sull'ultimo colore.

::: check chk:ecol-classes
1. La ruota $W_5$, con cinque vertici sul bordo e un mozzo, è di classe uno o di classe due? E $W_4$?
2. Dimostra che $K_{2n+1}$ privato di $n - 1$ archi qualsiasi è sovraccarico.
3. $K_4$ è sovraccarico? Di quale classe è $K_4$, e di quale classe è $K_4$ con un arco suddiviso?
:::
