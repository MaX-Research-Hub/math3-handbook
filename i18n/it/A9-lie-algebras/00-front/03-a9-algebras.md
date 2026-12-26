---
title: Le algebre di questo libro
source: content/A9-lie-algebras/00-front/03-a9-algebras.md
source_hash: "d59c8b17"
translator: agent
reviewed_by: ""
---

Le algebre di questa pagina attraversano tutto il libro. Ogni capitolo le incontra prima di enunciare un teorema, e ogni teorema viene verificato su di esse. Questa pagina dà ogni algebra con la sua dimensione, i suoi commutatori, il suo centro $Z(L)$, la sua algebra derivata $[L, L]$, la sua forma di Killing $\kappa$ e i capitoli che la usano. Il pacchetto Go `examples/A9/algebras` ricalcola ogni numero di questa pagina dalle matrici. La @fig:a9-root-systems disegna i tre sistemi di radici di rango 2 che il libro usa più spesso.

| Algebra | Dimensione | $Z(L)$ | $[L, L]$ | $\kappa$ |
| --- | --- | --- | --- | --- |
| $[x, y] = y$ | 2 | 0 | $\langle y \rangle$ | degenere |
| $\mathfrak{b}_2$ | 3 | scalari | $\langle E_{12} \rangle$ | degenere |
| Heisenberg | 3 | $\langle z \rangle$ | $\langle z \rangle$ | 0 |
| $\mathfrak{so}_3$ | 3 | 0 | $\mathfrak{so}_3$ | $-2\, u \cdot v$ |
| $\mathfrak{sl}_2$ | 3 | 0 | $\mathfrak{sl}_2$ | $4 \operatorname{tr}(xy)$ |
| $\mathfrak{gl}_n$ | $n^2$ | scalari | $\mathfrak{sl}_n$ | $2n \operatorname{tr}(xy) - 2 \operatorname{tr} x \operatorname{tr} y$ |
| $\mathfrak{sl}_3$ | 8 | 0 | $\mathfrak{sl}_3$ | $6 \operatorname{tr}(xy)$ |
| $\mathfrak{so}_4$ | 6 | 0 | $\mathfrak{so}_4$ | $2 \operatorname{tr}(xy)$ |
| $\mathfrak{sp}_4$ | 10 | 0 | $\mathfrak{sp}_4$ | $6 \operatorname{tr}(xy)$ |
| $\mathfrak{so}_5$ | 10 | 0 | $\mathfrak{so}_5$ | $3 \operatorname{tr}(xy)$ |

## L'algebra bidimensionale con $[x, y] = y$

L'algebra ha base $x, y$ e l'unico commutatore $[x, y] = y$. È l'algebra delle matrici $\begin{pmatrix} a & b \\ 0 & 0 \end{pmatrix}$, con $x = E_{11}$ e $y = E_{12}$. Il suo centro è 0 e la sua algebra derivata è la retta di $y$. Nella base $x, y$ l'applicazione $\operatorname{ad} x$ è $\operatorname{diag}(0, 1)$, quindi $\kappa(x, x) = 1$, e $\kappa$ si annulla su ogni coppia contenente $y$. Il Capitolo 1 mostra che ogni algebra di Lie di dimensione 2 non abeliana è questa. È risolubile e non nilpotente, e i Capitoli 1, 3 e 4 la usano.

## L'algebra triangolare superiore $\mathfrak{b}_2$

$\mathfrak{b}_2$ è l'algebra delle matrici $2 \times 2$ triangolari superiori, con base $E_{11}$, $E_{22}$ e $E_{12}$. I suoi commutatori sono $[E_{11}, E_{12}] = E_{12}$, $[E_{22}, E_{12}] = -E_{12}$ e $[E_{11}, E_{22}] = 0$. Il suo centro è la retta della matrice identità, e la sua algebra derivata è la retta di $E_{12}$. La sua forma di Killing è $\kappa(x, y) = (x_{11} - x_{22})(y_{11} - y_{22})$. È la somma diretta del suo centro e dell'ideale generato da $E_{11}$ ed $E_{12}$, che è l'algebra della sezione precedente. I Capitoli 1, 3, 4 e 5 la usano.

## L'algebra di Heisenberg

L'algebra di Heisenberg $\mathfrak{n}_3$ è l'algebra delle matrici $3 \times 3$ strettamente triangolari superiori. Con $x = E_{12}$, $y = E_{23}$ e $z = E_{13}$, il suo unico commutatore è $[x, y] = z$. Il suo centro e la sua algebra derivata sono entrambi la retta di $z$. È nilpotente, e la sua forma di Killing è 0. Le sue derivazioni formano uno spazio di dimensione 6, e le derivazioni interne un sottospazio di dimensione 2. I Capitoli 1, 3, 4 e 6 la usano.

## L'algebra $\mathfrak{so}_3$ e il prodotto vettoriale

$\mathbb{R}^3$ con il prodotto vettoriale è un'algebra di Lie, con $[e_1, e_2] = e_3$, $[e_2, e_3] = e_1$ e $[e_3, e_1] = e_2$. L'applicazione che manda $u$ nella matrice di $v \mapsto u \times v$ la identifica con l'algebra $\mathfrak{so}_3$ delle matrici $3 \times 3$ reali antisimmetriche. Il suo centro è 0, e coincide con la sua algebra derivata. La sua forma di Killing è $-2$ volte il prodotto scalare, con determinante $-8$, quindi è definita negativa. Su $\mathbb{C}$ l'algebra diventa $\mathfrak{sl}_2$. I Capitoli 1, 4 e 5 la usano.

## L'algebra $\mathfrak{sl}_2$

$\mathfrak{sl}_2$ è l'algebra delle matrici $2 \times 2$ di traccia 0, con base $e = E_{12}$, $h = E_{11} - E_{22}$ e $f = E_{21}$. I suoi commutatori sono $[h, e] = 2e$, $[h, f] = -2f$ e $[e, f] = h$. Il suo centro è 0, coincide con la sua algebra derivata, e su un campo di caratteristica diversa da 2 è semplice. Nella base $e, h, f$ la matrice di $\kappa$ è $\begin{pmatrix} 0 & 0 & 4 \\ 0 & 8 & 0 \\ 4 & 0 & 0 \end{pmatrix}$, con determinante $-128$, e $\kappa(x, y) = 4 \operatorname{tr}(xy)$. Ogni capitolo la usa.

## Le algebre $\mathfrak{gl}_n$ e $\mathfrak{sl}_n$

$\mathfrak{gl}_n$ è l'algebra di tutte le matrici $n \times n$, di dimensione $n^2$. Il suo centro è la retta delle matrici scalari, e la sua algebra derivata è $\mathfrak{sl}_n$, di dimensione $n^2 - 1$. La sua forma di Killing è $2n \operatorname{tr}(xy) - 2 \operatorname{tr} x \operatorname{tr} y$, che si annulla quando $x$ è l'identità. Le algebre classiche $\mathfrak{sl}_n$, $\mathfrak{so}_n$ e $\mathfrak{sp}_{2n}$ hanno dimensioni $n^2 - 1$, $n(n - 1)/2$ e $n(2n + 1)$. Le loro forme di Killing sono $2n \operatorname{tr}(xy)$, $(n - 2) \operatorname{tr}(xy)$ e $(2n + 2) \operatorname{tr}(xy)$. I Capitoli 1, 4, 5 e 6 le usano.

## L'algebra $\mathfrak{sl}_3$

$\mathfrak{sl}_3$ ha dimensione 8, centro 0, e coincide con la sua algebra derivata. La sua forma di Killing è $6 \operatorname{tr}(xy)$. Nella base formata dalle sei $E_{ij}$ con $i \neq j$, più $E_{11} - E_{22}$ e $E_{22} - E_{33}$, la matrice di $\kappa$ ha determinante $-5038848 = -3 \cdot 6^8$. Ogni derivazione di $\mathfrak{sl}_3$ è interna. Le matrici diagonali di traccia 0 agiscono su $E_{ij}$ tramite le sei radici $\varepsilon_i - \varepsilon_j$, che formano il sistema di radici $A_2$. I Capitoli 1, 2, 4, 5, 6, 7, 9, 11 e 12 usano $\mathfrak{sl}_3$ e i suoi moduli.

::: figure fig:a9-root-systems {fig=a9-front-root-systems width=0.95}
I sistemi di radici di rango 2 nel piano, in una scala: (a) $A_2$, (b) $B_2$ e (c) $G_2$. Le radici semplici $\alpha_1$ e $\alpha_2$ sono disegnate a colori, le altre radici positive in nero e le radici negative in grigio. Le radici corte hanno lunghezza 1, e le radici lunghe hanno lunghezza $\sqrt{2}$ in $B_2$ e $\sqrt{3}$ in $G_2$.
:::

## Le algebre $\mathfrak{so}_4$, $\mathfrak{so}_5$ e $\mathfrak{sp}_4$

Su $\mathbb{C}$ l'algebra $\mathfrak{so}_4$ di dimensione 6 è $\mathfrak{sl}_2 \times \mathfrak{sl}_2$. Le sue quattro radici $\pm(\varepsilon_1 - \varepsilon_2)$ e $\pm(\varepsilon_1 + \varepsilon_2)$ formano due coppie ortogonali, il sistema di radici $A_1 \times A_1$. Quindi $\mathfrak{so}_4$ è semisemplice ma non semplice. Le algebre $\mathfrak{sp}_4$ e $\mathfrak{so}_5$ hanno entrambe dimensione $10 = 2 + 8$ e otto radici. Le radici di $\mathfrak{sp}_4$ sono $\pm 2\varepsilon_1$ e $\pm 2\varepsilon_2$, che sono lunghe, e $\pm \varepsilon_1 \pm \varepsilon_2$, che sono corte. Le radici di $\mathfrak{so}_5$ sono $\pm \varepsilon_1$ e $\pm \varepsilon_2$, che sono corte, e $\pm \varepsilon_1 \pm \varepsilon_2$, che sono lunghe. Una rotazione di 45 gradi e un cambio di scala portano un insieme nell'altro. Quindi i tipi $B_2$ e $C_2$ coincidono, e per il teorema di isomorfismo del Capitolo 9 le algebre $\mathfrak{sp}_4$ e $\mathfrak{so}_5$ sono isomorfe. I Capitoli 1, 4, 5, 6, 7, 9, 11 e 12 usano una o più di queste algebre.

## I sistemi di radici di rango 2, $G_2$ ed $E_8$

Nella numerazione di Bourbaki, le matrici di Cartan di $A_2$, $B_2$ e $G_2$ sono $\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$, $\begin{pmatrix} 2 & -2 \\ -1 & 2 \end{pmatrix}$ e $\begin{pmatrix} 2 & -1 \\ -3 & 2 \end{pmatrix}$, con determinanti 3, 2 e 1. I tre sistemi hanno rispettivamente 6, 8 e 12 radici. I loro gruppi di Weyl sono i gruppi diedrali di ordine 6, 8 e 12. Le radici massime sono $\alpha_1 + \alpha_2$, $\alpha_1 + 2\alpha_2$ e $3\alpha_1 + 2\alpha_2$.

L'algebra di Lie semplice di tipo $G_2$ ha una sottoalgebra di Cartan di dimensione 2 e dodici radici, quindi la sua dimensione è $2 + 12 = 14$. Il sistema di radici $E_8$ in $\mathbb{R}^8$ ha 240 radici, e l'algebra semplice di tipo $E_8$ ha dimensione $8 + 240 = 248$. Il gruppo di Weyl di $E_8$ ha ordine 696729600. Il Capitolo 9 ottiene entrambe le algebre dal teorema di Serre, e i Capitoli 6, 7, 8, 9, 11 e 12 usano $G_2$ come esempio più difficile nel piano.
