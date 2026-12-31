---
title: Riepilogo
source: content/D1-discrete-mathematics/15-probability/summary.md
source_hash: "96272313"
translator: agent
reviewed_by: ""
---

- Uno spazio di probabilità finito è un insieme finito $\Omega$ con pesi $p(\omega) \ge 0$ la cui somma è 1 (@def:finite-probability-space). Un evento è un sottoinsieme $A$, e $\mathbb{P}(A)$ è la somma dei suoi pesi (@def:event). Nello spazio uniforme $\mathbb{P}(A) = \lvert A \rvert / \lvert \Omega \rvert$.
- Le regole per i complementari, le unioni e la stima dell'unione derivano dall'additività delle somme finite (@prop:dp-rules).
- La probabilità condizionata è $\mathbb{P}(A \mid B) = \mathbb{P}(A \cap B)/\mathbb{P}(B)$ (@def:conditional-probability-finite). La formula della probabilità totale (@thm:total-probability-finite) e la formula di Bayes (@thm:bayes-finite) ne derivano.
- Gli eventi sono indipendenti quando le probabilità delle loro intersezioni sono prodotti (@def:independent-events). Gli eventi relativi a coordinate diverse di uno spazio prodotto sono indipendenti (@prop:dp-product-independent).
- Una variabile aleatoria è una funzione su $\Omega$ (@def:random-variable-finite) e il suo valore atteso è la somma pesata dei suoi valori (@def:expectation-finite). Il valore atteso è lineare per tutte le variabili aleatorie (@thm:linearity-expectation-finite) e l'indicatrice di un evento ha media $\mathbb{P}(A)$ (@def:indicator-variable).
- La varianza è la distanza quadratica media dalla media (@def:variance-finite). È additiva sulle variabili aleatorie indipendenti (@prop:dp-variance-rules). La disuguaglianza di Chebyshev stima dall'alto $\mathbb{P}(\lvert X - \mu \rvert \ge t)$ con $\operatorname{Var}(X)/t^2$ (@thm:chebyshev-finite).
- Il numero di successi in $n$ prove indipendenti è binomiale, con media $nq$ e varianza $nq(1 - q)$ (@prop:dp-binomial). L'attesa di un successo ha media $1/q$.
- Con $N$ compleanni equamente probabili, un compleanno in comune diventa probabile dopo circa $\sqrt{N}$ persone, 23 per $N = 365$ (@prop:birthday). Il collezionista di figurine richiede in media $n H_n$ estrazioni (@prop:coupon-collector).
- Il metodo probabilistico: una variabile aleatoria assume un valore almeno pari alla sua media, e un conteggio con media minore di 1 qualche volta vale 0 (@prop:dp-first-moment). Così ogni grafo ha un taglio con metà dei suoi archi (@prop:large-cut), e un certo grafo su $2^{k/2}$ vertici non ha né clique né insiemi indipendenti di dimensione $k$ (@prop:dp-random-graph).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Omega$ | lo spazio campionario, l'insieme di tutti gli esiti | @sec:finite-spaces |
| $\mathbb{P}(A)$ | la probabilità dell'evento $A$, la somma dei pesi dei suoi esiti; con una barra, $\mathbb{P}(A \mid B)$ è la probabilità condizionata di $A$ dato $B$ | @sec:finite-spaces |
| $\chi_{A}$ | la funzione indicatrice di un sottoinsieme, con valore 1 sul sottoinsieme e 0 fuori da esso | @sec:expectation-finite |
| $\mathbb{E}[X]$ | il valore atteso della variabile aleatoria $X$ | @sec:expectation-finite |
| $\operatorname{Var}(X)$ | la varianza della variabile aleatoria $X$ | @sec:variance-chebyshev |
| $H_{n}$ | l'$n$-esimo numero armonico $1 + 1/2 + \dots + 1/n$ | @sec:birthdays-coupons |
