---
title: Esercizi
source: content/N10-dynamical-systems/02-hartman-grobman/exercises.md
source_hash: "3ff5002e"
translator: agent
reviewed_by: ""
---

::: exercise exr:hgr-which-hyperbolic {level=1}
Quali di queste matrici sono iperboliche? Per ciascuna di quelle iperboliche, determina $E^s$ ed $E^u$.
$$ \begin{pmatrix} 2 & 0 \\ 0 & \frac13 \end{pmatrix}, \quad \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \quad \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}, \quad \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}, \quad \begin{pmatrix} 0.6 & -0.8 \\ 0.8 & 0.6 \end{pmatrix} . $$
:::

::: exercise exr:hgr-three-by-three {level=1}
Trova i sottospazi stabile e instabile di
$$ A = \begin{pmatrix} 3 & 1 & 0 \\ 0 & 3 & 0 \\ 0 & 0 & \frac12 \end{pmatrix} , $$
e descrivi l'orbita $A^k x$ di $x = (1, 1, 1)$ per $k \to \infty$ e $k \to -\infty$.
:::

::: exercise exr:hgr-time-one-eigenvalues {level=1}
Sia $B$ una matrice reale $2 \times 2$. Esprimi gli autovalori di $e^B$ in termini di quelli di $B$. Dimostra che $e^B$ è iperbolica se e solo se $B$ non ha autovalori sull'asse immaginario. Trova una matrice $B$ con autovalori fuori dall'asse immaginario per cui $e^B$ ha una coppia di autovalori complessi.
:::

::: exercise exr:hgr-henon-fixed {level=1}
Sia $H(x, y) = (1 - a x^2 + y, \, 0.3 x)$ con $a = 0.3$. Determina esattamente i due punti fissi di $H$, calcola gli autovalori di $DH$ in ciascuno e stabilisci se è un pozzo, una sorgente o un punto di sella. Per quali valori di $a$ l'applicazione $H$ ha un punto fisso?
:::

::: exercise exr:hgr-classify {level=2}
Siano $\lambda, \mu$ numeri reali con $|\lambda|, |\mu| \notin \{ 0, 1 \}$. Dimostra che le applicazioni $x \mapsto \lambda x$ e $x \mapsto \mu x$ di $\mathbb{R}$ sono topologicamente coniugate se e solo se $\lambda$ e $\mu$ hanno lo stesso segno e vale $|\lambda|, |\mu| < 1$ oppure $|\lambda|, |\mu| > 1$. (Suggerimento: prova con $h(x) = \operatorname{sign}(x) |x|^\alpha$ e osserva che un omeomorfismo di $\mathbb{R}$ è monotono.)
:::

::: exercise exr:hgr-adapted-two {level=2}
Sia $A$ la matrice con righe $(0, 1)$ e $(-\frac12, 1)$.

1. Dimostra che $A$ è contraente e che la sua norma operatore euclidea è maggiore di $1$.
2. Dimostra che $\lVert (x, y) \rVert = \sqrt{x^2 + (2y - x)^2}$ soddisfa $\lVert A z \rVert = \lVert z \rVert / \sqrt 2$ per ogni $z$.
3. Spiega da dove viene questa norma, con la parte reale e la parte immaginaria di un autovettore.
:::

::: exercise exr:hgr-planar-conjugacy {level=2}
Dimostra che le applicazioni lineari $\operatorname{diag}(\frac12, 2)$ e $\operatorname{diag}(\frac13, 5)$ del piano sono topologicamente coniugate, con una coniugazione della forma $h(x, y) = (h_1(x), h_2(y))$. Una delle due applicazioni $h$ e $h^{-1}$ è derivabile in $0$?
:::

::: exercise exr:hgr-power-conjugacy {level=2}
Trova un omeomorfismo $h$ di $\mathbb{R}$ tale che $h(x/2) = h(x)/3$. Dimostra che $h$ è derivabile in $0$ e che $h^{-1}$ non lo è. Un omeomorfismo $k$ con $k(x/2) = k(x)/3$ può essere derivabile in $0$ con $k'(0) \ne 0$?
:::

::: exercise exr:hgr-koenigs-second {level=2}
Sia $f(x) = \lambda x + x^2$ con $0 < |\lambda| < 1$. Determina i coefficienti $a$ e $b$ della funzione di Koenigs $\varphi(x) = x + a x^2 + b x^3 + O(x^4)$. Verifica che per $\lambda = \frac12$ sono i valori $4$ e $\frac{32}{3}$ della @sec:hgr-koenigs.
:::

::: exercise exr:hgr-cycle-multipliers {level=2}
In coordinate polari sia $r' = r(1 - r^2)$, $\theta' = 1$.

1. Dimostra che la circonferenza unitaria è un'orbita periodica e determina i suoi moltiplicatori di Floquet dall'applicazione di Poincaré sulla sezione $\theta = 0$.
2. Verifica la tua risposta con l'@eq:pbt-multiplier, calcolando la divergenza del campo vettoriale sulla circonferenza.
3. Aggiungi l'equazione $z' = c z$ in coordinate cilindriche. Per quali valori di $c$ il ciclo in $\mathbb{R}^3$ è iperbolico, e quando è un punto di sella?
:::

::: exercise exr:hgr-saddle-unstable {level=2}
Sia $p$ un punto fisso iperbolico di un'applicazione di classe $C^1$ di $\mathbb{R}^n$ con $E^u \ne \{ 0 \}$. Usa il @thm:hgr-hartman-grobman per dimostrare che $p$ non è stabile: esiste un intorno $N$ di $p$ tale che ogni intorno di $p$ contiene un punto la cui orbita in avanti esce da $N$.
:::

::: exercise exr:hgr-adapted-necessary {level=3}
1. Dimostra che se una norma soddisfa $\lVert A x \rVert \le \lambda \lVert x \rVert$ per ogni $x$, allora ogni autovalore di $A$ ha modulo al più $\lambda$.
2. Deduci che la condizione $\max(\rho_s, \rho_u) < \lambda$ nel @thm:hgr-adapted-norm in generale non si può indebolire in $\max(\rho_s, \rho_u) \le \lambda$, con un blocco di Jordan come esempio.
3. Dimostra che si può indebolire quando $A$ è diagonalizzabile su $\mathbb{C}$.
:::

::: exercise exr:hgr-continuous-dependence {level=3}
Nelle ipotesi del @lem:hgr-unique con $F = 0$, sia $u_G$ la soluzione per la perturbazione $G$, in modo che $k = I + u_G$ soddisfi $k \circ A = (A + G) \circ k$. Dimostra che $\lVert u_G - u_{G'} \rVert_\infty \le C \lVert G - G' \rVert_\infty$ per due perturbazioni $G$ e $G'$ con costante di Lipschitz $\delta$, con $C = 1/(1 - \lambda - \delta)$. (Suggerimento: $u_G$ è il punto fisso di una contrazione che dipende da $G$.)
:::

::: exercise exr:hgr-resonant-family {level=3}
Sia $\lambda > 1$ e $f(x, y) = (\lambda x, \, \lambda^2 y + x^2)$.

1. Dimostra che nessun diffeomorfismo di classe $C^2$ vicino a $0$ coniuga $f$ a $\operatorname{diag}(\lambda, \lambda^2)$.
2. Trova una coniugazione di classe $C^1$ della forma $h(x, y) = (x, y + c x^2 \log|x|)$.
3. Dimostra che $f(x, y) = (\lambda x, \, \mu y + x^2)$ con $\mu \ne \lambda^2$ è coniugata alla sua parte lineare da un'applicazione polinomiale.
:::

::: exercise exr:hgr-koenigs-repelling {level=3}
Sia $f$ un'applicazione di classe $C^2$ vicino a $0$ in $\mathbb{R}$ con $f(0) = 0$ e $f'(0) = \lambda$, $|\lambda| > 1$. Dimostra che $f$ ha un'inversa $g$ di classe $C^2$ vicino a $0$, e che $\varphi(x) = \lim_{n \to \infty} \lambda^n g^n(x)$ è un diffeomorfismo di classe $C^1$ vicino a $0$ con $\varphi \circ f = \lambda \varphi$. Calcola $\varphi$ al secondo ordine per $f(x) = 2x + x^2$.
:::

::: exercise exr:hgr-compute-grid {level=2 compute=true}
Prendi il punto di sella $f(x, y) = (x/2, 3y) + 0.2 \, \chi(\lVert z \rVert_2) (y^2, x^2)$ della @fig:hgr-conjugacy-grid, con la funzione di taglio $\chi$ della @prop:hgr-cutoff.

1. Calcola $h(z)$ con l'@alg:hgr-conjugacy, usando il pacchetto `linearize` o un tuo programma, sulla griglia di punti $(0.15 i, 0.15 j)$ per $-10 \le i, j \le 10$, e stampa l'errore massimo in $h(f(z)) = A h(z)$ per $n = 5$, $10$ e $15$ termini.
2. I tassi $|\lambda_u|^{-n} = 3^{-n}$ e $|\lambda_s|^n = 2^{-n}$ maggiorano le code delle due serie. Perché l'errore su questa griglia decresce più in fretta e raggiunge il livello di arrotondamento per un $n$ finito?
3. Sostituisci $0.2$ con $2$. Il metodo funziona ancora? Stima la costante di Lipschitz di $F$ nei due casi e confrontala con il valore $1 - \lambda = \frac12$ che serve nella dimostrazione del @lem:hgr-unique.
:::

::: exercise exr:hgr-lean {level=2 lean=true}
Sia $A$ la matrice diagonale con elementi $2$ e $\frac12$, come `Matrix (Fin 2) (Fin 2) ℝ`. Dimostra in Lean che $\det A = 1$ e $\operatorname{tr} A = \frac52$, usando `Matrix.det_fin_two_of` e `norm_num`. Deduci a mano che gli autovalori di $A$ sono $2$ e $\frac12$, le radici di $\mu^2 - \frac52 \mu + 1$.
:::

::: exercise exr:hgr-hartman {level=4 source=hartman1960}
L'articolo [@hartman1960] di Hartman dimostra il teorema prima per le applicazioni e poi deduce la versione per i flussi.

1. Leggi l'enunciato del suo lemma. Che cosa suppone sulla perturbazione dell'applicazione lineare e come si confronta con il @lem:hgr-unique?
2. Confronta la sua costruzione della coniugazione con la contrazione dell'@eq:hgr-operator. In quale punto ciascun ragionamento usa il fatto che la perturbazione ha una costante di Lipschitz piccola?
3. Spiega come passa dalle applicazioni ai flussi e confronta con la dimostrazione del @thm:hgr-flows.
:::

::: exercise exr:hgr-grobman {level=4 source=grobman1959}
La nota [@grobman1959] di Grobman annunciò il teorema per i flussi in modo indipendente da Hartman.

1. Usando la nota, o la sua recensione su zbMATH, enuncia il teorema di Grobman: la classe dei sistemi, la condizione sugli autovalori e la conclusione.
2. Dimostra che le sue ipotesi implicano quelle del @thm:hgr-flows e deduci da questo la sua conclusione.
3. Il teorema per i flussi in questo capitolo è locale. Trova un esempio di sistema con un equilibrio iperbolico che non è coniugato alla sua parte lineare su tutto lo spazio.
:::
