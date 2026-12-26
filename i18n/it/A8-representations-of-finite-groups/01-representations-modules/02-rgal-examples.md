---
title: Esempi
source: content/A8-representations-of-finite-groups/01-representations-modules/02-rgal-examples.md
source_hash: "51dcc0a9"
translator: agent
reviewed_by: ""
---

Questa sezione raccoglie le rappresentazioni che il libro usa di continuo. Ogni gruppo del libro appare con una o due di esse.

## Rappresentazione banale e rappresentazione segno

Ogni gruppo ha la **rappresentazione banale**, su $V = k$ con $\rho(g) = 1$ per ogni $g$. Il gruppo simmetrico $S_n$ ha anche la **rappresentazione segno**, su $V = k$ con $\rho(\sigma) = \operatorname{sgn}(\sigma)$, che è un omomorfismo per la @prop:alt-sign-hom. Entrambe hanno grado $1$, e una rappresentazione di grado $1$ è un omomorfismo $G \to k^{\times} = \mathrm{GL}_1(k)$.

## Rappresentazioni di permutazione

::: definition def:rgal-permutation (Rappresentazione di permutazione)
Supponiamo che $G$ agisca su un insieme finito $X$. La **rappresentazione di permutazione** dell'azione è lo spazio $k^X$ con base $e_x$, $x \in X$, e $\rho(g)e_x = e_{gx}$.
:::

::: lean def:rgal-permutation
:::

È una rappresentazione, poiché $\rho(g)\rho(h)e_x = e_{g(hx)} = e_{(gh)x} = \rho(gh)e_x$. Ogni $\rho(g)$ permuta la base, quindi la sua matrice è una matrice di permutazione. L'elemento diagonale in $x$ vale $1$ quando $gx = x$ e $0$ altrimenti, così $\operatorname{tr}\rho(g)$ è il numero di punti di $X$ fissati da $g$. Il grado è $|X|$. Se l'azione è transitiva, allora $|X| = [G : G_x]$ per un punto $x$ con stabilizzatore $G_x$, per il @thm:act-orbit-stabilizer. I vertici del triangolo danno le matrici $P(g)$ della @sec:rgal-opening.

::: definition def:rgal-regular (Rappresentazione regolare)
La **rappresentazione regolare** di un gruppo finito $G$ è la rappresentazione di permutazione dell'azione di $G$ su sé stesso per moltiplicazione a sinistra. Il suo spazio è $k[G]$, con base $G$, e $\rho_{\mathrm{reg}}(g)$ è la moltiplicazione a sinistra per $g$.
:::

::: lean def:rgal-regular
:::

Il grado è $|G|$. Poiché $gx = x$ impone $g = 1$, la traccia di $\rho_{\mathrm{reg}}(g)$ è $|G|$ per $g = 1$ e $0$ per ogni altro elemento. Come spazio vettoriale, $k[G]$ è l'algebra di gruppo della @def:lmod-group-algebra. La @fig:rgal-regular mostra le sei matrici di $S_3$.

::: figure fig:rgal-regular {fig=a8-rgal-regular width=0.95}
La rappresentazione regolare di $S_3$. Ognuna delle sei griglie $6 \times 6$ è una matrice di permutazione $\rho_{\mathrm{reg}}(g)$, con un quadrato colorato nella riga $gx$ e colonna $x$. La griglia grande le raccoglie tutte: il quadrato nella riga $y$ e colonna $x$ ha il colore dell'elemento $g = yx^{-1}$, che è la tabella di moltiplicazione di $S_3$ letta in un modo nuovo.
:::

::: algorithm alg:rgal-regular (Matrici della rappresentazione regolare)
Ingressi: un gruppo finito $G$ con la sua tabella di moltiplicazione. Output: le matrici $\rho_{\mathrm{reg}}(x)$ per $x \in G$.

1. Per ogni $x$, parti dalla matrice nulla di dimensione $|G|$.
2. Per ogni $y$, metti $1$ nella riga $xy$ e nella colonna $y$.
:::

```go file=examples/A8/fingroup/fingroup.go region=regular
for i := range G.Elems {
    R := make(Mat, m)
    for r := range R {
        R[r] = make([]int, m)
    }
    for j := range G.Elems {
        R[G.Table[i][j]][j] = 1
    }
    out[i] = R
}
```

I test verificano che le tracce per $S_3$ siano $6, 0, 0, 0, 0, 0$, e che le matrici superino l'@alg:rgal-check-rep.

## Gruppi ciclici

Sia $C_n = \langle g \rangle$ e $\zeta = e^{2\pi i/n}$. Per ogni $m = 0, 1, \dots, n - 1$, l'applicazione $g^j \mapsto \zeta^{mj}$ è una rappresentazione di grado $1$ su $\mathbb{C}$. È ben definita, poiché $g^j = g^{j'}$ significa che $n$ divide $j - j'$, e allora $\zeta^{mj} = \zeta^{mj'}$. Su $\mathbb{R}$, la stessa regola con $\zeta^{m}$ sostituito dalla rotazione del piano di angolo $2\pi m/n$ dà una rappresentazione di grado $2$. La @fig:rgal-cyclic mostra i sei casi per $C_6$.

::: figure fig:rgal-cyclic {fig=a8-rgal-cyclic width=0.95}
Le sei rappresentazioni di $C_6$ di grado $1$ su $\mathbb{C}$. Per $m = 0, \dots, 5$, il cerchio mostra i punti $\zeta^{mj}$ per $j = 0, \dots, 5$, uniti nell'ordine di $j$. Per $m = 1$ e $m = 5$ i sei punti sono distinti, e il generatore ruota il cerchio di un passo in avanti o indietro. Per $m = 0$ tutti e sei i punti stanno in $1$.
:::

## Il quadrato e $D_4$

Etichetta i vertici di un quadrato $0, 1, 2, 3$ in $(1, 0)$, $(0, 1)$, $(-1, 0)$ e $(0, -1)$. Il gruppo $D_4$ delle sue otto simmetrie (@def:grp-dihedral) è generato dalla rotazione $r$ di $90^\circ$ e dalla riflessione $s$ rispetto all'asse orizzontale. Ogni simmetria è un'applicazione lineare del piano, quindi le matrici
$$ r = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad s = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} $$
generano una rappresentazione di $D_4$ di grado $2$. Soddisfano $r^4 = s^2 = I$ e $srs^{-1} = r^{-1}$. La traccia è $2$ in $1$, $-2$ in $r^2$ e $0$ negli altri sei elementi. La @fig:rgal-d4-square mostra le otto matrici.

::: figure fig:rgal-d4-square {fig=a8-rgal-d4-square width=0.95}
Il gruppo $D_4$ che agisce sul quadrato. Il pannello sinistro mostra il quadrato con i suoi vertici $0, 1, 2, 3$ e i suoi quattro assi di riflessione. Il pannello destro elenca le otto matrici: le rotazioni $1, r, r^2, r^3$ in alto e le riflessioni $s, rs, r^2s, r^3s$ in basso.
:::

Sui vertici, $r$ è la permutazione $(0\ 1\ 2\ 3)$ e $s$ è $(1\ 3)$. I test danno queste due permutazioni all'@alg:rgal-check-rep insieme alle due matrici sopra, e la verifica passa. Con la matrice sbagliata $\begin{pmatrix} 1 & 1 \\ 0 & -1 \end{pmatrix}$ al posto di $s$ non passa, benché anche questa matrice abbia quadrato $I$: essa non soddisfa $srs^{-1} = r^{-1}$.

## Il gruppo dei quaternioni

Il gruppo dei quaternioni $Q_8 = \{\pm 1, \pm i, \pm j, \pm k\}$ della @def:cos-quaternion ha $i^2 = j^2 = k^2 = -1$ e $ij = k = -ji$. Ha una rappresentazione di grado $2$ su $\mathbb{C}$:
$$ i \mapsto \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}, \qquad j \mapsto \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}, \qquad k \mapsto \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}, $$
con $\pm 1 \mapsto \pm I$ e $-x \mapsto$ l'opposto della matrice di $x$. L'@exr:rgal-q8-check verifica che si tratti di un omomorfismo. La matrice di $k$ è il prodotto di quelle di $i$ e $j$, come deve essere.

## La rappresentazione standard di $S_n$

Il gruppo $S_n$ agisce su $\{1, \dots, n\}$, quindi agisce su $k^n$ permutando le coordinate. Questa rappresentazione di permutazione lascia invariato il sottospazio $V_0 = \{x : x_1 + \dots + x_n = 0\}$, poiché una permutazione non cambia la somma delle coordinate. La **rappresentazione standard** di $S_n$ è $V_0$ con questa azione, e ha grado $n - 1$.

Per $n = 3$ su $\mathbb{R}$, lo spazio $V_0$ è il piano $x + y + z = 0$. I vettori $v_i = e_i - \tfrac{1}{3}(1, 1, 1)$ vi appartengono, hanno somma $0$ e formano un triangolo equilatero, che $S_3$ permuta come permuta $e_1, e_2, e_3$ (@fig:rgal-sum-zero). Nella base $v_1, v_2$ le matrici sono le matrici intere della @sec:rgal-opening. Quindi la rappresentazione standard di $S_3$ è il piano del triangolo.

::: figure fig:rgal-sum-zero {fig=a8-rgal-sum-zero width=0.95}
Il piano $x + y + z = 0$ in $\mathbb{R}^3$. I punti $e_1, e_2, e_3$ formano un triangolo nel piano $x + y + z = 1$, e il vettore $(1, 1, 1)$ è normale a entrambi i piani. Traslando il triangolo lungo $(1, 1, 1)$ di $-\tfrac{1}{3}(1, 1, 1)$ si ottiene il triangolo $v_1, v_2, v_3$ con centro $0$. Una permutazione degli assi agisce su di esso come una simmetria del triangolo.
:::

## Il tetraedro e il cubo

Il gruppo $A_4$ è il gruppo delle rotazioni di un tetraedro regolare, e $S_4$ è il gruppo delle rotazioni di un cubo (@sec:a8-groups). Entrambi danno rappresentazioni di grado $3$ su $\mathbb{R}$. Prendi il tetraedro con vertici $(1, 1, 1)$, $(1, -1, -1)$, $(-1, 1, -1)$ e $(-1, -1, 1)$. Le sue $12$ rotazioni sono le matrici che permutano le coordinate e cambiano un numero pari di segni, con determinante $1$.

Il cubo $[-1, 1]^3$ ha $24$ rotazioni. Permutano le sue quattro diagonali, le rette per $\pm d_1, \dots, \pm d_4$ con $d_1 = (1, 1, 1)$, $d_2 = (-1, 1, 1)$, $d_3 = (1, -1, 1)$ e $d_4 = (1, 1, -1)$. Una rotazione che conserva ogni diagonale manda ogni $d_i$ in $\pm d_i$. Poiché $d_4 = d_1 - d_2 - d_3$, i tre segni sulla base $d_1, d_2, d_3$ devono essere uguali, quindi la rotazione è $\pm I$, ed è $I$ poiché $\det(-I) = -1$. Quindi l'azione sulle diagonali è un'applicazione iniettiva da un gruppo di ordine $24$ in $S_4$, ed è un isomorfismo. La @fig:rgal-permutation mostra un quarto di giro come un $4$-ciclo delle diagonali.

::: figure fig:rgal-permutation {fig=a8-rgal-permutation width=0.95}
Le quattro diagonali di un cubo, ciascuna nel proprio colore. Il quarto di giro attorno all'asse verticale porta la diagonale $d_1$ in $d_2$, $d_2$ in $d_4$, $d_4$ in $d_3$ e $d_3$ in $d_1$, un $4$-ciclo in $S_4$. Il terzo di giro attorno a $d_1$ fissa $d_1$ e permuta le altre tre in un $3$-ciclo.
:::

::: check chk:rgal-examples
1. Trova la traccia di $\rho_{\mathrm{reg}}(g)$ per $g \ne 1$ nella rappresentazione regolare di $C_4$.
2. Quale matrice corrisponde a $r^2 s$ nella rappresentazione di $D_4$ sopra, e quale retta fissa?
3. Trova il grado della rappresentazione standard di $S_5$ e una sua base.
:::
