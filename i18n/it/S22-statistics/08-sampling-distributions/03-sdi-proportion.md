---
title: "La dispersione di una proporzione campionaria"
source: content/S22-statistics/08-sampling-distributions/03-sdi-proportion.md
source_hash: "106eb201"
translator: agent
reviewed_by: ""
---

La simulazione della Sezione 2 ha mostrato che $\hat{p}$ è centrata in $p$ e che un campione quattro volte più grande ha la metà della dispersione. In questa sezione dimostriamo entrambi i fatti. Lo strumento è una regola per la varianza di una somma di variabili casuali indipendenti.

Ricordiamo da S21 che una variabile casuale $X$ con valore atteso $\mu = E(X)$ ha varianza $\operatorname{Var}(X) = E\big((X - \mu)^2\big)$ e deviazione standard $\sqrt{\operatorname{Var}(X)}$. Se $c$ è un numero, allora $cX$ ha valore atteso $c\mu$, quindi $\operatorname{Var}(cX) = E\big((cX - c\mu)^2\big) = c^2\operatorname{Var}(X)$.

## Variabili casuali indipendenti

::: definition def:sdi-independent (Variabili casuali indipendenti)
Le variabili casuali $X_1, X_2, \ldots, X_n$ su uno stesso spazio campionario sono **variabili casuali indipendenti** se per tutti i valori $a_1, a_2, \ldots, a_n$
$$ P(X_1 = a_1 \text{ e } X_2 = a_2 \text{ e } \ldots \text{ e } X_n = a_n) = P(X_1 = a_1)P(X_2 = a_2) \cdots P(X_n = a_n) . $$
:::

Sia $X_i$ uguale a 1 quando l'estrazione numero $i$ di un campione con reinserimento ha la caratteristica, e 0 quando non ce l'ha. Le estrazioni sono prove indipendenti, quindi gli eventi «$X_1 = a_1$», ..., «$X_n = a_n$» sono indipendenti, e $X_1, \ldots, X_n$ sono variabili casuali indipendenti. Lo stesso vale per $n$ estrazioni di qualsiasi tipo, come le masse di $n$ mele estratte a sorte con reinserimento.

Se $X_1, \ldots, X_n$ sono indipendenti, allora due qualsiasi di queste variabili sono indipendenti. Per $X_1$ e $X_2$, sommiamo l'uguaglianza della definizione su tutti i valori $a_3, \ldots, a_n$. A sinistra otteniamo $P(X_1 = a_1 \text{ e } X_2 = a_2)$, perché gli eventi relativi ai valori diversi di $(a_3, \ldots, a_n)$ non si sovrappongono e insieme coprono l'evento «$X_1 = a_1$ e $X_2 = a_2$». A destra, ogni somma $\sum_{a} P(X_i = a)$ vale 1, e otteniamo $P(X_1 = a_1)P(X_2 = a_2)$.

::: lemma lem:sdi-product (Il valore atteso di un prodotto)
Se $X$ e $Y$ sono variabili casuali indipendenti con un numero finito di valori, allora $E(XY) = E(X)E(Y)$.
:::

::: proof
Raggruppiamo gli esiti dello spazio campionario secondo la coppia di valori $(X, Y) = (a, b)$. Nel gruppo della coppia $(a, b)$, il prodotto $XY$ vale $ab$, e il gruppo ha probabilità $P(X = a \text{ e } Y = b)$. Quindi
$$ E(XY) = \sum_{a}\sum_{b} ab \, P(X = a \text{ e } Y = b) = \sum_{a}\sum_{b} a P(X = a) \cdot b P(Y = b) . $$
La somma doppia è il prodotto $\left(\sum_a aP(X = a)\right)\left(\sum_b bP(Y = b)\right) = E(X)E(Y)$.
:::

::: theorem thm:sdi-variance-sum (La varianza di una somma)
Se $X_1, X_2, \ldots, X_n$ sono variabili casuali indipendenti con un numero finito di valori, allora
$$ \operatorname{Var}(X_1 + X_2 + \cdots + X_n) = \operatorname{Var}(X_1) + \operatorname{Var}(X_2) + \cdots + \operatorname{Var}(X_n) . $$
:::

::: proof
Sia $\mu_i = E(X_i)$ e $D_i = X_i - \mu_i$, così che $E(D_i) = 0$ ed $E(D_i^2) = \operatorname{Var}(X_i)$. Per la linearità del valore atteso, la somma $S = X_1 + \cdots + X_n$ ha $E(S) = \mu_1 + \cdots + \mu_n$, quindi $S - E(S) = D_1 + \cdots + D_n$. Sviluppiamo il quadrato:
$$ (D_1 + \cdots + D_n)^2 = \sum_{i} D_i^2 + \sum_{i \ne j} D_iD_j . $$
Per $i \ne j$, le variabili $D_i$ e $D_j$ sono indipendenti, perché $D_i = a - \mu_i$ esattamente quando $X_i = a$, e $X_i$ e $X_j$ sono indipendenti. Per il @lem:sdi-product, $E(D_iD_j) = E(D_i)E(D_j) = 0$. Quindi per la linearità del valore atteso
$$ \operatorname{Var}(S) = E\big((S - E(S))^2\big) = \sum_i E(D_i^2) + 0 = \sum_i \operatorname{Var}(X_i) . $$
:::

Per una somma di variabili che non sono indipendenti, la regola non vale. Sia $X$ il numero di teste in un lancio di una moneta equilibrata, e $Y = X$. Allora $\operatorname{Var}(X + Y) = \operatorname{Var}(2X) = 4\operatorname{Var}(X)$, non $2\operatorname{Var}(X)$.

## La distribuzione binomiale e la proporzione campionaria

::: corollary cor:sdi-binomial (La media e la varianza della distribuzione binomiale)
Se $X$ ha la distribuzione binomiale con parametri $n$ e $p$, allora $E(X) = np$ e $\operatorname{Var}(X) = np(1 - p)$.
:::

::: proof
Scriviamo $X = X_1 + \cdots + X_n$, dove $X_i$ vale 1 quando la prova $i$ è un successo e 0 quando è un insuccesso. Ciascun $X_i$ ha $E(X_i) = 1 \cdot p + 0 \cdot (1 - p) = p$. Poiché $X_i^2 = X_i$, anche $E(X_i^2) = p$, quindi $\operatorname{Var}(X_i) = E(X_i^2) - E(X_i)^2 = p - p^2 = p(1 - p)$. Le prove sono indipendenti, quindi le $X_i$ sono indipendenti. La rettarità del valore atteso dà $E(X) = np$, e il @thm:sdi-variance-sum dà $\operatorname{Var}(X) = np(1 - p)$.
:::

::: theorem thm:sdi-proportion (Il centro e la dispersione di una proporzione campionaria)
Sia $\hat{p}$ la proporzione campionaria di un campione casuale di dimensione $n$, estratto con reinserimento da una popolazione con proporzione $p$. Allora
$$ E(\hat{p}) = p \quad \text{e} \quad \text{la deviazione standard di } \hat{p} \text{ è } \sqrt{\frac{p(1 - p)}{n}} . $$
:::

::: proof
Per la Sezione 1, $\hat{p} = \frac{X}{n}$, dove $X$ è binomiale con parametri $n$ e $p$. Per il @cor:sdi-binomial, $E(\hat{p}) = \frac{np}{n} = p$ e
$$ \operatorname{Var}(\hat{p}) = \frac{1}{n^2}\operatorname{Var}(X) = \frac{np(1 - p)}{n^2} = \frac{p(1 - p)}{n} . $$
La deviazione standard è la radice quadrata della varianza.
:::

La prima parte afferma che $\hat{p}$ non ha distorsione: in media su tutti i campioni, coglie il bersaglio. La seconda parte misura di quanto un singolo campione, di solito, manca il bersaglio.

::: definition def:sdi-standard-error (Errore standard)
L'**errore standard** di una statistica è la deviazione standard della sua distribuzione campionaria. Lo scriviamo $\operatorname{SE}$. Per il @thm:sdi-proportion, $\operatorname{SE}(\hat{p}) = \sqrt{\frac{p(1 - p)}{n}}$.
:::

::: example ex:sdi-se-school (Di nuovo la scuola)
Per $p = 0.4$ e $n = 25$, $\operatorname{SE}(\hat{p}) = \sqrt{\frac{0.4 \cdot 0.6}{25}} = \sqrt{0.0096} \approx 0.098$. Per $n = 100$, $\operatorname{SE}(\hat{p}) = \sqrt{0.0024} \approx 0.049$. Le deviazioni standard della simulazione della Sezione 2 erano 0.095 e 0.049, vicine a questi valori.
:::

## La legge della radice quadrata

::: proposition prop:sdi-square-root (La legge della radice quadrata)
Per $p$ fissato, un campione $k^2$ volte più grande ha un errore standard $k$ volte più piccolo. In particolare, un campione quattro volte più grande dà la metà dell'errore standard.
:::

::: proof
$\sqrt{\frac{p(1 - p)}{k^2 n}} = \frac{1}{k}\sqrt{\frac{p(1 - p)}{n}}$.
:::

La @fig:sdi-sqrt mostra la legge per $p = 0.5$. Le prime centinaia di persone di un campione riducono molto l'errore. Poi ogni passo in più costa di più: per passare da un errore di 0.025 a 0.0125, un sondaggio deve interrogare 1200 persone in più.

::: figure fig:sdi-sqrt {fig=s22-sdi-sqrt width=1}
L'errore standard di $\hat{p}$ per $p = 0.5$ in funzione della dimensione $n$ del campione. Da $n = 100$ a $n = 400$ a $n = 1600$ scende da 0.05 a 0.025 a 0.0125.
:::

::: example ex:sdi-poll-se (L'errore di un sondaggio)
Un sondaggio interroga $n = 1000$ elettori, e la proporzione vera è vicina a 0.5. Allora $\operatorname{SE}(\hat{p}) \approx \sqrt{\frac{0.25}{1000}} \approx 0.0158$, circa 1.6 punti percentuali. Il fattore $p(1 - p)$ è massimo per $p = 0.5$, quindi per ogni $p$ l'errore è al massimo di circa 1.6 punti.
:::

Nota che cosa la formula non contiene: la dimensione della popolazione. Un campione casuale di 1000 elettori ha lo stesso errore standard in una città di 50 000 elettori e in un paese di 50 milioni di elettori. Questo sorprende la maggior parte delle persone. La probabilità di ciascun campione dipende dalla proporzione $p$ e da $n$, non dal numero di persone che non sono state interrogate.

::: pitfall
Un campione doppio non dà la metà dell'errore. Dà l'errore diviso per $\sqrt{2} \approx 1.41$. Per dimezzare l'errore serve un campione quattro volte più grande.
:::

::: check chk:sdi-proportion
1. Calcola $\operatorname{SE}(\hat{p})$ per $p = 0.1$ e $n = 400$.
2. Un sondaggio di 600 persone ha un errore standard di circa 0.02. Quante persone deve interrogare un sondaggio per avere un errore standard di circa 0.01?
3. Siano $X$ e $Y$ indipendenti, con $\operatorname{Var}(X) = 4$ e $\operatorname{Var}(Y) = 9$. Calcola $\operatorname{Var}(X + Y)$ e la deviazione standard di $X + Y$. La deviazione standard di $X + Y$ è uguale a $2 + 3$?
:::
