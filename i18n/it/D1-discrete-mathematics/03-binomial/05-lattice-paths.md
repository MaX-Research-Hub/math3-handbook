---
title: Cammini reticolari e problema del ballottaggio
source: content/D1-discrete-mathematics/03-binomial/05-lattice-paths.md
source_hash: "908899e4"
translator: agent
reviewed_by: ""
---

Due candidati si sfidano in un'elezione. Il candidato $A$ ottiene 6 voti e il candidato $B$ ne ottiene 4. I voti vengono contati uno alla volta, in ordine casuale. Qual è la probabilità che $A$ sia in testa durante tutto lo spoglio? Questo è il **problema del ballottaggio**, posto da J. Bertrand nel 1887. La sua soluzione, $(6 - 4)/(6 + 4) = 1/5$, deriva dal conteggio dei cammini reticolari che restano da una parte di una retta.

## Cammini reticolari

Nel Capitolo 2 abbiamo contato i cammini reticolari da $(0, 0)$ con le loro parole in E e N. Qui ci servono cammini che partono da un punto qualsiasi, e ci servono i loro punti.

::: definition def:lattice-path (Cammino reticolare)
Siano $(a, b)$ e $(c, d)$ punti a coordinate intere, con $a \le c$ e $b \le d$. Un **cammino reticolare** da $(a, b)$ a $(c, d)$ è una successione di punti $P_0 = (a, b), P_1, \dots, P_r = (c, d)$ in cui ogni passo $P_i - P_{i-1}$ è $(1, 0)$, un passo E, oppure $(0, 1)$, un passo N. Il cammino tocca una retta $L$ se qualche punto $P_i$ appartiene a $L$.
:::

::: lean def:lattice-path
:::

Il numero di passi è $r = (c - a) + (d - b)$, poiché ogni passo aumenta di 1 una coordinata. Una traslazione di vettore $(-a, -b)$ mette in corrispondenza biiettiva i cammini da $(a, b)$ a $(c, d)$ con i cammini da $(0, 0)$ a $(c - a, d - b)$. Quindi per la @prop:sel-lattice-paths il numero di cammini reticolari da $(a, b)$ a $(c, d)$ è
$$ \binom{(c - a) + (d - b)}{c - a} . $$ {#eq:bin-paths-count}
Se $c < a$ oppure $d < b$ non esiste alcun cammino di questo tipo e il conteggio è 0.

## Il principio di riflessione

Fissa un intero $t$ e la retta $L$ di equazione $y = x + t$. L'immagine speculare di un punto $(x, y)$ rispetto a $L$ è $\sigma(x, y) = (y - t, x + t)$. Applicare $\sigma$ due volte restituisce il punto di partenza e $\sigma$ fissa esattamente i punti di $L$. Un punto sta sopra $L$ quando $y - x > t$ e sotto $L$ quando $y - x < t$, e $\sigma$ scambia fra loro le due parti. L'immagine speculare di un passo E è un passo N, e vale anche il viceversa, quindi $\sigma$ trasforma un cammino reticolare in un cammino reticolare.

::: theorem thm:reflection-principle (Principio di riflessione)
Sia $L$ la retta $y = x + t$ e siano $A$ e $B$ punti a coordinate intere sotto $L$. Sia $A' = \sigma(A)$ l'immagine speculare di $A$ rispetto a $L$. Il numero dei cammini reticolari da $A$ a $B$ che toccano $L$ è uguale al numero di tutti i cammini reticolari da $A'$ a $B$.
:::

::: proof
Sia $P_0, \dots, P_r$ un cammino da $A$ a $B$ che tocca $L$ e sia $P_j$ il primo dei suoi punti su $L$. Sostituisci la parte precedente a $P_j$ con la sua immagine speculare: il nuovo cammino è $\sigma(P_0), \dots, \sigma(P_j), P_{j+1}, \dots, P_r$. Poiché $\sigma(P_j) = P_j$ e $\sigma$ manda passi in passi, si tratta di un cammino reticolare da $A'$ a $B$. Chiamiamo questa applicazione $\Phi$.

Ora prendiamo un cammino reticolare $Q_0, \dots, Q_r$ da $A'$ a $B$. Ogni passo varia $y - x$ di esattamente 1. Il cammino parte sopra $L$ e finisce sotto, quindi $y - x$ assume il valore $t$ lungo il tragitto: il cammino tocca $L$. Sia $Q_j$ il suo primo punto su $L$ e riflettiamo la parte precedente a $Q_j$. Si ottiene un cammino da $A$ a $B$ che tocca $L$; chiamiamo questa applicazione $\Psi$.

I punti precedenti al primo contatto stanno fuori da $L$ e $\sigma$ li mantiene fuori da $L$. Quindi il primo contatto di $\Phi(P)$ è ancora $P_j$, e $\Psi(\Phi(P)) = P$ perché $\sigma$ annulla se stessa. Allo stesso modo $\Phi(\Psi(Q)) = Q$. Quindi $\Phi$ è una biiezione e i due insiemi hanno la stessa cardinalità.
:::

::: lean thm:reflection-principle
:::

La @fig:reflection mostra la biiezione. Il **principio di riflessione** trasforma una domanda sui cammini che evitano una retta nella differenza di due conteggi di tutti i cammini, e il conteggio di tutti i cammini è l'@eq:bin-paths-count.

::: figure fig:reflection {fig=d1-reflection width=0.85}
Il principio di riflessione con la retta $L$: $y = x + 1$. Un cammino da $A = (0, 0)$ a $B = (7, 5)$ tocca $L$ per la prima volta in $P = (1, 2)$. La sua parte da $A$ a $P$, disegnata con linea continua, ha come immagine speculare la parte da $A' = (-1, 1)$ a $P$, disegnata tratteggiata. Il resto del cammino è comune.
:::

::: corollary cor:bin-paths-below (Cammini che restano sotto la diagonale)
Sia $m \ge n \ge 0$. Il numero dei cammini reticolari da $(0, 0)$ a $(m, n)$ i cui punti soddisfano tutti $y \le x$ è
$$ \binom{m+n}{n} - \binom{m+n}{n-1} = \frac{m - n + 1}{m + 1} \binom{m+n}{n} . $$
:::

::: proof
Un punto a coordinate intere ha $y > x$ esattamente quando $y \ge x + 1$, e un cammino con un punto così tocca la retta $L$: $y = x + 1$. Questo perché $y - x$ varia a passi di 1 a partire dal valore 0 all'inizio. Quindi i cammini che cerchiamo sono tutti i cammini meno quelli che toccano $L$. Sia $(0, 0)$ sia $(m, n)$ stanno sotto $L$. Per il @thm:reflection-principle i cammini che toccano $L$ corrispondono ai cammini da $\sigma(0, 0) = (-1, 1)$ a $(m, n)$, con $m + 1$ passi E e $n - 1$ passi N, e l'@eq:bin-paths-count li conta come $\binom{m+n}{n-1}$. Per la seconda forma, $\binom{m+n}{n-1} = \frac{n}{m+1}\binom{m+n}{n}$ per l'@eq:bin-factorial-formula.
:::

::: lean cor:bin-paths-below
:::

Per $m = n$ il corollario conta i cammini da $(0, 0)$ a $(n, n)$ che non salgono mai sopra la diagonale: sono $\frac{1}{n+1}\binom{2n}{n}$. Sono i numeri di Catalan $1, 1, 2, 5, 14, 42, \dots$, oggetto del Capitolo 7. L'@exr:bin-catalan-paths elenca i cinque cammini per $n = 3$.

## Il problema del ballottaggio

::: theorem thm:ballot (Teorema del ballottaggio)
Siano $a > b \ge 0$ interi. In un'elezione il candidato $A$ ottiene $a$ voti e il candidato $B$ ne ottiene $b$. Degli $\binom{a+b}{a}$ ordini in cui si possono contare i voti, esattamente
$$ \frac{a - b}{a + b} \binom{a + b}{a} $$
hanno $A$ in vantaggio stretto dopo ogni voto.
:::

::: proof
Un ordine di spoglio è una parola di lunghezza $a + b$ con $a$ lettere A e $b$ lettere B. Leggiamola come un cammino reticolare da $(0, 0)$ a $(a, b)$, con un passo E per ogni A e un passo N per ogni B. Dopo $i$ voti il cammino si trova in $(x, y)$, dove $x$ e $y$ sono i voti di $A$ e di $B$ fino a quel momento. Dobbiamo quindi contare i cammini i cui punti dopo l'inizio soddisfano tutti $x > y$, cioè stanno sotto la retta $L$: $y = x$.

Un cammino di questo tipo deve cominciare con E, fino al punto $(1, 0)$. Dopo è un cammino da $(1, 0)$ a $(a, b)$ che non tocca $L$. Entrambi i punti stanno sotto $L$, poiché $b < a$. Per il @thm:reflection-principle con $t = 0$, i cammini da $(1, 0)$ a $(a, b)$ che toccano $L$ corrispondono a tutti i cammini da $\sigma(1, 0) = (0, 1)$ a $(a, b)$. Per l'@eq:bin-paths-count il numero che cerchiamo è
$$ \binom{a + b - 1}{a - 1} - \binom{a + b - 1}{a} = \frac{a}{a+b}\binom{a+b}{a} - \frac{b}{a+b}\binom{a+b}{a} = \frac{a - b}{a + b}\binom{a+b}{a} , $$
dove il passaggio intermedio usa l'@eq:bin-factorial-formula.
:::

::: lean thm:ballot
:::

Quando tutti gli ordini di scrutinio sono ugualmente probabili, la probabilità che $A$ sia in testa dal principio alla fine è $(a - b)/(a + b)$. Nell'elezione iniziale questa vale $2/10 = 1/5$ e, tra i $\binom{10}{6} = 210$ ordini, 42 mantengono $A$ in vantaggio. La risposta dipende solo dal margine come frazione di tutti i voti: il 60 per cento contro il 40 per cento dà $1/5$, che ci siano 10 elettori o dieci milioni. La @fig:ballot-paths mostra i cinque ordini favorevoli per $a = 4$ e $b = 2$, dove $\frac{2}{6} \binom{6}{4} = 5$.

::: figure fig:ballot-paths {fig=d1-ballot-paths width=0.95}
I cinque ordini di spoglio di 4 voti per $A$ e 2 per $B$ in cui $A$ resta in vantaggio stretto, come cammini reticolari da $(0, 0)$ a $(4, 2)$. Un passo a destra è un voto per $A$, un passo in alto un voto per $B$. Dopo l'inizio, ogni cammino resta rigorosamente sotto la diagonale tratteggiata $y = x$. Sotto ogni cammino c'è la sua parola.
:::

I test di `examples/D1/binomial` verificano il @thm:ballot elencando tutti gli ordini per $a \le 12$ e verificano il conteggio dei cammini che toccano $y = x + 1$ nel @cor:bin-paths-below per $m \le 10$.

::: check chk:bin-paths
1. Quanti cammini reticolari vanno da $(2, 1)$ a $(5, 4)$?
2. Qual è l'immagine speculare di $(3, 0)$ rispetto alla retta $y = x + 2$?
3. In un'elezione con 5 voti per $A$ e 3 per $B$, in quanti ordini di spoglio $A$ è in vantaggio stretto per tutto lo svolgimento?
:::
