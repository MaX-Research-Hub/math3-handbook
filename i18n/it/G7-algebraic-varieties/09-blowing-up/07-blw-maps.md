---
title: Applicazioni razionali e scoppiamenti
source: content/G7-algebraic-varieties/09-blowing-up/07-blw-maps.md
source_hash: "0cf73d5a"
translator: agent
reviewed_by: ""
---

## La trasformazione di Cremona

L'applicazione razionale $\mathbb{A}^2 \dashrightarrow \mathbb{P}^1$, $(x, y) \mapsto [x : y]$, non è definita nell'origine. Sullo scoppiamento $B$ diventa un morfismo, la seconda proiezione $B \to \mathbb{P}^1$. Uno scoppiamento può fare lo stesso per altre applicazioni razionali di superfici. Ricorda la trasformazione di Cremona quadratica $\kappa([x : y : z]) = [yz : xz : xy]$ della @prop:mrat-cremona. Non è definita nei punti coordinati $p_1 = [1 : 0 : 0]$, $p_2 = [0 : 1 : 0]$, $p_3 = [0 : 0 : 1]$, e manda ogni retta coordinata in un punto.

Possiamo scoppiare più punti di una superficie uno dopo l'altro. Ogni scoppiamento cambia la superficie solo sopra il proprio punto, quindi l'ordine non conta.

::: proposition prop:blw-cremona (La trasformazione di Cremona con gli scoppiamenti) {lean="none: Mathlib has no scoppiamenti of P^2 at points, so the Cremona transformation by scoppiamentis has no statement there"}
Sia
$$ G = \{ ([x : y : z], [x' : y' : z']) \in \mathbb{P}^2 \times \mathbb{P}^2 : xx' = yy' = zz' \} , $$ {#eq:blw-cremona}
con le due proiezioni $\sigma, \tau : G \to \mathbb{P}^2$.

1. $\sigma$ è lo scoppiamento di $\mathbb{P}^2$ nei punti $p_1, p_2, p_3$, e lo stesso vale per $\tau$.
2. $G$ è la chiusura del grafico di $\kappa$. Vale $\tau = \kappa \circ \sigma$ dove $\kappa \circ \sigma$ è definita.
3. Sia $E_i = \sigma^{-1}(p_i)$, e siano $L_1, L_2, L_3$ le trasformate strette delle rette $x = 0$, $y = 0$, $z = 0$ con $\sigma$. Allora $\tau$ manda $L_i$ nel punto $p_i$, e manda $E_1, E_2, E_3$ sulle rette $x' = 0$, $y' = 0$, $z' = 0$. Le curve $E_i$ e $L_j$ si incontrano in un punto esattamente quando $i \ne j$.
:::

::: proof
*Parte 1.* Sopra il piano $z = 1$ le equazioni sono $xx' = yy'$ e $z' = xx'$. Quindi $x'$ e $y'$ non sono tutti e due $0$, e $[x' : y' : z']$ è determinato da $x, y$ e $[x' : y']$. Con $[u : v] = [y' : x']$ l'equazione $xx' = yy'$ diventa $xv = yu$. Questa è l'@eq:blw-plane, quindi sopra questo piano $G$ è lo scoppiamento di $p_3$. Allo stesso modo sopra i piani $x = 1$ e $y = 1$ è lo scoppiamento di $p_1$ e di $p_2$. Questi tre piani ricoprono $\mathbb{P}^2$. Le equazioni non cambiano quando si scambiano i due fattori, quindi lo stesso vale per $\tau$.

*Parte 2.* Per la parte 1, $G$ è irriducibile. Il suo sottoinsieme aperto non vuoto $xyz \ne 0$ è formato dalle coppie con $[x' : y' : z'] = [1/x : 1/y : 1/z] = [yz : xz : xy]$, quindi è parte del grafico di $\kappa$.

*Parte 3.* Sopra $p_3$ le equazioni dicono $z' = 0$, e $E_3 = \{ p_3 \} \times \{ z' = 0 \}$. Un punto della retta $x = 0$ con $yz \ne 0$ ha $y' = z' = 0$, quindi $\tau$ lo manda, e quindi tutto $L_1$, in $p_1$. Gli altri indici sono analoghi. La retta $x = 0$ contiene $p_2$ e $p_3$ ma non $p_1$, e la sua trasformata stretta incontra $E_2$ ed $E_3$ nel punto della sua direzione.
:::

Quindi $\kappa$ scoppia tre punti e poi contrae tre curve a punti (@fig:blw-cremona).

::: figure fig:blw-cremona {fig=g7-blw-cremona width=0.95}
Il triangolo delle rette coordinate, l'esagono sul piano scoppiato, e il triangolo dall'altra parte. A sinistra i punti diventano i lati $E_i$ dell'esagono. A destra i lati $L_i$ diventano punti. La fila di numeri su ogni lato dell'esagono è la sua classe, che definiamo nella @sec:blw-classes. Ogni lato ha numero di autointersezione $-1$.
:::

## La quadrica e il piano

La proiezione di una quadrica liscia da uno dei suoi punti è un'applicazione birazionale al piano. Usiamo il modello $\mathbb{P}^1 \times \mathbb{P}^1$ della @prop:mrat-segre con le coordinate $[a : b]$ e $[c : d]$.

::: proposition prop:blw-quadric (Una quadrica e un piano) {lean="none: Mathlib has no scoppiamentis of P^2 and of P^1 x P^1 at points, so this statement is not there"}
Sia
$$ B_2 = \{ ([X : Y : Z], [a : b], [c : d]) \in \mathbb{P}^2 \times \mathbb{P}^1 \times \mathbb{P}^1 : Xb = Za , \ Xd = Yc \} . $$ {#eq:blw-quadric}
La proiezione sul primo fattore è lo scoppiamento di $\mathbb{P}^2$ nei punti $p_2 = [0 : 1 : 0]$ e $p_3 = [0 : 0 : 1]$. La proiezione sugli altri due fattori è lo scoppiamento di $\mathbb{P}^1 \times \mathbb{P}^1$ nel punto $o = ([0 : 1], [0 : 1])$. La sua curva eccezionale è la trasformata stretta della retta $X = 0$ per $p_2$ e $p_3$. Le trasformate strette delle due rette $a = 0$ e $c = 0$ della quadrica per $o$ sono le curve eccezionali sopra $p_3$ e $p_2$.
:::

La dimostrazione è l'@exr:blw-quadric. L'applicazione dalla quadrica al piano è $[ac : ad : bc]$, la proiezione della quadrica di Segre dal punto $o$ (@fig:blw-quadric).

::: figure fig:blw-quadric {fig=g7-blw-quadric width=0.95}
La proiezione di una quadrica dal suo punto $o$ a un piano. Le due rette della quadrica per $o$ sono contratte nei punti $p_2$ e $p_3$. Il punto $o$ viene scoppiato, e le sue direzioni diventano i punti della retta per $p_2$ e $p_3$.
:::

::: check chk:blw-maps
1. Quale delle sei curve $E_i, L_i$ viene contratta a un punto da $\sigma$, e quale da $\tau$? Dai una curva su $G$ che tutte e due le applicazioni mandano su una retta.
2. L'applicazione $\mathbb{P}^2 \dashrightarrow \mathbb{P}^1$, $[x : y : z] \mapsto [x : y]$, non è definita in $p_3$. Descrivi le fibre del morfismo che definisce sullo scoppiamento di $\mathbb{P}^2$ in $p_3$.
:::
