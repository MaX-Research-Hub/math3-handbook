---
title: "La formula binomiale"
source: content/S21-counting-and-probability/12-binomial-distribution/02-bdi-formula.md
source_hash: "054595b2"
translator: agent
reviewed_by: ""
---

In 4 lanci di un dado, quanto è probabile ottenere esattamente 2 sei? La sequenza $SFFS$ ha probabilità $\frac{25}{1296}$, per l'@ex:bdi-sequence. Ma i due sei possono comparire in altre posizioni, e ogni posizione dà una sequenza diversa. Per trovare la probabilità di 2 sei, contiamo queste sequenze.

## Contare le sequenze

Una sequenza di $n$ risultati con $k$ successi è determinata dall'insieme delle $k$ posizioni dei successi. Quindi il numero di queste sequenze è il numero dei sottoinsiemi con $k$ elementi delle $n$ posizioni, cioè il [[binomial-coefficient-school|coefficiente binomiale]] $\binom{n}{k}$ della @def:cmb-combination. La @fig:bdi-sequences mostra le 16 sequenze per $n = 4$.

::: figure fig:bdi-sequences {fig=s21-bdi-sequences width=0.95}
Le 16 sequenze di 4 prove, divise in colonne secondo il numero $k$ di successi. Le colonne hanno $\binom{4}{k} = 1, 4, 6, 4, 1$ sequenze. Per un dado con il sei come successo, ogni sequenza nella colonna $k$ ha probabilità $\left(\frac{1}{6}\right)^k \left(\frac{5}{6}\right)^{4-k}$. L'ultima riga dà la probabilità totale di ogni colonna.
:::

::: theorem thm:bdi-formula (La formula binomiale)
Sia $X$ il numero di successi in $n$ prove di Bernoulli con probabilità $p$ di successo, e sia $q = 1 - p$. Allora per $k = 0, 1, \dots, n$,
$$ P(X = k) = \binom{n}{k} p^k q^{n-k}. $$
:::

::: proof
L'evento $X = k$ è l'insieme delle sequenze con $k$ successi. Ce ne sono $\binom{n}{k}$, e sequenze diverse sono esiti diversi, quindi sono eventi incompatibili. Per il @thm:bdi-sequence ciascuna ha probabilità $p^k q^{n-k}$. Sommiamo le $\binom{n}{k}$ probabilità uguali.
:::

::: definition def:bdi-binomial (Distribuzione binomiale) {lean="none: the school form of PMF.binomial for n trials with the success probability p"}
La distribuzione del @thm:bdi-formula è la **distribuzione binomiale** con parametri $n$ e $p$. La indichiamo con $\operatorname{Bin}(n, p)$, e diciamo che $X$ ha distribuzione $\operatorname{Bin}(n, p)$.
:::

::: example ex:bdi-four (Sei in quattro lanci)
Lancia un dado 4 volte, e sia $X$ il numero di sei. Allora $X$ ha distribuzione $\operatorname{Bin}(4, \frac{1}{6})$, e
$$ P(X = k) = \binom{4}{k} \frac{5^{4-k}}{6^4} = \binom{4}{k} \frac{5^{4-k}}{1296}. $$

| $k$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $P(X = k)$ | $\frac{625}{1296}$ | $\frac{500}{1296}$ | $\frac{150}{1296}$ | $\frac{20}{1296}$ | $\frac{1}{1296}$ |

I numeratori hanno somma $625 + 500 + 150 + 20 + 1 = 1296$. Due sei si ottengono con probabilità $\frac{150}{1296} \approx 0.116$, sei volte la probabilità della singola sequenza $SFFS$.
:::

::: example ex:bdi-free-throws (La domanda iniziale)
Per 10 tiri liberi con $p = 0.7$,
$$ P(X = 7) = \binom{10}{7} (0.7)^7 (0.3)^3 = 120 \cdot 0.0823543 \cdot 0.027 \approx 0.267. $$
La giocatrice realizza almeno 8 tiri con probabilità $P(X = 8) + P(X = 9) + P(X = 10) \approx 0.233 + 0.121 + 0.028 = 0.383$.
:::

## Le probabilità hanno somma 1

Il nome della distribuzione deriva dal teorema binomiale del Capitolo 5. I numeri $P(X = k)$ sono i termini dello sviluppo di $(q + p)^n$.

::: theorem thm:bdi-sum-one (Il totale è 1)
Per ogni $n \ge 1$ e ogni $p$ con $0 \le p \le 1$,
$$ \sum_{k=0}^{n} \binom{n}{k} p^k q^{n-k} = 1. $$
:::

::: proof
Poniamo $a = q$ e $b = p$ nel @thm:bnt-binomial:
$$ \sum_{k=0}^{n} \binom{n}{k} q^{n-k} p^k = (q + p)^n = 1^n = 1. $$
:::

Per $p = \frac{1}{2}$ ogni termine è $\binom{n}{k} \frac{1}{2^n}$, e il teorema dice di nuovo che la riga $n$ del triangolo di Tartaglia ha somma $2^n$, come nella @prop:bnt-row-sum.

## Almeno e al massimo

Molte domande chiedono almeno o al massimo $k$ successi. Somma i termini della formula, oppure usa la regola del complementare quando il complementare ha meno termini.

::: example ex:bdi-pepys (Sei, dodici e diciotto dadi)
Che cosa è più probabile: almeno un sei con 6 dadi, almeno due sei con 12 dadi, o almeno tre sei con 18 dadi? In ogni caso il numero medio di sei è quello richiesto. Con 6 dadi,
$$ P(X \ge 1) = 1 - \left(\frac{5}{6}\right)^6 \approx 0.665. $$
Con 12 dadi, il complementare è 0 o 1 sei:
$$ P(X \ge 2) = 1 - \left(\frac{5}{6}\right)^{12} - 12 \cdot \frac{1}{6} \left(\frac{5}{6}\right)^{11} \approx 1 - 0.112 - 0.269 = 0.619. $$
Con 18 dadi lo stesso calcolo con tre termini dà circa 0.597. Quindi la prima scommessa è la migliore. Samuel Pepys fece questa domanda a Isaac Newton, e Newton diede questa risposta [@mosteller1965].
:::

::: pitfall pit:bdi-coefficient (Il coefficiente dimenticato)
La probabilità di 2 Sei in 4 lanci non è $\left(\frac{1}{6}\right)^2 \left(\frac{5}{6}\right)^2 = \frac{25}{1296}$. Quel numero è la probabilità di una singola sequenza, come $SSFF$. L'evento «2 sei» ha $\binom{4}{2} = 6$ sequenze, quindi la sua probabilità è $\frac{150}{1296}$. Prima di usare $p^k q^{n-k}$, chiediti se le posizioni dei successi sono fissate.
:::

::: check chk:bdi-formula
1. Si lanciano cinque monete. Trova la probabilità di esattamente 3 teste, e di almeno 1 testa.
2. Un compito ha 8 domande, e uno studente conosce ciascuna risposta con probabilità 0.9, in modo indipendente. Trova la probabilità che conosca tutte e 8 le risposte, e che ne conosca almeno 7.
3. Costruisci la tabella di $\operatorname{Bin}(3, 0.4)$, e verifica che le probabilità abbiano somma 1.
4. Sviluppa $(q + p)^3$, e dimostra che i suoi quattro termini sono le quattro probabilità di $\operatorname{Bin}(3, p)$.
:::
