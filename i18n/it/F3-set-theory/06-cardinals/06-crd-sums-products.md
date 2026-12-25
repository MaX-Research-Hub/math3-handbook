---
title: Unioni e prodotti di famiglie
source: content/F3-set-theory/06-cardinals/06-crd-sums-products.md
source_hash: "2f97fcda"
translator: agent
reviewed_by: ""
---

La somma e il prodotto di due cardinali si estendono a qualsiasi famiglia di cardinali. La somma di una famiglia è la cardinalità di un'unione disgiunta, e un prodotto è la cardinalità di un prodotto di insiemi. Questa sezione li usa per limitare la cardinalità di un'unione e mostra dove entra in gioco l'assioma della scelta.

## Somme e prodotti di famiglie

Sia $(\kappa_i)_{i \in I}$ una famiglia di cardinali, indicizzata da un insieme $I$, come nel Capitolo 2.

::: definition def:crd-family-sum (Somma e prodotto di una famiglia)
La somma e il prodotto di una famiglia $(\kappa_i)_{i \in I}$ di cardinali sono

$$
\sum_{i \in I} \kappa_i = \Bigl|\bigcup_{i \in I} \kappa_i \times \{i\}\Bigr|, \qquad \prod_{i \in I} \kappa_i = \Bigl|\prod_{i \in I} \kappa_i\Bigr|.
$$

Nel prodotto a destra, $\prod_{i \in I} \kappa_i$ è l'insieme delle funzioni $f$ su $I$ tali che $f(i) \in \kappa_i$ per ogni $i$.
:::

::: lean def:crd-family-sum
:::

Per $I = \{0, 1\}$ si ottengono $\kappa_0 + \kappa_1$ e $\kappa_0 \cdot \kappa_1$. Se ogni $\kappa_i$ è lo stesso cardinale $\kappa$, allora la somma è $|I \times \kappa| = |I| \cdot \kappa$ e il prodotto è $\kappa^{|I|}$. Il prodotto di una famiglia di insiemi non vuoti è non vuoto per l'assioma della scelta, la @def:zfc-choice. Quindi un prodotto di cardinali non nulli è non nullo.

::: proposition prop:crd-sum-sup (La cardinalità di una somma)
Sia $(\kappa_i)_{i \in I}$ una famiglia di cardinali non nulli, con $I$ o qualche $\kappa_i$ infinito. Sia $\kappa = \sup_{i \in I} \kappa_i$. Allora

$$
\sum_{i \in I} \kappa_i = |I| \cdot \kappa = \max(|I|, \kappa).
$$
:::

::: proof
Ogni $\kappa_i \times \{i\}$ è un sottoinsieme di $\kappa \times I$, quindi la somma è al più $|I| \cdot \kappa$. Nella direzione opposta, la somma è almeno $|I|$, tramite l'iniezione $i \mapsto (0, i)$, e almeno ogni $\kappa_i$. Quindi è almeno $\max(|I|, \kappa_i)$ per ogni $i$. L'estremo superiore di un insieme di cardinali è un cardinale. È l'elemento massimo dell'insieme, oppure è l'estremo superiore di infiniti aleph, che è un aleph per la @prop:crd-alephs. Quindi la somma è almeno $\max(|I|, \kappa)$. Per la @prop:crd-max, $\max(|I|, \kappa) = |I| \cdot \kappa$.
:::

::: lean prop:crd-sum-sup
:::

## La cardinalità di un'unione

Un'unione non è per forza disgiunta e quindi può solo essere più piccola di un'unione disgiunta. Per dimostrarlo serve l'assioma della scelta.

::: theorem thm:crd-union-bound (La cardinalità di un'unione)
Sia $(A_i)_{i \in I}$ una famiglia di insiemi, con $|A_i| \le \kappa$ per ogni $i \in I$. Allora

$$
\Bigl|\bigcup_{i \in I} A_i\Bigr| \le |I| \cdot \kappa.
$$
:::

::: proof
Togliamo gli insiemi $A_i$ vuoti, che non aggiungono nulla. Per ogni $i$, l'insieme $S_i$ delle applicazioni da $\kappa$ su $A_i$ è non vuoto, poiché $0 < |A_i| \le \kappa$. Per l'assioma della scelta esiste una funzione $i \mapsto f_i$ con $f_i \in S_i$ per ogni $i$.

L'applicazione $F(i, \xi) = f_i(\xi)$ manda $I \times \kappa$ sull'unione $U$. Con un buon ordinamento su $I \times \kappa$, mandiamo ogni $u \in U$ alla coppia minima $p$ tale che $F(p) = u$. Questa applicazione da $U$ a $I \times \kappa$ è iniettiva, quindi $|U| \le |I \times \kappa| = |I| \cdot \kappa$.
:::

::: lean thm:crd-union-bound
:::

La @fig:crd-union-bound rappresenta la dimostrazione per un'infinità numerabile di insiemi numerabili. La scelta avviene nel primo passo. Ogni $A_i$ ammette molte enumerazioni e il teorema ne richiede una per ogni $i$ contemporaneamente. F1 ha fatto la stessa scelta nella @prop:card-countable-union, e l'@rem:card-axiom-of-choice lo ha segnalato. Senza scelta, ZF non dimostra il caso numerabile [@jech2003]. Il Capitolo 7 dimostra di nuovo il teorema, con il lemma di Zorn.

::: figure fig:crd-union-bound {fig=f3-crd-union-bound width=0.6}
L'unione di un'infinità numerabile di insiemi numerabili, come griglia. La riga $n$ elenca l'insieme $A_n$ tramite un'enumerazione $f_n$, e il punto nella riga $n$ e colonna $k$ è $f_n(k)$. Gli anelli segnano il passo che richiede la scelta: si fissa un'enumerazione $f_n$ per ogni riga contemporaneamente.
:::

## Il cardinale $\aleph_\omega$

Gli aleph $\aleph_0 < \aleph_1 < \aleph_2 < \dots$ hanno estremo superiore $\aleph_\omega$, per il caso 3 della @def:crd-aleph. Come insieme, $\omega_\omega$ è l'unione degli insiemi $\omega_n$ per $n < \omega$. Quindi un insieme di cardinalità $\aleph_\omega$ è l'unione di un'infinità numerabile di insiemi più piccoli.

Per la @prop:crd-sum-sup, $\sum_{n < \omega} \aleph_n = \aleph_0 \cdot \aleph_\omega = \aleph_\omega$. Nessun $\aleph_n$ con $n \ge 1$ finito ha questa proprietà. Se $\aleph_{n + 1}$ fosse l'unione di un'infinità numerabile di insiemi di cardinalità al più $\aleph_n$, allora la stima per l'unione darebbe cardinalità al più $\aleph_0 \cdot \aleph_n = \aleph_n$, il che è falso. Il Capitolo 8 dà a questa differenza i nomi «regolare» e «singolare». I cardinali $\aleph_{n + 1}$ sono regolari, mentre $\aleph_\omega$ è singolare, con cofinalità $\aleph_0$.

::: example ex:crd-product-naturals (Un prodotto di numeri naturali)
Il prodotto $\prod_{n \ge 1} n = 1 \cdot 2 \cdot 3 \cdots$ è la cardinalità dell'insieme delle successioni $(a_1, a_2, \dots)$ con $a_n < n$. Ogni fattore da $n = 2$ in poi è almeno $2$, quindi il prodotto è almeno $\prod_{n \ge 2} 2 = 2^{\aleph_0}$. Ogni fattore è al più $\aleph_0$, quindi il prodotto è al più $\aleph_0^{\aleph_0} = 2^{\aleph_0}$. Dunque è $\mathfrak{c}$.
:::

::: check chk:crd-sums-products
1. Calcola $\sum_{n < \omega} n$ e $\sum_{n < \omega} \aleph_1$.
2. Dove la dimostrazione del @thm:crd-union-bound usa l'assioma della scelta?
3. Dimostra che $\prod_{n < \omega} 2 = 2^{\aleph_0}$.
:::
