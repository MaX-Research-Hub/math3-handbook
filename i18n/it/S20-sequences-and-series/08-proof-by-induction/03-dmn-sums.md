---
title: "Somme per induzione"
source: content/S20-sequences-and-series/08-proof-by-induction/03-dmn-sums.md
source_hash: "24317f49"
translator: agent
reviewed_by: ""
---

Le formule per le somme sono il terreno naturale dell'induzione. La somma fino a $n + 1$ è la somma fino a $n$ più un termine, quindi l'ipotesi induttiva compare sempre nell'obiettivo. Questa sezione dimostra in un modo nuovo formule già note, e poi formule nuove, che prima indoviniamo.

## Numeri dispari e quadrati

::: proposition prop:dmn-odd (Numeri dispari per induzione)
Per ogni numero intero $n \ge 1$, $1 + 3 + 5 + \dots + (2n - 1) = n^2$.
:::

::: proof
Sia $P(n)$ l'enunciato.

Passo base. Per $n = 1$ entrambi i membri valgono 1.

Passo induttivo. Supponiamo che $1 + 3 + \dots + (2n - 1) = n^2$ per un certo $n \ge 1$. Dobbiamo dimostrare che $1 + 3 + \dots + (2n - 1) + (2n + 1) = (n + 1)^2$. L'ultimo termine per $n + 1$ è $2(n + 1) - 1 = 2n + 1$. Per l'ipotesi induttiva, il primo membro è $n^2 + (2n + 1) = (n + 1)^2$.

Per induzione, $P(n)$ è vero per ogni $n \ge 1$.
:::

Nel passo, il numero dispari $2n + 1$ è la striscia a forma di L che trasforma un quadrato di lato $n$ in un quadrato di lato $n + 1$, come nella @fig:dmn-odd-step. Il Capitolo 3 ha disegnato tutte le strisce in una volta (@prop:gau-odd). La dimostrazione per induzione disegna una striscia, ma per ogni $n$.

::: figure fig:dmn-odd-step {fig=s20-dmn-odd-step width=0.32}
Il passo induttivo per i numeri dispari con $n = 4$. Il quadrato chiaro di $4^2 = 16$ è l'ipotesi induttiva. La striscia scura a forma di L ha $2 \cdot 4 + 1 = 9$ quadrati, e forma il quadrato di $5^2 = 25$.
:::

## La somma geometrica per induzione

Il Capitolo 5 ha trovato la [[geometric-sum|serie geometrica]] moltiplicando per $r$ e sottraendo (@thm:gsm-sum). L'induzione dà una seconda dimostrazione.

::: proposition prop:dmn-geometric (La somma geometrica per induzione)
Sia $r \ne 1$. Per ogni numero intero $n \ge 1$,
$$ 1 + r + r^2 + \dots + r^{n - 1} = \frac{r^n - 1}{r - 1}. $$
:::

::: proof
Passo base. Per $n = 1$ il primo membro è 1, e il secondo membro è $\frac{r - 1}{r - 1} = 1$.

Passo induttivo. Supponiamo la formula per un certo $n \ge 1$. Dobbiamo dimostrare che $1 + r + \dots + r^{n - 1} + r^n = \frac{r^{n + 1} - 1}{r - 1}$. Per l'ipotesi induttiva, il primo membro è
$$ \frac{r^n - 1}{r - 1} + r^n = \frac{r^n - 1 + r^n(r - 1)}{r - 1} = \frac{r^{n + 1} - 1}{r - 1}. $$
Per induzione, la formula è vera per ogni $n \ge 1$.
:::

Con $r = 2$ la formula dà $1 + 2 + 4 + \dots + 2^{n - 1} = 2^n - 1$, i chicchi sulla scacchiera di S18 (@prop:dbl-sum).

## Una striscia divisa a metà

Taglia una striscia di lunghezza 1 a metà, poi taglia il resto a metà, e così via. La @fig:dmn-halves mostra i pezzi $\frac12, \frac14, \frac18, \dots$ affiancati. Le somme sono
$$ \frac12,\quad \frac34,\quad \frac78,\quad \frac{15}{16},\quad \frac{31}{32}. $$
Ogni volta la parte mancante è lunga come l'ultimo pezzo. Quindi indoviniamo che la somma di $n$ pezzi è $1 - \frac{1}{2^n}$.

::: figure fig:dmn-halves {fig=s20-dmn-halves width=1}
Una striscia di lunghezza 1 tagliata più volte a metà. I pezzi $\frac12, \frac14, \frac18, \frac1{16}$ riempiono tutta la striscia tranne un vuoto di $\frac1{16}$, della stessa lunghezza dell'ultimo pezzo.
:::

::: proposition prop:dmn-halves (Le metà)
Per ogni numero intero $n \ge 1$, $\frac12 + \frac14 + \dots + \frac1{2^n} = 1 - \frac1{2^n}$.
:::

::: proof
Passo base. Per $n = 1$ entrambi i membri valgono $\frac12$.

Passo induttivo. Supponiamo la formula per un certo $n \ge 1$. Dobbiamo dimostrare che $\frac12 + \dots + \frac1{2^n} + \frac1{2^{n + 1}} = 1 - \frac1{2^{n + 1}}$. Per l'ipotesi induttiva, il primo membro è
$$ 1 - \frac1{2^n} + \frac1{2^{n + 1}} = 1 - \frac2{2^{n + 1}} + \frac1{2^{n + 1}} = 1 - \frac1{2^{n + 1}}. $$
Per induzione, la formula è vera per ogni $n \ge 1$.
:::

## Indovina, poi dimostra

L'induzione dimostra una formula. Non la trova. Di solito si calcolano i primi valori, si indovina una formula e poi la si dimostra per induzione.

::: example ex:dmn-guess (Indovinare e dimostrare una somma di frazioni)
Trova una formula per $S_n = \frac1{1 \cdot 3} + \frac1{3 \cdot 5} + \frac1{5 \cdot 7} + \dots + \frac1{(2n - 1)(2n + 1)}$.

I primi valori sono $S_1 = \frac13$, $S_2 = \frac13 + \frac1{15} = \frac25$, $S_3 = \frac25 + \frac1{35} = \frac37$ e $S_4 = \frac49$. Il numeratore è $n$, e il denominatore è il numero dispari $2n + 1$. Congettura: $S_n = \frac{n}{2n + 1}$.

Passo base. $S_1 = \frac13 = \frac{1}{2 \cdot 1 + 1}$.

Passo induttivo. Supponiamo che $S_n = \frac{n}{2n + 1}$ per un certo $n \ge 1$. Dobbiamo dimostrare che $S_{n + 1} = \frac{n + 1}{2n + 3}$. L'ultimo termine di $S_{n + 1}$ è $\frac1{(2n + 1)(2n + 3)}$. Per l'ipotesi induttiva,
$$ S_{n + 1} = \frac{n}{2n + 1} + \frac1{(2n + 1)(2n + 3)} = \frac{n(2n + 3) + 1}{(2n + 1)(2n + 3)} = \frac{2n^2 + 3n + 1}{(2n + 1)(2n + 3)}. $$
Il numeratore si scompone come $(2n + 1)(n + 1)$, quindi $S_{n + 1} = \frac{n + 1}{2n + 3}$. Per induzione, $S_n = \frac{n}{2n + 1}$ per ogni $n \ge 1$.
:::

La stessa somma è telescopica, poiché ogni termine è $\frac12\left(\frac1{2k - 1} - \frac1{2k + 1}\right)$ (@thm:sig-telescope). La verifica di una formula indovinata nella @prop:sig-guess è un'induzione mascherata: controlla un valore iniziale e un passo da $k - 1$ a $k$.

## Il rompicapo della torre

Il Capitolo 7 ha trovato la regola $M_1 = 1$ e $M_{n + 1} = 2M_n + 1$ per il numero minimo di mosse nel rompicapo delle torri di Hanoi (@fig:rcs-hanoi). Lì, nell'@ex:rcs-hanoi-proof, ha dimostrato la [[explicit-formula|formula esplicita]] $M_n = 2^n - 1$. Vista con gli occhi di oggi, quella dimostrazione è un'induzione.

- Passo base: $M_1 = 1 = 2^1 - 1$.
- Passo induttivo: se $M_n = 2^n - 1$, allora $M_{n + 1} = 2(2^n - 1) + 1 = 2^{n + 1} - 1$.

L'idea che sta dietro la @prop:rcs-same-start, cioè che l'uguaglianza passa da ogni indice al successivo, è il principio del @thm:dmn-principle.

Una torre di 20 dischi richiede $2^{20} - 1 = 1\,048\,575$ mosse. Con una mossa al secondo ci vogliono più di 12 giorni senza pause.

::: pitfall pit:dmn-last-term (Il termine finale sbagliato)
Mai dimostra che $1 + 3 + \dots + (2n - 1) = n^2$. Nel passo induttivo aggiunge $2n - 1$ alla somma fino a $n$ e ottiene $n^2 + 2n - 1$, che non è $(n + 1)^2$. Il nuovo termine è la formula del termine con $n + 1$ al posto di $n$, quindi è $2(n + 1) - 1 = 2n + 1$. Prima di sommare, scrivi gli ultimi due termini della somma fino a $n + 1$.
:::

::: check chk:dmn-sums
1. Dimostra per induzione che $2 + 4 + 8 + \dots + 2^n = 2^{n + 1} - 2$ per ogni $n \ge 1$.
2. Qual è l'ultimo termine di $1 \cdot 2 + 2 \cdot 3 + \dots + n(n + 1)$ quando $n$ viene sostituito con $n + 1$?
3. Calcola $\frac1{1 \cdot 2} + \frac1{2 \cdot 3} + \frac1{3 \cdot 4}$ e confronta con $\frac{n}{n + 1}$ per $n = 3$.
4. Calcola $M_5$ per il rompicapo delle torri di Hanoi in due modi: con la regola di passo e con la formula.
:::
