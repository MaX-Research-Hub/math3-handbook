---
title: Le radici delle algebre classiche
source: content/A9-lie-algebras/06-root-space-decomposition/09-rtsp-classical.md
source_hash: "ae2ebd16"
translator: agent
reviewed_by: ""
---

Per $\mathfrak{sl}_n$ le matrici diagonali svolgono il ruolo di $H$. Nell'algebra delle matrici antisimmetriche l'unica matrice diagonale è $0$. Cambiamo prima di tutto il modello di $\mathfrak{so}_m$ in modo che $H$ sia diagonale.

## Un modello per $\mathfrak{so}_m$ e $\mathfrak{sp}_{2n}$

Per una matrice quadrata $S$, le matrici $x$ tali che $x^TS + Sx = 0$ formano un'algebra di Lie (@def:lalg-classical). È $\mathfrak{so}_m$ per $S = I$ e $\mathfrak{sp}_{2n}$ per $S = J_n$. Poniamo $i' = n + i$ per $1 \leq i \leq n$ e $o = 2n + 1$, e usiamo le seguenti forme $B$. Nel Capitolo 1 la lettera della forma era $\beta$, che qui è una radice.

- per $\mathfrak{so}_{2n}$, la forma simmetrica con $B(e_i, e_{i'}) = B(e_{i'}, e_i) = 1$ e tutti gli altri valori uguali a $0$, quindi $S = \begin{bmatrix} 0 & I \\ I & 0 \end{bmatrix}$;
- per $\mathfrak{so}_{2n+1}$, gli stessi valori, con un vettore di base in più $e_o$ e $B(e_o, e_o) = 1$;
- per $\mathfrak{sp}_{2n}$, la forma alternante con $B(e_i, e_{i'}) = 1 = -B(e_{i'}, e_i)$, quindi $S = J_n$ come nel Capitolo 1.

Che relazione c'è con le matrici antisimmetriche? In $\mathbb{C}^{2n}$ con la forma standard $\mathbf{v}^T\mathbf{w}$ e la base standard $u_1, \dots, u_{2n}$, i vettori
$$ e_k = \tfrac{1}{\sqrt2}(u_k + iu_{n+k}), \qquad e_{k'} = \tfrac{1}{\sqrt2}(u_k - iu_{n+k}) $$ {#eq:rtsp-change-basis}
soddisfano $e_k^Te_k = \tfrac12(1 - 1) = 0$ e $e_k^Te_{k'} = \tfrac12(1 + 1) = 1$. Sia $P$ la matrice con queste colonne, e con una colonna in più $u_o$ quando $m$ è dispari. Allora $P^TP = S$, e per il Capitolo 1 l'applicazione $x \mapsto P^{-1}xP$ è un isomorfismo dalle matrici antisimmetriche all'algebra di $S$. Ciò richiede $i \in \mathbb{C}$. Su $\mathbb{R}$ le due algebre non sono isomorfe per $m \geq 3$. La matrice antisimmetrica $E_{n+k,k} - E_{k,n+k}$ manda $u_k$ in $u_{n+k}$ e $u_{n+k}$ in $-u_k$. Ha quindi $e_k$ come autovettore con autovalore $-i$, e $e_{k'}$ con autovalore $i$. Nel nuovo modello essa è $-i(E_{kk} - E_{k'k'})$, una matrice diagonale.

In tutti e tre i casi sia $H$ l'insieme delle matrici
$$ h = \sum_{i=1}^n h_i(E_{ii} - E_{i'i'}), \qquad \varepsilon_i(h) = h_i . $$ {#eq:rtsp-classical-h}
Quindi $e_i$ ha peso $\varepsilon_i$, $e_{i'}$ ha peso $-\varepsilon_i$, ed $e_o$ ha peso $0$. Abbiamo $\dim H = n$.

## I quattro elenchi

::: proposition prop:rtsp-classical-roots (Radici delle algebre classiche) {lean="none: a computation of the roots of the classical algebras; Mathlib does not have them"}
Sia $L$ una delle algebre della tabella, su $\mathbb{C}$, con $H$ le matrici diagonali di traccia $0$ per $\mathfrak{sl}_{n+1}$, e $H$ come nell'@eq:rtsp-classical-h per le altre. Allora $H$ è una sottoalgebra torale massimale di dimensione $n$, e le radici sono quelle della tabella.

| $L$ | Condizione | Radici, con $i \neq j$ | Numero |
| --- | --- | --- | --- |
| $\mathfrak{sl}_{n+1}$ | $n \geq 1$ | $\varepsilon_i - \varepsilon_j$ | $n(n + 1)$ |
| $\mathfrak{so}_{2n+1}$ | $n \geq 1$ | $\pm\varepsilon_i \pm \varepsilon_j$ e $\pm\varepsilon_i$ | $2n^2$ |
| $\mathfrak{sp}_{2n}$ | $n \geq 1$ | $\pm\varepsilon_i \pm \varepsilon_j$ e $\pm2\varepsilon_i$ | $2n^2$ |
| $\mathfrak{so}_{2n}$ | $n \geq 2$ | $\pm\varepsilon_i \pm \varepsilon_j$ | $2n(n - 1)$ |

In $\pm\varepsilon_i \pm \varepsilon_j$ compaiono tutte e quattro le combinazioni di segni.
:::

::: proof
L'algebra $\mathfrak{sl}_{n+1}$ è l'@ex:rtsp-sln-roots. Sia $L$ una delle altre tre. È semisemplice per l'@ex:kill-semisimple.

*$H$ è torale massimale.* Ogni $h \in H$ è diagonale e appartiene a $L$, poiché $B(he_i, e_{i'}) + B(e_i, he_{i'}) = h_i - h_i = 0$ e $he_o = 0$. Quindi $\operatorname{ad} h$ è diagonalizzabile su $\mathfrak{gl}_m$, e anche sul sottospazio invariante $L$ (@lem:inv-restriction-diagonalizable). Dunque $H$ è torale. Sia $x \in L$ che commuta con $H$. Allora $x$ manda ogni spazio di peso di $\mathbb{C}^m$ in sé stesso. I pesi $\pm\varepsilon_1, \dots, \pm\varepsilon_n$, e $0$ quando $m$ è dispari, sono distinti, quindi questi spazi sono le rette dei vettori di base. Dunque $x$ è diagonale, con elementi $d_i$, $d_{i'}$, $d_o$. La condizione $B(xe_i, e_{i'}) + B(e_i, xe_{i'}) = 0$ dà $d_{i'} = -d_i$, e $2B(xe_o, e_o) = 0$ dà $d_o = 0$. Quindi $x \in H$.

*Vettori radice.* Le seguenti matrici appartengono a $L$ e sono autovettori di ogni $\operatorname{ad} h$. Gli indici soddisfano $i \neq j$, e nelle righe con $\varepsilon_i + \varepsilon_j$ prendiamo $i < j$.

| Radice | Vettore in $\mathfrak{so}_m$ | Vettore in $\mathfrak{sp}_{2n}$ |
| --- | --- | --- |
| $\varepsilon_i - \varepsilon_j$ | $E_{ij} - E_{j'i'}$ | $E_{ij} - E_{j'i'}$ |
| $\varepsilon_i + \varepsilon_j$ | $E_{ij'} - E_{ji'}$ | $E_{ij'} + E_{ji'}$ |
| $-\varepsilon_i - \varepsilon_j$ | $E_{j'i} - E_{i'j}$ | $E_{j'i} + E_{i'j}$ |
| $\varepsilon_i$, $-\varepsilon_i$ | $E_{io} - E_{oi'}$, $E_{i'o} - E_{oi}$, per $m = 2n + 1$ | nessuna |
| $2\varepsilon_i$, $-2\varepsilon_i$ | nessuna | $E_{ii'}$, $E_{i'i}$ |

Verifichiamo la seconda riga. La matrice $x = E_{ij'} \mp E_{ji'}$ manda $e_{j'}$ in $e_i$ e $e_{i'}$ in $\mp e_j$, e gli altri vettori di base in $0$. L'unica coppia che dà una condizione è $e_{j'}, e_{i'}$:
$$ B(xe_{j'}, e_{i'}) + B(e_{j'}, xe_{i'}) = B(e_i, e_{i'}) \mp B(e_{j'}, e_j) = 1 \mp B(e_{j'}, e_j) . $$
Nel caso simmetrico $B(e_{j'}, e_j) = 1$, e il segno superiore dà $0$. Nel caso alternante $B(e_{j'}, e_j) = -1$, e il segno inferiore dà $0$. I due posti $(i, j')$ e $(j, i')$ hanno entrambi il peso $\varepsilon_i + \varepsilon_j$, quindi $x$ è un autovettore. Le altre righe si verificano nello stesso modo.

*Non ci sono altre radici.* Le funzioni nella tabella sono diverse tra loro e non sono $0$, quindi questi vettori insieme a una base di $H$ sono linearmente indipendenti. Contiamo le coppie. Le prime tre righe forniscono $n(n - 1) + 2 \cdot \tfrac12n(n - 1) = 2n(n - 1)$ vettori, e le ultime righe ne forniscono altri $2n$ nei due casi in cui servono. Quindi insieme a $H$ si hanno $2n(n - 1) + n = n(2n - 1)$ elementi indipendenti in $\mathfrak{so}_{2n}$, e $2n(n - 1) + 2n + n = n(2n + 1)$ in $\mathfrak{so}_{2n+1}$ e $\mathfrak{sp}_{2n}$. Queste sono le dimensioni delle algebre (@prop:lalg-classical-dimensions). Dunque i vettori formano una base di $L$, e ogni radice compare nell'elenco.
:::

## Coradici e lunghezze

Le coradici si ricavano dall'@alg:rtsp-root-spaces. Per $\varepsilon_i$ in $\mathfrak{so}_{2n+1}$ il calcolo è quello dell'@ex:rtsp-root-so3. In termini degli elementi $a_i = E_{ii} - E_{i'i'}$ di $H$ essi sono
$$ h_{\varepsilon_i - \varepsilon_j} = a_i - a_j, \qquad h_{\varepsilon_i + \varepsilon_j} = a_i + a_j, \qquad h_{\varepsilon_i} = 2a_i, \qquad h_{2\varepsilon_i} = a_i . $$ {#eq:rtsp-classical-coroots}
Per la @prop:kill-classical la forma di Killing è $(m - 2)\operatorname{tr}(xy)$ su $\mathfrak{so}_m$ e $(2n + 2)\operatorname{tr}(xy)$ su $\mathfrak{sp}_{2n}$, e $\operatorname{tr}(a_ia_j) = 2\delta_{ij}$. Quindi $t_{\varepsilon_i}$ è $\tfrac{1}{2(m-2)}a_i$ oppure $\tfrac{1}{4(n+1)}a_i$, e
$$ (\varepsilon_i, \varepsilon_j) = \frac{\delta_{ij}}{2(m - 2)} \ \text{ in } \mathfrak{so}_m, \qquad (\varepsilon_i, \varepsilon_j) = \frac{\delta_{ij}}{4(n + 1)} \ \text{ in } \mathfrak{sp}_{2n} . $$ {#eq:rtsp-classical-form}
Quindi $\varepsilon_1, \dots, \varepsilon_n$ è una base ortogonale di $E$ con vettori di uguale lunghezza. Possiamo disegnare le radici in $\mathbb{R}^n$ con $\varepsilon_i$ come base standard, a meno di un fattore comune.

::: example ex:rtsp-so5 (Le radici di $\mathfrak{so}_5$)
Qui $n = 2$ e $m = 5$. Le otto radici sono $\pm\varepsilon_1$, $\pm\varepsilon_2$ e $\pm\varepsilon_1 \pm \varepsilon_2$ (@fig:rtsp-so5), e $2 + 8 = 10 = \dim\mathfrak{so}_5$. Per l'@eq:rtsp-classical-form le radici corte $\pm\varepsilon_i$ hanno $(\alpha, \alpha) = \tfrac16$, e le lunghe hanno $\tfrac13$. Il rapporto tra le lunghezze è $\sqrt2$. Prendiamo $\alpha = \varepsilon_2$ e $\beta = \varepsilon_1 - \varepsilon_2$. La stringa di $\beta$ lungo $\alpha$ è $\varepsilon_1 - \varepsilon_2$, $\varepsilon_1$, $\varepsilon_1 + \varepsilon_2$, quindi $r = 0$, $q = 2$ e $\langle\beta, \alpha\rangle = -2$. Ciò è coerente con $\beta(2a_2) = -2$. Nella direzione opposta $\langle\alpha, \beta\rangle = \varepsilon_2(a_1 - a_2) = -1$. La coradice della somma $\alpha + \beta = \varepsilon_1$ è $2a_1$, ma $h_\alpha + h_\beta = a_1 + a_2$. Quindi le coradici non si sommano come le radici.
:::

::: figure fig:rtsp-so5 {fig=a9-rtsp-so5 width=0.6}
Le otto radici di $\mathfrak{so}_5$: quattro radici corte $\pm\varepsilon_i$ sugli assi e quattro radici lunghe $\pm\varepsilon_1 \pm \varepsilon_2$ sulle diagonali. Sotto ogni radice è indicato il suo vettore radice, con $1' = 3$, $2' = 4$ e $o = 5$.
:::

::: example ex:rtsp-sp4 (Le radici di $\mathfrak{sp}_4$)
Le otto radici sono $\pm2\varepsilon_1$, $\pm2\varepsilon_2$ e $\pm\varepsilon_1 \pm \varepsilon_2$ (@fig:rtsp-sp4). Ora le radici sugli assi sono lunghe, con $(\alpha, \alpha) = \tfrac{4}{12} = \tfrac13$, e quelle sulle diagonali sono corte, con $\tfrac{2}{12} = \tfrac16$. La figura è quella di $\mathfrak{so}_5$ ruotata di $45$ gradi, quindi assi e diagonali si scambiano di posto. Il Capitolo 9 mostra che le due algebre sono isomorfe.
:::

::: figure fig:rtsp-sp4 {fig=a9-rtsp-sp4 width=0.6}
Le otto radici di $\mathfrak{sp}_4$: quattro radici lunghe $\pm2\varepsilon_i$ sugli assi e quattro radici corte $\pm\varepsilon_1 \pm \varepsilon_2$ sulle diagonali. Sotto ogni radice è indicato il suo vettore radice, con $1' = 3$ e $2' = 4$.
:::

::: example ex:rtsp-so4 (Le radici di $\mathfrak{so}_4$)
Le quattro radici $\pm(\varepsilon_1 - \varepsilon_2)$ e $\pm(\varepsilon_1 + \varepsilon_2)$ stanno su due rette ortogonali (@fig:rtsp-so4). Né la somma né la differenza di radici provenienti da rette diverse è una radice, quindi i commutatori tra le due copie di $\mathfrak{sl}_2$ sono $0$. Insieme esse hanno dimensione $6 = \dim\mathfrak{so}_4$. Quindi $\mathfrak{so}_4 = S_{\varepsilon_1 - \varepsilon_2} \oplus S_{\varepsilon_1 + \varepsilon_2}$ è una somma diretta di due ideali isomorfi a $\mathfrak{sl}_2$. Questo è l'isomorfismo della @prop:lalg-so4, letto dalla figura.
:::

::: figure fig:rtsp-so4 {fig=a9-rtsp-so4 width=0.45}
Le quattro radici di $\mathfrak{so}_4$ su due rette ortogonali. Ciascuna retta appartiene a un ideale isomorfo a $\mathfrak{sl}_2$.
:::

## I casi piccoli

- $\mathfrak{so}_2$ ha dimensione $1$, quindi è abeliana e non semisemplice. Le matrici $h_1(E_{11} - E_{22})$ costituiscono l'intera algebra, e non ci sono radici. Per questo la tabella richiede $n \geq 2$ nell'ultima riga.
- $\mathfrak{so}_3$ ha le radici $\pm\varepsilon_1$, e $\mathfrak{sp}_2 = \mathfrak{sl}_2$ ha le radici $\pm2\varepsilon_1$. In entrambi i casi $L = S_\alpha \cong \mathfrak{sl}_2$.

::: check chk:rtsp-classical
1. Quante radici hanno $\mathfrak{so}_6$ e $\mathfrak{sl}_4$? Confronta anche le dimensioni di $H$.
2. Trova la stringa di $\varepsilon_1 - \varepsilon_2$ lungo $2\varepsilon_2$ in $\mathfrak{sp}_4$, e verificala con la coradice.
3. Scrivi i vettori radice di $\mathfrak{so}_4$ per $\varepsilon_1 + \varepsilon_2$ e $\varepsilon_1 - \varepsilon_2$, e verifica che commutano.
:::
