---
title: Processi che devono fermarsi
source: content/D11-olympiad-combinatorics/03-monovariants/02-mono-must-stop.md
source_hash: "9ea349ab"
translator: agent
reviewed_by: ""
---

La maggior parte dei processi nei problemi olimpici ha un numero infinito di stati. Il pentagono della @fig:mono-opening può contenere cinque interi qualsiasi con somma positiva. Un monovariante stretto non basta quindi di per sé, poiché una quantità può decrescere all'infinito: i numeri $1, \frac12, \frac14, \frac18, \dots$ decrescono a ogni passo e non si fermano mai. Ciò di cui abbiamo bisogno è un monovariante i cui valori non possano decrescere all'infinito.

## I numeri naturali non possono decrescere all'infinito

::: theorem thm:mono-stops (Un monovariante naturale fa fermare il processo)
Sia $f$ una funzione dagli stati di un processo ai numeri naturali $\{0, 1, 2, \dots\}$, e supponi che ogni mossa abbassi $f$: $f(t) < f(s)$ per ogni mossa da $s$ a $t$. Allora ogni sequenza di mosse a partire da uno stato $s$ è finita e ha al massimo $f(s)$ mosse.
:::

::: proof
Supponi che qualche sequenza di mosse $s = s_0, s_1, s_2, \dots$ non si fermi mai. L'insieme $\{f(s_0), f(s_1), f(s_2), \dots\}$ è un insieme non vuoto di numeri naturali, quindi per il [[well-ordering-principle|principio del buon ordinamento]] ha un [[least-element|elemento minimo]], diciamo $f(s_m)$. Ma una mossa porta da $s_m$ a $s_{m+1}$, quindi $f(s_{m+1}) < f(s_m)$, e $f(s_m)$ non è il minimo. Questa contraddizione dimostra che ogni sequenza di mosse si ferma.

Per la stima, un numero naturale che decresce diminuisce di almeno 1. Dopo $m$ mosse, $f(s_m) \le f(s) - m$, e $f(s_m) \ge 0$, quindi $m \le f(s)$.
:::

::: lean thm:mono-stops
:::

Il teorema è il motivo per cui un ciclo in un programma termina, come nel Capitolo 16 di D1. Un certo numero naturale, come la lunghezza della parte di una lista che resta da leggere, decresce a ogni passaggio del ciclo. La @fig:mono-stop disegna un monovariante come una scala. Deve scendere a ogni passo, e il piano 0 lo ferma.

::: figure fig:mono-stop {fig=d11-mono-stop}
I valori di $f$ lungo un'evoluzione del processo del pentagono a partire da $3, 1, -5, 2, 0$. Ogni passo abbassa $f$ di almeno 2, da 92 all'inizio a 2 dopo 21 passi, e $f$ non può mai scendere sotto il piano 0.
:::

La dimostrazione del @thm:mono-stops usa solo due fatti: le mosse abbassano $f$, e i valori di $f$ non hanno sequenze infinite decrescenti. Quindi il teorema vale in molti altri casi.

- Se $f$ assume valori interi e $f \ge c$ per un intero fisso $c$, applica il teorema a $f - c$.
- Se $f$ assume valori reali, $f \ge c$, e ogni mossa abbassa $f$ di almeno un $\delta > 0$ fisso, allora $(f - c)/\delta$ decresce di almeno 1 a ogni mossa. Sono possibili al massimo $(f(s) - c)/\delta$ mosse.
- Se $f$ assume valori in un insieme con un ordine totale in cui non esiste nessuna sequenza infinita decrescente, la prima metà della dimostrazione funziona senza modifiche. La Sezione 4 usa questo fatto con liste di numeri.

Il secondo caso richiede un passo fisso $\delta$. Un monovariante reale che decresce di quantità sempre più piccole, come $1, \frac12, \frac14, \dots$, non dimostra niente.

## Il pentagono dell'IMO 1986

::: example ex:mono-pentagon (IMO 1986, Problema 3)
A ogni vertice di un pentagono regolare è assegnato un intero, e la somma dei cinque interi è positiva. Se tre vertici contigui portano i numeri $x$, $y$, $z$ in questo ordine e $y < 0$, un passo li sostituisce con $x + y$, $-y$ e $z + y$. I passi continuano finché almeno uno dei cinque numeri è negativo. Il processo si ferma necessariamente dopo un numero finito di passi?
:::

Il problema proviene dalle Olimpiadi tenutesi a Varsavia [@imo1986]. La risposta è sì. Numeriamo i vertici $0, 1, 2, 3, 4$ attorno al pentagono e leggiamo i numeri modulo 5, così che il vertice 4 sia adiacente al vertice 0. Scrivi $x_i$ per il numero nel vertice $i$ e $S$ per la somma di tutti e cinque.

Una prima osservazione: un passo aggiunge $y$ due volte e trasforma $y$ in $-y$, quindi la somma cambia di $2y - 2y = 0$. La somma $S$ è un invariante e resta positiva. La somma dei numeri negativi non è un monovariante, e non lo è nemmeno la somma dei valori assoluti. Da $-1, 0, 0, 2, 0$ un passo nel vertice 0 dà $1, -1, 0, 2, -1$, e la somma dei valori assoluti sale da 3 a 5.

Il monovariante che funziona confronta i due vicini di ogni vertice. Sia
$$ f = \sum_{i=0}^{4} (x_{i+1} - x_{i-1})^2 . $$
È una somma di quadrati di interi, quindi è un numero naturale.

::: proposition prop:mono-pentagon (Il pentagono deve fermarsi)
Un passo in un vertice con numero $y < 0$ cambia $f$ di esattamente $2yS$. Poiché $S \ge 1$ e $y \le -1$, ogni passo abbassa $f$ di almeno 2, e il processo si ferma dopo al massimo $f/2$ passi, dove $f$ è il suo valore all'inizio.
:::

::: proof
Chiamiamo i numeri attorno al pentagono $v, x, y, z, w$, in modo che il passo agisca su $y$ e $w$ sia adiacente a $v$. I vertici e le coppie di vicini sono

| vertice | i suoi due vicini | termine di $f$ prima | termine di $f$ dopo |
| --- | --- | --- | --- |
| $v$ | $w$, $x$ | $(x - w)^2$ | $(x + y - w)^2$ |
| $x$ | $v$, $y$ | $(y - v)^2$ | $(-y - v)^2$ |
| $y$ | $x$, $z$ | $(z - x)^2$ | $(z + y - x - y)^2$ |
| $z$ | $y$, $w$ | $(w - y)^2$ | $(w + y)^2$ |
| $w$ | $z$, $v$ | $(v - z)^2$ | $(v - z - y)^2$ |

Il termine in $y$ non cambia. Gli altri quattro cambiano di
$$ 2y(x - w) + y^2 , \quad 4yv , \quad 4yw , \quad -2y(v - z) + y^2 , $$
e la loro somma è $2y^2 + 2y(x + v + w + z) = 2y(v + x + y + z + w) = 2yS$. Poiché $y \le -1$ e $S \ge 1$, la variazione $2yS$ è al massimo $-2$. Per il @thm:mono-stops applicata a $f/2$, il processo si ferma dopo al massimo $f/2$ passi.
:::

Alla dimostrazione non importa quale numero negativo si sceglie a ogni passo. Ogni scelta abbassa $f$, quindi ogni evoluzione si ferma. La stima è in realtà $f/(2S)$, poiché ogni passo abbassa $f$ di $2 \lvert y \rvert S \ge 2S$. Nella @fig:mono-opening, $S = 3$ e $f$ scende da 42 di $2 \cdot 3 \cdot 3 = 18$ al primo passo e di 6 a ciascuno degli altri tre.

Come si potrebbe trovare $f$? Ecco una strada. Un passo cambia tre numeri, e $y$ cambia solo di segno, quindi $y^2$ è lo stesso prima e dopo. I quadrati dei singoli numeri non funzionano, quindi proviamo con i quadrati delle differenze. La differenza $z - x$ dei due vicini di $y$ mantiene il suo valore, e le altre differenze variano di $\pm y$. Una somma dei loro quadrati cambia quindi di termini della forma $2y(\dots) + y^2$, e con un po' di fortuna i termini tra parentesi danno la somma $S$, che sappiamo essere positiva. Ed è proprio così. Trovare un monovariante è spesso una ricerca di questo tipo: scrivi la variazione di un'espressione naturale, e modifica l'espressione finché il segno della variazione diventa evidente.

## Il processo come programma

::: algorithm alg:mono-pentagon (Il processo del pentagono)
1. Se nessun numero è negativo, fermati
2. Altrimenti sia $i$ il primo vertice con $x_i < 0$, e sia $y = x_i$
3. Aggiungi $y$ a $x_{i-1}$ e a $x_{i+1}$, e sostituisci $x_i$ con $-y$
4. Torna al passo 1
:::

Il programma examples/D11/process esegue questo processo. Una stima sul numero di passi impedisce a un programma sbagliato di girare all'infinito; per la @prop:mono-pentagon la stima $f/2$ è sempre sufficiente.

```go file=examples/D11/process/process.go region=pentagon
states := [][5]int{x}
for step := 0; step < limit; step++ {
    i := 0
    for i < 5 && x[i] >= 0 {
        i++
    }
    if i == 5 {
        return states, true // no negative number: the process stops
    }
    y := x[i]
    x[(i+4)%5] += y
    x[i] = -y
    x[(i+1)%5] += y
    states = append(states, x)
}
return states, false
```

I test eseguono ogni condizione iniziale le cui voci sono comprese tra $-4$ e $4$ e la cui somma è positiva. Per ciascuna verificano che il processo si fermi, che $f$ scenda di almeno $2S$ a ogni passo, e che il numero di passi sia al massimo $f/(2S)$. L'evoluzione della @fig:mono-stop a partire da $3, 1, -5, 2, 0$ ha $S = 1$ e richiede 21 passi, mentre $f$ scende da 92 a 2.

::: check chk:mono-must-stop
1. Esegui il processo del pentagono a partire da $1, 1, 1, 1, -3$, scegliendo sempre il primo numero negativo. Quanti passi sono necessari? Calcola $f$ all'inizio e alla fine.
2. Trova un processo i cui stati siano numeri reali, con un monovariante stretto, che non si fermi mai.
3. Un mucchio di $n$ sassi viene diviso in mucchi. Una mossa prende un mucchio di almeno 2 sassi e lo divide in due mucchi più piccoli. Dimostra che il processo si ferma, e trova il numero di mosse.
:::
