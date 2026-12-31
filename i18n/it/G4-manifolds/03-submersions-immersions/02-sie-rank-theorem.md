---
title: Il teorema del rango
source: content/G4-manifolds/03-submersions-immersions/02-sie-rank-theorem.md
source_hash: "b0620836"
translator: agent
reviewed_by: ""
---

Un'applicazione lineare di rango $r$ è, in basi opportune, l'applicazione $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^r, 0, \dots, 0)$. Il teorema del rango afferma lo stesso per un'applicazione liscia di rango costante $r$, con le carte al posto delle basi. La sua dimostrazione usa due volte il teorema della funzione inversa del Capitolo 2.

## L'enunciato

::: theorem thm:sie-rank-theorem (Teorema del rango) {lean="none: Mathlib has no constant rank theorem"}
Sia $F \colon M \to N$ un'applicazione liscia tra varietà di dimensioni $m$ e $n$, di rango costante $r$ in un intorno di un punto $p$. Allora esistono una carta $(U, \varphi)$ di $M$ in $p$ e una carta $(V, \psi)$ di $N$ in $F(p)$ con $F(U) \subseteq V$ e
$$ \psi \circ F \circ \varphi^{-1}(x^1, \dots, x^r, x^{r+1}, \dots, x^m) = (x^1, \dots, x^r, 0, \dots, 0) . $$ {#eq:sie-rank-form}
:::

È il **teorema del rango**, chiamato anche teorema del rango costante. Nelle carte dell'@eq:sie-rank-form, gli insiemi di livello di $F$ vicino a $p$ sono le fette in cui $x^1, \dots, x^r$ sono fisse, e l'immagine di $U$ è la fetta in cui le ultime $n - r$ coordinate si annullano. L'ipotesi di rango costante è essenziale. L'applicazione $F(x, y) = (x^2, y)$ del @chk:sie-rank ha rango $1$ sulla retta $x = 0$ e rango $2$ altrove. L'immagine di ogni intorno di $(0, 0)$ è contenuta nel semipiano $x \ge 0$ e contiene punti con $x > 0$ vicini a $(0, 0)$, quindi non è un pezzo di retta né un insieme aperto. Quindi nessuna carta dà la forma @eq:sie-rank-form né con $r = 1$ né con $r = 2$.

## La dimostrazione

La dimostrazione ha quattro passi. Prima lavoriamo in carte e riordiniamo le coordinate, in modo che una sottomatrice $r \times r$ della matrice jacobiana sia invertibile. Poi un cambio di coordinate in $M$, grazie al teorema della funzione inversa, rende le prime $r$ componenti di $F$ uguali a $x^1, \dots, x^r$. Quindi il rango costante forza le altre componenti a dipendere solo da $x^1, \dots, x^r$. Infine un cambio di coordinate in $N$ le elimina.

::: proof
*Passo 1: ridurre a $\mathbb{R}^m$ e $\mathbb{R}^n$.* Prendi carte in $p$ e $F(p)$ e sostituisci $F$ con il suo rappresentante locale. Così $F$ è un'applicazione liscia da un insieme aperto $W_0 \subseteq \mathbb{R}^m$ a $\mathbb{R}^n$, con $p = \mathbf{0}$, $F(\mathbf{0}) = \mathbf{0}$ e $\operatorname{rank} DF = r$ su $W_0$. La matrice $DF(\mathbf{0})$ ha una sottomatrice invertibile $r \times r$. Dopo aver riordinato le coordinate di $\mathbb{R}^m$ e di $\mathbb{R}^n$, che sono carte lineari, quella sottomatrice è il blocco in alto a sinistra. Scrivi i punti di $\mathbb{R}^m$ come $(\mathbf{x}, \mathbf{y})$ con $\mathbf{x} \in \mathbb{R}^r$ e $\mathbf{y} \in \mathbb{R}^{m-r}$, e scrivi $F = (Q, R)$ con $Q$ le prime $r$ componenti. Allora la matrice $\partial Q / \partial \mathbf{x}$ è invertibile in $\mathbf{0}$.

*Passo 2: raddrizzare $Q$.* Sia $\varphi(\mathbf{x}, \mathbf{y}) = \big( Q(\mathbf{x}, \mathbf{y}), \mathbf{y} \big)$ su $W_0$. La sua matrice jacobiana in $\mathbf{0}$ è
$$ D\varphi(\mathbf{0}) = \begin{pmatrix} \partial Q / \partial \mathbf{x} & \partial Q / \partial \mathbf{y} \\ 0 & I_{m-r} \end{pmatrix} , $$
che è invertibile. Per il teorema della funzione inversa (@thm:inverse-function), $\varphi$ manda un insieme aperto $U_0 \ni \mathbf{0}$ in modo diffeomorfo su un insieme aperto $W \ni \mathbf{0}$. Quindi $\varphi$ è una carta di $\mathbb{R}^m$ vicino a $\mathbf{0}$. La sua inversa ha la forma $\varphi^{-1}(\mathbf{u}, \mathbf{y}) = \big( A(\mathbf{u}, \mathbf{y}), \mathbf{y} \big)$ con $Q\big( A(\mathbf{u}, \mathbf{y}), \mathbf{y} \big) = \mathbf{u}$. Quindi
$$ F \circ \varphi^{-1}(\mathbf{u}, \mathbf{y}) = \big( \mathbf{u}, \tilde{R}(\mathbf{u}, \mathbf{y}) \big) , \qquad \tilde{R}(\mathbf{u}, \mathbf{y}) = R\big( A(\mathbf{u}, \mathbf{y}), \mathbf{y} \big) . $$

*Passo 3: usare il rango costante.* La matrice jacobiana di $F \circ \varphi^{-1}$ è
$$ \begin{pmatrix} I_r & 0 \\ \partial \tilde{R} / \partial \mathbf{u} & \partial \tilde{R} / \partial \mathbf{y} \end{pmatrix} . $$
Per la regola della catena è $DF$ moltiplicata per la matrice invertibile $D\varphi^{-1}$, quindi il suo rango è $r$ su $W$. Le operazioni sulle righe che usano le prime $r$ righe annullano il blocco $\partial \tilde{R} / \partial \mathbf{u}$ e non cambiano il rango. Così il rango è $r + \operatorname{rank}(\partial \tilde{R} / \partial \mathbf{y})$, e quindi $\partial \tilde{R} / \partial \mathbf{y} = 0$ su $W$. Restringi $W$ a un prodotto $W' \times W''$ di palle aperte centrate in $\mathbf{0}$. Lungo ogni segmento nelle direzioni $\mathbf{y}$, $\tilde{R}$ è costante, quindi $\tilde{R}(\mathbf{u}, \mathbf{y}) = S(\mathbf{u})$ con $S(\mathbf{u}) = \tilde{R}(\mathbf{u}, \mathbf{0})$, un'applicazione liscia su $W'$.

*Passo 4: raddrizzare $S$.* Sia $\psi(\mathbf{v}, \mathbf{w}) = \big( \mathbf{v}, \mathbf{w} - S(\mathbf{v}) \big)$ sull'insieme aperto $V = W' \times \mathbb{R}^{n-r}$ di $\mathbb{R}^n$. È un diffeomorfismo di $V$ su se stesso, con inversa $(\mathbf{v}, \mathbf{w}) \mapsto \big( \mathbf{v}, \mathbf{w} + S(\mathbf{v}) \big)$, quindi è una carta. Per $(\mathbf{u}, \mathbf{y}) \in W' \times W''$ il punto $F \circ \varphi^{-1}(\mathbf{u}, \mathbf{y}) = \big( \mathbf{u}, S(\mathbf{u}) \big)$ appartiene a $V$, e
$$ \psi \circ F \circ \varphi^{-1}(\mathbf{u}, \mathbf{y}) = \big( \mathbf{u}, S(\mathbf{u}) - S(\mathbf{u}) \big) = (\mathbf{u}, \mathbf{0}) . $$
Sia $Z \subseteq \mathbb{R}^n$ l'immagine della carta di $N$ in $F(p)$ del Passo 1. I punti $F \circ \varphi^{-1}(\mathbf{u}, \mathbf{y})$ stanno in $V \cap Z$, e $\psi$ ristretta all'insieme aperto $V \cap Z$ è ancora una carta. Con $U = \varphi^{-1}(W' \times W'')$, componendo con le prime carte, ottieni l'@eq:sie-rank-form.
:::

## Immersioni e submersioni

Un'immersione ha rango costante $m$, e una submersione rango costante $n$. Quindi il teorema si applica a tutte e due senza ipotesi aggiuntive, e dà le loro forme locali.

::: corollary cor:sie-local-forms (Forme locali delle immersioni e delle submersioni) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
Sia $F \colon M \to N$ liscia, con $m = \dim M$ e $n = \dim N$, e sia $p \in M$.

1. Se $F$ è un'immersione in $p$, esistono carte in $p$ e in $F(p)$ in cui $F$ è $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^m, 0, \dots, 0)$.
2. Se $F$ è una submersione in $p$, esistono carte in $p$ e in $F(p)$ in cui $F$ è $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^n)$.
:::

::: proof
Per la @prop:sie-rank-semicontinuous, $F$ ha rango $m$, oppure $n$, in un intorno di $p$, il massimo possibile. Applica il @thm:sie-rank-theorem con $r = m$, oppure $r = n$. Per $r = n$ non ci sono zeri da aggiungere.
:::

La @fig:sie-normal-forms disegna tutte e due le forme. A sinistra, una curva $c(s) = (s, 0.5\sin 1.5s)$ nel piano, e la carta $\psi(x, y) = \big( x, y - 0.5\sin(1.5x) \big)$ del Passo 4, che la trasforma nell'asse $y = 0$. A destra, la submersione $F(x, y) = y - 0.4x^2$, le cui curve di livello sono parabole, e la carta $\varphi(x, y) = (x, y - 0.4x^2)$ del Passo 2, in cui $F$ è la proiezione $(u, v) \mapsto v$ e le curve di livello sono rette orizzontali.

::: figure fig:sie-normal-forms {fig=g4-sie-normal-forms width=1.0}
Le forme locali del @cor:sie-local-forms. (a) L'immersione $c(s) = (s, 0.5\sin 1.5s)$ con la griglia della carta $\psi$, le cui rette orizzontali seguono la curva. (b) La stessa griglia dopo $\psi$: la curva è l'asse. (c) Le curve di livello della submersione $F(x, y) = y - 0.4x^2$, con $F = 0$ più spessa. (d) Dopo la carta $\varphi$, le curve di livello sono rette orizzontali.
:::

Per $m = n$ tutti e due i casi sono il teorema della funzione inversa: un'immersione o una submersione tra varietà della stessa dimensione è un diffeomorfismo locale. Il teorema del rango dà anche un teorema sugli insiemi di livello per le applicazioni di rango costante. Se $F$ ha rango costante $r$ su $M$, allora nelle carte dell'@eq:sie-rank-form ogni insieme di livello $F^{-1}(q)$ incontra $U$ in una fetta di dimensione $m - r$. La @sec:sie-level-sets lo usa con $r = n$.

::: check chk:sie-rank-theorem
1. Scrivi $F(x, y) = x + y^2$ su $\mathbb{R}^2$ nella forma $(u, v) \mapsto u$ mediante una carta della forma $\varphi(x, y) = (x + y^2, y)$. Quanto vale $\varphi^{-1}$?
2. L'applicazione $F(x, y) = (x + y, (x + y)^2)$ ha rango costante $1$. Trova l'applicazione $S$ del Passo 3 nel punto $(0, 0)$.
3. Perché il teorema non vale per $F(x) = x^3$ in $0$, con $m = n = 1$?
:::
