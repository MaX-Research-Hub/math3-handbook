---
title: Molteplicità
source: content/A1-linear-algebra/08-eigenvalues/05-multiplicities.md
source_hash: "05fa61dc"
translator: agent
reviewed_by: ""
---

Le matrici
$$ 2I = \begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix} \quad\text{e}\quad J = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix} $$
hanno lo stesso polinomio caratteristico $(\lambda - 2)^2$. Per $2I$ ogni vettore non nullo è un autovettore, e l'autospazio $E_2$ è tutto il piano. Per $J$ la matrice $J - 2I = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ ha rango 1, e $E_2$ è solo l'asse $x$. Il polinomio conta l'autovalore 2 due volte, ma $J$ ha una sola direzione di autovettori, non due. La @fig:shear-defective mostra la differenza. Questa sezione dà un nome ai due conteggi e li confronta.

::: figure fig:shear-defective {fig=a1-shear-defective}
Frecce dai punti $\mathbf{x}$ sulla circonferenza goniometrica lungo i vettori immagine, disegnate a un quarto della loro lunghezza. (a) Per $2I$ ogni freccia punta direttamente verso l'esterno dall'origine: ogni direzione è una direzione di autovettore. (b) Per $J = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix}$ le frecce si inclinano a destra sopra l'asse e a sinistra sotto, e solo i due punti sull'asse $x$ hanno frecce lungo la propria direzione.
:::

## Due conteggi

::: definition def:algebraic-multiplicity (Molteplicità algebrica)
Sia $\lambda$ un autovalore della matrice $A$ di dimensioni $n \times n$. La **molteplicità algebrica** di $\lambda$ è il più grande $m$ tale che $(t - \lambda)^m$ divida $p_A(t)$. È il numero di volte che $\lambda$ compare come radice del polinomio caratteristico.
:::

::: definition def:geometric-multiplicity (Molteplicità geometrica)
La **molteplicità geometrica** di un autovalore $\lambda$ di $A$ è la dimensione del suo autospazio, $\dim E_\lambda = n - \operatorname{rank}(A - \lambda I)$.
:::

In questa sezione scriviamo $t$ per la variabile di $p_A$, così che $\lambda$ possa restare un autovalore fisso.

::: example ex:eig-multiplicities (I due conteggi)
1. Per $2I$, l'autovalore 2 ha molteplicità algebrica 2 e molteplicità geometrica 2.
2. Per $J$, l'autovalore 2 ha molteplicità algebrica 2 e molteplicità geometrica 1.
3. Per $B = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix}$ dell'@ex:eig-eigenspaces-b, con $p_B(t) = (t - 1)^2(t - 4)$, l'autovalore 1 ha entrambe le molteplicità pari a 2, e l'autovalore 4 ha entrambe pari a 1.
4. Per $M = \begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$, la traccia è 4 e il determinante è 4, quindi $p_M(t) = t^2 - 4t + 4 = (t - 2)^2$. Allora $M - 2I = \begin{bmatrix} 1 & 1 \\ -1 & -1 \end{bmatrix}$ ha rango 1. L'autovalore 2 ha molteplicità algebrica 2 e molteplicità geometrica 1, e $E_2$ è la retta per $(1, -1)$. Niente, negli elementi di $M$, lo mostra a prima vista.
:::

In ogni esempio la molteplicità geometrica è al massimo quella algebrica. Questo è sempre vero.

::: theorem thm:multiplicity-bound (La geometrica è al massimo l'algebrica)
Sia $\lambda$ un autovalore della matrice $A$ di dimensioni $n \times n$. Allora
$$ 1 \le \dim E_\lambda \le \text{(molteplicità algebrica di } \lambda) . $$ {#eq:eig-multiplicity-bound}
:::

::: proof
La prima disuguaglianza vale perché un autovalore ha un autovettore, quindi $E_\lambda \neq \{\mathbf{0}\}$.

Per la seconda, sia $g = \dim E_\lambda$ e sia $\mathbf{v}_1, \dots, \mathbf{v}_g$ una base di $E_\lambda$. Estendiamola a una base $\mathbf{v}_1, \dots, \mathbf{v}_n$ di $\mathbb{R}^n$, come permette il Capitolo 5, e sia $P$ la matrice che ha questi vettori come colonne. Allora $P$ è invertibile, e consideriamo $M = P^{-1}AP$. Per $j \le g$, la colonna $j$ di $M$ è
$$ P^{-1}A\mathbf{v}_j = P^{-1}(\lambda\mathbf{v}_j) = \lambda P^{-1}\mathbf{v}_j = \lambda\mathbf{e}_j , $$
poiché $P\mathbf{e}_j = \mathbf{v}_j$. Quindi le prime $g$ colonne di $M$ sono $\lambda$ volte le prime $g$ colonne di $I$:
$$ M = \begin{bmatrix} \lambda I_g & X \\ 0 & Y \end{bmatrix} $$
per un certo blocco $g \times (n - g)$ $X$ e un certo blocco quadrato $Y$. La prima colonna di $tI - M$ è $(t - \lambda)\mathbf{e}_1$. Sviluppiamo $\det(tI - M)$ lungo questa colonna con la @prop:cofactor-expansion. Questo dà $(t - \lambda)$ volte il determinante della matrice senza la prima riga e la prima colonna, che ha la stessa forma con $g - 1$ al posto di $g$. Dopo $g$ passi,
$$ \det(tI - M) = (t - \lambda)^g \det(tI - Y) . $$
(Questa è la regola per le matrici a blocchi triangolari dell'@exr:block-triangular.) Per la @prop:similar-charpoly, $p_A(t) = p_M(t) = (t - \lambda)^g \det(tI - Y)$. Quindi $(t - \lambda)^g$ divide $p_A$, e la molteplicità algebrica è almeno $g$.
:::

::: lean thm:multiplicity-bound
:::

## Ritorno alla diagonalizzazione

Quando $p_A$ è un prodotto di fattori di primo grado reali, la somma delle molteplicità algebriche è il grado $n$. Allora la disuguaglianza dà un criterio di diagonalizzazione, un autovalore alla volta.

::: corollary cor:eig-diagonalizable-multiplicities (Diagonalizzabile vuol dire che non manca nulla)
Sia $A$ una matrice $n \times n$ il cui polinomio caratteristico è un prodotto di fattori di primo grado reali, $p_A(t) = (t - \lambda_1)^{m_1} \cdots (t - \lambda_k)^{m_k}$ con i $\lambda_i$ distinti. Allora $A$ è diagonalizzabile esattamente quando $\dim E_{\lambda_i} = m_i$ per ogni $i$.
:::

::: proof
I gradi danno $m_1 + \dots + m_k = n$. Per il @thm:multiplicity-bound, $\dim E_{\lambda_i} \le m_i$ per ogni $i$, quindi
$$ \sum_i \dim E_{\lambda_i} \le \sum_i m_i = n , $$
con uguaglianza esattamente quando ogni $\dim E_{\lambda_i} = m_i$. Per il @thm:diagonalizable-criterion, l'uguaglianza è la condizione perché $A$ sia diagonalizzabile.
:::

Una matrice che non è diagonalizzabile si dice [difettiva]{.idx}. Per il corollario, una matrice difettiva con autovalori reali ha un autovalore ripetuto il cui autospazio è troppo piccolo. Un autovalore di molteplicità algebrica 1 non crea mai problemi, poiché allora $1 \le \dim E_\lambda \le 1$.

::: example ex:eig-family (Una famiglia di matrici)
Sia $J_a = \begin{bmatrix} 2 & a \\ 0 & 2 \end{bmatrix}$ per un numero $a$. Per ogni $a$, $p_{J_a}(t) = (t - 2)^2$. Se $a = 0$, allora $J_0 = 2I$ è diagonale. Se $a \neq 0$, allora $J_a - 2I = \begin{bmatrix} 0 & a \\ 0 & 0 \end{bmatrix}$ ha rango 1, la molteplicità geometrica è 1, e $J_a$ è difettiva. Quindi un solo valore di $a$ tra tutti i numeri reali dà una matrice diagonalizzabile.

Ora cambiamo invece l'elemento nell'angolo in basso: $K_\varepsilon = \begin{bmatrix} 2 & 1 \\ 0 & 2 + \varepsilon \end{bmatrix}$. Per $\varepsilon \neq 0$ gli autovalori 2 e $2 + \varepsilon$ sono distinti, quindi $K_\varepsilon$ è diagonalizzabile per il @cor:distinct-eigenvalues, con autovettori $(1, 0)$ e $(1, \varepsilon)$. Quando $\varepsilon \to 0$ il secondo autovettore tende al primo, e la base di autovettori si schiaccia su una sola retta.
:::

::: remark rem:eig-jordan (Che cosa sostituisce la forma diagonale)
Una matrice difettiva non può essere resa diagonale, ma può essere resa quasi diagonale. Ogni matrice quadrata il cui polinomio caratteristico si scompone completamente è simile a una [forma di Jordan]{.idx}, una matrice a blocchi diagonali i cui blocchi sono fatti come $J$ [@axler2024, Capitolo 8]. Ogni blocco ha un solo autovalore sulla diagonale e l'elemento 1 sopra ogni elemento diagonale tranne il primo. Il secondo volume di algebra lineare dimostra questo. In questo libro incontrerai di nuovo le matrici difettive nel Capitolo 9, dove producono soluzioni come $t e^{\lambda t}$ delle equazioni differenziali.
:::

::: pitfall pit:eig-repeated-not-defective
Un autovalore ripetuto non rende una matrice difettiva. La matrice $B$ ha l'autovalore ripetuto 1 ed è diagonalizzabile. Devi calcolare $\operatorname{rank}(A - \lambda I)$ per saperlo.
:::

::: pitfall pit:eig-count-roots
Conta le radici con la loro molteplicità quando usi la traccia e il determinante. Per $J$, dire che gli autovalori «danno la traccia» significa $2 + 2 = 4$, non $2 = 4$.
:::

::: check chk:eig-multiplicities
1. Trova entrambe le molteplicità di ogni autovalore di $\begin{bmatrix} 3 & 1 & 0 \\ 0 & 3 & 0 \\ 0 & 0 & 3 \end{bmatrix}$. La matrice è diagonalizzabile?
2. Un autovalore di una matrice $5 \times 5$ ha molteplicità algebrica 2. Quale può essere la sua molteplicità geometrica?
3. Per quali numeri $b$ la matrice $\begin{bmatrix} 1 & b \\ 0 & 4 \end{bmatrix}$ è diagonalizzabile?
:::
