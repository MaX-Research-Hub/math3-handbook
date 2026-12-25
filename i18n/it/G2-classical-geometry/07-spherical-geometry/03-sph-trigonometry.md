---
title: Trigonometria sferica
source: content/G2-classical-geometry/07-spherical-geometry/03-sph-trigonometry.md
source_hash: "428edc20"
translator: agent
reviewed_by: ""
---

Un triangolo sulla sfera ha tre lati e tre angoli. Agli astronomi servivano le leggi che li collegano, per calcolare le posizioni delle stelle. Noi le dimostriamo con il prodotto scalare e il prodotto vettoriale.

## Triangoli e i loro angoli

::: definition def:sph-triangle (Triangolo sferico)
Un **triangolo sferico** $ABC$ è dato da tre punti $A$, $B$, $C$ di $S^2$ che non stanno su una circonferenza massima. I suoi lati sono gli archi $BC$, $CA$, $AB$, con le lunghezze
$$a = d(B, C), \quad b = d(C, A), \quad c = d(A, B).$$
Il suo angolo in $C$ è l'angolo tra i vettori tangenti in $C$ degli archi $CA$ e $CB$. Scriviamo $A$, $B$, $C$ anche per gli angoli.
:::

::: lean def:sph-triangle
:::

I vertici sono linearmente indipendenti, quindi due qualsiasi di essi non sono uguali né antipodali, e tutti i lati e gli angoli appartengono a $(0, \pi)$.

Il vettore tangente in $C$ dell'arco $CA$ è il versore $t_A$ nella direzione di $A - \langle A, C \rangle C$. Come nella @sec:sph-great-circles,
$$A = \cos b \, C + \sin b \, t_A, \qquad B = \cos a \, C + \sin a \, t_B,$$
dove $t_B$ è il vettore tangente dell'arco $CB$, e $\cos C = \langle t_A, t_B \rangle$. L'applicazione $v \mapsto C \times v$ ruota il piano ortogonale a $C$ di un angolo retto e manda $t_A$ in un multiplo di $C \times A$. Quindi l'angolo in $C$ è anche l'angolo tra le normali $C \times A$ e $C \times B$ dei piani dei due lati.

::: theorem thm:sph-law-cosines (Teorema del coseno)
In un triangolo sferico,
$$\cos c = \cos a \cos b + \sin a \sin b \cos C.$$
:::

::: proof
Prendiamo il prodotto scalare delle due formule per $A$ e $B$ qui sopra. Poiché $t_A$ e $t_B$ sono ortogonali a $C$,
$$\cos c = \langle A, B \rangle = \cos a \cos b + \sin a \sin b \, \langle t_A, t_B \rangle = \cos a \cos b + \sin a \sin b \cos C.$$
:::

::: lean thm:sph-law-cosines
:::

Il teorema del coseno dà il terzo lato a partire da due lati e l'angolo compreso, e dà ciascun angolo a partire dai tre lati.

## Il triangolo polare

I poli dei lati di un triangolo formano un secondo triangolo, mostrato nella @fig:sph-polar.

::: definition def:sph-polar-triangle (Triangolo polare)
Sia $ABC$ un triangolo sferico. Sia $A'$ il versore ortogonale a $B$ e $C$ con $\langle A', A \rangle > 0$, e definiamo $B'$ e $C'$ nello stesso modo. Il triangolo $A'B'C'$ è il **triangolo polare** di $ABC$.
:::

::: lean def:sph-polar-triangle
:::

Quindi $A'$ è il polo della circonferenza massima $BC$ dalla stessa parte di $A$. Se $\det(A, B, C) > 0$, allora $A' = (B \times C)/|B \times C|$, e $B'$ e $C'$ si ottengono con una permutazione ciclica delle lettere.

::: figure fig:sph-polar {fig=g2-sph-polar width=0.5}
Un triangolo $ABC$ e il suo triangolo polare $A'B'C'$. Il vertice $A'$ è il polo del lato $BC$ dalla parte di $A$. Il programma della figura verifica che i lati di $A'B'C'$ sono $\pi - A$, $\pi - B$ e $\pi - C$.
:::

::: proposition prop:sph-polar-duality (Dualità polare) {lean="none: this library has not stated it yet"}
Sia $A'B'C'$ il triangolo polare di $ABC$, con lati $a'$, $b'$, $c'$ e angoli $A'$, $B'$, $C'$.

1. $A'B'C'$ è un triangolo sferico, e il suo triangolo polare è $ABC$.
2. I lati di ciascun triangolo sono $\pi$ meno gli angoli dell'altro:
$$a' = \pi - A, \quad b' = \pi - B, \quad c' = \pi - C, \qquad a = \pi - A', \quad b = \pi - B', \quad c = \pi - C'.$$
:::

::: proof
(1) Sia $M$ la matrice con righe $A'$, $B'$, $C'$ e $N$ la matrice con colonne $A$, $B$, $C$. Il prodotto $MN$ ha sulla diagonale gli elementi $\langle A', A \rangle$, $\langle B', B \rangle$, $\langle C', C \rangle$, tutti positivi, e $0$ altrove. Quindi $M$ è invertibile e $A'$, $B'$, $C'$ sono linearmente indipendenti. Inoltre $A \perp B', C'$ e $\langle A, A' \rangle > 0$, quindi $A$ è il primo vertice del polare di $A'B'C'$.

(2) Siano $t_B$ e $t_C$ i vettori tangenti in $A$ degli archi $AB$ e $AC$, nel piano $P$ ortogonale ad $A$. Il punto $B'$ è ortogonale ad $A$ e $C$, quindi appartiene a $P$ ed è ortogonale a $t_C$. Da $B = \cos c \, A + \sin c \, t_B$ si ricava $\langle B', t_B \rangle > 0$. Allo stesso modo $C' \in P$, $C' \perp t_B$ e $\langle C', t_C \rangle > 0$.

Prendiamo coordinate in $P$ con $t_B = (1, 0)$ e $t_C = (\cos A, \sin A)$. I versori ortogonali a $t_C$ sono $\pm(\sin A, -\cos A)$, e la condizione $\langle B', t_B \rangle > 0$ dà $B' = (\sin A, -\cos A)$. Allo stesso modo $C' = (0, 1)$. Quindi $\cos a' = \langle B', C' \rangle = -\cos A$, e $a' = \pi - A$. Gli altri due lati si ottengono nello stesso modo. Per (1), il polare di $A'B'C'$ è $ABC$, quindi lo stesso ragionamento applicato a $A'B'C'$ dà $a = \pi - A'$, $b = \pi - B'$ e $c = \pi - C'$.
:::

Il triangolo polare trasforma enunciati sui lati in enunciati sugli angoli.

::: theorem thm:sph-dual-law-cosines (Teorema del coseno duale) {lean="none: the proof needs polar duality, which this library has not stated yet"}
In un triangolo sferico,
$$\cos C = -\cos A \cos B + \sin A \sin B \cos c.$$
:::

::: proof
Applichiamo il @thm:sph-law-cosines al triangolo polare: $\cos c' = \cos a' \cos b' + \sin a' \sin b' \cos C'$. Per la @prop:sph-polar-duality, $c' = \pi - C$, $a' = \pi - A$, $b' = \pi - B$ e $C' = \pi - c$. Poiché $\cos(\pi - x) = -\cos x$ e $\sin(\pi - x) = \sin x$, si ottiene $-\cos C = \cos A \cos B - \sin A \sin B \cos c$.
:::

Il teorema del coseno duale dà ciascun lato a partire dai tre angoli, quindi sulla sfera gli angoli fissano la grandezza di un triangolo (@cor:sph-no-similar).

## Teorema dei seni

::: theorem thm:sph-law-sines (Teorema dei seni) {lean="none: this library has not stated it yet"}
In un triangolo sferico,
$$\frac{\sin A}{\sin a} = \frac{\sin B}{\sin b} = \frac{\sin C}{\sin c}.$$
:::

::: proof
Per il @thm:sph-law-cosines, $\sin a \sin b \cos C = \cos c - \cos a \cos b$. Quindi
$$\sin^2 a \sin^2 b \sin^2 C = (1 - \cos^2 a)(1 - \cos^2 b) - (\cos c - \cos a \cos b)^2 = \Delta,$$
dove
$$\Delta = 1 - \cos^2 a - \cos^2 b - \cos^2 c + 2 \cos a \cos b \cos c.$$
Allora $\sin^2 C / \sin^2 c = \Delta / (\sin^2 a \sin^2 b \sin^2 c)$. Il membro di destra non cambia se si permutano $a$, $b$, $c$, quindi i tre quozienti $\sin^2 A / \sin^2 a$, $\sin^2 B / \sin^2 b$, $\sin^2 C / \sin^2 c$ sono uguali. Tutti i seni sono positivi, quindi si possono estrarre le radici quadrate.
:::

Il numero $\Delta$ è il determinante della matrice dei prodotti scalari di $A$, $B$, $C$, quindi $\Delta = \det(A, B, C)^2$ (@exr:sph-law-sines).

## Triangoli piccoli

Una piccola parte della sfera sembra piana, e la legge euclidea è il limite di quella sferica.

::: proposition prop:sph-small-triangles (Triangoli piccoli) {lean="none: this library has not stated it yet"}
Sulla sfera di raggio $R$ prendiamo un triangolo con lati $a$, $b$, $c$ e angolo $C$ opposto a $c$. Fissati $a$, $b$ e $C$,
$$c^2 = a^2 + b^2 - 2ab \cos C + O(1/R^2) \quad \text{per } R \to \infty.$$
:::

::: proof
Sulla sfera unitaria i lati sono $a/R$, $b/R$, $c/R$, quindi il @thm:sph-law-cosines dà
$$\cos \frac{c}{R} = \cos \frac{a}{R} \cos \frac{b}{R} + \sin \frac{a}{R} \sin \frac{b}{R} \cos C.$$
Per la disuguaglianza triangolare, $c \le a + b$, quindi $c$ resta limitato. Usiamo $\cos x = 1 - x^2/2 + O(x^4)$ e $\sin x = x + O(x^3)$ per $x$ piccolo. Il membro di sinistra è $1 - c^2/(2R^2) + O(R^{-4})$, e quello di destra è $1 - (a^2 + b^2)/(2R^2) + ab \cos C / R^2 + O(R^{-4})$. Sottraiamo $1$ e moltiplichiamo per $-2R^2$.
:::

::: check chk:sph-trigonometry
1. Un triangolo sferico equilatero ha lato $a = \pi/3$. Trova $\cos A$ con il teorema del coseno.
2. Il triangolo polare di un triangolo ha angoli $\pi/2$, $\pi/2$, $\pi/3$. Quali sono i lati del triangolo?
3. Un triangolo sferico ha angoli $A = B = \pi/2$. Usa il teorema del coseno duale per trovare i lati $a$ e $b$.
:::
