---
title: Famiglie indicizzate di insiemi
source: content/F1-proofs/04-sets/05-indexed-families.md
source_hash: "4aa0aead"
translator: agent
reviewed_by: ""
---

L'unione di due insiemi si estende a tre insiemi, e per la @prop:sets-basic-laws le parentesi non contano nulla. Spesso abbiamo bisogno dell'unione di molti insiemi alla volta, anche di infiniti. Diamo un nome a ogni insieme con un indice, come $A_1, A_2, A_3, \dots$, e formiamo l'unione di tutti.

::: definition def:indexed-union (Unione e intersezione di una famiglia)
Sia $I$ un insieme e, per ogni $i \in I$, sia $A_i$ un insieme. Gli insiemi $A_i$ formano una **famiglia indicizzata** $(A_i)_{i \in I}$ con insieme degli indici $I$. L'unione e l'intersezione della famiglia sono
$$ \bigcup_{i \in I} A_i = \{x \mid x \in A_i \text{ per un certo } i \in I\}, \qquad \bigcap_{i \in I} A_i = \{x \mid x \in A_i \text{ per ogni } i \in I\} . $$
Per l'intersezione richiediamo che $I$ non sia vuoto.
:::

L'unione di una famiglia corrisponde al quantificatore «esiste», e l'intersezione corrisponde a «per ogni», del Capitolo 2. Quando $I = \{1, 2\}$, l'unione della famiglia è $A_1 \cup A_2$ e l'intersezione è $A_1 \cap A_2$. Quindi la definizione estende le operazioni della @sec:set-operations. Quando $I = \{1, 2, 3, \dots\}$ scriviamo anche $\bigcup_{n=1}^{\infty} A_n$ e $\bigcap_{n=1}^{\infty} A_n$. Il simbolo $\infty$ in alto dice soltanto che l'indice percorre tutti gli interi positivi.

Perché serve $I \neq \varnothing$ per l'intersezione? Se $I$ è vuoto, allora l'enunciato «$x \in A_i$ per ogni $i \in I$» è vero a vuoto per ogni oggetto $x$. L'intersezione conterrebbe allora ogni oggetto, e la @sec:russell-paradox mostra che una tale raccolta non è un insieme.

::: example ex:sets-finite-family (Una famiglia di tre insiemi)
Siano $A_1 = \{1, 2\}$, $A_2 = \{2, 3, 4\}$ e $A_3 = \{3, 4, 5, 6\}$, una famiglia con $I = \{1, 2, 3\}$. L'unione è $\{1, 2, 3, 4, 5, 6\}$. L'intersezione è vuota: nessun numero appartiene a tutti e tre gli insiemi. Eppure due insiemi consecutivi della famiglia si intersecano, poiché $A_1 \cap A_2 = \{2\}$ e $A_2 \cap A_3 = \{3, 4\}$. Per stare nell'intersezione un elemento deve superare tutte le prove.
:::

## Famiglie di intervalli

::: example ex:sets-union-intervals (Unione di intervalli)
Per $n = 2, 3, 4, \dots$ sia $A_n = (\tfrac1n, 1]$. Affermiamo che
$$ \bigcup_{n=2}^{\infty} \left(\tfrac1n, 1\right] = (0, 1] . $$
La @fig:indexed-union mostra i primi intervalli. Si estendono verso sinistra, ma non raggiungono mai 0.

Cominciamo dall'inclusione $\subseteq$. Sia $x$ nell'unione. Allora $x \in (\tfrac1n, 1]$ per un certo $n \geq 2$. Quindi $0 < \tfrac1n < x \leq 1$, e dunque $x \in (0, 1]$.

Ora l'inclusione $\supseteq$. Sia $x \in (0, 1]$. Allora $1/x$ è un numero reale positivo, ed esiste un intero $n$ con $n \geq 2$ e $n > 1/x$. Allora $\tfrac1n < x$, quindi $x \in (\tfrac1n, 1] = A_n$, e $x$ sta nell'unione. Il numero 0 non appartiene a nessun $A_n$, quindi l'unione non lo contiene.
:::

::: figure fig:indexed-union {fig=f1-indexed-union width=0.9}
Gli intervalli $A_n = (\tfrac1n, 1]$ per $n$ da 2 a 8, aperti all'estremo sinistro e chiusi in 1. La barra in basso è la loro unione su tutti gli $n \geq 2$, l'intervallo $(0, 1]$, aperto in 0.
:::

La dimostrazione ha usato un fatto sui numeri reali: per ogni numero reale $t$ esiste un intero $n > t$. Questo fatto è la proprietà archimedea. Lo conosci dalla scuola, e il volume sull'analisi lo dimostra a partire dagli assiomi di $\mathbb{R}$.

::: example ex:sets-intersection-intervals (Un'intersezione vuota)
Per $n = 1, 2, 3, \dots$ sia $B_n = (0, \tfrac1n)$. Affermiamo che
$$ \bigcap_{n=1}^{\infty} \left(0, \tfrac1n\right) = \varnothing . $$
Supponiamo che qualche $x$ stia nell'intersezione. Allora $x \in B_1$, quindi $x > 0$. Prendi un intero $n > 1/x$. Allora $\tfrac1n < x$, quindi $x \notin B_n$, e quindi $x$ non sta nell'intersezione. Questa è una contraddizione, quindi l'intersezione è vuota.
:::

La @fig:indexed-intersection mostra le barre $B_n$. Ogni numero positivo esce dalle barre a un certo punto: il numero $x = 0.3$ sta in $B_1$, $B_2$ e $B_3$, ma non in $B_4 = (0, 0.25)$. Confronta con una parte finita della famiglia. Per ogni $N$, l'intersezione $B_1 \cap \dots \cap B_N$ è $B_N = (0, \tfrac1N)$, che non è vuota. Quindi ogni parte finita della famiglia ha un'intersezione non vuota, mentre la famiglia intera ne ha una vuota.

::: figure fig:indexed-intersection {fig=f1-indexed-intersection width=0.9}
Gli intervalli $B_n = (0, \tfrac1n)$ da $n = 1$ a $7$, aperti a entrambi gli estremi. La linea tratteggiata in $x = 0.3$ incontra $B_1$, $B_2$ e $B_3$, ma non $B_4$, poiché $\tfrac14 < 0.3$. Nessun numero appartiene a tutte le barre.
:::

## Leggi di De Morgan per le famiglie

Le leggi della @sec:set-algebra si estendono alle famiglie. Ecco le leggi di De Morgan. La loro dimostrazione usa la negazione dei quantificatori del Capitolo 2 al posto delle leggi di De Morgan per «e» e «o».

::: proposition prop:sets-de-morgan-families (Leggi di De Morgan per le famiglie)
Sia $(A_i)_{i \in I}$ una famiglia di sottoinsiemi di un insieme universo $U$, con $I \neq \varnothing$. Allora
$$ \Bigl(\bigcup_{i \in I} A_i\Bigr)^{c} = \bigcap_{i \in I} A_i^{c} \quad\text{e}\quad \Bigl(\bigcap_{i \in I} A_i\Bigr)^{c} = \bigcup_{i \in I} A_i^{c} . $$
:::

::: proof
Per ogni $x \in U$, l'enunciato $x \notin \bigcup_i A_i$ significa «non (esiste un $i$ con $x \in A_i$)». Per la regola di negazione del Capitolo 2 questo equivale a «per tutti gli $i$, $x \notin A_i$», cioè $x \in \bigcap_i A_i^{c}$. La seconda legge segue nello stesso modo dalla negazione di «per ogni».
:::

::: lean prop:sets-de-morgan-families
:::

L'insieme degli indici può essere un insieme qualsiasi, non solo un insieme di interi. Per ogni numero reale $r$, la retta $L_r = \{(x, y) \in \mathbb{R}^2 \mid y = x + r\}$ è un insieme di punti, e $(L_r)_{r \in \mathbb{R}}$ è una famiglia con insieme degli indici $\mathbb{R}$. La sua unione è tutto il piano, e due rette diverse della famiglia sono disgiunte. Il Capitolo 5 mostra che una famiglia è una funzione dall'insieme degli indici agli insiemi.

::: check chk:sets-families
1. Sia $A_n = \{n, n + 1\}$ per $n \in \mathbb{N}$. Trova $\bigcup_{n \in \mathbb{N}} A_n$ e $A_3 \cap A_4$.
2. Trova $\bigcup_{n=1}^{\infty} [0, n]$ e $\bigcap_{n=1}^{\infty} [0, \tfrac1n]$.
3. Perché l'intersezione nel punto 2 non è vuota, mentre l'intersezione dell'@ex:sets-intersection-intervals è vuota?
:::
