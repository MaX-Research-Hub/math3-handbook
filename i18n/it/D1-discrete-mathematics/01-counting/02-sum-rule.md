---
title: La regola della somma
source: content/D1-discrete-mathematics/01-counting/02-sum-rule.md
source_hash: "76e10ac4"
translator: agent
reviewed_by: ""
---

Un bar vende 4 bevande calde e 3 bevande fredde, e tu ordini una bevanda. Hai $4 + 3 = 7$ possibilità, perché ogni bevanda è o calda o fredda, e nessuna bevanda è entrambe le cose. Se il bar considerasse il caffè freddo sia come bevanda calda sia come bevanda fredda, la somma 7 lo conterebbe due volte. La regola «somma i conteggi delle parti» richiede parti senza elementi in comune.

La @fig:sum-rule mostra perché la regola vale. Numera le bevande calde da 1 a 4. Poi numera le bevande fredde da 5 a 7, aggiungendo 4 a ciascun numero. Insieme, le due liste numerano l'intero menù da 1 a 7, senza usare nessun numero due volte.

::: figure fig:sum-rule {fig=d1-sum-rule width=0.8}
La regola della somma. (a) Due insiemi disgiunti $A$ e $B$ con 4 e 3 elementi. (b) Un conteggio di $A$ da 1 a 4, seguito da un conteggio di $B$ traslato di 4, è un conteggio di $A \cup B$ da 1 a 7.
:::

::: theorem thm:sum-rule (La regola della somma)
Siano $A$ e $B$ due insiemi finiti disgiunti. Allora $A \cup B$ è finito e
$$ \lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert . $$
Più in generale, se $A_1, \dots, A_k$ sono insiemi finiti e $A_i \cap A_j = \varnothing$ per ogni $i \ne j$, allora $\lvert A_1 \cup \dots \cup A_k \rvert = \lvert A_1 \rvert + \dots + \lvert A_k \rvert$.
:::

::: proof
Sia $m = \lvert A \rvert$ e $n = \lvert B \rvert$, con le biiezioni $f \colon [m] \to A$ e $g \colon [n] \to B$. Definisci $h \colon [m + n] \to A \cup B$ ponendo $h(i) = f(i)$ per $i \le m$ e $h(i) = g(i - m)$ per $i > m$. Questo è il conteggio della @fig:sum-rule.

L'applicazione $h$ è suriettiva. Un elemento di $A$ è $f(i)$ per qualche $i \le m$, quindi è $h(i)$. Un elemento di $B$ è $g(j)$ per qualche $j \le n$, quindi è $h(m + j)$.

L'applicazione $h$ è iniettiva. Sia $h(i) = h(i')$. Se sia $i$ sia $i'$ sono al massimo $m$, allora $f(i) = f(i')$, e $i = i'$ perché $f$ è iniettiva. Se entrambi sono maggiori di $m$, allora $g(i - m) = g(i' - m)$ e di nuovo $i = i'$. Se $i \le m < i'$, allora $h(i)$ sta in $A$ e $h(i')$ sta in $B$, quindi sono diversi perché $A \cap B = \varnothing$. Questo caso non può verificarsi.

Quindi $h$ è una biiezione e $\lvert A \cup B \rvert = m + n$. Per $k$ insiemi si procede per induzione su $k$. Il caso $k = 1$ non richiede dimostrazione. Per $k \ge 2$, l'insieme $A_1 \cup \dots \cup A_{k-1}$ è disgiunto da $A_k$, perché $A_k$ è disgiunto da ogni $A_i$ con $i < k$. Il caso di due insiemi e il caso $k - 1$ danno $\lvert A_1 \cup \dots \cup A_k \rvert = (\lvert A_1 \rvert + \dots + \lvert A_{k-1} \rvert) + \lvert A_k \rvert$.
:::

::: lean thm:sum-rule
:::

Il teorema è la **regola della somma**. In pratica dice: per contare un insieme, suddividilo in casi che non si sovrappongono e che non lasciano fuori niente, conta ogni caso e somma.

::: example ex:cnt-grid-squares (Quadrati in una griglia)
Quanti quadrati di qualsiasi dimensione puoi trovare in una griglia $3 \times 3$ di quadrati unitari? Dividi i quadrati per lato. Ci sono 9 quadrati di lato 1. Un quadrato di lato 2 ha il vertice in basso a sinistra in uno dei 4 punti della griglia, e c'è 1 quadrato di lato 3. Nessun quadrato ha due lati in comune con un altro caso, quindi i casi sono disgiunti, e la regola della somma dà $9 + 4 + 1 = 14$ quadrati.
:::

::: example ex:cnt-repdigits (Numeri con cifre uguali)
Quanti interi positivi minori di 1000 hanno tutte le cifre uguali? Dividili per numero di cifre. Con una cifra ce ne sono 9, $1, \dots, 9$. Con due cifre, il numero è $11d$ per una cifra $d$ da 1 a 9, quindi di nuovo 9. Con tre cifre è $111d$, e sono altri 9. Il totale è $27$.
:::

Un insieme e una sua parte danno una seconda forma della regola. Se $B \subseteq A$, allora $A$ è l'unione disgiunta di $B$ e $A \setminus B$.

::: corollary cor:cnt-complement (La regola del complementare)
Sia $A$ un insieme finito e $B \subseteq A$. Allora $\lvert A \setminus B \rvert = \lvert A \rvert - \lvert B \rvert$.
:::

::: proof
Gli insiemi $B$ e $A \setminus B$ sono disgiunti e la loro unione è $A$. Per il @thm:sum-rule, $\lvert A \rvert = \lvert B \rvert + \lvert A \setminus B \rvert$.
:::

::: lean cor:cnt-complement
:::

Il complementare aiuta quando gli oggetti che ti interessano sono molti e gli altri sono pochi. Tra gli interi di $[100]$, i multipli di 5 sono $5, 10, \dots, 100$, cioè 20 numeri, quindi $100 - 20 = 80$ interi in $[100]$ non sono multipli di 5. La sezione successiva usa il complementare per i numeri che contengono una data cifra.

::: pitfall pit:cnt-overlap (Casi che si sovrappongono)
In una classe, 12 studenti studiano francese e 9 studiano spagnolo. La classe non deve necessariamente avere 21 studenti che studiano una lingua: uno studente che studia entrambe le lingue è contato in entrambi i conteggi. La regola della somma richiede casi disgiunti. Il Capitolo 5 dà la regola per insiemi che si sovrappongono, $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$, e la sua forma per molti insiemi.
:::

::: pitfall pit:cnt-missing-case (Un caso dimenticato)
«Quadrati in una griglia» contiene anche i quadrati inclinati i cui vertici sono punti della griglia. In una griglia $3 \times 3$ ce ne sono 6, quindi il conteggio di tutti i quadrati con vertici sulla griglia è 20, non 14. Prima di sommare, di' a parole quali sono i casi, e verifica che ogni oggetto rientri esattamente in uno di essi.
:::

::: check chk:cnt-sum
1. Uno scaffale contiene 5 romanzi, 7 raccolte di poesie e 3 atlanti. In quanti modi puoi prendere un libro?
2. Quanti quadrati con lati lungo le linee della griglia ha una griglia $4 \times 4$ di quadrati unitari?
3. Quanti interi in $[60]$ non sono multipli di 4?
:::
