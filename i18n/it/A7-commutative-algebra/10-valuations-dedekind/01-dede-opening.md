---
title: Due scomposizioni di 6
source: content/A7-commutative-algebra/10-valuations-dedekind/01-dede-opening.md
source_hash: "974612a2"
translator: agent
reviewed_by: ""
---

In A4, nell'anello $A = \mathbb{Z}[\sqrt{-5}]$, abbiamo trovato che
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}) , $$ {#eq:dede-six}
con quattro fattori irriducibili, e né $2$ né $3$ è associato a $1 \pm \sqrt{-5}$ (@prop:ufd-sqrt-minus-five). Ricordiamo gli ideali che stanno dietro questa equazione, poi li esaminiamo un primo alla volta.

## Quattro fattori ideali

Sia $P = (2, 1 + \sqrt{-5})$, $Q = (3, 1 + \sqrt{-5})$ e $Q' = (3, 1 - \sqrt{-5})$. Come insiemi di numeri (@exr:ufd-3-sqrt-minus-five),
$$ P = \{a + b\sqrt{-5} : a \equiv b \bmod 2\}, \quad Q = \{a + b\sqrt{-5} : a \equiv b \bmod 3\}, \quad Q' = \{a + b\sqrt{-5} : a \equiv -b \bmod 3\} . $$
Hanno indice $2$, $3$ e $3$ in $A$. Quindi i quozienti sono i campi $\mathbb{F}_2$, $\mathbb{F}_3$ e $\mathbb{F}_3$, e i tre ideali sono massimali. Per l'@ex:ufd-ideal-factorization,
$$ (2) = P^2, \qquad (3) = QQ', \qquad (1 + \sqrt{-5}) = PQ, \qquad (1 - \sqrt{-5}) = PQ' . $$ {#eq:dede-four-products}
I due membri dell'@eq:dede-six danno lo stesso prodotto di ideali, $(6) = P^2QQ'$, solo raggruppato in due modi, come $(P^2)(QQ')$ e come $(PQ)(PQ')$. Nessuno tra $P$, $Q$, $Q'$ è principale. La norma di un generatore di $P$ dividerebbe $N(2) = 4$ e $N(1 + \sqrt{-5}) = 6$. Per $Q$ e $Q'$ dividerebbe $N(3) = 9$ e $6$. Non può essere $1$, poiché gli ideali non sono $A$. Quindi sarebbe $2$ o $3$, ma nessun elemento di $A$ ha norma $a^2 + 5b^2$ uguale a $2$ o $3$. Perciò nessuno dei tre può comparire in una scomposizione di numeri.

## Un primo alla volta

Localizziamo in $P$. In $A_P$ il numero $3$ è invertibile, poiché $3 \notin P$. Quindi
$$ 2 = \frac{(1 + \sqrt{-5})(1 - \sqrt{-5})}{3} $$
è un multiplo di $\pi = 1 + \sqrt{-5}$ in $A_P$. L'ideale $PA_P$ è generato da $2$ e $\pi$, dunque $PA_P = (\pi)$. L'ideale $P$ non è generato da un solo elemento, ma lo diventa dopo la localizzazione. Possiamo andare oltre:
$$ \pi^2 = -4 + 2\sqrt{-5} = 2(-2 + \sqrt{-5}) , $$
e $-2 + \sqrt{-5} \notin P$ è un elemento invertibile di $A_P$. Quindi $2$ è il prodotto di $\pi^2$ per un elemento invertibile, e $1 - \sqrt{-5} = 2 - \pi$ è il prodotto di $\pi$ per un elemento invertibile. Ogni numero ha un esponente in $P$. Lo stesso vale in $Q$ e $Q'$, e gli esponenti coincidono con l'@eq:dede-four-products.

| Esponente in | $2$ | $3$ | $1 + \sqrt{-5}$ | $1 - \sqrt{-5}$ | $6$ |
| --- | --- | --- | --- | --- | --- |
| $P$ | 2 | 0 | 1 | 1 | 2 |
| $Q$ | 0 | 1 | 1 | 0 | 1 |
| $Q'$ | 0 | 1 | 0 | 1 | 1 |

La colonna di $6$ è la somma delle colonne di $2$ e $3$, e anche la somma delle colonne di $1 + \sqrt{-5}$ e $1 - \sqrt{-5}$. Questa tabella contiene il programma del capitolo. Un esponente in un primo è una valutazione, e la @sec:dede-valuation studia gli anelli definiti dalle valutazioni. Gli anelli con esponenti interi sono l'oggetto della @sec:dede-dvr. La @sec:dede-dedekind e la @sec:dede-fractional mettono insieme gli esponenti in tutti i primi e dimostrano che determinano un ideale. La @sec:dede-class-group si chiede quali tabelle provengono da numeri.

::: check chk:dede-opening
1. Trova la colonna di $\sqrt{-5}$ e la colonna di $1 + 2\sqrt{-5}$ nella tabella.
2. Quale ideale ha la colonna $(1, 1, 1)$ ed esponente $0$ in tutti gli altri primi? È principale?
3. Dimostra che $QA_Q$ è generato da $1 + \sqrt{-5}$.
:::
