---
title: Il teorema delle funzioni implicite in generale
source: content/N2-multivariable-calculus/08-inverse-implicit/05-inv-implicit.md
source_hash: "5b6a0297"
translator: agent
reviewed_by: ""
---

Un sistema di $m$ equazioni in $n$ incognite, con $m < n$, di solito lascia libere $n - m$ incognite e fissa le altre $m$. Per un sistema lineare $A\mathbf{u} + B\mathbf{w} = \mathbf{c}$ con $\mathbf{u}$ in $\mathbb{R}^{n-m}$, $\mathbf{w}$ in $\mathbb{R}^m$ e una matrice invertibile $B$ di tipo $m \times m$, ciò è esatto: per ogni $\mathbf{u}$ esiste un unico $\mathbf{w}$, cioè $\mathbf{w} = B^{-1}(\mathbf{c} - A\mathbf{u})$. Il teorema delle funzioni implicite dice che un sistema non lineare si comporta allo stesso modo vicino a un punto, quando il blocco $B$ della sua matrice jacobiana è invertibile.

## Notazione

Sia $U \subseteq \mathbb{R}^n$ un insieme aperto e sia $\mathbf{F} \colon U \to \mathbb{R}^m$ con $1 \le m < n$. Scriviamo ogni punto di $\mathbb{R}^n$ come $\mathbf{x} = (\mathbf{u}, \mathbf{w})$, con le prime $n - m$ coordinate in $\mathbf{u}$ e le ultime $m$ coordinate in $\mathbf{w}$. La matrice jacobiana di $\mathbf{F}$ in un punto si divide nello stesso modo in due blocchi,
$$ D\mathbf{F}(\mathbf{x}) = \begin{bmatrix} A(\mathbf{x}) & B(\mathbf{x}) \end{bmatrix} , $$
dove $A(\mathbf{x})$ è la matrice $m \times (n - m)$ delle derivate parziali rispetto alle coordinate di $\mathbf{u}$, e $B(\mathbf{x})$ è la matrice $m \times m$ delle derivate parziali rispetto alle coordinate di $\mathbf{w}$. Per $m = 1$ e $n = 2$, $A = F_x$ e $B = F_y$, e la condizione $B \ne 0$ è la condizione $F_y \ne 0$ del @thm:implicit-function-two-variables.

## Il teorema

::: theorem thm:implicit-function (Teorema delle funzioni implicite)
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto, sia $\mathbf{F} \colon U \to \mathbb{R}^m$ di classe $C^1$ con $1 \le m < n$, sia $\mathbf{a} = (\mathbf{b}, \mathbf{a}_2)$ un punto di $U$, e sia $\mathbf{c} = \mathbf{F}(\mathbf{a})$. Scriviamo $D\mathbf{F}(\mathbf{a}) = \begin{bmatrix} A & B \end{bmatrix}$ come sopra, e supponiamo che la matrice $B$ di tipo $m \times m$ sia invertibile. Allora esistono un insieme aperto $V$ di $\mathbb{R}^{n-m}$ con $\mathbf{b} \in V$, un insieme aperto $W \subseteq U$ con $\mathbf{a} \in W$, e un'applicazione $\boldsymbol{\varphi} \colon V \to \mathbb{R}^m$ di classe $C^1$ con $\boldsymbol{\varphi}(\mathbf{b}) = \mathbf{a}_2$, tali che
$$ \{ \mathbf{x} \in W : \mathbf{F}(\mathbf{x}) = \mathbf{c} \} = \{ (\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) : \mathbf{u} \in V \} . $$ {#eq:inv-implicit-graph}
Per ogni $\mathbf{u}$ in $V$ il blocco $B(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u}))$ è invertibile, e
$$ D\boldsymbol{\varphi}(\mathbf{u}) = -B\big(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})\big)^{-1} A\big(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})\big) , \qquad \text{in particolare} \qquad D\boldsymbol{\varphi}(\mathbf{b}) = -B^{-1} A . $$ {#eq:inv-implicit-jacobian}
Se $\mathbf{F}$ è di classe $C^k$, allora $\boldsymbol{\varphi}$ è di classe $C^k$.
:::

::: lean thm:implicit-function
:::

L'idea della dimostrazione è di aggiungere $n - m$ equazioni al sistema, in modo che abbia tante equazioni quante incognite, e poi di usare il teorema della funzione inversa. Le equazioni aggiunte dicono che $\mathbf{u}$ resta invariato.

::: proof
Definiamo $\mathbf{G} \colon U \to \mathbb{R}^n$ ponendo $\mathbf{G}(\mathbf{u}, \mathbf{w}) = \big(\mathbf{u}, \mathbf{F}(\mathbf{u}, \mathbf{w})\big)$. È di classe $C^1$, e la sua matrice jacobiana ha la forma a blocchi
$$ D\mathbf{G}(\mathbf{x}) = \begin{bmatrix} I & 0 \\ A(\mathbf{x}) & B(\mathbf{x}) \end{bmatrix} , $$
con la matrice identità $I$ di ordine $n - m$ nell'angolo in alto a sinistra.

*La matrice $D\mathbf{G}(\mathbf{x})$ è invertibile esattamente quando lo è $B(\mathbf{x})$.* Abbiamo $D\mathbf{G}(\mathbf{x})(\mathbf{p}, \mathbf{q}) = \big(\mathbf{p}, A(\mathbf{x})\mathbf{p} + B(\mathbf{x})\mathbf{q}\big)$. Se $B(\mathbf{x})$ è invertibile e questo vettore è nullo, allora $\mathbf{p} = \mathbf{0}$, quindi $B(\mathbf{x})\mathbf{q} = \mathbf{0}$ e $\mathbf{q} = \mathbf{0}$. Se $B(\mathbf{x})\mathbf{q} = \mathbf{0}$ con $\mathbf{q} \ne \mathbf{0}$, allora $D\mathbf{G}(\mathbf{x})(\mathbf{0}, \mathbf{q}) = \mathbf{0}$. In entrambi i casi il @thm:invertible-matrix dà l'affermazione.

*L'inversa locale.* In $\mathbf{a}$ il blocco $B$ è invertibile, quindi $D\mathbf{G}(\mathbf{a})$ è invertibile. Per il teorema della funzione inversa (@thm:inverse-function) esistono un insieme aperto $W \subseteq U$ con $\mathbf{a} \in W$ e un insieme aperto $W'$ di $\mathbb{R}^n$ con $\mathbf{G}(\mathbf{a}) = (\mathbf{b}, \mathbf{c}) \in W'$, tali che $\mathbf{G}$ manda $W$ in modo biunivoco su $W'$. L'inversa $\mathbf{H} \colon W' \to W$ è di classe $C^1$. L'applicazione $\mathbf{G}$ non cambia le prime $n - m$ coordinate, e lo stesso vale per $\mathbf{H}$: se $\mathbf{H}(\mathbf{v}, \mathbf{z}) = (\mathbf{u}, \mathbf{w})$, allora $(\mathbf{v}, \mathbf{z}) = \mathbf{G}(\mathbf{u}, \mathbf{w}) = (\mathbf{u}, \mathbf{F}(\mathbf{u}, \mathbf{w}))$, quindi $\mathbf{u} = \mathbf{v}$. Dunque $\mathbf{H}(\mathbf{v}, \mathbf{z}) = (\mathbf{v}, \mathbf{h}(\mathbf{v}, \mathbf{z}))$ per un'applicazione $\mathbf{h} \colon W' \to \mathbb{R}^m$ di classe $C^1$, le ultime $m$ componenti di $\mathbf{H}$.

*La funzione implicita.* Sia $V = \{\mathbf{u} \in \mathbb{R}^{n-m} : (\mathbf{u}, \mathbf{c}) \in W'\}$. È la controimmagine dell'insieme aperto $W'$ tramite l'applicazione continua $\mathbf{u} \mapsto (\mathbf{u}, \mathbf{c})$, quindi è aperto (@prop:top-preimages), e contiene $\mathbf{b}$. Per $\mathbf{u}$ in $V$, poniamo $\boldsymbol{\varphi}(\mathbf{u}) = \mathbf{h}(\mathbf{u}, \mathbf{c})$. È di classe $C^1$ per la regola della catena, e $\boldsymbol{\varphi}(\mathbf{b}) = \mathbf{a}_2$, poiché $\mathbf{H}(\mathbf{b}, \mathbf{c}) = \mathbf{a}$.

*I due insiemi dell'@eq:inv-implicit-graph coincidono.* Sia $\mathbf{u} \in V$. Allora $(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = \mathbf{H}(\mathbf{u}, \mathbf{c})$ appartiene a $W$, e $\mathbf{G}(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = (\mathbf{u}, \mathbf{c})$, quindi $\mathbf{F}(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = \mathbf{c}$. Viceversa, sia $\mathbf{x} = (\mathbf{u}, \mathbf{w})$ in $W$ tale che $\mathbf{F}(\mathbf{x}) = \mathbf{c}$. Allora $\mathbf{G}(\mathbf{x}) = (\mathbf{u}, \mathbf{c})$ appartiene a $\mathbf{G}(W) = W'$, quindi $\mathbf{u} \in V$, e $\mathbf{x} = \mathbf{H}(\mathbf{u}, \mathbf{c}) = (\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u}))$.

*La derivata.* Per $\mathbf{u}$ in $V$, il punto $\mathbf{x} = (\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u}))$ appartiene a $W$, dove $\mathbf{G}$ ha l'inversa differenziabile $\mathbf{H}$. Per la @prop:inverse-derivative-rn, $D\mathbf{G}(\mathbf{x})$ è invertibile, quindi $B(\mathbf{x})$ è invertibile. Deriviamo l'identità $\mathbf{F}(\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u})) = \mathbf{c}$ con la regola della catena (@thm:chain-rule-rn). L'applicazione $\mathbf{u} \mapsto (\mathbf{u}, \boldsymbol{\varphi}(\mathbf{u}))$ ha matrice jacobiana $\begin{bmatrix} I \\ D\boldsymbol{\varphi}(\mathbf{u}) \end{bmatrix}$, quindi
$$ A(\mathbf{x}) + B(\mathbf{x}) \, D\boldsymbol{\varphi}(\mathbf{u}) = 0 , $$
e ne segue l'@eq:inv-implicit-jacobian. Se $\mathbf{F}$ è di classe $C^k$, lo è anche $\mathbf{G}$, e per l'@rem:inv-ck lo sono anche $\mathbf{H}$ e $\boldsymbol{\varphi}$.
:::

In pratica non calcoliamo $\boldsymbol{\varphi}$, ma la sua matrice jacobiana in $\mathbf{b}$ tramite l'@eq:inv-implicit-jacobian, oppure, il che è lo stesso, derivando le equazioni e risolvendo un sistema lineare nelle derivate.

Il teorema risolve rispetto alle ultime $m$ variabili. Un qualsiasi insieme di $m$ variabili va bene, purché le $m$ colonne di $D\mathbf{F}(\mathbf{a})$ che gli corrispondono formino una matrice invertibile: basta rinumerare le variabili in modo che siano le ultime. Quando $D\mathbf{F}(\mathbf{a})$ ha rango $m$, ha $m$ colonne linearmente indipendenti, e il teorema si applica alle variabili corrispondenti. Quali $m$ variabili scegliere dipende dal punto.

## Esempi

::: example ex:inv-sphere-plane (Una circonferenza nello spazio)
La sfera $x^2 + y^2 + z^2 = 6$ e il piano $x + y + z = 4$ si intersecano in una circonferenza, che contiene il punto $\mathbf{a} = (1, 2, 1)$. Qui $n = 3$ e $m = 2$, con
$$ \mathbf{F}(x, y, z) = \begin{bmatrix} x^2 + y^2 + z^2 - 6 \\ x + y + z - 4 \end{bmatrix}, \qquad D\mathbf{F}(\mathbf{a}) = \begin{bmatrix} 2 & 4 & 2 \\ 1 & 1 & 1 \end{bmatrix} . $$
Per risolvere rispetto a $(y, z)$ in funzione di $x$, poniamo $\mathbf{u} = x$ e $\mathbf{w} = (y, z)$:
$$ A = \begin{bmatrix} 2 \\ 1 \end{bmatrix}, \qquad B = \begin{bmatrix} 4 & 2 \\ 1 & 1 \end{bmatrix}, \qquad \det B = 2 . $$
Per il teorema, vicino a $\mathbf{a}$ la circonferenza è il grafico di un'applicazione di classe $C^1$, $x \mapsto (\varphi_1(x), \varphi_2(x))$, e
$$ \begin{bmatrix} \varphi_1'(1) \\ \varphi_2'(1) \end{bmatrix} = -B^{-1}A = -\frac12 \begin{bmatrix} 1 & -2 \\ -1 & 4 \end{bmatrix} \begin{bmatrix} 2 \\ 1 \end{bmatrix} = \begin{bmatrix} 0 \\ -1 \end{bmatrix} . $$
Quindi $y' = 0$ e $z' = -1$ in $\mathbf{a}$, e la circonferenza ha direzione tangente $(1, 0, -1)$ in quel punto. Per $x = 1.1$ l'approssimazione lineare dà $(y, z) \approx (2, 0.9)$, e i valori esatti sono $(1.9908, 0.9092)$.

Possiamo risolvere rispetto a $(x, z)$ in funzione di $y$? Le colonne di $x$ e $z$ formano la matrice $\begin{bmatrix} 2 & 2 \\ 1 & 1 \end{bmatrix}$, che è singolare, quindi il teorema non si applica. Infatti $y$ non può fare da parametro vicino a $\mathbf{a}$: il valore $y = 2$ è il valore massimo di $y$ sulla circonferenza. Dunque per $y$ di poco inferiore a $2$ ci sono due punti della circonferenza vicino a $\mathbf{a}$, mentre per $y > 2$ non ce ne sono. Le colonne di $x$ e $y$ formano la matrice $\begin{bmatrix} 2 & 4 \\ 1 & 1 \end{bmatrix}$ con determinante $-2$, quindi vicino a $\mathbf{a}$ possiamo anche risolvere rispetto a $(x, y)$ in funzione di $z$.
:::

::: example ex:inv-which-variables (Risolvere rispetto alle variabili giuste)
Il sistema
$$ x^2 - y^2 + uv = 1, \qquad 2xy + u - v = 0 $$
vale in $(x, y, u, v) = (1, 0, 0, 0)$. La matrice jacobiana dei primi membri, nell'ordine $(x, y, u, v)$, è
$$ \begin{bmatrix} 2x & -2y & v & u \\ 2y & 2x & 1 & -1 \end{bmatrix} = \begin{bmatrix} 2 & 0 & 0 & 0 \\ 0 & 2 & 1 & -1 \end{bmatrix} \quad \text{in } (1, 0, 0, 0) . $$
Le colonne di $(x, y)$ formano la matrice invertibile $2I$, quindi vicino a questo punto il sistema definisce $x$ e $y$ come funzioni di classe $C^1$ di $(u, v)$. Con $A = \begin{bmatrix} 0 & 0 \\ 1 & -1 \end{bmatrix}$ e $B = 2I$,
$$ D\boldsymbol{\varphi}(0, 0) = -\tfrac12 \begin{bmatrix} 0 & 0 \\ 1 & -1 \end{bmatrix}, \qquad \text{quindi} \qquad \frac{\partial x}{\partial u} = \frac{\partial x}{\partial v} = 0, \quad \frac{\partial y}{\partial u} = -\frac12, \quad \frac{\partial y}{\partial v} = \frac12 . $$
Le colonne di $(u, v)$ formano la matrice $\begin{bmatrix} 0 & 0 \\ 1 & -1 \end{bmatrix}$, che è singolare. Quindi il teorema non permette di risolvere rispetto a $u$ e $v$ in funzione di $x$ e $y$ in questo punto. Le colonne di $(x, u)$ formano $\begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$, quindi possiamo risolvere rispetto a $x$ e $u$ in funzione di $y$ e $v$.
:::

::: check chk:inv-implicit
1. L'equazione $xyz + \sin(x + y + z) = 0$ vale nell'origine. Dimostra che vicino all'origine essa definisce $z$ come funzione di classe $C^1$ di $(x, y)$, e calcola $\partial z/\partial x$ e $\partial z/\partial y$ nell'origine.
2. Un sistema di $3$ equazioni in $5$ incognite ha matrice jacobiana di rango $3$ in una soluzione $\mathbf{a}$. Quante incognite puoi scegliere liberamente vicino a $\mathbf{a}$, e quante sono allora funzioni di queste?
:::
