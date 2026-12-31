---
title: "Collegamento: coordinate isoterme"
source: content/G6-riemann-surfaces/01-riemann-surfaces/09-rsurf-link-g3.md
source_hash: "f188dcb7"
translator: agent
reviewed_by: ""
---

G3 studia superfici in $\mathbb{R}^3$ con la loro prima forma fondamentale. Questa sezione mostra che ogni superficie regolare orientata e connessa è una superficie di Riemann, e che il genere in G3 è il genere della Sezione 1.8. I capitoli successivi non ne dipendono.

## Coordinate isoterme {#sec:rsurf-link-g3-isothermal link=G3}

Una parametrizzazione $\mathbf{x}(u, v)$ di una superficie regolare $S$ ha coordinate isoterme quando $E = G$ e $F = 0$ (@def:ffm-isothermal). Allora la prima forma fondamentale è $\lambda (du^2 + dv^2)$ con $\lambda > 0$, quindi $\mathbf{x}$ conserva gli angoli. Per il @thm:ffm-isothermal-existence ogni punto di $S$ appartiene all'immagine di una parametrizzazione di questo tipo. G3 enuncia questo teorema senza dimostrazione, e il @thm:msf-isothermal lo dimostra per le superfici minime.

Sia $S$ orientata, e usa solo le parametrizzazioni isoterme compatibili con l'orientazione. Scrivi $z = u + i v$, così ogni inversa $\mathbf{x}^{-1}$ è una carta a valori in $\mathbb{C}$. Siano $\mathbf{x}$ e $\mathbf{y}$ due di esse, e $f = \mathbf{x}^{-1} \circ \mathbf{y}$ la loro applicazione di transizione. Tutte e due portano la prima forma fondamentale a un multiplo positivo di $du^2 + dv^2$. Quindi la derivata di $f$ in ogni punto è un multiplo positivo di una matrice ortogonale. Il suo determinante è positivo, quindi è una rotazione composta con una dilatazione, una matrice $\begin{pmatrix} a & -b \\ b & a \end{pmatrix}$. Queste sono le equazioni di Cauchy-Riemann, quindi $f$ è olomorfa. Le carte isoterme compatibili con l'orientazione formano un atlante olomorfo su $S$. Una superficie regolare orientata e connessa è di Hausdorff con base numerabile, come sottospazio di $\mathbb{R}^3$, quindi è una superficie di Riemann. La sua struttura complessa dipende solo dalla metrica e dall'orientazione: un'isometria che conserva l'orientazione è un'applicazione biolomorfa.

Per una superficie minima si può dire di più. Le funzioni coordinate di una parametrizzazione isoterma sono armoniche, quindi vicino a ogni punto sono le parti reali di funzioni olomorfe. Questa è la rappresentazione di Weierstrass in G3, Capitolo 11. Viceversa, il Capitolo 9 mostra che ogni superficie di Riemann ammette una metrica compatibile con la sua struttura complessa, a curvatura costante.

## Il genere in G3 {#sec:rsurf-link-g3-genus link=G3}

G3 definisce il genere di una superficie compatta e connessa con i suoi manici disgiunti (@def:ggb-genus), e mostra che una superficie di genere $g$ ha caratteristica di Eulero $2 - 2g$ (@thm:ggb-classification). Per l'@eq:rsurf-euler-genus lo stesso numero determina il genere della Sezione 1.8. Quindi per una superficie regolare compatta, connessa e orientata $S$, il genere in G3 è il genere $g(S)$ della struttura complessa qui sopra, e il teorema di Gauss-Bonnet globale si scrive
$$ \iint_S K \, dA = 2 \pi (2 - 2 g(S)) , $$
per il @thm:ggb-gauss-bonnet. Quel teorema riguarda superfici in $\mathbb{R}^3$, ma la stessa formula vale per una metrica su una superficie compatta orientata astratta. Quindi su una superficie di Riemann compatta con una metrica a curvatura costante $K$, il genere determina il segno di $K$: $K > 0$ per $g = 0$, $K = 0$ per $g = 1$ e $K < 0$ per $g \ge 2$. Il Capitolo 10 usa quest'ultimo caso, con il piano iperbolico.
