---
title: Funzioni generatrici dei momenti e limiti
source: content/P1-probability/11-central-limit-theorem/04-clt-mgf-continuity.md
source_hash: "21c9f995"
translator: agent
reviewed_by: ""
---

La dimostrazione di de Moivre e Laplace usava le probabilità binomiali esatte. Per una somma di variabili generali, la legge di $S_n$ è una convoluzione di $n$ leggi e non c'è una formula semplice. Il Capitolo 9 ha dato uno strumento che trasforma una somma di variabili indipendenti in un prodotto: la funzione generatrice dei momenti $M_X(t) = \mathbb{E}[e^{tX}]$ (@def:mgf), con $M_{X+Y} = M_X M_Y$ per $X$ e $Y$ indipendenti (@thm:mgf-sum-independent). Un prodotto di $n$ fattori uguali è una potenza, e le potenze hanno limiti che possiamo calcolare. Quello che manca è un teorema che trasforma la convergenza delle funzioni generatrici dei momenti in convergenza in distribuzione.

## Il teorema di continuità

::: theorem thm:mgf-continuity (Teorema di continuità per le funzioni generatrici dei momenti)
Siano $Z, Z_1, Z_2, \ldots$ variabili aleatorie e sia $t_0 > 0$. Supponi che $M_Z(t)$ e ogni $M_{Z_n}(t)$ siano finiti per $|t| < t_0$, e che
$$ M_{Z_n}(t) \to M_Z(t) \quad \text{per ogni } t \in (-t_0, t_0) . $$
Allora $Z_n \xrightarrow{d} Z$.
:::

::: lean thm:mgf-continuity
:::

La dimostrazione richiede un teorema di compattezza per le funzioni di ripartizione, il teorema di selezione di Helly, e si trova nel Volume P3. Curtiss la diede nel 1942 [@curtiss1942] e il libro di Billingsley contiene una dimostrazione completa [@billingsley1995]. Descriviamo le sue due idee.

1. Nessuna massa sfugge. Fissa $0 < s < t_0$. Per la disuguaglianza di Markov applicata a $e^{sZ_n}$ e a $e^{-sZ_n}$,
$$ \mathbb{P}(|Z_n| \ge a) \le e^{-sa} \big(M_{Z_n}(s) + M_{Z_n}(-s)\big) . $$
La parentesi converge, quindi è limitata in $n$. Quindi $\mathbb{P}(|Z_n| \ge a)$ è piccola per $a$ grande, uniformemente in $n$.
2. Tutti i limiti sono uguali. Il teorema di Helly dà, per ogni sottosuccessione dei $Z_n$, un'altra sottosuccessione che converge in distribuzione a una qualche variabile $W$. Il Passo 1 mostra che $W$ è una variabile aleatoria propria, senza massa in $\pm\infty$, e che $M_W = M_Z$ in un intorno di 0. Per il teorema di unicità delle funzioni generatrici dei momenti (@thm:mgf-uniqueness), $W$ ha la legge di $Z$. Se una successione di numeri ha la proprietà che ogni sottosuccessione possiede un'altra sottosuccessione con limite $L$, allora la successione stessa tende a $L$. Applica questo a $F_{Z_n}(x)$ in ogni punto di continuità $x$ di $F_Z$.

Il teorema vale anche con la funzione caratteristica $\mathbb{E}[e^{itX}]$ al posto della funzione generatrice dei momenti, e in questo caso non serve nessuna condizione di finitezza. Questa versione è il teorema di continuità di Lévy, e la @sec:clt-general la usa.

## Un limite di potenze

La funzione generatrice dei momenti di una somma di $n$ variabili indipendenti e identicamente distribuite è una potenza $n$-esima. Il suo limite segue da una piccola estensione della @prop:elem-exp-limit.

::: lemma lem:clt-exp-limit (Potenze con una base mobile)
Siano $c_n$ numeri reali con $c_n \to c$. Allora $\big(1 + \frac{c_n}{n}\big)^n \to e^c$.
:::

::: proof
Per $n$ grande si ha $|c_n| < \frac n2$, quindi $1 + \frac{c_n}{n} > \frac12$ e il logaritmo è definito. Per $|y| \le \frac12$, lo sviluppo di Taylor di $\ln(1 + y)$ dà $|\ln(1 + y) - y| \le y^2$. Con $y = \frac{c_n}{n}$,
$$ \Big| n \ln\Big(1 + \frac{c_n}{n}\Big) - c_n \Big| \le \frac{c_n^2}{n} \to 0 , $$
perché $c_n$ è limitato. Quindi $n \ln(1 + \frac{c_n}{n}) \to c$, e la funzione esponenziale è continua.
:::

::: lean lem:clt-exp-limit
:::

La maggiorazione $|\ln(1 + y) - y| \le y^2$ per $|y| \le \frac12$ segue dalla serie $\ln(1 + y) - y = -\frac{y^2}{2} + \frac{y^3}{3} - \cdots$. I suoi termini dopo il primo hanno valore assoluto al più $\frac{y^2}{2}(|y| + |y|^2 + \cdots) \le \frac{y^2}{2}$.

## Due esempi

::: example ex:clt-poisson-normal (Una variabile di Poisson con media grande)
Sia $X_\lambda$ una variabile di Poisson di media $\lambda$ (@def:poisson), e sia $Z_\lambda = \frac{X_\lambda - \lambda}{\sqrt\lambda}$. La funzione generatrice dei momenti di $X_\lambda$ è $\exp(\lambda(e^t - 1))$, quindi
$$ \ln M_{Z_\lambda}(t) = -t\sqrt\lambda + \lambda\big(e^{t/\sqrt\lambda} - 1\big) = -t\sqrt\lambda + \lambda\Big(\frac{t}{\sqrt\lambda} + \frac{t^2}{2\lambda} + \frac{t^3}{6\lambda^{3/2}} + \cdots\Big) = \frac{t^2}{2} + \frac{t^3}{6\sqrt\lambda} + \cdots . $$
Per $\lambda \to \infty$, il secondo membro tende a $\frac{t^2}{2}$, il logaritmo della funzione generatrice dei momenti della legge normale standard (@prop:mgf-normal). Il teorema di continuità dà $Z_\lambda \xrightarrow{d} Z$. Quindi un conteggio di Poisson con media grande è quasi normale. Questo segue anche dal teorema del limite centrale, perché una variabile di Poisson di media $n$ è una somma di $n$ variabili di Poisson indipendenti di media 1.
:::

::: example ex:clt-binomial-poisson (Di nuovo il limite di Poisson)
Lo stesso metodo dà il limite di Poisson della legge binomiale (@thm:poisson-limit). Sia $S_n$ binomiale con parametri $n$ e $\frac{\lambda}{n}$. La sua funzione generatrice dei momenti è
$$ M_{S_n}(t) = \Big(1 + \frac{\lambda(e^t - 1)}{n}\Big)^n \to \exp\big(\lambda(e^t - 1)\big) $$
per il @lem:clt-exp-limit, con la costante $c_n = \lambda(e^t - 1)$. Il limite è la funzione generatrice dei momenti della legge di Poisson con media $\lambda$, quindi $S_n$ converge in distribuzione a quella legge. Qui il limite è discreto. Il riscalamento è diverso da quello del teorema del limite centrale: $p$ varia con $n$ e $S_n$ non è standardizzata.
:::

::: pitfall pit:clt-mgf-exists (Non ogni legge ha una funzione generatrice dei momenti)
Il teorema di continuità richiede funzioni generatrici dei momenti finite in un intorno di 0. Molte leggi non ne hanno una. La legge di Cauchy (@def:cauchy-law) ha $\mathbb{E}[e^{tX}] = \infty$ per ogni $t \ne 0$, e la legge di Pareto con densità $3x^{-4}$ per $x \ge 1$ ha $\mathbb{E}[e^{tX}] = \infty$ per ogni $t > 0$, anche se la sua varianza è finita. Per queste leggi la dimostrazione della sezione successiva non si applica. Le funzioni caratteristiche esistono sempre, poiché $|e^{itX}| = 1$, ed eliminano il problema.
:::

::: check chk:clt-mgf-continuity
1. Sia $Z_n$ uniforme su $[-\frac1n, \frac1n]$. Calcola $M_{Z_n}(t)$ e il suo limite. Che cosa dice il teorema di continuità?
2. Usa il @lem:clt-exp-limit per trovare $\lim_{n \to \infty} \big(1 - \frac{2}{n} + \frac{1}{n^2}\big)^n$.
3. Perché la legge di Pareto con densità $3x^{-4}$ su $[1, \infty)$ ha varianza finita ma nessuna funzione generatrice dei momenti?
:::
