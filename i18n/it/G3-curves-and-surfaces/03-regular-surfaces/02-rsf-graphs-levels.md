---
title: Grafici e insiemi di livello
source: content/G3-curves-and-surfaces/03-regular-surfaces/02-rsf-graphs-levels.md
source_hash: "c6a68ba9"
translator: agent
reviewed_by: ""
---

Verificare le tre condizioni carta per carta è un lavoro lungo. Due teoremi danno subito quasi tutte le superfici di questo libro: un grafico è una superficie regolare, e lo è anche l'insieme dei punti in cui una funzione assume un valore regolare. Viceversa, ogni superficie regolare è un grafico vicino a ogni suo punto. Con questo criterio si vede che un cono non è una superficie regolare nel vertice.

## Grafici

::: theorem thm:rsf-graph (I grafici sono superfici regolari)
Sia $U \subseteq \mathbb{R}^2$ aperto e sia $f \colon U \to \mathbb{R}$ liscia. Allora il grafico $\{ (x, y, f(x, y)) : (x, y) \in U \}$ è una superficie regolare, con l'unica parametrizzazione $\mathbf{x}(u, v) = (u, v, f(u, v))$.
:::

::: proof
Il grafico è $V \cap S$ con $V = U \times \mathbb{R}$, un insieme aperto di $\mathbb{R}^3$, ed è l'immagine di $U$ secondo $\mathbf{x}$. L'applicazione $\mathbf{x}$ è liscia. La proiezione $\mathbf{g}(x, y, z) = (x, y)$ è continua su $V$ e inverte $\mathbf{x}$, quindi il @lem:rsf-continuous-inverse dà la condizione 2. Infine $\mathbf{x}_u = (1, 0, f_u)$ e $\mathbf{x}_v = (0, 1, f_v)$ sono indipendenti, poiché lo sono le loro prime due coordinate.
:::

::: lean thm:rsf-graph
:::

Lo stesso vale per i grafici $x = f(y, z)$ e $y = f(x, z)$ sugli altri piani coordinati. Il paraboloide $z = x^2 + y^2$ e la sella $z = xy$ sono superfici regolari con una sola carta.

## Insiemi di livello

::: theorem thm:rsf-level-set (Insiemi di livello di valori regolari)
Sia $W \subseteq \mathbb{R}^3$ aperto, sia $F \colon W \to \mathbb{R}$ liscia e sia $c$ un [[regular-value|valore regolare]] di $F$. Se l'insieme $S = F^{-1}(c)$ non è vuoto, allora è una superficie regolare.
:::

::: proof
Sia $\mathbf{p} \in S$. Poiché $c$ è un valore regolare, $\nabla F(\mathbf{p}) \ne \mathbf{0}$. Supponiamo che $F_z(\mathbf{p}) \ne 0$; negli altri casi basta cambiare nome alle coordinate. Scriviamo $\mathbf{p} = (a, b, d)$. Il teorema delle funzioni implicite (@thm:implicit-function) con $n = 3$ e $m = 1$ dà un insieme aperto $U \ni (a, b)$ di $\mathbb{R}^2$, un insieme aperto $V \ni \mathbf{p}$ di $\mathbb{R}^3$ e una funzione liscia $\varphi \colon U \to \mathbb{R}$ tali che
$$ V \cap S = \{ (u, v, \varphi(u, v)) : (u, v) \in U \} . $$
Quindi $V \cap S$ è un grafico, e per il @thm:rsf-graph l'applicazione $(u, v, \varphi(u, v))$ soddisfa le tre condizioni. Poiché $V \cap S$ è aperto in $S$, questa è una carta di $S$ in $\mathbf{p}$.
:::

::: example ex:rsf-quadrics (Ellissoidi e iperboloidi)
Per $a, b, c > 0$ l'ellissoide
$$ \frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2} = 1 $$
è $F^{-1}(1)$ dove $F$ è il polinomio al primo membro. Il suo gradiente $2(x/a^2, y/b^2, z/c^2)$ è $\mathbf{0}$ solo nell'origine, dove $F = 0$. Quindi $1$ è un valore regolare, e l'ellissoide è una superficie regolare. L'iperboloide a una falda $x^2 + y^2 - z^2 = 1$ e l'iperboloide a due falde $-x^2 - y^2 + z^2 = 1$ sono superfici regolari per lo stesso motivo, con il gradiente $2(x, y, -z)$ o il suo opposto. La @fig:rsf-level-sets mostra le tre superfici.
:::

::: figure fig:rsf-level-sets {fig=g3-rsf-level-sets width=1.0}
Tre insiemi di livello di valori regolari: l'ellissoide $x^2/4 + y^2 + z^2/0.64 = 1$, l'iperboloide a una falda $x^2 + y^2 - z^2 = 1$ e l'iperboloide a due falde $-x^2 - y^2 + z^2 = 1$.
:::

::: example ex:rsf-torus-level (Il toro)
Sia $0 < r < a$. Il [[torus|toro]] di N2 è l'insieme dei punti a distanza $r$ dalla circonferenza di raggio $a$ del piano $z = 0$ con centro nell'origine. Con $\rho = \sqrt{x^2 + y^2}$ è l'insieme di livello $F = r^2$ di
$$ F(x, y, z) = (\rho - a)^2 + z^2 , $$
sull'insieme aperto $W = \{ \rho > 0 \}$, dove $F$ è liscia. Il suo gradiente è $2\big( (\rho - a)x/\rho, \ (\rho - a)y/\rho, \ z \big)$. È $\mathbf{0}$ solo dove $z = 0$ e $\rho = a$, cioè sulla circonferenza stessa, dove $F = 0 \ne r^2$. Quindi il toro è una superficie regolare. Il toro è contenuto in $W$, poiché i suoi punti hanno $\rho \ge a - r > 0$.
:::

## Ogni superficie è localmente un grafico

Il viceversa del @thm:rsf-graph vale vicino a ogni punto.

::: proposition prop:rsf-local-graph (Le superfici regolari sono localmente grafici)
Sia $S$ una superficie regolare e sia $\mathbf{p} \in S$. Allora esiste un insieme aperto $V$ di $\mathbb{R}^3$ con $\mathbf{p} \in V$ tale che $V \cap S$ è il grafico di una funzione liscia su un insieme aperto di un piano coordinato: $z = f(x, y)$, $y = f(x, z)$ oppure $x = f(y, z)$.
:::

::: proof
Sia $\mathbf{x} = (x, y, z) \colon U \to S$ una carta con $\mathbf{x}(\mathbf{q}) = \mathbf{p}$. La matrice $3 \times 2$ di $d\mathbf{x}_{\mathbf{q}}$ ha rango $2$, quindi due sue righe formano una matrice $2 \times 2$ invertibile. Supponiamo che siano le righe di $x$ e $y$, quindi il determinante jacobiano $\partial(x, y)/\partial(u, v)$ non è $0$ in $\mathbf{q}$. Sia $\pi(x, y, z) = (x, y)$. Per il teorema della funzione inversa (@thm:inverse-function) l'applicazione $\pi \circ \mathbf{x}$ è un diffeomorfismo di un insieme aperto $U_1 \ni \mathbf{q}$ su un insieme aperto $D \ni \pi(\mathbf{p})$ di $\mathbb{R}^2$, con inversa liscia $\mathbf{h} \colon D \to U_1$ (@rem:inv-ck).

Per la condizione 2, $\mathbf{x}(U_1)$ è aperto in $S$, quindi $\mathbf{x}(U_1) = V \cap S$ per un insieme aperto $V$ di $\mathbb{R}^3$. Per $(x, y) \in D$ il punto $\mathbf{x}(\mathbf{h}(x, y))$ appartiene a $V \cap S$, e le sue prime due coordinate sono $(x, y)$. Quindi è del tipo $(x, y, f(x, y))$ con $f = z \circ \mathbf{h}$, che è liscia. Ogni punto di $V \cap S$ è $\mathbf{x}(\mathbf{w})$ per un certo $\mathbf{w} \in U_1$, e allora $\mathbf{w} = \mathbf{h}(\pi(\mathbf{x}(\mathbf{w})))$. Quindi $V \cap S$ è il grafico di $f$ su $D$. Le altre scelte di due righe danno gli altri due piani coordinati.
:::

## Il cono

Il cono a doppia falda $x^2 + y^2 = z^2$ è l'insieme di livello $F = 0$ con $F = x^2 + y^2 - z^2$. Il suo gradiente $2(x, y, -z)$ è $\mathbf{0}$ nel vertice, quindi lì il @thm:rsf-level-set non si applica. Questo però non dimostra che il cono non è regolare. Il piano $z = 0$ è l'insieme di livello $z^2 = 0$, e il gradiente $(0, 0, 2z)$ è $\mathbf{0}$ in tutti i suoi punti. Il criterio della @prop:rsf-local-graph decide la questione.

::: proposition prop:rsf-cone (Il cono non è regolare nel vertice)
Sia $C = \{ x^2 + y^2 = z^2 \}$. Allora $C \setminus \{\mathbf{0}\}$ è una superficie regolare, ma $C$ non lo è. Anche la sola falda $C_+ = \{ z = \sqrt{x^2 + y^2} \}$ non è una superficie regolare.
:::

::: proof
Sull'insieme aperto $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ il gradiente di $F$ non è mai $\mathbf{0}$, quindi $C \setminus \{\mathbf{0}\}$ è una superficie regolare per il @thm:rsf-level-set.

Supponiamo che $C$ sia una superficie regolare. Per la @prop:rsf-local-graph esiste un insieme aperto $V \ni \mathbf{0}$ tale che $V \cap C$ è un grafico su uno dei piani coordinati. Prendiamo $\varepsilon > 0$ con la palla di raggio $2\varepsilon$ e centro $\mathbf{0}$ contenuta in $V$. I punti $(\varepsilon, 0, \pm\varepsilon)$ di $C$ appartengono a $V$ e hanno la stessa $x$ e la stessa $y$. Quindi $V \cap C$ non è un grafico $z = f(x, y)$. I punti $(0, \pm\varepsilon, \varepsilon)$ hanno la stessa $x$ e la stessa $z$, e i punti $(\pm\varepsilon, 0, \varepsilon)$ hanno la stessa $y$ e la stessa $z$. Quindi $V \cap C$ non è un grafico su nessuno dei tre piani: contraddizione.

Per $C_+$ le stesse coppie escludono i grafici sul piano $xz$ e sul piano $yz$. Un grafico sul piano $xy$ sarebbe il grafico di $\sqrt{x^2 + y^2}$ vicino a $(0, 0)$, poiché $C_+$ è proprio quel grafico. Questa funzione non ha derivata parziale rispetto a $x$ in $(0, 0)$, poiché $\lvert x \rvert$ non ce l'ha in $0$. Quindi non è liscia: contraddizione.
:::

La @fig:rsf-cone mostra le due ragionamenti. Gauss prese il vertice di un cono come esempio di punto in cui una superficie non ha piano tangente [@gauss1827, Articolo 3].

::: figure fig:rsf-cone {fig=g3-rsf-cone width=1.0}
A sinistra: il cono a doppia falda $x^2 + y^2 = z^2$. La retta verticale per $(\varepsilon, 0, 0)$ lo incontra due volte vicino al vertice, quindi vicino al vertice non è un grafico sul piano $xy$. A destra: la sua sezione con il piano $y = 0$, le due rette $z = \pm x$. I punti $(\varepsilon, \pm\varepsilon)$ hanno la stessa $x$, e i punti $(\pm\varepsilon, \varepsilon)$ hanno la stessa $z$.
:::

::: check chk:rsf-graphs-levels
1. È $1$ un valore regolare di $F = x^2 + y^2$ su $\mathbb{R}^3$? Qual è l'insieme di livello?
2. Dimostra che l'insieme $z^3 = x$ è una superficie regolare in due modi: come grafico e come insieme di livello.
3. Per quali valori di $c$ l'insieme di livello $x^2 + y^2 - z^2 = c$ è una superficie regolare per il @thm:rsf-level-set?
:::
