---
title: Prodotti scalari hermitiani
source: content/A2-advanced-linear-algebra/08-complex-inner-products/01-cip-hermitian.md
source_hash: "54f07831"
translator: agent
reviewed_by: ""
---

In $\mathbb{R}^n$ la lunghezza di un vettore deriva dal prodotto scalare. In $\mathbb{C}^n$ la stessa formula non funziona subito. Il vettore $(1, i)$ dà $1 \cdot 1 + i \cdot i = 0$, e il vettore $(1, 2i)$ dà $1 - 4 = -3$, quindi il «quadrato della lunghezza» può essere 0 o negativo. Per un numero complesso, il quadrato della distanza da 0 non è $z^2$ ma $|z|^2 = \overline{z} z$. Quindi il prodotto che dà le lunghezze in $\mathbb{C}^n$ deve coniugare le componenti di uno dei due vettori. Questa sezione trova le regole di quel prodotto e le trasforma in una definizione.

## Il prodotto scalare di $\mathbb{C}^n$

Per $z$ e $w$ in $\mathbb{C}^n$ poniamo
$$ \langle z, w \rangle = \overline{z_1} w_1 + \overline{z_2} w_2 + \dots + \overline{z_n} w_n . $$ {#eq:cip-standard}
Allora $\langle z, z \rangle = |z_1|^2 + \dots + |z_n|^2$, che è positivo per $z \neq 0$. Il coniugato sta sul primo vettore, quindi il prodotto è lineare nel secondo argomento. Scambiando i due vettori si coniuga ogni termine, quindi $\langle w, z \rangle = \overline{\langle z, w \rangle}$.

::: example ex:cip-c2 (Un calcolo in $\mathbb{C}^2$)
Prendiamo $z = (1 + i, 1 + 2i)$ e $w = (3, 1 - i)$. I coniugati delle componenti di $z$ sono $1 - i$ e $1 - 2i$, quindi
$$ \langle z, w \rangle = (1 - i) \cdot 3 + (1 - 2i)(1 - i) = (3 - 3i) + (-1 - 3i) = 2 - 6i . $$
Nell'altro ordine, $\langle w, z \rangle = 3(1 + i) + (1 + i)(1 + 2i) = (3 + 3i) + (-1 + 3i) = 2 + 6i$, il coniugato di $\langle z, w \rangle$. La lunghezza di $z$ si ottiene da $\langle z, z \rangle = |1 + i|^2 + |1 + 2i|^2 = 2 + 5 = 7$, quindi $\lVert z \rVert = \sqrt 7$.
:::

La @fig:cip-c2-vector disegna $z$ come due frecce, una nel piano di ciascuna componente, insieme a $iz$. Letti in $\mathbb{R}^4$, i vettori $z$ e $iz$ sono perpendicolari. Ma $\langle z, iz \rangle = i\langle z, z \rangle = 7i$: il prodotto scalare complesso vede $iz$ come un multiplo di $z$.

::: figure fig:cip-c2-vector {fig=a2-cip-c2-vector width=0.9}
Il vettore $z = (1 + i, 1 + 2i)$ di $\mathbb{C}^2$ disegnato come due frecce (a colori), una nel piano complesso di ciascuna componente. Le frecce tratteggiate mostrano $iz = (-1 + i, -2 + i)$: ogni freccia ruota di un quarto di giro e mantiene la sua lunghezza. Letti in $\mathbb{R}^4$, $z$ e $iz$ sono perpendicolari, ma $\langle z, iz \rangle = 7i$.
:::

In forma di matrice, scriviamo $z^*$ per la riga $(\overline{z_1}, \dots, \overline{z_n})$. Allora $\langle z, w \rangle = z^* w$, una riga per una colonna. Questo sostituisce la formula $\mathbf{u} \cdot \mathbf{v} = \mathbf{u}^{\mathsf T}\mathbf{v}$ di A1.

## La definizione

Prendiamo le tre proprietà dell'@eq:cip-standard come definizione.

::: definition def:cip-hermitian-inner-product (Prodotto scalare hermitiano)
Sia $V$ uno spazio vettoriale su $\mathbb{C}$. Un **prodotto scalare hermitiano** su $V$ assegna a ogni coppia di vettori $u$, $v$ di $V$ un numero complesso $\langle u, v \rangle$ tale che, per tutti gli $u$, $v$, $w$ in $V$ e per ogni numero complesso $c$:

1. $\langle u, v + w \rangle = \langle u, v \rangle + \langle u, w \rangle$ e $\langle u, cv \rangle = c\langle u, v \rangle$ (linearità nel secondo argomento);
2. $\langle v, u \rangle = \overline{\langle u, v \rangle}$ (simmetria hermitiana);
3. $\langle v, v \rangle \ge 0$, e $\langle v, v \rangle = 0$ solo per $v = 0$ (positività).

Uno **spazio vettoriale complesso con prodotto scalare** è uno spazio vettoriale su $\mathbb{C}$ dotato di un prodotto scalare hermitiano. La lunghezza di $v$ è $\lVert v \rVert = \sqrt{\langle v, v \rangle}$, e $u$ e $v$ sono ortogonali quando $\langle u, v \rangle = 0$.
:::

::: lean def:cip-hermitian-inner-product
:::

La regola 2 con $u = v$ dà $\langle v, v \rangle = \overline{\langle v, v \rangle}$, quindi $\langle v, v \rangle$ è reale, e la regola 3 ha senso. Le regole 1 e 2 insieme determinano il comportamento nel primo argomento:
$$ \langle u + w, v \rangle = \langle u, v \rangle + \langle w, v \rangle, \qquad \langle cu, v \rangle = \overline{c}\,\langle u, v \rangle . $$ {#eq:cip-first-slot}
Per la seconda formula, $\langle cu, v \rangle = \overline{\langle v, cu \rangle} = \overline{c}\,\overline{\langle v, u \rangle} = \overline{c}\langle u, v \rangle$. Un'applicazione con queste due proprietà è [semilineare coniugata]{.idx}. Una funzione di due vettori lineare in un argomento e semilineare coniugata nell'altro è [sesquilineare]{.idx}.

Quando ogni vettore e ogni scalare è reale, i coniugati non fanno nulla. Allora le tre regole sono quelle di un [[inner-product|prodotto scalare]] reale (A1, la @def:inner-product). Quindi ogni dimostrazione in questo capitolo che non usa $i$ vale anche su $\mathbb{R}$.

::: check chk:cip-first-slot
Sia $\langle u, v \rangle = 2 + i$. Trova $\langle iu, v \rangle$, $\langle u, iv \rangle$ e $\langle v, u \rangle$.
:::

## La trasposta coniugata

Per le matrici, la riga $z^*$ di coniugati ha una forma generale.

::: definition def:cip-conjugate-transpose (Trasposta coniugata)
La **trasposta coniugata** di una matrice complessa $A$ di dimensione $m \times n$ è la matrice $A^*$ di dimensione $n \times m$ con elementi $(A^*)_{jk} = \overline{a_{kj}}$. È la trasposta di $A$ con ogni elemento coniugato.
:::

::: lean def:cip-conjugate-transpose
:::

Per esempio,
$$ A = \begin{pmatrix} 1 & i \\ 2 - i & 3 \end{pmatrix}, \qquad A^* = \begin{pmatrix} 1 & 2 + i \\ -i & 3 \end{pmatrix} . $$
Per una matrice reale, $A^* = A^{\mathsf T}$. Le regole della trasposta si estendono, ma uno scalare esce coniugato:
$$ (A + B)^* = A^* + B^*, \quad (cA)^* = \overline{c}A^*, \quad (AB)^* = B^*A^*, \quad (A^*)^* = A . $$
La trasposta coniugata sposta una matrice da un argomento del prodotto scalare all'altro. Per $A$ di dimensione $m \times n$, $z$ in $\mathbb{C}^n$ e $w$ in $\mathbb{C}^m$,
$$ \langle Az, w \rangle = (Az)^* w = z^* A^* w = \langle z, A^*w \rangle . $$ {#eq:cip-move}
La @sec:cip-adjoint trasforma l'@eq:cip-move nell'aggiunta di un'applicazione lineare.

## Altri prodotti scalari

::: example ex:cip-weighted (Un prodotto pesato)
Siano $p_1, \dots, p_n$ numeri reali positivi. Allora $\langle z, w \rangle_p = p_1\overline{z_1}w_1 + \dots + p_n\overline{z_n}w_n$ è un prodotto scalare hermitiano su $\mathbb{C}^n$. La regola 2 richiede che ogni $p_k$ sia reale, e la regola 3 richiede che ogni $p_k$ sia positivo.
:::

::: example ex:cip-functions (Funzioni complesse su una circonferenza)
Sia $V$ lo spazio delle funzioni continue $f : [0, 2\pi] \to \mathbb{C}$ con $f(0) = f(2\pi)$. Una funzione di questo tipo è $f = g + ih$ con $g$ e $h$ reali e continue, e il suo integrale è $\int f = \int g + i\int h$. Poniamo
$$ \langle f, g \rangle = \frac{1}{2\pi}\int_0^{2\pi} \overline{f(x)}\,g(x)\,dx . $$ {#eq:cip-integral}
Le regole 1 e 2 seguono dalle proprietà dell'integrale. Per la regola 3, $\langle f, f \rangle = \frac{1}{2\pi}\int_0^{2\pi} |f(x)|^2\,dx$, e l'argomento di A1 per una funzione continua mostra che questo è positivo quando $f \neq 0$. Le funzioni $e_k(x) = e^{ikx}$ per gli interi $k$ appartengono a $V$. Per $j \neq k$,
$$ \langle e_j, e_k \rangle = \frac{1}{2\pi}\int_0^{2\pi} e^{-ijx}e^{ikx}\,dx = \frac{1}{2\pi}\left[\frac{e^{i(k - j)x}}{i(k - j)}\right]_0^{2\pi} = 0, $$
perché $e^{2\pi i(k - j)} = 1$. Per $j = k$ l'integrando è 1, quindi $\langle e_k, e_k \rangle = 1$. Le funzioni $e_k$ sono ortonormali, e la @sec:cip-fourier si basa su questo fatto.
:::

## L'altro ordine degli argomenti

Molti libri, Axler [@axler2024] e Halmos [@halmos1958] tra gli altri, pongono il coniugato sul secondo vettore. Il loro prodotto $(u, v)$ è lineare nel primo argomento, e $(u, v) = \langle v, u \rangle$. Noi usiamo il secondo argomento per tre motivi. La fisica scrive $\langle u | v \rangle$ con il coniugato a sinistra, seguendo Dirac [@dirac1939]. La libreria Lean Mathlib usa lo stesso ordine. E $\langle z, w \rangle = z^*w$ si legge da sinistra a destra.

::: pitfall pit:cip-order (Mescolare i due ordini)
In un libro con l'altro ordine, $(cu, v) = c\,(u, v)$. Copiata senza modifiche, direbbe $\langle cu, v \rangle = c\langle u, v \rangle$, che è falso per $c = i$. Prima di copiare una formula, riscrivi ogni $(x, y)$ come $\langle y, x \rangle$.
:::

## Calcolare il prodotto scalare

Il pacchetto Go `cmat` di questo libro contiene vettori complessi come slice di `complex128`. La funzione `Inner` calcola l'@eq:cip-standard, con il coniugato sul primo argomento.

```go file=examples/A2/cmat/cmat.go region=inner
var s complex128
for k := range u {
    s += cmplx.Conj(u[k]) * v[k]
}
return s
```

I test del pacchetto verificano l'@ex:cip-c2, le regole di linearità e l'@eq:cip-move su ingressi casuali.
