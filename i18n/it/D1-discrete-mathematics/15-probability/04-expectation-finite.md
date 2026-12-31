---
title: Variabili aleatorie e valore atteso
source: content/D1-discrete-mathematics/15-probability/04-expectation-finite.md
source_hash: "b5a48e30"
translator: agent
reviewed_by: ""
---

Molte domande su un esperimento chiedono un numero: la somma di due dadi, il numero di teste in dieci lanci, il numero di confronti di un programma di ordinamento. Una variabile aleatoria è proprio un numero di questo tipo, e il suo valore atteso è il suo valore medio, pesato secondo le probabilità.

## Variabili aleatorie

::: definition def:random-variable-finite (Variabile aleatoria)
Una **variabile aleatoria** su uno spazio di probabilità finito $\Omega$ è una funzione $X \colon \Omega \to \mathbb{R}$.
:::

::: lean def:random-variable-finite
:::

Una variabile aleatoria in sé non ha nulla di casuale; il caso sta nella scelta dell'esito. Per un valore $x$, scriviamo $\{X = x\}$ per l'evento $\{\omega \in \Omega : X(\omega) = x\}$, e $\mathbb{P}(X = x)$ per la sua probabilità. L'elenco dei valori di $X$ con queste probabilità è la distribuzione di $X$. La somma $S$ di due dadi è una variabile aleatoria sui 36 esiti, con $\mathbb{P}(S = 7) = 6/36$ e $\mathbb{P}(S = 12) = 1/36$.

::: definition def:indicator-variable (Variabile indicatrice)
La **variabile indicatrice** di un evento $A$ è la variabile aleatoria $\chi_A$ con $\chi_A(\omega) = 1$ per $\omega \in A$ e $\chi_A(\omega) = 0$ per $\omega \notin A$.
:::

::: lean def:indicator-variable
:::

Questa è la funzione indicatrice del Capitolo 1, per il sottoinsieme $A$ di $\Omega$. Le indicatrici trasformano i conteggi in somme. Se $X$ conta quanti degli eventi $A_1, \dots, A_n$ si verificano, allora $X = \chi_{A_1} + \dots + \chi_{A_n}$, poiché per ogni esito il secondo membro somma 1 per ogni evento che lo contiene, come mostra la @fig:indicator-sum.

::: figure fig:indicator-sum {fig=d1-indicator-sum width=0.9}
Un esito di dieci lanci di una moneta, e le indicatrici $\chi_{A_i}$ degli eventi $A_i$ «il lancio $i$ dà testa». Il numero di teste, qui 6, è la somma delle dieci indicatrici. La stessa identità vale per ogni esito, quindi vale per le variabili aleatorie.
:::

## Il valore atteso

::: definition def:expectation-finite (Valore atteso)
Il **valore atteso**, o media, di una variabile aleatoria $X$ su uno spazio di probabilità finito è
$$ \mathbb{E}[X] = \sum_{\omega \in \Omega} p(\omega) \, X(\omega) . $$
:::

::: lean def:expectation-finite
:::

La somma ha un termine per ogni esito. Se raggruppiamo gli esiti secondo il valore di $X$, otteniamo una somma sui valori.

::: proposition prop:dp-expectation-values (Valore atteso con i valori)
$$ \mathbb{E}[X] = \sum_{x} x \, \mathbb{P}(X = x) , $$ {#eq:dp-mean-values}
dove $x$ varia tra i valori di $X$.
:::

::: proof
Gli eventi $\{X = x\}$ per i diversi valori $x$ sono a due a due disgiunti, e la loro unione è $\Omega$. Quindi la somma su $\Omega$ si spezza in somme su questi eventi. Su $\{X = x\}$ il termine $p(\omega) X(\omega)$ è $p(\omega) \, x$, e la somma di $p(\omega)$ sull'evento è $\mathbb{P}(X = x)$.
:::

::: lean prop:dp-expectation-values
:::

Per un dado equilibrato, l'@eq:dp-mean-values dà $\mathbb{E}[X] = (1 + 2 + \dots + 6)/6 = 7/2$. Il valore atteso può non essere un valore di $X$; è il centro di massa della distribuzione, con peso $\mathbb{P}(X = x)$ nel punto $x$. Per una variabile indicatrice, $\mathbb{E}[\chi_A] = 1 \cdot \mathbb{P}(A) + 0 \cdot \mathbb{P}(A^c) = \mathbb{P}(A)$.

## Linearità

Il fatto più utile sul valore atteso non richiede alcuna condizione sulle variabili aleatorie.

::: theorem thm:linearity-expectation-finite (Linearità del valore atteso)
Per variabili aleatorie $X$ e $Y$ sullo stesso spazio finito e per numeri reali $a$ e $b$,
$$ \mathbb{E}[aX + bY] = a \, \mathbb{E}[X] + b \, \mathbb{E}[Y] . $$
In particolare $\mathbb{E}[X_1 + \dots + X_n] = \mathbb{E}[X_1] + \dots + \mathbb{E}[X_n]$.
:::

::: proof
Per la @def:expectation-finite, $\mathbb{E}[aX + bY] = \sum_\omega p(\omega) \bigl(a X(\omega) + b Y(\omega)\bigr)$. Spezza la somma in due somme e porta fuori $a$ e $b$. La seconda affermazione segue per induzione su $n$.
:::

::: lean thm:linearity-expectation-finite
:::

La dimostrazione è di due righe, ma il teorema è forte perché $X$ e $Y$ possono dipendere l'una dall'altra in qualsiasi modo. Insieme alle variabili indicatrici dà i valori attesi senza conoscere la distribuzione: se $X$ conta gli eventi $A_1, \dots, A_n$ che si verificano, allora
$$ \mathbb{E}[X] = \mathbb{P}(A_1) + \dots + \mathbb{P}(A_n) . $$ {#eq:dp-count-mean}

::: example ex:dp-empty-boxes (Scatole vuote)
Lancia $n$ palline in $n$ scatole, ciascuna in una scatola scelta uniformemente a caso, in modo indipendente. Quante scatole restano vuote in media? La scatola $i$ è vuota quando tutte le $n$ palline la evitano, con probabilità $(1 - 1/n)^n$. Per l'@eq:dp-count-mean il numero atteso di scatole vuote è $n (1 - 1/n)^n$. Per $n = 100$ questo vale circa $36.6$, vicino a $n/e$. La distribuzione del numero di scatole vuote è complicata, ma non ci è mai servita.
:::

La somma di due dadi ha media $7/2 + 7/2 = 7$, e $n$ prove con probabilità di successo $q$ danno $nq$ successi in media, come somma di $n$ indicatrici, ciascuna di media $q$.

## Variabili aleatorie indipendenti

::: definition def:dp-independent-variables (Variabili aleatorie indipendenti)
Le variabili aleatorie $X$ e $Y$ sullo stesso spazio sono indipendenti quando $\mathbb{P}(X = x, Y = y) = \mathbb{P}(X = x) \, \mathbb{P}(Y = y)$ per tutti i valori $x$ di $X$ e $y$ di $Y$.
:::

::: lean def:dp-independent-variables
:::

Qui $\mathbb{P}(X = x, Y = y)$ è la probabilità dell'evento $\{X = x\} \cap \{Y = y\}$. I due dadi sono variabili aleatorie indipendenti per la @prop:dp-product-independent. La linearità vale per tutte le variabili aleatorie; la regola del prodotto che segue richiede l'indipendenza.

::: proposition prop:dp-product-mean (La media di un prodotto)
Se $X$ e $Y$ sono indipendenti, allora $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$.
:::

::: proof
Raggruppa gli esiti secondo la coppia di valori $(X, Y)$, come nella dimostrazione della @prop:dp-expectation-values: $\mathbb{E}[XY] = \sum_{x, y} x y \, \mathbb{P}(X = x, Y = y)$. Per l'indipendenza la somma doppia è $\sum_x x \, \mathbb{P}(X = x) \cdot \sum_y y \, \mathbb{P}(Y = y)$.
:::

::: lean prop:dp-product-mean
:::

Per $X = Y = \chi_A$ con $0 < \mathbb{P}(A) < 1$ la regola non vale: $\mathbb{E}[\chi_A \chi_A] = \mathbb{P}(A)$, ma $\mathbb{E}[\chi_A]^2 = \mathbb{P}(A)^2$.

## Stime con la simulazione

Un computer può ripetere un esperimento molte volte con un generatore di numeri casuali. La frazione delle esecuzioni in cui si verifica un evento stima la sua probabilità, e la media dei valori di una variabile aleatoria stima il suo valore atteso.

::: algorithm alg:simulate-finite (Stimare una probabilità con la simulazione)
In ingresso: un esperimento che segnala se si verifica un evento $A$, e un numero $T$ di esecuzioni.

1. $h \gets 0$
2. per $t$ da 1 a $T$:
3. $\quad$ esegui l'esperimento una volta, con numeri casuali nuovi
4. $\quad$ se $A$ si verifica, $h \gets h + 1$
5. restituisci $h / T$
:::

::: lean alg:simulate-finite
:::

Il valore restituito è la media delle $T$ indicatrici di $A$ nelle esecuzioni, quindi il suo valore atteso è $\mathbb{P}(A)$ per linearità. La Sezione 5 mostra che il suo errore è dell'ordine $1/\sqrt{T}$. La versione Go prende l'esperimento come funzione e un generatore con seme, così che un'esecuzione con lo stesso seme dia la stessa stima.

```go file=examples/D1/simulate/simulate.go region=estimate
hits := 0
for t := 0; t < trials; t++ {
    if event(r) { // one run of the experiment
        hits++
    }
}
return float64(hits) / float64(trials)
```

::: check chk:dp-expectation
1. Una variabile aleatoria assume i valori $0, 1, 2$ con probabilità $1/4, 1/2, 1/4$. Trova il suo valore atteso.
2. Dieci persone lanciano ciascuna un dado equilibrato. Qual è il numero atteso di persone che ottengono un 6?
3. Sia $X$ il risultato di un dado equilibrato. Calcola $\mathbb{E}[X^2]$ e confrontalo con $\mathbb{E}[X]^2$.
:::
