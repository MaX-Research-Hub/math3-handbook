---
title: La classificazione affine
source: content/G2-classical-geometry/06-conics-quadrics/04-cnq-affine.md
source_hash: "c59e8e95"
translator: agent
reviewed_by: ""
---

Una trasformazione affine può dilatare il piano in una sola direzione. Quindi trasforma una circonferenza in un'ellisse di qualsiasi forma, e i numeri $a$, $b$, $p$ delle forme normali euclidee perdono significato. Ciò che resta è la segnatura, per la legge d'inerzia di Sylvester. Ricorda che la [[signature|segnatura]] di una matrice reale simmetrica è la coppia $(n_+, n_-)$ dei numeri di elementi positivi e negativi di una matrice diagonale congruente ad essa (@def:form-signature).

Il fattore $\lambda$ in «$q$ a meno di un fattore» può essere negativo, e $q \mapsto -q$ scambia $n_+$ e $n_-$ in entrambe le segnature. Quindi normalizziamo: scegliamo il segno di $q$ in modo che $A$ abbia $n_+ \ge n_-$, e in modo che $\hat A$ abbia $n_+ \ge n_-$ quando $A$ ha $n_+ = n_-$. Le due segnature con questa scelta di segno formano la coppia di segnature di $q$. Per l'@eq:cnq-change e il @thm:form-sylvester, un cambiamento affine di coordinate non la modifica.

::: theorem thm:cnq-affine-classification (Classificazione affine delle coniche) {lean="none: the proof is long and is left to a later pass"}
Per ogni conica esiste una trasformazione affine che la trasforma, a meno di un fattore non nullo, esattamente in una delle nove coniche della tabella. Due coniche vengono trasformate nella stessa conica esattamente quando hanno la stessa coppia di segnature.

| Forma normale | Nome | Segnatura di $A$ | Segnatura di $\hat A$ |
| --- | --- | --- | --- |
| $x^2 + y^2 - 1$ | ellisse | $(2, 0)$ | $(2, 1)$ |
| $x^2 + y^2 + 1$ | ellisse immaginaria | $(2, 0)$ | $(3, 0)$ |
| $x^2 - y^2 - 1$ | iperbole | $(1, 1)$ | $(2, 1)$ |
| $x^2 - y$ | parabola | $(1, 0)$ | $(2, 1)$ |
| $x^2 + y^2$ | punto | $(2, 0)$ | $(2, 0)$ |
| $x^2 - y^2$ | due rette incidenti | $(1, 1)$ | $(1, 1)$ |
| $x^2 - 1$ | due rette parallele | $(1, 0)$ | $(1, 1)$ |
| $x^2 + 1$ | due rette parallele immaginarie | $(1, 0)$ | $(2, 0)$ |
| $x^2$ | retta doppia | $(1, 0)$ | $(1, 0)$ |
:::

::: proof
Portiamo prima la conica nella sua forma normale euclidea (@thm:cnq-euclidean-normal-form). La trasformazione affine $(x, y) \mapsto (a x, b y)$ manda $x^2/a^2 \pm y^2/b^2$ in $x^2 \pm y^2$. Essa trasforma l'ellisse, l'ellisse immaginaria, l'iperbole, il punto e le due rette incidenti nelle forme della tabella. La trasformazione $(x, y) \mapsto (a x, y)$ fa lo stesso per le due rette parallele e le due rette parallele immaginarie. Per la parabola $y^2 - 2px$, scambiamo $x$ e $y$ e dilatiamo $y$ di un fattore $2p$.

Ogni conica della tabella è diagonale, o quasi, e le sue segnature si possono leggere direttamente. L'unica che non è diagonale è la parabola. La sua matrice $\hat A$ è $\operatorname{diag}(1)$ accanto al blocco con le righe $(0, -1/2)$ e $(-1/2, 0)$, e questo blocco ha segnatura $(1, 1)$. Per l'iperbole, $\hat A = \operatorname{diag}(1, -1, -1)$ ha $n_+ < n_-$. Poiché $A$ ha $n_+ = n_-$, usiamo $-q$, il cui $\hat A$ ha segnatura $(2, 1)$. Le nove coppie di segnature sono diverse, quindi nessuna trasformazione affine trasforma una conica della tabella in un'altra. Una conica con una data coppia di segnature viene trasformata nella conica della tabella con quella coppia.
:::

Il tipo di una conica è facile da determinare dai determinanti. Se $\det A > 0$, la conica è un'ellisse, un'ellisse immaginaria o un punto. Se $\det A < 0$, è un'iperbole o due rette incidenti. Se $\det A = 0$, è una parabola o uno dei tre casi di rette parallele. In ogni caso $\det \hat A = 0$ individua le coniche degeneri, come nella @prop:cnq-degenerate-det. Resta da distinguere l'ellisse dall'ellisse immaginaria, e basta il segno di $a_{11} \det \hat A$: è negativo per l'ellisse.

## Le ellissi sono immagini di una circonferenza

::: corollary cor:cnq-ellipse-image-circle (Le ellissi come immagini affini di una circonferenza) {lean="none: the proof needs the affine classification of conics, which this library has not stated yet"}
Ogni ellisse è l'immagine della circonferenza goniometrica con una trasformazione affine. Ogni iperbole è l'immagine dell'iperbole $xy = 1$, e ogni parabola è l'immagine della parabola $y = x^2$.
:::

::: proof
Per il @thm:cnq-affine-classification esiste una trasformazione affine $f$ con $q \circ f = \lambda (x^2 + y^2 - 1)$ per un'ellisse $q$. Allora $f$ manda la circonferenza goniometrica su $Z(q)$. La trasformazione $(x, y) \mapsto ((x + y)/2, (x - y)/2)$ trasforma l'iperbole $xy = 1$ in $x^2 - y^2 = 1$, poiché $((x + y)/2)^2 - ((x - y)/2)^2 = xy$. La parabola $y = x^2$ è la parabola della tabella.
:::

Una trasformazione affine conserva le rette, le rette parallele, i punti medi e i rapporti tra segmenti paralleli (@prop:afg-ratio-kept). Quindi una proprietà delle circonferenze che usa solo queste nozioni vale per tutte le ellissi.

::: example ex:cnq-diameters (Corde parallele)
I punti medi di una famiglia di corde parallele di una circonferenza stanno sul diametro perpendicolare alle corde, per simmetria. Una trasformazione affine $f$ trasforma la circonferenza in un'ellisse qualsiasi, e manda le corde parallele in corde parallele e i punti medi in punti medi. Quindi i punti medi delle corde parallele di un'ellisse stanno su una retta per il suo centro. L'angolo tra le corde e questa retta non è per forza retto.
:::

::: example ex:cnq-ellipse-area (L'area di un'ellisse)
La trasformazione $(x, y) \mapsto (a x, b y)$ trasforma il disco unitario nella regione $x^2/a^2 + y^2/b^2 \le 1$. Essa moltiplica le aree per $\det \operatorname{diag}(a, b) = ab$, per l'@exr:afg-area-ratio. Quindi l'area dell'ellisse è $\pi a b$.
:::

::: check chk:cnq-affine
1. Trova il tipo affine di $x^2 + 4xy + y^2 - 1$.
2. Trova il tipo affine di $x^2 + 2xy + y^2 + x$.
3. Quali tipi affini non hanno punti reali? Quali ne hanno esattamente uno?
:::
