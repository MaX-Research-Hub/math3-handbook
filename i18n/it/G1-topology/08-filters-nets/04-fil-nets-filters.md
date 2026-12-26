---
title: Reti e filtri sono un'unica teoria
source: content/G1-topology/08-filters-nets/04-fil-nets-filters.md
source_hash: "3d8cf271"
translator: agent
reviewed_by: ""
---

Nelle ultime due sezioni abbiamo dimostrato due volte gli stessi teoremi. Questa sezione mostra perché: ogni rete dà un filtro, ogni filtro dà una rete, e le due hanno gli stessi limiti e gli stessi punti di accumulazione.

*Il filtro di una rete.* Sia $(x_d)_{d \in D}$ una rete in $X$. Le sue *code* sono gli insiemi $T_d = \{ x_e : e \ge d \}$. Non sono vuote e, se $f$ è un maggiorante di $d$ e $d'$, allora $T_d \cap T_{d'} \supseteq T_f$. Quindi le code formano una base di filtro, e il suo filtro è il *filtro delle code* della rete. Un insieme $A$ ne fa parte esattamente quando $A$ contiene una coda, cioè quando la rete è definitivamente in $A$. La @fig:fil-tails mostra le code di una successione nel piano.

::: figure fig:fil-tails {fig=g1-fil-tails width=0.85}
Le code della successione $x_n = (1/n) (\cos n, \sin n)$, che avvitandosi tende all'origine. Le code $T_1$, $T_3$ e $T_6$ sono disegnate in colori via via più scuri dall'esterno verso l'interno, ognuna con il suo inviluppo convesso. Ogni coda contiene la successiva, e ogni disco centrato nell'origine contiene una coda; il disco tratteggiato contiene $T_6$.
:::

*La rete di un filtro.* Sia $\mathcal{F}$ un filtro su $X$. Sia $D_{\mathcal{F}}$ l'insieme delle coppie $(x, A)$ con $A \in \mathcal{F}$ e $x \in A$, e poni $(x, A) \le (y, B)$ quando $B \subseteq A$. Questa relazione è riflessiva e transitiva. Due coppie $(x, A)$ e $(y, B)$ hanno un maggiorante $(z, A \cap B)$, per ogni $z$ nell'insieme $A \cap B$, che non è vuoto. Quindi $D_{\mathcal{F}}$ è un insieme diretto. La *rete di* $\mathcal{F}$ è la rete $x_{(x, A)} = x$ indicata da $D_{\mathcal{F}}$. Un indice è fatto di un punto e di un insieme grande che lo contiene, e negli indici che vengono dopo l'insieme è più piccolo.

::: theorem thm:fil-nets-filters (Reti e filtri)
1. Una rete converge a $x$ esattamente quando il suo filtro delle code converge a $x$, e $x$ è un punto di accumulazione della rete esattamente quando è un punto di accumulazione del suo filtro delle code.
2. Il filtro delle code della rete di un filtro $\mathcal{F}$ è $\mathcal{F}$.
3. Un filtro converge a $x$ esattamente quando la sua rete converge a $x$, e le due hanno gli stessi punti di accumulazione.
4. Il filtro delle code di una sottorete contiene il filtro delle code della rete.
:::

::: proof
1. La rete converge a $x$ quando è definitivamente in ogni $N \in \mathcal{N}(x)$, cioè quando ogni $N$ è nel filtro delle code. La rete ha $x$ come punto di accumulazione quando ogni $N$ incontra ogni coda $T_d$. Ogni elemento del filtro contiene una coda, quindi questo vale esattamente quando ogni $N$ incontra ogni elemento del filtro.

2. La coda della rete di $\mathcal{F}$ nell'indice $(x, A)$ è l'insieme dei punti $y$ con $y \in B \subseteq A$ per qualche $B \in \mathcal{F}$. Con $B = A$, è $A$. Quindi le code sono esattamente gli elementi di $\mathcal{F}$, e generano $\mathcal{F}$.

3. Questo segue dalle parti 1 e 2.

4. Questo è l'@exr:fil-nets-filters-proof.
:::

::: lean thm:fil-nets-filters
:::

Quindi i due linguaggi dicono le stesse cose, e ogni teorema in uno ha una dimostrazione nell'altro. La @fig:fil-correspondence disegna i due passaggi. Andare dai filtri alle reti e tornare dà lo stesso filtro, per la parte 2. Andare dalle reti ai filtri e tornare dà una nuova rete, con nuovi indici, che ha lo stesso filtro delle code e quindi gli stessi limiti.

::: figure fig:fil-correspondence {fig=g1-fil-correspondence width=0.9}
I due passaggi tra reti e filtri. Una rete va al suo filtro delle code, e un filtro va alla sua rete, indicizzata dalle coppie $(x, A)$ con $x \in A \in \mathcal{F}$. Dai filtri alle reti e ritorno si torna allo stesso filtro. Dalle reti ai filtri e ritorno si trova una rete con lo stesso filtro delle code.
:::

La tabella mette a confronto i due linguaggi, per una rete $(x_d)_{d \in D}$ e il suo filtro delle code $\mathcal{F}$.

| Reti | Filtri |
| --- | --- |
| la rete è definitivamente in $A$ | $A \in \mathcal{F}$ |
| la rete è frequentemente in $A$ | $A$ incontra ogni elemento di $\mathcal{F}$ |
| $x_d \to x$ | $\mathcal{N}(x) \subseteq \mathcal{F}$ |
| $x$ è un punto di accumulazione | $x \in \overline{A}$ per ogni $A \in \mathcal{F}$ |
| una sottorete | un filtro più fine |
| la rete $(f(x_d))$ | il filtro immagine $f(\mathcal{F})$ |
| una rete universale (@sec:fil-ultrafilters) | un ultrafiltro |

Ogni linguaggio ha i suoi vantaggi. Le reti assomigliano a successioni, quindi una dimostrazione di N3 spesso diventa una dimostrazione con reti quando $n$ si legge come $d$. I filtri sono sottoinsiemi di $\mathcal{P}(X)$, quindi i filtri su $X$ formano un insieme, ordinato per inclusione, e il lemma di Zorn ne trova di massimali. Le reti in $X$ non formano un insieme, poiché i loro insiemi di indici possono essere grandi quanto si vuole. I filtri richiedono anche meno scelte: il @thm:fil-closure-nets sceglie un punto in ogni intorno, mentre la parte 1 del @thm:fil-closure-filters non sceglie niente. Per questi motivi Bourbaki, e più tardi Mathlib, hanno adottato i filtri come linguaggio dei limiti, mentre molti analisti usano le reti.

::: check chk:fil-nets-filters
1. Qual è il filtro delle code della rete $(\alpha)_{\alpha < \omega_1}$ in $[0, \omega_1]$? Converge?
2. Trova il filtro delle code di una rete che è costante da un certo indice in poi, con valore $a$.
3. Sia $\mathcal{F} = \mathcal{N}(0)$ in $\mathbb{R}$. Scrivi un indice della rete di $\mathcal{F}$ che viene dopo l'indice $(1, (-2, 2))$.
:::
