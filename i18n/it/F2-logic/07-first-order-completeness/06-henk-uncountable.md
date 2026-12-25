---
title: Linguaggi di qualsiasi dimensione
source: content/F2-logic/07-first-order-completeness/06-henk-uncountable.md
source_hash: "d600dd2b"
translator: agent
reviewed_by: ""
---

## Il lemma di Zorn al posto della lista {#sec:henk-uncountable-link link=A2}

Questa sezione collega il capitolo al [[zorns-lemma|lemma di Zorn]] di A2 (@thm:fld-zorn), e il resto del libro non ne dipende. Finora il linguaggio $\mathcal{L}$ era numerabile. Ciò è stato usato una volta, nel @thm:henk-lindenbaum, per mettere gli enunciati di $\mathcal{L}^{+}$ in una lista. Linguaggi di qualsiasi dimensione si incontrano nella pratica. Il Capitolo 8 aggiunge una nuova costante per ogni elemento di una struttura, e la struttura può essere più che numerabile.

Esamina gli altri passi per un linguaggio $\mathcal{L}$ di qualsiasi dimensione. Il linguaggio dei testimoni $\mathcal{L}^{+}$ e l'insieme $W$ degli assiomi dei testimoni sono definiti come nella @def:henk-witness, con una nuova costante per ogni enunciato $\exists x \, \varphi$ di ogni stadio. La dimostrazione del @thm:henk-witness-conservative prende un numero finito di assiomi dei testimoni alla volta e non usa la dimensione del linguaggio. Il modello dei termini, la @prop:henk-well-defined e il @thm:henk-truth-lemma non usano nemmeno loro una lista di enunciati. Quindi solo il lemma di Lindenbaum deve cambiare, e il lemma di Zorn sostituisce la lista, come nell'ultima sezione del Capitolo 4.

::: proposition prop:henk-any-language (Completezza per un linguaggio qualsiasi)
Sia $\mathcal{L}$ un linguaggio di qualsiasi dimensione. Ogni teoria coerente $T$ in $\mathcal{L}$ è contenuta in una teoria di Henkin coerente massimale in $\mathcal{L}^{+}$. Quindi $T$ ha un modello e, per ogni formula $\varphi$ di $\mathcal{L}$, $T \models \varphi$ implica $T \vdash \varphi$.
:::

::: proof
Sia $P$ l'insieme delle teorie coerenti in $\mathcal{L}^{+}$ che contengono $T \cup W$, ordinato per $\subseteq$. Non è vuoto, poiché $T \cup W \in P$ per il @thm:henk-witness-conservative. Sia $C$ una [[chain-in-order|catena]] non vuota in $P$ (@def:fld-chain) e sia $U$ l'unione dei suoi elementi. Una derivazione di $\bot$ da $U$ avrebbe un numero finito di ipotesi aperte. Ognuna appartiene a un elemento di $C$ e, poiché $C$ è una catena, uno di questi elementi le contiene tutte. Quell'elemento sarebbe incoerente. Quindi $U \in P$ e $U$ è un maggiorante di $C$. Per il lemma di Zorn, $P$ ha un elemento massimale $T^{*}$. Se $T^{*} \cup \{\sigma\}$ fosse coerente per un enunciato $\sigma \notin T^{*}$, sarebbe un elemento più grande di $P$. Quindi $T^{*}$ è coerente massimale ed è una teoria di Henkin, poiché $W \subseteq T^{*}$. Il resto è la dimostrazione del @thm:henk-model-existence e del @thm:henk-completeness, con questo $T^{*}$ al posto di quello del @thm:henk-lindenbaum.
:::

La dimostrazione non richiede una lista, ma usa il lemma di Zorn, che è una forma dell'assioma della scelta. Per un linguaggio numerabile, la lista del @lem:henk-formulas-countable faceva tutte le scelte secondo una regola, e nessuna forma di scelta era necessaria.

La dimensione del modello segue quella del linguaggio. Il suo universo è l'immagine dell'insieme dei termini chiusi di $\mathcal{L}^{+}$, e questi sono stringhe finite di simboli. Se $\mathcal{L}$ è infinito, l'insieme delle stringhe finite di simboli di $\mathcal{L}$ ha la stessa dimensione di $\mathcal{L}$, e ogni stadio di $\mathcal{L}^{+}$ aggiunge al massimo tante costanti. Quindi il modello dei termini ha al massimo $|\mathcal{L}| + \aleph_0$ elementi, dove $|\mathcal{L}| + \aleph_0$ è la più grande delle due dimensioni $|\mathcal{L}|$ e $\aleph_0$. Il fatto sulle stringhe è un teorema dell'aritmetica cardinale, che questo volume non dimostra. F3, *Teoria degli insiemi*, lo dimostra, e il Capitolo 8 usa il limite.
