---
title: Esercizi
source: content/G2-classical-geometry/07-spherical-geometry/exercises.md
source_hash: "aa1b9e6d"
translator: agent
reviewed_by: ""
---

::: exercise exr:sph-new-york-madrid {level=1}
New York ha latitudine $40.7128^\circ$ N e longitudine $74.0060^\circ$ O, e Madrid ha $40.4168^\circ$ N e $3.7038^\circ$ O. Trova la loro distanza su una sfera di raggio $6371$ km.
:::

::: exercise exr:sph-three-right {level=1}
Un triangolo sferico ha tre angoli retti. Trova i suoi lati e la sua area. Quale frazione della sfera copre?
:::

::: exercise exr:sph-polar-octant {level=1}
Trova il triangolo polare dell'ottante sferico con vertici $e_1$, $e_2$, $e_3$. Verifica su di esso la @prop:sph-polar-duality.
:::

::: exercise exr:sph-cosines-dot {level=2}
Dimostra che $\langle p \times q, r \times s \rangle = \langle p, r \rangle \langle q, s \rangle - \langle p, s \rangle \langle q, r \rangle$ per vettori di $\mathbb{R}^3$. Applicalo alle normali $C \times A$ e $C \times B$, e dimostra di nuovo il @thm:sph-law-cosines.
:::

::: exercise exr:sph-law-sines {level=2}
Sia $ABC$ un triangolo sferico, e sia $\Delta$ il numero nella dimostrazione del @thm:sph-law-sines. Mostra che $\Delta$ è il determinante della matrice dei prodotti scalari di $A$, $B$, $C$. Deduci che $|\det(A, B, C)| = \sin a \sin b \sin C$.
:::

::: exercise exr:sph-small-cosines {level=2}
Un triangolo sferico equilatero ha lato $a$ e angolo $A$. Mostra che $\cos A = \cos a / (1 + \cos a)$. Trova il limite di $A$ per $a \to 0$, il lato per cui $A = \pi/2$, e il limite di $A$ per $a \to 2\pi/3$.
:::

::: exercise exr:sph-stereo-angles {level=2}
1. Sia $C$ una circonferenza massima che non passa per $N$. Mostra che l'immagine $s(C)$ incontra la circonferenza unitaria in due punti antipodali.
2. Trova l'immagine della circonferenza massima $x_1 = x_3$.
3. Mostra che le immagini di un meridiano e di un parallelo si incontrano in angolo retto, come prevede il @thm:sph-stereographic-conformal.
:::

::: exercise exr:sph-pentagon {level=2}
Un pentagono sferico regolare ha cinque lati uguali e cinque angoli uguali $\alpha$, ed è contenuto in un emisfero. Trova la sua area quando $\alpha = 2\pi/3$. Mostra che $\alpha > 3\pi/5$ per ogni pentagono sferico regolare. Confronta con il piano.
:::

::: exercise exr:sph-stereo-antipode {level=2}
Dimostra le due formule dell'ultima parte della @sec:sph-stereographic: $s(-x) = -1/\overline{s(x)}$, e la riflessione rispetto all'equatore diventa $z \mapsto 1/\bar{z}$. Mostra che l'applicazione $z \mapsto -1/\bar{z}$ non ha punti fissi, e spiega il perché con la sfera.
:::

::: exercise exr:sph-fix-three {level=3}
1. Dimostra che un'isometria della sfera che fissa tre punti non tutti su una stessa circonferenza massima è l'identità.
2. Siano $x$ e $y$ punti di $S^2$ con $y \ne \pm x$. Dimostra che un'isometria che fissa $x$ e $y$ è l'identità oppure la riflessione rispetto alla circonferenza massima per $x$ e $y$. Usa il fatto che $A(p \times q) = \det(A) \, (Ap \times Aq)$ per $A \in \mathrm{O}(3)$.
:::

::: exercise exr:sph-twelve-pentagons {level=3}
La sfera è coperta da $F$ pentagoni sferici regolari congruenti che si incontrano lungo i lati, con tre pentagoni in ogni vertice. Dimostra che $F = 12$ in due modi: con il @thm:sph-girard, e con il @thm:sph-legendre-euler. Quale poliedro dà una copertura di questo tipo?
:::

::: exercise exr:sph-angle-sum-range {level=3}
Dimostra che la somma degli angoli di ogni triangolo sferico appartiene all'intervallo aperto $(\pi, 3\pi)$. Usa i triangoli equilateri per mostrare che ogni valore di questo intervallo si ottiene.
:::

::: exercise exr:sph-two-reflections {level=3}
Due circonferenze massime si incontrano in $u$ e $-u$ con angolo $\theta$. Dimostra che il prodotto delle due riflessioni è una rotazione attorno all'asse per $u$ di angolo $2\theta$. Deduci che ogni rotazione della sfera è un prodotto di due riflessioni.
:::

::: exercise exr:sph-solve-sas {level=3 compute=true}
Scrivi un programma che risolva un triangolo sferico da due lati $b$, $c$ e l'angolo $A$ fra essi. Restituisci $a$, $B$, $C$ e l'area. Risolvi il triangolo con $b = 60^\circ$, $c = 80^\circ$ e $A = 50^\circ$. Perché il teorema dei seni è un metodo poco adatto per trovare $B$ e $C$ in questo caso?
:::

::: exercise exr:sph-girard-invention {level=4 source=girard1629}
Albert Girard enunciò il suo teorema nel 1629 come una proporzione. L'area di un triangolo sferico sta all'area dell'emisfero come l'eccesso della somma dei suoi angoli su due angoli retti sta a quattro angoli retti.

1. Mostra che questa proporzione è il @thm:sph-girard.
2. Enuncia e dimostra la stessa proporzione per un poligono sferico convesso con $n$ lati contenuto in un emisfero.
3. Usa il risultato per trovare l'area del quadrato sferico con vertici $(\pm 1, \pm 1, 1)/\sqrt{3}$.
:::

::: exercise exr:sph-legendre-euler {level=4 source=legendre1794}
La dimostrazione di Legendre del @thm:sph-legendre-euler proietta il poliedro da un punto $O$ interno.

1. Mostra che la dimostrazione funziona per ogni poliedro con un punto $O$ tale che ogni semiretta da $O$ incontri il bordo esattamente una volta, e nessuna faccia sta su un piano per $O$.
2. Una cornice è il poliedro che si ottiene dando spessore a un quadrato con un foro quadrato. Mostra che ha $V = 16$, $E = 32$ e $F = 16$ quando ogni faccia è un quadrilatero. Quale passo della dimostrazione non funziona?
:::

::: exercise exr:sph-euler-trig {level=4 source=euler1782}
Eulero dedusse le formule della trigonometria sferica da pochi primi principi nel 1782. Sia $ABC$ un triangolo sferico con $C = \pi/2$, e con lati minori di $\pi/2$. Dimostra le formule per i triangoli rettangoli:
$$\cos c = \cos a \cos b, \quad \sin a = \sin c \sin A, \quad \tan b = \tan c \cos A, \quad \tan a = \sin b \tan A.$$
Poi trova le altre formule di ciascun tipo scambiando $a$ con $b$ e $A$ con $B$.
:::

## Parliamone

- Sulla sfera la somma degli angoli di un triangolo ne misura l'area. Che cosa suggerirebbe una somma degli angoli minore di $\pi$? Confronta con il Capitolo 10.
- Quali applicazioni della Terra mostrano le circonferenze massime come linee rette? Quali mostrano le rotoidi come linee rette? Una sola applicazione può fare entrambe le cose?
