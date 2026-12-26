---
title: Applicazioni lineari e loro norma
source: content/N2-multivariable-calculus/01-rn/04-rn-linear-maps.md
source_hash: "3fdc3065"
translator: agent
reviewed_by: ""
---

In N1 la derivata di $f$ in $a$ è un numero $f'(a)$, e la retta tangente varia di $f'(a) h$ quando $x$ varia di $h$. Il Capitolo 4 mostra che per una funzione da $\mathbb{R}^n$ a $\mathbb{R}^m$ la derivata è un'applicazione lineare. Per limitare gli errori ci serve allora la grandezza di un'applicazione lineare: quanto può allungare un vettore? Questa sezione definisce tale grandezza e la limita in termini degli elementi della matrice.

Per A1, ogni applicazione lineare $T \colon \mathbb{R}^n \to \mathbb{R}^m$ è la moltiplicazione per una matrice $A$ di tipo $m \times n$, la cui colonna $j$ è $T(\mathbf{e}_j)$ (@thm:matrix-of-map). Spesso usiamo la stessa lettera sia per l'applicazione sia per la sua matrice, e scriviamo $A\mathbf{x}$ per $T(\mathbf{x})$.

Consideriamo il taglio $S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$. Esso manda $\mathbf{e}_1$ in $(1, 0)$, di lunghezza 1, e $\mathbf{e}_2$ in $(1, 1)$, di lunghezza $\sqrt 2 \approx 1.414$. Il vettore unitario $(1, 1)/\sqrt 2$ va in $(2, 1)/\sqrt 2$, di lunghezza $\sqrt{5/2} \approx 1.581$. Alcuni vettori unitari vengono allungati più di altri, e il fattore massimo è la grandezza che cerchiamo. Prima mostriamo che i fattori sono limitati.

::: proposition prop:operator-norm-bound (Limitazioni con gli elementi)
Sia $A = (a_{ij})$ una matrice $m \times n$. Per ogni $\mathbf{x}$ in $\mathbb{R}^n$,
$$ \lVert A\mathbf{x} \rVert \le \Big( \sum_{i=1}^{m} \sum_{j=1}^{n} a_{ij}^2 \Big)^{1/2} \lVert \mathbf{x} \rVert , $$ {#eq:rn-frobenius-bound}
e per ogni $i$ e $j$ esiste un vettore unitario $\mathbf{x}$ tale che $\lVert A\mathbf{x} \rVert \ge |a_{ij}|$.
:::

::: proof
Sia $\mathbf{r}_i$ la riga $i$ di $A$. La coordinata $i$ di $A\mathbf{x}$ è $\mathbf{r}_i \cdot \mathbf{x}$, e per la disuguaglianza di Cauchy-Schwarz $(\mathbf{r}_i \cdot \mathbf{x})^2 \le \lVert \mathbf{r}_i \rVert^2 \lVert \mathbf{x} \rVert^2$. Sommando su $i$ si ottiene
$$ \lVert A\mathbf{x} \rVert^2 \le \big( \lVert \mathbf{r}_1 \rVert^2 + \dots + \lVert \mathbf{r}_m \rVert^2 \big) \lVert \mathbf{x} \rVert^2 , $$
e la somma tra parentesi è la somma di tutti gli $a_{ij}^2$. Per la seconda affermazione prendiamo $\mathbf{x} = \mathbf{e}_j$. Allora $A\mathbf{e}_j$ è la colonna $j$ di $A$, e la sua norma è almeno la grandezza $|a_{ij}|$ della sua coordinata $i$ per l'@eq:rn-coordinate-bound.
:::

::: lean prop:operator-norm-bound
:::

Il numero tra parentesi nell'@eq:rn-frobenius-bound è la norma di Frobenius $\lVert A \rVert_F$ di A1 (@def:frobenius-norm). Quindi l'insieme dei numeri $\lVert A\mathbf{x} \rVert$ con $\lVert \mathbf{x} \rVert \le 1$ è limitato superiormente da $\lVert A \rVert_F$, e ammette estremo superiore per la completezza di $\mathbb{R}$.

::: definition def:operator-norm (Norma operatore)
La **norma operatore** di un'applicazione lineare $T \colon \mathbb{R}^n \to \mathbb{R}^m$ è il numero
$$ \lVert T \rVert = \sup \{ \lVert T\mathbf{x} \rVert : \mathbf{x} \in \mathbb{R}^n, \ \lVert \mathbf{x} \rVert \le 1 \} . $$
La norma operatore di una matrice è la norma operatore della sua applicazione.
:::

::: lean def:operator-norm
:::

Per ogni $\mathbf{x} \ne \mathbf{0}$ il vettore $\mathbf{x} / \lVert \mathbf{x} \rVert$ ha norma 1, quindi $\lVert T\mathbf{x} \rVert / \lVert \mathbf{x} \rVert \le \lVert T \rVert$. Si ottiene così la disuguaglianza che usiamo più spesso:
$$ \lVert T\mathbf{x} \rVert \le \lVert T \rVert \, \lVert \mathbf{x} \rVert \quad \text{per ogni } \mathbf{x} \text{ in } \mathbb{R}^n . $$ {#eq:rn-operator-inequality}
Viceversa, se $\lVert T\mathbf{x} \rVert \le M \lVert \mathbf{x} \rVert$ per ogni $\mathbf{x}$, allora ogni numero dell'insieme della definizione è al più $M$ e quindi $\lVert T \rVert \le M$. Perciò $\lVert T \rVert$ è il più piccolo numero $M$ per cui vale l'@eq:rn-operator-inequality. Per la @prop:operator-norm-bound,
$$ \max_{i, j} |a_{ij}| \le \lVert A \rVert \le \lVert A \rVert_F . $$ {#eq:rn-entry-bounds}

A1 ha definito lo stesso numero con un massimo al posto dell'estremo superiore: è la norma spettrale (@def:spectral-norm), e per il @thm:norm-sigma è il più grande valore singolare $\sigma_1$ di $A$. Le due definizioni coincidono, perché A1 mostra che il fattore massimo $\sigma_1$ è raggiunto in un vettore unitario. Per le nostre esigenze i limiti dell'@eq:rn-entry-bounds spesso bastano, e non richiedono valori singolari.

::: example ex:rn-shear-norm (La norma del taglio)
Per il taglio $S$ sopra, $S^{\mathsf T} S = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$ ha autovalori $(3 \pm \sqrt 5)/2$. Quindi $\lVert S \rVert = \sigma_1 = \sqrt{(3 + \sqrt 5)/2} = (1 + \sqrt 5)/2 \approx 1.618$, il rapporto aureo; puoi verificare che $\big((1 + \sqrt 5)/2\big)^2 = (3 + \sqrt 5)/2$. I limiti dell'@eq:rn-entry-bounds danno $1 \le \lVert S \rVert \le \sqrt 3 \approx 1.732$. La @fig:rn-operator-norm mostra l'immagine della circonferenza unitaria, un'ellisse il cui raggio maggiore è $\lVert S \rVert$.
:::

::: figure fig:rn-operator-norm {fig=n2-operator-norm width=0.8}
Il taglio $S$ manda la circonferenza unitaria (a) in un'ellisse (b). Il vettore unitario $\mathbf{u}$ va nel raggio maggiore $S\mathbf{u}$ dell'ellisse, la cui lunghezza è la norma operatore $\lVert S \rVert = (1 + \sqrt 5)/2 \approx 1.618$. Il raggio minore ha lunghezza $1/\lVert S \rVert \approx 0.618$, poiché $\det S = 1$.
:::

::: proposition prop:rn-operator-norm-rules (Regole della norma operatore)
Siano $S$ e $T$ applicazioni lineari da $\mathbb{R}^n$ a $\mathbb{R}^m$, sia $R$ un'applicazione lineare da $\mathbb{R}^m$ a $\mathbb{R}^p$, e sia $c$ un numero. Allora:

1. $\lVert T \rVert \ge 0$, e $\lVert T \rVert = 0$ solo quando $T = 0$;
2. $\lVert cT \rVert = |c| \, \lVert T \rVert$;
3. $\lVert S + T \rVert \le \lVert S \rVert + \lVert T \rVert$;
4. $\lVert R \circ T \rVert \le \lVert R \rVert \, \lVert T \rVert$.
:::

::: proof
Se $\lVert T \rVert = 0$, allora $T\mathbf{x} = \mathbf{0}$ per ogni $\mathbf{x}$ per l'@eq:rn-operator-inequality, quindi $T = 0$. Il punto 2 vale perché $\lVert cT\mathbf{x} \rVert = |c| \, \lVert T\mathbf{x} \rVert$ per ogni $\mathbf{x}$. Per il punto 3, $\lVert (S + T)\mathbf{x} \rVert \le \lVert S\mathbf{x} \rVert + \lVert T\mathbf{x} \rVert \le (\lVert S \rVert + \lVert T \rVert) \lVert \mathbf{x} \rVert$, e l'osservazione dopo l'@eq:rn-operator-inequality dà la tesi. Per il punto 4, applica l'@eq:rn-operator-inequality due volte: $\lVert R(T\mathbf{x}) \rVert \le \lVert R \rVert \, \lVert T\mathbf{x} \rVert \le \lVert R \rVert \, \lVert T \rVert \, \lVert \mathbf{x} \rVert$.
:::

::: lean prop:rn-operator-norm-rules
:::

I punti da 1 a 3 dicono che la norma operatore è una norma sulle matrici $m \times n$, che formano lo spazio $\mathbb{R}^{mn}$. Per il @thm:norms-equivalent essa è equivalente a ogni altra norma su quello spazio, e l'@eq:rn-entry-bounds fornisce le costanti per la norma del massimo degli elementi e per la norma di Frobenius. Il punto 4 non ha un analogo per la maggior parte delle norme su $\mathbb{R}^{mn}$, ed è il motivo per cui si preferisce la norma operatore: il Capitolo 5 la usa per limitare la derivata di una composizione.

## Le applicazioni lineari sono continue

::: proposition prop:linear-maps-continuous (Le applicazioni lineari sono continue)
Sia $T \colon \mathbb{R}^n \to \mathbb{R}^m$ lineare. Allora
$$ \lVert T\mathbf{x} - T\mathbf{y} \rVert \le \lVert T \rVert \, \lVert \mathbf{x} - \mathbf{y} \rVert \quad \text{per ogni } \mathbf{x}, \mathbf{y} \text{ in } \mathbb{R}^n . $$
In particolare, se $\lVert \mathbf{x}_k - \mathbf{a} \rVert \to 0$, allora $\lVert T\mathbf{x}_k - T\mathbf{a} \rVert \to 0$.
:::

::: proof
Per linearità $T\mathbf{x} - T\mathbf{y} = T(\mathbf{x} - \mathbf{y})$, e l'@eq:rn-operator-inequality ne limita la norma. La seconda affermazione segue per il teorema del confronto (@thm:squeeze).
:::

::: lean prop:linear-maps-continuous
:::

Una funzione tale che $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ per un $L$ fissato è detta [lipschitziana]{.idx} con costante $L$. Quindi ogni applicazione lineare è lipschitziana, con costante $\lVert T \rVert$. Nel linguaggio del Capitolo 2 è continua, anzi uniformemente continua: per ogni $\varepsilon > 0$ il numero $\delta = \varepsilon / \lVert T \rVert$ funziona contemporaneamente in tutti i punti, quando $T \ne 0$. Sugli spazi di dimensione infinita un'applicazione lineare può non essere continua, ed è un altro caso in cui la dimensione finita di $\mathbb{R}^n$ ci viene in aiuto.

::: pitfall
L'elemento di massimo modulo non è la norma operatore. Per la matrice $J$ di tipo $n \times n$ con tutti gli elementi uguali a 1, l'elemento massimo è 1, ma $J(1, \dots, 1) = (n, \dots, n)$, quindi $\lVert J \rVert \ge \lVert (n, \dots, n) \rVert / \lVert (1, \dots, 1) \rVert = n$. Anche la norma di Frobenius qui è $n$, quindi $\lVert J \rVert = n$. Una matrice con elementi piccoli può allungare un vettore di un fattore grande quando ha molti elementi.
:::

::: check chk:rn-linear-maps
1. Calcola $\lVert A \rVert$ per $A = \begin{bmatrix} 3 & 0 \\ 0 & -5 \end{bmatrix}$ e per una rotazione del piano.
2. Limita $\lVert A \rVert$ superiormente e inferiormente con l'@eq:rn-entry-bounds per $A = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$, e confronta con $\lVert A \rVert = 3$.
3. Sia $\lVert T \rVert = 2$. Limita $\lVert T\mathbf{x} - T\mathbf{y} \rVert$ quando $\lVert \mathbf{x} - \mathbf{y} \rVert \le 0.01$.
:::
