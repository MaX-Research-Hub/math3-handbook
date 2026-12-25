---
title: Esempi
source: content/A1-linear-algebra/04-spaces/02-examples.md
source_hash: "ea2bacb1"
translator: agent
reviewed_by: ""
---

Uno spazio vettoriale richiede un insieme, un'addizione, una moltiplicazione per uno scalare, un vettore nullo e gli opposti, e le otto regole devono valere. In ogni esempio qui sotto le operazioni agiscono su numeri che gli oggetti portano con sé: elementi, coefficienti o valori. Le regole valgono allora perché valgono per i numeri reali. Questa sezione passa in rassegna gli esempi che il resto del volume usa.

## Liste e tabelle

Lo spazio $\mathbb{R}^n$ è il primo esempio, per la @prop:vector-arithmetic. L'insieme $\mathbb{R}^{m \times n}$ delle matrici $m \times n$ è il secondo. Le matrici della stessa dimensione si sommano elemento per elemento, e un numero moltiplica ogni elemento (@sec:matrices-as-maps). Lo zero è la matrice nulla, e l'opposto di $A = [a_{ij}]$ è $-A = [-a_{ij}]$. Ognuna delle otto regole è una regola dei numeri reali in ciascuna delle $mn$ posizioni. Anzi, una matrice $m \times n$ è una lista di $mn$ numeri scritta in un rettangolo, e le operazioni non guardano la forma. Come spazio vettoriale, $\mathbb{R}^{2 \times 3}$ è $\mathbb{R}^6$ con gli elementi disposti su due righe.

Il prodotto tra matrici non entra in gioco qui. Uno spazio vettoriale non ha un prodotto di due vettori, e quando trattiamo le matrici come vettori usiamo solo le loro somme e i loro multipli.

## Polinomi

Per un numero intero $n \ge 0$, sia $\mathcal{P}_n$ l'insieme dei polinomi
$$ p(x) = a_0 + a_1 x + a_2 x^2 + \dots + a_n x^n $$
a coefficienti reali $a_0, \dots, a_n$. Il grado di $p$ è il più grande $k$ con $a_k \neq 0$, quindi $\mathcal{P}_n$ contiene i polinomi di grado al massimo $n$ e il polinomio nullo, i cui coefficienti sono tutti 0. Due polinomi si sommano coefficiente per coefficiente, e un numero moltiplica ogni coefficiente:
$$ (p + q)(x) = (a_0 + b_0) + (a_1 + b_1)x + \dots + (a_n + b_n)x^n, \qquad (cp)(x) = ca_0 + ca_1 x + \dots + ca_n x^n . $$
La somma e il multiplo stanno di nuovo in $\mathcal{P}_n$. Un polinomio di $\mathcal{P}_n$ è determinato dalla sua lista di coefficienti $(a_0, a_1, \dots, a_n)$ in $\mathbb{R}^{n+1}$, e le due operazioni agiscono sulle liste come fanno le operazioni di $\mathbb{R}^{n+1}$. Quindi le otto regole valgono in $\mathcal{P}_n$ perché valgono in $\mathbb{R}^{n+1}$, e $\mathcal{P}_n$ è uno spazio vettoriale.

::: example ex:polynomial-sum (Una somma di polinomi)
Prendi $p(x) = 1 + x - x^2$ e $q(x) = -2 + x^2$ in $\mathcal{P}_2$. La loro somma è $(p + q)(x) = -1 + x$, un polinomio di grado 1, che sta ancora in $\mathcal{P}_2$. In termini di liste di coefficienti la somma si scrive $(1, 1, -1) + (-2, 0, 1) = (-1, 1, 0)$. Il pannello (a) della @fig:polynomial-space disegna i tre grafici. Per ogni $x$, l'altezza di $p + q$ è la somma delle altezze di $p$ e $q$.
:::

::: figure fig:polynomial-space {fig=a1-polynomial-space width=0.95}
Polinomi come vettori. (a) Le parabole $p(x) = 1 + x - x^2$ e $q(x) = -2 + x^2$ si sommano nella retta $p + q$, che sta anch'essa in $\mathcal{P}_2$. (b) I multipli $2p$, $p/2$ e $-p$ stirano e comprimono verticalmente il grafico di $p$ rispetto all'asse $x$.
:::

L'insieme $\mathcal{P}$ di tutti i polinomi, di qualsiasi grado, è anch'esso uno spazio vettoriale. Due polinomi di $\mathcal{P}$ hanno grado al massimo $n$ per un certo $n$, quindi stanno entrambi in $\mathcal{P}_n$, e lì possiamo sommarli e verificare le regole. Ogni $\mathcal{P}_n$ sta dentro $\mathcal{P}$, e $\mathcal{P}_0 \subseteq \mathcal{P}_1 \subseteq \mathcal{P}_2 \subseteq \cdots$. Lo spazio $\mathcal{P}$ non è $\mathbb{R}^k$ travestito per nessun $k$: il Capitolo 5 mostra che è troppo grande per esserlo.

## Funzioni

I coefficienti di un polinomio danno un modo di sommare i polinomi. I valori ne danno un altro. Il valore di $p + q$ in $x$ è $p(x) + q(x)$, e questo modo di sommare funziona per qualsiasi funzione a valori reali, non solo per i polinomi. Sia $S$ un insieme. Scriviamo $\mathcal{F}(S)$ per l'insieme di tutte le funzioni $f$ da $S$ a $\mathbb{R}$. Per $f$ e $g$ in $\mathcal{F}(S)$ e un numero reale $c$, la somma $f + g$ e il multiplo $cf$ sono le funzioni con i valori
$$ (f + g)(s) = f(s) + g(s), \qquad (cf)(s) = c\,f(s) \qquad \text{per ogni } s \text{ in } S. $$ {#eq:pointwise}
Diciamo che le operazioni agiscono punto per punto. Lo zero di $\mathcal{F}(S)$ è la funzione nulla, che vale 0 in ogni punto, e l'opposto di $f$ è la funzione $-f$ con valori $(-f)(s) = -f(s)$.

::: proposition prop:function-space (Le funzioni formano uno spazio vettoriale)
Per ogni insieme $S$, l'insieme $\mathcal{F}(S)$ delle funzioni da $S$ a $\mathbb{R}$, con le operazioni dell'@eq:pointwise, la funzione nulla e gli opposti $-f$, è uno spazio vettoriale.
:::

::: proof
La somma e il multiplo dell'@eq:pointwise sono funzioni da $S$ a $\mathbb{R}$, quindi stanno in $\mathcal{F}(S)$. Due funzioni sono uguali quando hanno lo stesso valore in ogni punto. Quindi ogni regola è un enunciato sui valori in ogni punto $s$, e lì è una regola dei numeri reali. Per esempio, la regola 7 chiede $c(f + g) = cf + cg$. Nel punto $s$ il membro di sinistra ha valore $c\,(f(s) + g(s))$ e quello di destra $c\,f(s) + c\,g(s)$, e questi sono uguali per la proprietà distributiva dei numeri reali. La regola 3 in $s$ si scrive $f(s) + 0 = f(s)$, e la regola 4 si scrive $f(s) + (-f(s)) = 0$. Per le altre regole si procede allo stesso modo.
:::

La proposizione vale per ogni insieme $S$, piccolo o grande. Quando $S = \{1, 2, \dots, n\}$, una funzione su $S$ è una lista di $n$ valori, e la @sec:r-n ha già letto così i vettori di $\mathbb{R}^n$. Le operazioni dell'@eq:pointwise sono allora le operazioni di $\mathbb{R}^n$, quindi $\mathbb{R}^n$ è $\mathcal{F}(\{1, \dots, n\})$. Quando $S$ è l'intervallo $[0, 1]$, un vettore è una funzione sull'intervallo intero, e il suo grafico è una curva. La @fig:function-space mette i due casi uno accanto all'altro.

::: figure fig:function-space {fig=a1-function-space width=0.95}
Due vettori di spazi di funzioni. (a) Una funzione sull'insieme $\{1, 2, 3\}$ ha tre valori, qui 2, $-1$ e 1.5, quindi è il vettore $(2, -1, 1.5)$ di $\mathbb{R}^3$. (b) Una funzione $f$ sull'intervallo $[0, 1]$ ha un valore in ognuno di infiniti punti. Il multiplo $2f$ raddoppia ogni valore.
:::

Allo stesso modo, $\mathbb{R}^{m \times n}$ è $\mathcal{F}(S)$ per l'insieme $S$ delle coppie $(i, j)$ con $1 \le i \le m$ e $1 \le j \le n$, e $\mathcal{P}_n$ sta dentro $\mathcal{F}(\mathbb{R})$, poiché un polinomio è una funzione sulla retta reale. Due polinomi diversi hanno valori diversi in qualche punto, quindi i due modi di sommare i polinomi, per coefficienti e per valori, danno lo stesso polinomio.

## Successioni

Una successione $(a_0, a_1, a_2, \dots)$ di numeri reali è una funzione sull'insieme $\{0, 1, 2, \dots\}$: manda $k$ in $a_k$. Per la @prop:function-space le successioni formano uno spazio vettoriale. Le successioni si sommano termine per termine e un numero moltiplica ogni termine, come nel terzo pannello della @fig:spaces-opening. Una successione è un vettore con infiniti elementi.

::: example ex:fibonacci-sum (Successioni con la regola di Fibonacci)
La successione di Fibonacci $(0, 1, 1, 2, 3, 5, 8, 13, \dots)$ e la successione di Lucas $(2, 1, 3, 4, 7, 11, 18, 29, \dots)$ obbediscono entrambe alla regola
$$ a_{k+2} = a_{k+1} + a_k \qquad \text{per } k = 0, 1, 2, \dots $$ {#eq:fibonacci-rule}
La loro somma è $(2, 2, 4, 6, 10, 16, 26, 42, \dots)$ e obbedisce anch'essa alla regola: $4 = 2 + 2$, $6 = 4 + 2$, $10 = 6 + 4$. Non è un caso. Se $\mathbf{a}$ e $\mathbf{b}$ obbediscono all'@eq:fibonacci-rule, allora
$$ a_{k+2} + b_{k+2} = (a_{k+1} + a_k) + (b_{k+1} + b_k) = (a_{k+1} + b_{k+1}) + (a_k + b_k), $$
quindi $\mathbf{a} + \mathbf{b}$ obbedisce alla regola. Allo stesso modo $c\mathbf{a}$ obbedisce alla regola, e così anche la successione nulla.
:::

Quindi le successioni che obbediscono all'@eq:fibonacci-rule sono chiuse rispetto alle due operazioni. La sezione seguente mostra che un insieme di questo tipo è di per sé uno spazio vettoriale, senza bisogno di verificare di nuovo le otto regole. Lo stesso vale per le soluzioni di un sistema omogeneo $A\mathbf{x} = \mathbf{0}$ (@prop:homogeneous-closed). In ogni caso l'insieme sta dentro uno spazio vettoriale più grande ed è chiuso rispetto alle sue operazioni. Questi insiemi sono l'oggetto della @sec:subspaces.

La libreria Lean di questo libro scrive $\mathcal{F}(S)$ come il tipo di Lean `S → ℝ` delle funzioni. In Mathlib è già un modulo su $\mathbb{R}$, con le operazioni dell'@eq:pointwise, e il teorema collegato costruisce le otto regole a partire da quel modulo.

::: lean prop:function-space
:::

::: check chk:examples
1. In $\mathcal{P}_3$ calcola $2(1 - x + x^3) - 3(x - x^2)$. Qual è la sua lista di coefficienti in $\mathbb{R}^4$?
2. Sia $S = \{a, b\}$, un insieme con due punti. Quale spazio del Capitolo 1 è $\mathcal{F}(S)$ travestito?
3. La successione $(1, 3, 4, 7, 11, \dots)$ obbedisce all'@eq:fibonacci-rule. Scrivila come somma di un multiplo della successione di Fibonacci e di un multiplo della successione di Lucas.
:::
