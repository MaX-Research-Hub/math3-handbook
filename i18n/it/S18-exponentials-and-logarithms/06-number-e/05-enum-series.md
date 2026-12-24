---
title: Una strada veloce per e
source: content/S18-exponentials-and-logarithms/06-number-e/05-enum-series.md
source_hash: "441f387b"
translator: agent
reviewed_by: ""
---

Le successioni $a_n$ e $b_n$ catturano $e$, ma lentamente: $a_{1000}$ dà solo due decimali corretti. In questa sezione apriamo le parentesi di $a_n$ e troviamo una somma che con poco lavoro dà $e$ con molti decimali.

## Aprire le parentesi

Per un numero intero $k \ge 1$, il prodotto $1 \cdot 2 \cdot 3 \cdots k$ si scrive $k!$ e si legge «$k$ fattoriale». Quindi $1! = 1$, $2! = 2$, $3! = 6$, $4! = 24$ e $5! = 120$. Poniamo anche $0! = 1$. Il numero $k!$ conta i modi di mettere in fila $k$ oggetti: $k$ scelte per il primo posto, poi $k - 1$ per il secondo, e così via.

Ora prendiamo $n = 3$ e scriviamo $a_3 = \left(1 + \frac13\right)\left(1 + \frac13\right)\left(1 + \frac13\right)$. Per moltiplicare, scegliamo 1 oppure $\frac13$ da ogni parentesi, e sommiamo i prodotti di tutte le $2^3 = 8$ scelte (@fig:enum-tree). Una scelta non prende nessun $\frac13$, tre scelte ne prendono uno, tre ne prendono due e una ne prende tre. Quindi
$$ a_3 = 1 + 3 \cdot \frac13 + 3 \cdot \frac19 + 1 \cdot \frac{1}{27} = \frac{64}{27}. $$

::: figure fig:enum-tree {fig=s18-enum-tree width=0.9}
Gli otto modi di scegliere 1 o $\frac13$ da ciascuna delle tre parentesi di $\left(1 + \frac13\right)^3$. La colonna a destra le ordina secondo il numero di fattori $\frac13$: 1 modo senza nessuno, 3 con uno, 3 con due e 1 con tre. La somma è $\frac{64}{27} \approx 2.370$.
:::

::: proposition prop:enum-expand (Le parentesi di $a_n$ aperte)
Per ogni numero intero $n \ge 1$,
$$ a_n = 1 + 1 + \frac{1}{2!}\left(1 - \frac1n\right) + \frac{1}{3!}\left(1 - \frac1n\right)\left(1 - \frac2n\right) + \dots + \frac{1}{n!}\left(1 - \frac1n\right)\cdots\left(1 - \frac{n-1}{n}\right). $$
:::

::: proof
Moltiplichiamo le $n$ parentesi di $\left(1 + \frac1n\right)^n$. Ogni termine del risultato prende 1 oppure $\frac1n$ da ogni parentesi. Un termine che prende $\frac1n$ da esattamente $k$ parentesi vale $\frac{1}{n^k}$. Per contare questi termini, prima contiamo gli elenchi ordinati di $k$ parentesi distinte: $n$ scelte per la prima, $n - 1$ per la seconda, fino a $n - k + 1$ per l'ultima. Ogni insieme di $k$ parentesi appare in $k!$ ordini in questi elenchi. Quindi ci sono $\frac{n(n-1)\cdots(n-k+1)}{k!}$ termini, e insieme danno
$$ \frac{n(n-1)\cdots(n-k+1)}{k! \, n^k} = \frac{1}{k!} \cdot \frac{n}{n} \cdot \frac{n-1}{n} \cdots \frac{n-k+1}{n} = \frac{1}{k!}\left(1 - \frac1n\right)\cdots\left(1 - \frac{k-1}{n}\right). $$
Per $k = 0$ e $k = 1$ questo vale 1. Sommiamo su $k = 0, 1, \dots, n$.
:::

## La serie

Ogni parentesi $\left(1 - \frac{i}{n}\right)$ è minore di 1, quindi ogni termine della @prop:enum-expand è minore di $\frac{1}{k!}$. Quando $n$ cresce, ogni parentesi si avvicina a 1, e il termine si avvicina a $\frac{1}{k!}$. Questo suggerisce che $e$ sia la somma di tutti i numeri $\frac{1}{k!}$:
$$ e = 1 + 1 + \frac{1}{2!} + \frac{1}{3!} + \frac{1}{4!} + \dots $$
Sia $s_j = 1 + 1 + \frac{1}{2!} + \dots + \frac{1}{j!}$ la somma dei primi termini. Il teorema dice quanto $s_j$ è vicino a $e$.

::: theorem thm:enum-series (La serie di e)
Per ogni numero intero $j \ge 1$,
$$ s_j < e \le s_j + \frac{1}{j! \cdot j}. $$
:::

::: proof
La stima dall'alto. Per $n > j$, la @prop:enum-expand dà $a_n < s_n = s_j + \frac{1}{(j+1)!} + \dots + \frac{1}{n!}$. Ogni termine di questa coda è al massimo $q = \frac{1}{j+1}$ volte il termine che lo precede, quindi la coda è minore di
$$ \frac{1}{(j+1)!}\left(1 + q + \dots + q^{n-j-1}\right) < \frac{1}{(j+1)!} \cdot \frac{1}{1 - q} = \frac{1}{(j+1)!} \cdot \frac{j+1}{j} = \frac{1}{j! \cdot j}. $$
Qui abbiamo usato $1 + q + \dots + q^m = \frac{1 - q^{m+1}}{1 - q} < \frac{1}{1 - q}$, come nel Capitolo 1. Poniamo $c = s_j + \frac{1}{j! \, j}$. Allora $a_n < c$ per ogni $n$, poiché la successione cresce. Supponiamo che $e > c$. Allora $e - a_n > e - c$ per ogni $n$. Ma $e - a_n < b_n - a_n < \frac3n$, e $\frac3n < e - c$ per $n$ grande. Questo è impossibile, quindi $e \le c$.

La stima dal basso. Fissiamo $k \le j < n$. Per numeri $x$ e $y$ tra 0 e 1, $(1 - x)(1 - y) = 1 - x - y + xy \ge 1 - x - y$. Applicando più volte questa disuguaglianza si ottiene
$$ \left(1 - \frac1n\right)\cdots\left(1 - \frac{k-1}{n}\right) \ge 1 - \frac{1 + 2 + \dots + (k - 1)}{n} \ge 1 - \frac{j^2}{n}. $$
Quindi i termini della @prop:enum-expand per $k \le j$ sono almeno $\left(1 - \frac{j^2}{n}\right)\frac{1}{k!}$, e $e > a_n \ge \left(1 - \frac{j^2}{n}\right) s_j > s_j - \frac{3j^2}{n}$, poiché $s_j < 3$. Lo stesso vale con $j + 1$ al posto di $j$. Se $e$ fosse minore di $s_{j+1}$, un $n$ grande darebbe $\frac{3(j+1)^2}{n} < s_{j+1} - e$, il che è impossibile. Quindi $e \ge s_{j+1} > s_j$.
:::

La stima $\frac{1}{j! \, j}$ diventa piccola rapidamente. Per $j = 10$ è minore di $0.000\,000\,03$, quindi gli undici termini da $\frac{1}{0!}$ a $\frac{1}{10!}$ danno $e$ con sette decimali. Confronta con la successione $a_n$, che richiede $n$ nell'ordine dei milioni per sei decimali (@fig:enum-race).

| $j$ | 2 | 4 | 6 | 8 | 10 |
|---|---|---|---|---|---|
| $s_j$ | 2.5 | 2.708 33 | 2.718 06 | 2.718 279 | 2.718 281 80 |
| $\frac{1}{j! \, j}$ | 0.25 | 0.0104 | 0.000 23 | 0.000 003 1 | 0.000 000 028 |

::: figure fig:enum-race {fig=s18-enum-race width=0.85}
Due strade per $e$. Le somme $s_j$ per $j = 1, \dots, 8$ (quadrati) raggiungono la linea tratteggiata $y = e$ in pochi passi. I valori $a_n$ per $n = 1, \dots, 8$ (punti) sono ancora ben lontani.
:::

::: example ex:enum-three-decimals (e con tre decimali)
Quanti termini della serie servono per dare $e$ con tre decimali?

Serve che la stima $\frac{1}{j! \, j}$ sia minore di $0.0005$. Per $j = 6$ è $\frac{1}{4320} \approx 0.000\,23$. Quindi $2.718\,05 < e < 2.718\,29$, e $e = 2.718$ con tre decimali. Sette termini, da $\frac{1}{0!}$ a $\frac{1}{6!}$, bastano.
:::

::: check chk:enum-series
1. Calcola $5!$, $6!$ e $\frac{8!}{6!}$.
2. Scrivi la @prop:enum-expand per $n = 4$, e verifica che dà $\left(\frac54\right)^4 = \frac{625}{256}$.
3. Calcola $s_5$ come frazione, e usa il @thm:enum-series per dare un intervallo per $e$.
4. Perché ogni termine della @prop:enum-expand è minore del termine corrispondente $\frac{1}{k!}$ della serie?
:::
