---
title: I numeri di Catalan
source: content/D1-discrete-mathematics/07-generating-functions/04-catalan-numbers.md
source_hash: "251ac5cb"
translator: agent
reviewed_by: ""
---

Torniamo alla domanda dell'inizio del capitolo. Un albero binario è vuoto, oppure è una radice insieme a una coppia ordinata $(L, R)$ di alberi binari, il sottoalbero sinistro e quello destro della radice. I nodi dell'albero sono la radice e i nodi di $L$ e $R$. La @fig:gf-binary-trees mostra i cinque alberi binari con tre nodi. Sinistra e destra qui sono diverse: una radice con un solo figlio sinistro e una radice con un solo figlio destro sono due alberi diversi.

::: definition def:catalan-number (Numero di Catalan)
Per $n \ge 0$, il **numero di Catalan** $C_n$ è il numero degli alberi binari con $n$ nodi.
:::

::: lean def:catalan-number
:::

L'albero vuoto dà $C_0 = 1$. Un albero con $n + 1$ nodi è una radice, un sottoalbero sinistro con un certo numero $k$ di nodi e un sottoalbero destro con $n - k$ nodi. Per la regola della somma su $k$ e la regola del prodotto,
$$ C_{n+1} = \sum_{k=0}^{n} C_k C_{n-k} = C_0 C_n + C_1 C_{n-1} + \dots + C_n C_0 \qquad (n \ge 0) . $$ {#eq:gf-catalan-rule}
Da questa regola, $C_1 = 1$, $C_2 = 2$, $C_3 = 5$, $C_4 = 14$, $C_5 = 42$ e $C_6 = 132$. Il secondo membro dell'@eq:gf-catalan-rule è una convoluzione della successione con sé stessa, quindi l'@eq:gf-convolution trasforma la regola in un'equazione per la funzione generatrice.

::: proposition prop:gf-catalan-equation (L'equazione della serie di Catalan)
La funzione generatrice $C(x) = \sum_{n \ge 0} C_n x^n$ soddisfa
$$ C(x) = 1 + x \, C(x)^2 . $$ {#eq:gf-catalan-equation}
:::

::: proof
Per l'@eq:gf-convolution, il coefficiente di $x^n$ in $C(x)^2$ è $\sum_{k=0}^n C_k C_{n-k} = C_{n+1}$. Quindi il coefficiente di $x^{n+1}$ in $x C(x)^2$ è $C_{n+1}$ per ogni $n \ge 0$, e il suo termine noto è 0. Aggiungendo 1 si ottiene il termine noto $C_0 = 1$.
:::

::: lean prop:gf-catalan-equation
:::

## La formula

Con i numeri al posto delle serie, la formula risolutiva risolve l'@eq:gf-catalan-equation come $C = \frac{1 - \sqrt{1 - 4x}}{2x}$. In questo capitolo non abbiamo radici quadrate di serie, ma l'idea alla base della formula funziona comunque. La formula risolutiva deriva dal completamento del quadrato, e lo stesso vale per la dimostrazione che segue.

::: theorem thm:catalan-formula (La formula di Catalan)
Per ogni $n \ge 0$,
$$ C_n = \frac{1}{n + 1} \binom{2n}{n} = \frac{(2n)!}{n! \, (n + 1)!} . $$ {#eq:gf-catalan-formula}
:::

::: proof
Sia $D(x) = 1 - 2x C(x) = \sum_{n \ge 0} d_n x^n$. Allora $d_0 = 1$ e $d_n = -2 C_{n-1}$ per $n \ge 1$. Per l'@eq:gf-catalan-equation, $x C(x)^2 = C(x) - 1$, quindi
$$ D(x)^2 = 1 - 4x C(x) + 4x \cdot x C(x)^2 = 1 - 4x C(x) + 4x (C(x) - 1) = 1 - 4x . $$
Deriva con la @prop:gf-derivative: $2 D(x) D'(x) = -4$. Moltiplica per $D(x)$ e usa $D(x)^2 = 1 - 4x$:
$$ (1 - 4x) D'(x) = -2 D(x) . $$
Confronta i coefficienti di $x^n$: $(n + 1) d_{n+1} - 4n \, d_n = -2 d_n$, cioè
$$ (n + 1) \, d_{n+1} = (4n - 2) \, d_n \qquad (n \ge 0) . $$
Per $n \ge 1$ sostituisci $d_{n+1} = -2C_n$ e $d_n = -2 C_{n-1}$, e dividi per $-2$:
$$ C_n = \frac{4n - 2}{n + 1} \, C_{n-1} \qquad (n \ge 1) . $$ {#eq:gf-catalan-ratio}
Ora dimostriamo @eq:gf-catalan-formula per induzione su $n$. Per $n = 0$ entrambi i membri valgono 1. Sia $n \ge 1$ e supponi che la formula valga per $n - 1$. Allora
$$ C_n = \frac{2(2n - 1)}{n + 1} \cdot \frac{(2n - 2)!}{(n - 1)! \, n!} = \frac{2n (2n - 1) (2n - 2)!}{n (n - 1)! \cdot (n + 1) n!} = \frac{(2n)!}{n! \, (n + 1)!} , $$
dove abbiamo moltiplicato numeratore e denominatore per $n$.
:::

::: lean thm:catalan-formula
:::

La regola @eq:gf-catalan-ratio è un modo veloce per calcolare: $C_7 = \frac{26}{8} \cdot 132 = 429$ e $C_8 = \frac{30}{9} \cdot 429 = 1430$. Mostra anche la crescita. Il fattore $\frac{4n - 2}{n + 1}$ è minore di 4 e tende a 4, quindi $C_n$ cresce di un fattore quasi 4 a ogni passo, un po' più lentamente di $4^n$. Una stima accurata dà $C_n \approx 4^n / (n^{3/2} \sqrt{\pi})$.

## Cammini di Dyck

I numeri di Catalan contano molte altre famiglie, e la regola @eq:gf-catalan-rule è il filo conduttore. Un cammino di Dyck di lunghezza $2n$ è un cammino nel piano da $(0, 0)$ a $(2n, 0)$ con passi $U = (1, 1)$ e $D = (1, -1)$ che non scende mai sotto l'asse orizzontale. Lo scriviamo come una parola nelle lettere $U$ e $D$. Una parola con $n$ lettere $U$ e $n$ lettere $D$ è un cammino di Dyck esattamente quando ogni suo prefisso ha almeno tante lettere $U$ quante lettere $D$. La @fig:gf-dyck mostra i cinque cammini di Dyck di lunghezza 6.

::: figure fig:gf-dyck {fig=d1-dyck-paths width=0.95}
I cinque cammini di Dyck di lunghezza 6, con passi verso l'alto e verso il basso che non scendono mai sotto l'asse. Sotto ogni cammino c'è la sua parola nelle lettere $U$ e $D$.
:::

::: proposition prop:gf-dyck-count (Conteggio dei cammini di Dyck)
Per ogni $n \ge 0$, il numero dei cammini di Dyck di lunghezza $2n$ è $C_n$.
:::

::: proof
Sia $c_n$ il numero dei cammini di Dyck di lunghezza $2n$; allora $c_0 = 1$ per il cammino vuoto. Un cammino $P$ di lunghezza $2n + 2$ inizia con $U$. Sia $(2k + 2, 0)$ il primo punto dopo l'inizio in cui $P$ ritorna sull'asse. Allora $P = U P_1 D P_2$, dove $P_1$ è la parte tra il primo passo e questo ritorno, traslata in alto di un'unità, e $P_2$ è il resto. Qui $P_1$ è un cammino di Dyck di lunghezza $2k$, poiché non tocca l'asse prima della fine, e $P_2$ è un cammino di Dyck di lunghezza $2(n - k)$. Viceversa, ogni scelta di $k$ e di $P_1$ e $P_2$ dà un cammino $U P_1 D P_2$ di lunghezza $2n + 2$ il cui primo ritorno è in $(2k + 2, 0)$. Quindi $c_{n+1} = \sum_{k=0}^{n} c_k c_{n-k}$. Questa è la regola @eq:gf-catalan-rule con la stessa condizione iniziale $c_0 = C_0$, quindi $c_n = C_n$ per ogni $n$ per induzione forte.
:::

::: lean prop:gf-dyck-count
:::

I cammini reticolari danno una seconda dimostrazione della formula di Catalan, senza funzioni generatrici.

::: proof (Seconda dimostrazione di @thm:catalan-formula)
Trasforma ogni passo $U$ in un passo verso est e ogni passo $D$ in un passo verso nord. Una parola con $n$ lettere di ciascun tipo diventa un cammino reticolare da $(0, 0)$ a $(n, n)$ (@def:lattice-path). Un prefisso della parola con $u$ lettere $U$ e $d$ lettere $D$ termina nel punto $(u, d)$. Quindi la parola è un cammino di Dyck esattamente quando il suo cammino reticolare non sale mai sopra la diagonale $y = x$. Per il @cor:bin-paths-below con $m = n$ ci sono $\binom{2n}{n} - \binom{2n}{n-1} = \frac{1}{n+1}\binom{2n}{n}$ cammini di questo tipo. Per la @prop:gf-dyck-count questo numero è $C_n$.
:::

## Parentesi e triangolazioni

La dimostrazione della @prop:gf-dyck-count mette in corrispondenza i cammini di Dyck con gli alberi binari. All'albero vuoto associa la parola vuota, e a un albero con i sottoalberi $L$ e $R$ la parola
$$ w(T) = U \, w(L) \, D \, w(R) . $$
Per induzione sul numero dei nodi, $w$ è una biiezione dagli alberi binari con $n$ nodi ai cammini di Dyck di lunghezza $2n$; la decomposizione $U P_1 D P_2$ qui sopra è la sua inversa. Una terza famiglia si nasconde negli stessi alberi. Appendi una foglia a ogni posto vuoto di un albero binario $T$ con $n$ nodi. Conta i posti vuoti per induzione: l'albero vuoto ne ha uno, e una radice aggiunge i posti vuoti di $L$ e di $R$. Quindi ci sono $n + 1$ foglie, che chiamiamo $a, b, c, \dots$ da sinistra a destra. Ora leggi l'albero come una disposizione di parentesi: una foglia è il suo nome, e un nodo è il prodotto tra parentesi $(X Y)$ della sua parte sinistra $X$ e della sua parte destra $Y$. La @fig:gf-bijections mostra i tre oggetti per un albero.

::: figure fig:gf-bijections {fig=d1-catalan-bijections width=0.9}
Un albero binario con tre nodi, il suo cammino di Dyck $UUDDUD$ e la sua disposizione di parentesi $((ab)(cd))$. Le quattro piccole foglie $a$, $b$, $c$ e $d$ stanno sui posti vuoti dell'albero, da sinistra a destra.
:::

Quindi $C_n$ conta i modi di inserire parentesi in un prodotto $a_0 a_1 \cdots a_n$ di $n + 1$ fattori, in modo che ogni coppia di parentesi racchiuda un prodotto di due fattori. Per $abcd$ queste sono $(((ab)c)d)$, $((a(bc))d)$, $((ab)(cd))$, $(a((bc)d))$ e $(a(b(cd)))$. Ogni disposizione di parentesi dice a un computer in che ordine eseguire $n$ moltiplicazioni.

::: proposition prop:gf-triangulations (Triangolazioni di un poligono)
Per ogni $n \ge 1$, un poligono convesso con $n + 2$ vertici si può suddividere in triangoli, con diagonali che non si tagliano, in esattamente $C_n$ modi.
:::

::: proof
Sia $t_n$ il numero di queste triangolazioni di un poligono convesso con i vertici $0, 1, \dots, n + 1$ in ordine, e poni $t_0 = 1$ per un poligono con due vertici, un segmento. In una triangolazione il lato da $0$ a $n + 1$ appartiene a esattamente un triangolo. Il suo terzo vertice $k$ è uno tra $1, \dots, n$. Il triangolo divide il poligono nel poligono con i vertici $0, \dots, k$ e nel poligono con i vertici $k, \dots, n + 1$. Questi hanno $k + 1$ e $n - k + 2$ vertici, e il resto della triangolazione è una triangolazione di ciascuno. Quindi $t_n = \sum_{k=1}^{n} t_{k-1} t_{n-k}$, che è @eq:gf-catalan-rule con l'indice traslato di uno. Poiché $t_0 = 1$, si ha $t_n = C_n$ per induzione forte. La @fig:gf-triangulations mostra il caso $n = 4$.
:::

::: lean prop:gf-triangulations
:::

::: figure fig:gf-triangulations {fig=d1-triangulations width=0.95}
Le quattordici triangolazioni di un esagono convesso. Ciascuna ha tre diagonali e quattro triangoli. Un esagono ha $n + 2 = 6$ vertici, e $C_4 = 14$.
:::

Tre dimostrazioni in questa sezione hanno usato lo stesso schema: dividere un oggetto in un punto naturale in due oggetti più piccoli della stessa famiglia. Lo schema dà sempre la regola @eq:gf-catalan-rule, e la funzione generatrice completa il lavoro. [@stanley2015] elenca più di duecento famiglie contate dai numeri di Catalan.

::: check chk:gf-catalan
1. Calcola $C_9$ da $C_8 = 1430$ con l'@eq:gf-catalan-ratio.
2. Trova l'albero binario il cui cammino di Dyck è $UDUDUD$.
3. Elenca di nuovo le 5 disposizioni di parentesi di un prodotto $abcd$, e trova l'impaginazione dell'albero la cui radice ha un solo figlio destro, che a sua volta ha un solo figlio destro.
:::
