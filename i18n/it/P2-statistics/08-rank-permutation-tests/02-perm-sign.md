---
title: Il test dei segni
source: content/P2-statistics/08-rank-permutation-tests/02-perm-sign.md
source_hash: "5ec74101"
translator: agent
reviewed_by: ""
---

Il test più semplice di questo capitolo conta i segni. Verifica una [[median|mediana]], richiede solo una legge continua e, invertendolo, dà un intervallo di confidenza per la mediana a partire da due [[sample-order-statistic|statistiche d'ordine]] (@def:desc-order-statistics).

## Il test

Siano $X_1, \dots, X_n$ un campione i.i.d. da una legge continua $F$ con mediana $m$, quindi $F(m) = \frac12$. Per verificare l'ipotesi $H_0 : m = m_0$, conta i valori maggiori di $m_0$:
$$ S = \#\{i : X_i > m_0\} . $$
Sotto $H_0$ ogni $X_i$ è maggiore di $m_0$ con probabilità $\frac12$, in modo indipendente, quindi $S$ ha la [[binomial-distribution|legge binomiale]] $\operatorname{Bin}(n, \frac12)$ (@def:binomial). La legge non dipende da $F$.

::: definition def:perm-sign-test (Test dei segni)
Il **test dei segni** per $H_0 : m = m_0$ rifiuta per valori di $S$ lontani da $\frac n2$. Per un conteggio osservato $s$, con $K \sim \operatorname{Bin}(n, \frac12)$, il suo [[p-value|valore p]] bilaterale è
$$ p = \min\bigl(1, \, 2 \min\{P(K \le s), P(K \ge s)\}\bigr) . $$
I valori uguali a $m_0$ vengono esclusi e $n$ è il numero di valori rimasti.
:::

::: lean def:perm-sign-test
:::

Una legge continua dà valori uguali a $m_0$ con probabilità 0, ma i dati arrotondati li contengono, e di solito si escludono.

::: example ex:perm-sleep-sign (I dati sul sonno)
Le dieci differenze dei dati sul sonno (@ex:desc-sleep-data) sono 1.2, 2.4, 1.3, 1.3, 0.0, 1.0, 1.8, 0.8, 4.6 e 1.4 ore. Il farmaco cambia la mediana del sonno, $m_0 = 0$? Un valore è 0 e viene escluso. Tutti gli altri nove sono positivi, quindi $s = 9$ con $n = 9$, e
$$ p = 2 \, P(K \ge 9) = 2 \cdot 2^{-9} = 0.0039 . $$
Il [[t-test|test t]] del Capitolo 6 (@prop:hyt-t-test) usa $\bar x = 1.58$ e $s/\sqrt{n} = 0.389$, quindi $t = 4.06$ con 9 gradi di libertà e $p = 0.0028$. Il test dei segni usa meno dati, solo i segni, e comunque rifiuta al livello 0.01.
:::

Uno dei più antichi ragionamenti di questo tipo mai stampati è un test dei segni. In ognuno degli 82 anni dal 1629 al 1710, i registri di Londra mostrano più maschi nati di femmine. Se ogni anno fosse il lancio di una moneta equilibrata, questo avrebbe probabilità $2^{-82} \approx 2 \times 10^{-25}$, e Arbuthnot concluse che il caso non poteva spiegarlo [@arbuthnot1710].

Per $n$ grande la legge binomiale è vicina a quella normale, e $P(K \le s) \approx \Phi\bigl((s + \frac12 - \frac n2)/\frac{\sqrt n}{2}\bigr)$ con la correzione di continuità della @prop:normal-approximation-binomial.

La @fig:perm-sign mostra la legge sotto l'ipotesi nulla per $n = 20$. Il test che rifiuta quando $S \le 5$ o $S \ge 15$ ha livello $2 \, P(K \le 5) = 0.041$. Aggiungendo 6 e 14 alla [[rejection-region|regione critica]] si ottiene il livello 0.115. Nessuna regione ha esattamente livello 0.05.

::: figure fig:perm-sign {fig=p2-perm-sign width=0.68}
La legge sotto l'ipotesi nulla $\operatorname{Bin}(20, \frac12)$ del conteggio dei segni. Le barre scure, $S \le 5$ e $S \ge 15$, formano la regione critica del test al livello 0.041.
:::

::: pitfall pit:perm-discrete-level (Una legge discreta ha pochi livelli)
Un test basato su una statistica discreta può raggiungere solo pochi livelli. Se chiedi il livello 0.05, il test dei segni con $n = 20$ lavora a 0.041, e con $n = 9$ i livelli vicini a 0.05 sono 0.039 e 0.180. Riporta il livello esatto, oppure il valore p, e non dichiarare 0.05 quando il test non lo ha.
:::

## Un intervallo di confidenza per la mediana

Inverti il test: l'insieme dei $m_0$ che il test dei segni non rifiuta è un intervallo tra due statistiche d'ordine.

::: proposition prop:perm-sign-interval (Un intervallo per la mediana)
Siano $X_1, \dots, X_n$ un campione i.i.d. da una legge continua con mediana $m$, sia $K \sim \operatorname{Bin}(n, \frac12)$ e sia $1 \le k \le \frac n2$. Allora
$$ P\bigl(X_{(k)} \le m \le X_{(n+1-k)}\bigr) = 1 - 2 \, P(K \le k - 1) . $$
:::

::: proof
L'intervallo manca $m$ a sinistra quando $X_{(k)} > m$, e questo succede quando meno di $k$ valori sono minori o uguali a $m$. Il numero di valori minori o uguali a $m$ è $\operatorname{Bin}(n, F(m)) = \operatorname{Bin}(n, \frac12)$, quindi questo ha probabilità $P(K \le k - 1)$. L'intervallo manca $m$ a destra quando $X_{(n+1-k)} < m$, e questo succede quando meno di $k$ valori sono maggiori o uguali a $m$. Poiché $P(X_i \ge m) = \frac12$ per una legge continua, questo ha la stessa probabilità. I due eventi sono disgiunti, perché $X_{(k)} \le X_{(n+1-k)}$. Quindi l'intervallo manca $m$ con probabilità $2 \, P(K \le k - 1)$.
:::

::: lean prop:perm-sign-interval
:::

La [[coverage-probability|probabilità di copertura]] (@def:cint-coverage) è la stessa per ogni legge continua, e possiamo calcolarla esattamente per ogni $n$.

::: example ex:perm-sleep-median (Il guadagno mediano nel sonno)
Le differenze del sonno ordinate sono 0.0, 0.8, 1.0, 1.2, 1.3, 1.3, 1.4, 1.8, 2.4, 4.6. Con $n = 10$ e $k = 2$, $P(K \le 1) = \frac{11}{1024}$, quindi $[x_{(2)}, x_{(9)}] = [0.8, 2.4]$ è un intervallo per la mediana con confidenza $1 - \frac{22}{1024} = 0.979$. Con $k = 3$, $P(K \le 2) = \frac{56}{1024}$, e $[1.0, 1.8]$ ha confidenza 0.891. Nessuna coppia di statistiche d'ordine dà esattamente 0.95.
:::

::: check chk:perm-sign
1. Su 12 misure accoppiate, 10 differenze sono positive e 2 negative. Trova il valore p bilaterale del test dei segni.
2. Per $n = 5$, qual è la confidenza di $[X_{(1)}, X_{(5)}]$ come intervallo per la mediana?
3. Perché il test dei segni per $m_0 = 0$ sui dati sul sonno usa $n = 9$ e non $n = 10$?
:::
