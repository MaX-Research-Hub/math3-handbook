---
title: "Media e varianza"
source: content/S21-counting-and-probability/12-binomial-distribution/04-bdi-mean.md
source_hash: "20ccb798"
translator: agent
reviewed_by: ""
---

La giocatrice della domanda iniziale realizza in media 7 canestri su 10 tiri, come ci si aspetta da $10 \cdot 0.7 = 7$. Per ricavare questa regola dalla definizione di valore atteso servirebbe la somma $\sum_k k \binom{n}{k} p^k q^{n-k}$. Il Capitolo 11 dà un modo più breve. Scriviamo il numero di successi come somma di variabili indicatrici.

## Il numero di successi come somma

Sia $X$ il numero di successi in $n$ prove di Bernoulli. Per $j = 1, \dots, n$, sia $I_j$ la [[indicator-of-event|variabile indicatrice]] dell'evento «la prova $j$ è un successo». Per ogni esito, $I_1 + I_2 + \dots + I_n$ aggiunge 1 per ogni successo e 0 per ogni insuccesso. Quindi
$$ X = I_1 + I_2 + \dots + I_n. $$
Ogni $I_j$ vale 1 con probabilità $p$ e 0 con probabilità $q$. Quindi $E(I_j) = p$ e $\operatorname{Var}(I_j) = p(1 - p)$, come nella @sec:rvr-spread.

::: theorem thm:bdi-mean (Media e varianza della distribuzione binomiale)
Se $X$ ha la distribuzione $\operatorname{Bin}(n, p)$, allora
$$ E(X) = np, \qquad \operatorname{Var}(X) = np(1 - p), \qquad \sigma = \sqrt{np(1 - p)}. $$
:::

::: proof
Per la [[linearity-of-expectation|linearità del valore atteso]] @thm:rvr-linearity,
$$ E(X) = E(I_1) + \dots + E(I_n) = p + \dots + p = np. $$
Le prove sono indipendenti, quindi due qualsiasi delle variabili indicatrici sono indipendenti. La regola che segue il @thm:rvr-independent dà allora
$$ \operatorname{Var}(X) = \operatorname{Var}(I_1) + \dots + \operatorname{Var}(I_n) = np(1 - p). $$
La deviazione standard è la radice quadrata della varianza.
:::

La dimostrazione della media non richiede l'indipendenza, ma quella della varianza sì. Le formule dipendono solo da $n$ e $p$, quindi valgono per ogni variabile aleatoria con distribuzione $\operatorname{Bin}(n, p)$.

::: example ex:bdi-check-four (Una verifica con una tabella)
Per $\operatorname{Bin}(4, \frac{1}{6})$, la tabella dell'@ex:bdi-four dà
$$ E(X) = \frac{0 \cdot 625 + 1 \cdot 500 + 2 \cdot 150 + 3 \cdot 20 + 4 \cdot 1}{1296} = \frac{864}{1296} = \frac{2}{3}, $$
e $np = 4 \cdot \frac{1}{6} = \frac{2}{3}$. Inoltre $E(X^2) = \frac{500 + 4 \cdot 150 + 9 \cdot 20 + 16}{1296} = 1$, quindi il @thm:rvr-shortcut dà $\operatorname{Var}(X) = 1 - \frac{4}{9} = \frac{5}{9}$. È proprio $np(1 - p) = 4 \cdot \frac{1}{6} \cdot \frac{5}{6} = \frac{5}{9}$.
:::

::: example ex:bdi-free-mean (I tiri liberi)
Per $n = 10$ e $p = 0.7$: $E(X) = 7$, $\operatorname{Var}(X) = 10 \cdot 0.7 \cdot 0.3 = 2.1$ e $\sigma \approx 1.45$. In circa il 70% delle partite realizza 6, 7 o 8 canestri, entro una deviazione standard dalla media.
:::

::: example ex:bdi-hundred (Cento lanci)
Lancia una moneta equilibrata 100 volte. Il numero di teste ha media 50 e deviazione standard $\sqrt{100 \cdot \frac{1}{2} \cdot \frac{1}{2}} = 5$. Sommando i termini della formula con un computer si trova $P(40 \le X \le 60) \approx 0.965$. Quindi il numero di teste è entro 2 deviazioni standard dalla media in circa 96 serie su 100 di questo tipo.
:::

## La proporzione di successi

La proporzione di successi in $n$ prove è $\frac{X}{n}$. Per la @prop:rvr-linear e la @prop:rvr-var-linear con $a = \frac{1}{n}$,
$$ E\left(\frac{X}{n}\right) = \frac{np}{n} = p, \qquad \operatorname{Var}\left(\frac{X}{n}\right) = \frac{np(1 - p)}{n^2} = \frac{p(1 - p)}{n}. $$
Quindi la deviazione standard della proporzione è $\sqrt{\frac{p(1 - p)}{n}}$. Diventa più piccola al crescere di $n$, ma lentamente: con un numero di prove quattro volte più grande si dimezza. Per una moneta equilibrata vale 0.05 con 100 lanci e 0.005 con 10 000 lanci.

::: figure fig:bdi-grow {fig=s21-bdi-grow width=0.95}
La distribuzione della proporzione di teste $\frac{X}{n}$ in $n$ lanci di una moneta equilibrata, per $n = 10$, $n = 40$ e $n = 160$. Ogni barra del grafico relativo a $n$ si trova in $\frac{k}{n}$ e ha altezza $n\,P(X = k)$, così i tre grafici hanno la stessa area. Al crescere di $n$ il grafico diventa più stretto attorno a $\frac{1}{2}$ e assume la forma di una campana.
:::

La @fig:bdi-grow mostra la proporzione per tre valori di $n$. Il grafico diventa stretto attorno a $p$. È questo il motivo per cui una lunga serie di prove può misurare $p$. Il grafico assume anche la forma di una campana, la curva normale di S22.

::: pitfall pit:bdi-due (Croce non è in ritardo)
Dopo 6 teste di fila, molti giocatori pensano che ora croce sia più probabile, perché la proporzione deve tornare a $\frac{1}{2}$. Ma le prove sono indipendenti, quindi il lancio successivo dà testa con probabilità $\frac{1}{2}$, come prima. La proporzione si avvicina a $\frac{1}{2}$ in un altro modo. Le 6 teste in più restano, ma in 1000 lanci successivi diventano una piccola parte del totale.
:::

::: check chk:bdi-mean
1. Trova la media, la varianza e la deviazione standard di $\operatorname{Bin}(50, 0.2)$.
2. Una variabile aleatoria con distribuzione binomiale ha media 6 e varianza 4.2. Trova $n$ e $p$.
3. Si lancia un dado 180 volte. Trova la media e la deviazione standard del numero di sei e della proporzione di sei.
4. Per quale $p$ la varianza $np(1 - p)$ è massima, per $n$ fissato?
:::
