---
title: Funzioni su insiemi aperti
source: content/F6-category-theory/12-sheaves/01-shv-opening.md
source_hash: "4974166b"
translator: agent
reviewed_by: ""
---

Questa sezione esamina le funzioni definite sugli aperti di $\mathbb{R}$ e si chiede quando le funzioni definite sui pezzi di un ricoprimento provengono da un'unica funzione sull'unione. La risposta dipende dalla classe di funzioni, e il resto del capitolo la trasforma in una definizione.

## Restrizione e incollamento

Per un aperto $U \subseteq \mathbb{R}$, sia $C(U)$ l'insieme delle applicazioni continue $U \to \mathbb{R}$. Quando $V \subseteq U$ è aperto, ogni $f \in C(U)$ ha la restrizione $f|_V \in C(V)$. Restringere a $U$ stesso non cambia nulla, e per $W \subseteq V \subseteq U$ restringere prima a $V$ e poi a $W$ equivale a restringere direttamente a $W$.

Sia $U$ l'unione degli insiemi aperti $U_i$ e siano $f_i \in C(U_i)$ funzioni tali che
$$ f_i|_{U_i \cap U_j} = f_j|_{U_i \cap U_j} \quad \text{per ogni } i, j . $$ {#eq:shv-compatible}
Allora esiste un unico $f \in C(U)$ con $f|_{U_i} = f_i$ per ogni $i$. Per $x \in U$ scegliamo un $i$ con $x \in U_i$ e poniamo $f(x) = f_i(x)$, e l'@eq:shv-compatible dice che la scelta di $i$ non conta. La funzione $f$ è continua: per un aperto $W \subseteq \mathbb{R}$, la controimmagine $f^{-1}(W)$ è l'unione degli insiemi $f_i^{-1}(W)$, e ciascuno di essi è aperto in $U_i$, quindi in $\mathbb{R}$. È l'unica funzione con questa proprietà, poiché il suo valore in ogni punto è determinato.

La parte sinistra della @fig:shv-opening mostra la funzione $x^2$ su $(-2, 1)$ e una funzione $g$ su $(-1, 2)$ che coincide con $x^2$ fino a $1$ e con la retta tangente $2x - 1$ dopo $1$. Coincidono su $(-1, 1)$, quindi si incollano in un'unica applicazione continua su $(-2, 2)$.

## Altre tre specie di funzioni

Gli stessi due passi, restrizione e incollamento, hanno senso per altre specie di funzioni. Si comportano però in modo diverso.

::: example ex:shv-four-kinds (Funzioni derivabili, limitate e costanti)
1. *Funzioni derivabili.* Sia $D(U)$ l'insieme delle funzioni derivabili $U \to \mathbb{R}$ (@def:derivative). La derivata in $x$ dipende solo dai valori della funzione vicino a $x$, quindi le funzioni $f_i \in D(U_i)$ che soddisfano l'@eq:shv-compatible si incollano in una funzione derivabile su $U$. La funzione $g$ della @fig:shv-opening è derivabile in $1$, poiché entrambe le espressioni hanno derivata $2$ in quel punto, così $f$ e $g$ si incollano in una funzione derivabile su $(-2, 2)$.
2. *Funzioni limitate.* Sia $B(U)$ l'insieme delle applicazioni continue limitate su $U$. La restrizione di una funzione limitata è limitata. Ma la parte destra della @fig:shv-opening mostra le restrizioni della funzione $x$ agli intervalli $(n - 1, n + 1)$ per $n \in \mathbb{Z}$. Ciascuna restrizione è limitata da $|n| + 1$, e due di esse coincidono sulla loro intersezione, eppure l'unica funzione in cui si incollano è $x$, che non è limitata su $\mathbb{R}$.
3. *Funzioni costanti.* Sia $K(U)$ l'insieme delle funzioni costanti $U \to \mathbb{R}$. Su $U = (0, 1) \cup (2, 3)$, la costante $0$ su $(0, 1)$ e la costante $1$ su $(2, 3)$ coincidono sull'intersezione vuota, ma nessuna funzione costante su $U$ si restringe a entrambe. La funzione in cui si incollano è *localmente costante*: ogni punto ha un intorno aperto su cui è costante.
:::

In ciascuna delle tre specie, una funzione su $U$ è ancora determinata dalle sue restrizioni ai pezzi di un ricoprimento, poiché è una funzione. Ciò che può fallire è l'esistenza della funzione incollata all'interno della specie.

## Condizioni locali e globali

Si dice che una condizione sulle funzioni è *locale* se una funzione $f$ su $U$ la soddisfa ogni volta che ogni punto di $U$ ha un intorno aperto $V \subseteq U$ tale che $f|_V$ la soddisfa. Continuità, derivabilità e costanza locale sono condizioni locali. La limitatezza e la costanza non lo sono, poiché riguardano tutti i valori insieme. Le funzioni con una condizione locale si incollano, con lo stesso ragionamento usato per $C(U)$: la funzione incollata soddisfa la condizione vicino a ogni punto.

Una questione affine chiede un oggetto che esiste vicino a ogni punto ma non su tutto lo spazio. Sia $p \colon \mathbb{R} \to S^1$ l'applicazione che avvolge la retta attorno alla circonferenza, $p(t) = (\cos 2 \pi t, \sin 2 \pi t)$. Su ogni arco aperto $A \ne S^1$ esistono applicazioni continue $s \colon A \to \mathbb{R}$ con $p \circ s = 1_A$, i rami dell'angolo diviso per $2 \pi$. Due rami che coincidono in un punto di un arco coincidono su tutto l'arco, e così i rami si incollano lungo intersezioni connesse. Eppure non esiste un'applicazione continua $s \colon S^1 \to \mathbb{R}$ con $p \circ s = 1_{S^1}$. La @sec:shv-etale torna su questa applicazione.

Il capitolo rende precise queste osservazioni. Un prefascio (@sec:shv-presheaves) registra gli insiemi $C(U)$, $D(U)$, $B(U)$ o $K(U)$ con le loro restrizioni, e un fascio (@sec:shv-sheaves) è un prefascio in cui l'incollamento funziona sempre. La questione del capitolo è quali dati locali si incollano in dati globali, e come correggere un prefascio in cui ciò non avviene.

::: check chk:shv-opening
1. Sia $P(U)$ l'insieme delle applicazioni continue $U \to \mathbb{R}$ a valori strettamente positivi. Le funzioni $f_i \in P(U_i)$ che soddisfano l'@eq:shv-compatible si incollano in una funzione di $P(U)$?
2. Quante funzioni localmente costanti $(0, 1) \cup (2, 3) \cup (4, 5) \to \{0, 1\}$ esistono, e quante di esse sono costanti?
3. Dimostra che le applicazioni continue limitate si incollano lungo ogni ricoprimento formato da un numero finito di aperti.
:::
