---
title: Limiti e ordine
source: content/N1-calculus/02-sequences/05-seq-limits-order.md
source_hash: "72957c4e"
translator: agent
reviewed_by: ""
---

I limiti rispettano le disuguaglianze, con una differenza: le disuguaglianze strette tra i termini diventano deboli tra i limiti.

::: proposition prop:limit-preserves-le (I limiti conservano le disuguaglianze deboli)
Siano $a_n \to a$ e $b_n \to b$, e supponiamo che $a_n \le b_n$ per ogni $n$ a partire da un certo indice $K$. Allora $a \le b$.
:::

::: proof
Supponiamo per assurdo che $a > b$ e poniamo $\varepsilon = (a - b)/2$. Per ogni $n$ abbastanza grande si ha sia $\lvert a_n - a \rvert < \varepsilon$ sia $\lvert b_n - b \rvert < \varepsilon$, e quindi
$$ a_n > a - \varepsilon = \frac{a + b}{2} = b + \varepsilon > b_n . $$
Scegliamo un tale $n$ con anche $n \ge K$. Allora $a_n > b_n$, il che contraddice l'ipotesi. Quindi $a \le b$.
:::

::: lean prop:limit-preserves-le
:::

Con una successione costante da una parte: se $a_n \le c$ per ogni $n$ abbastanza grande e $a_n \to a$, allora $a \le c$. Allo stesso modo $a_n \ge c$ dà $a \ge c$.

::: pitfall pit:seq-strict-not-preserved
Le disuguaglianze strette non si conservano. Ogni termine di $1/n$ è positivo, e il limite è 0. Ogni termine di $1 - 1/n$ è minore di 1, e il limite è 1. Da $a_n < b_n$ per ogni $n$ puoi concludere solo $\lim a_n \le \lim b_n$.
:::

## Il teorema del confronto

::: theorem thm:squeeze (Teorema del confronto)
Supponiamo che $a_n \le b_n \le c_n$ per ogni $n$ a partire da un certo indice $K$, e che $a_n \to L$ e $c_n \to L$. Allora $b_n \to L$.
:::

::: proof
Sia $\varepsilon > 0$. Scegliamo $N \ge K$ tale che $L - \varepsilon < a_n$ e $c_n < L + \varepsilon$ per ogni $n \ge N$. Per questi $n$,
$$ L - \varepsilon < a_n \le b_n \le c_n < L + \varepsilon , $$
quindi $\lvert b_n - L \rvert < \varepsilon$.
:::

Nota che il teorema dimostra che $(b_n)$ converge. La sola @prop:limit-preserves-le avrebbe bisogno di questo fatto come ipotesi. La @fig:seq-squeeze mostra il teorema all'opera per $(\sin n)/n$.

::: figure fig:seq-squeeze {fig=n1-squeeze width=1}
Il teorema del confronto per $b_n = (\sin n)/n$. Poiché $-1 \le \sin n \le 1$, ogni punto sta tra i punti di $a_n = -1/n$ e $c_n = 1/n$, indicati con curve tratteggiate. Le due successioni esterne tendono a 0, e portano con sé $b_n$.
:::

::: example ex:seq-squeeze-examples (Confronto)
1. Per la funzione seno, come la conosci da scuola, $\lvert \sin x \rvert \le 1$ per ogni $x$, quindi $-1/n \le (\sin n)/n \le 1/n$ e $(\sin n)/n \to 0$, come nella @fig:seq-squeeze. Il Capitolo 16 definisce il seno e dimostra questa limitazione.
2. $0 \le n/(n^2 + 1) \le n/n^2 = 1/n$, quindi $n/(n^2 + 1) \to 0$.
3. $\lvert a_n \rvert \to 0$ implica $a_n \to 0$, poiché $-\lvert a_n \rvert \le a_n \le \lvert a_n \rvert$. Vale anche il viceversa, poiché $\bigl\lvert \lvert a_n \rvert - 0 \bigr\rvert = \lvert a_n - 0 \rvert$.
:::

Il terzo esempio si generalizza. Per dimostrare che $a_n \to L$ basta trovare una successione $e_n \to 0$ con $\lvert a_n - L \rvert \le e_n$ per ogni $n$ abbastanza grande. La successione $e_n$ è una stima dell'errore, e il teorema del confronto trasforma la stima in un limite. La maggior parte delle dimostrazioni nella sezione seguente ha questa forma.

::: check chk:seq-limits-order
1. Supponiamo che $a_n \to a$ e $0 \le a_n \le 1/2$ per ogni $n$. Che cosa puoi dire di $a$?
2. Usa il teorema del confronto per calcolare $\lim (n + (-1)^n)/(n + 1)$.
3. Trova successioni con $a_n < b_n$ per ogni $n$ e $\lim a_n = \lim b_n$.
:::
