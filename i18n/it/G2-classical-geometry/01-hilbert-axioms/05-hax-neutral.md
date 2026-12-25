---
title: Geometria neutra
source: content/G2-classical-geometry/01-hilbert-axioms/05-hax-neutral.md
source_hash: "3be26b26"
translator: agent
reviewed_by: ""
---

La **geometria neutra** è lo studio dei teoremi che valgono in ogni piano di Hilbert. Non usa alcun assioma sulle parallele, quindi i suoi teoremi valgono sia nel piano di Euclide sia nel piano iperbolico dei Capitoli 10 e 11. Tutto ciò che va dalla @sec:hax-incidence alla @sec:hax-congruence è geometria neutra. In questa sezione ci chiediamo fino a che punto la geometria neutra porta alla somma degli angoli $180^\circ$ di Euclide.

## Misure

Per sommare gli angoli di un triangolo servono dei numeri. Ecco la proprietà di un piano di Hilbert che ci permette di misurare i segmenti con dei numeri.

::: definition def:hax-archimedes (Assioma di Archimede)
L'**assioma di Archimede** afferma: per due segmenti qualsiasi $AB$ e $CD$ esiste un numero naturale $n$ con questa proprietà. Se sulla semiretta da $A$ per $B$ si riporta $n$ volte, uno dopo l'altro, un segmento congruente a $CD$, l'ultimo estremo sta oltre $B$.
:::

::: lean def:hax-archimedes
:::

Per gli angoli fissiamo una misura in gradi. Una misura in gradi su un piano di Hilbert assegna a ogni angolo un numero reale in $(0, 180)$ in modo che:

- gli angoli congruenti abbiano la stessa misura;
- se $D$ è interno a $\angle BAC$, la misura di $\angle BAC$ è la somma delle misure di $\angle BAD$ e $\angle DAC$;
- due angoli supplementari hanno misure la cui somma è $180$, quindi un angolo retto ha misura $90$;
- per ogni numero $x$ in $(0, 180)$, per ogni semiretta e per ogni lato della sua retta, da quel lato esiste un angolo di misura $x$ con quella semiretta.

Indichiamo la misura di un angolo con lo stesso nome dell'angolo. Il piano $\mathbb{R}^2$ ha una misura in gradi (@sec:hax-cartesian). L'@exr:hax-non-archimedean mostra un piano di Hilbert in cui l'assioma di Archimede non vale e che non ha una misura in gradi. Nel resto di questa sezione lavoriamo in un piano di Hilbert con una misura in gradi. La somma degli angoli di un triangolo è la somma delle misure dei suoi tre angoli. Per la @prop:hax-two-angles, due angoli qualsiasi di un triangolo hanno somma minore di $180$.

## Teorema di Saccheri-Legendre

::: lemma lem:hax-legendre-halving (Dimezzare un angolo di un triangolo) {lean="none: the proof is long and is left to a later pass"}
Per ogni triangolo $ABC$ esiste un triangolo con la stessa somma degli angoli e con un angolo al massimo metà dell'angolo in $A$.
:::

::: proof
Sia $M$ il punto medio di $BC$ e sia $E$ il punto tale che $M$ sta tra $A$ ed $E$ e $ME \cong AM$. Gli angoli $\angle AMB$ e $\angle EMC$ sono opposti al vertice, quindi il criterio LAL dà $AMB \cong EMC$. Quindi $\angle BAM \cong \angle CEM$ e $\angle ABM \cong \angle ECM$.

Ora confrontiamo gli angoli del triangolo $AEC$ con quelli di $ABC$. Il suo angolo in $A$ è $\angle CAM$ e il suo angolo in $E$ è congruente a $\angle BAM$: questi due sommano all'angolo $A$ di $ABC$. Il suo angolo in $C$ è $\angle ACM + \angle MCE$, poiché $M$ è interno a $\angle ACE$, e questo vale $C + B$. Quindi $AEC$ ha la stessa somma degli angoli di $ABC$. Una delle due parti $\angle CAM$ e $\angle BAM$ dell'angolo $A$ è al massimo la sua metà.
:::

::: theorem thm:hax-saccheri-legendre (Teorema di Saccheri-Legendre) {lean="none: the statement uses a degree measure, which this library has not defined yet"}
In un piano di Hilbert con una misura in gradi, la somma degli angoli di ogni triangolo è al massimo $180$.
:::

::: proof
Supponiamo che un triangolo abbia somma degli angoli $180 + \varepsilon$ con $\varepsilon > 0$, e un angolo $\alpha$ in $A$. Applichiamo il @lem:hax-legendre-halving $n$ volte. Il risultato è un triangolo con somma degli angoli $180 + \varepsilon$ e con un angolo al massimo $\alpha / 2^n$. Scegliamo $n$ abbastanza grande che $\alpha / 2^n < \varepsilon$. Allora gli altri due angoli di questo triangolo hanno somma maggiore di $180$, il che contraddice la @prop:hax-two-angles.
:::

Il teorema non dice nulla sui triangoli con somma degli angoli minore di $180$. Nel disco del Capitolo 11 ogni triangolo ha una somma di questo tipo, e sulla sfera del Capitolo 7, che non è un piano di Hilbert, ogni triangolo ha somma degli angoli maggiore di $180$.

## Quadrilateri di Saccheri

::: definition def:hax-saccheri (Quadrilatero di Saccheri)
Un **quadrilatero di Saccheri** $ABCD$ è formato da quattro punti tali che $\angle DAB$ e $\angle ABC$ sono angoli retti, $AD \cong BC$, e $C$ e $D$ stanno dalla stessa parte della retta $AB$. Il segmento $AB$ è la base, $CD$ è la sommità, e gli angoli in $C$ e $D$ sono gli angoli alla sommità.
:::

::: lean def:hax-saccheri
:::

Girolamo Saccheri studiò queste figure nel 1733 [@saccheri1733]. Gli angoli alla sommità sono congruenti (@exr:hax-summit-angles). Saccheri indicò tre ipotesi: gli angoli alla sommità sono retti, ottusi o acuti. La @fig:hax-saccheri mostra i tre casi. In geometria neutra il caso ottuso è impossibile (@exr:hax-summit-obtuse), e gli altri due portano al piano di Euclide e al piano iperbolico.

::: figure fig:hax-saccheri {fig=g2-hax-saccheri width=1}
Quadrilateri di Saccheri. (a) Nel piano, un rettangolo: gli angoli alla sommità sono retti. (b) Nel disco del Capitolo 11, i lati sono archi di circonferenza e gli angoli alla sommità sono acuti. (c) Su una sfera, con la base sull'equatore e i lati sui meridiani, gli angoli alla sommità sono ottusi.
:::

## Equivalenti dell'assioma delle parallele

Due triangoli sono simili quando le loro tre coppie di angoli sono congruenti. Un rettangolo è un quadrilatero con quattro angoli retti. Il teorema seguente usa un fatto di geometria neutra che non dimostriamo: se un triangolo ha somma degli angoli $180$, allora ogni triangolo ha somma degli angoli $180$ [@hartshorne2000, Capitolo 7].

::: theorem thm:hax-parallel-equivalents (Equivalenti dell'assioma di Playfair) {lean="none: the statement uses a degree measure, which this library has not defined yet"}
In un piano di Hilbert con una misura in gradi, questi enunciati sono equivalenti.

1. Vale l'assioma di Playfair.
2. Ogni triangolo ha somma degli angoli $180$.
3. Esiste un rettangolo.
4. Esistono due triangoli simili e non congruenti.
:::

::: proof
(1) implica (2). Sia $ABC$ un triangolo. Per la @prop:hax-alternate-angles, la retta $m$ per $C$ che forma con $AC$ un angolo congruente a $\angle CAB$, dalla parte di $AC$ opposta a $B$, è parallela alla retta $AB$. Lo è anche la retta per $C$ che forma con $BC$ un angolo congruente a $\angle CBA$, dalla parte di $BC$ opposta ad $A$. Per l'assioma di Playfair queste rette coincidono nella retta $m$. I tre angoli in $C$ tra $m$, il segmento $CA$, il segmento $CB$ e di nuovo $m$ riempiono un angolo piatto. Sono congruenti agli angoli $A$, $C$ e $B$ del triangolo, quindi la somma è $180$.

(2) implica (1). Sia $\ell$ una retta, $P$ un punto non su di essa e $Q$ il piede della perpendicolare da $P$ a $\ell$. La retta $m$ per $P$ perpendicolare a $PQ$ è parallela a $\ell$, per la @prop:hax-alternate-angles. Sia $n$ un'altra retta per $P$. Se $n$ è la retta $PQ$, essa incontra $\ell$. Altrimenti $n$ forma un angolo $\theta < 90$ con la semiretta da $P$ per $Q$, su un lato della retta $PQ$. Sia $R_1$ il punto di $\ell$ da quel lato tale che $Q R_1 \cong Q P$. Per $k \ge 1$, sia $R_{k+1}$ il punto di $\ell$ tale che $R_k$ sta tra $Q$ e $R_{k+1}$ e $R_k R_{k+1} \cong R_k P$. Mostriamo che $\angle Q P R_k = 90 - 90/2^k$. Per $k = 1$, il triangolo $P Q R_1$ è isoscele con un angolo retto in $Q$, quindi per (2) i suoi altri angoli valgono $45$. Se l'affermazione vale per $k$, il triangolo $P Q R_k$ ha l'angolo $90/2^k$ in $R_k$, per (2). Quindi il triangolo isoscele $P R_k R_{k+1}$ ha l'angolo $180 - 90/2^k$ in $R_k$, e i suoi altri due angoli valgono ciascuno $90/2^{k+1}$, per (2) e il @thm:hax-isosceles. Quindi $\angle Q P R_{k+1} = 90 - 90/2^k + 90/2^{k+1} = 90 - 90/2^{k+1}$. Scegliamo $k$ tale che $90 - 90/2^k > \theta$. Allora la semiretta di $n$ è interna a $\angle Q P R_k$ e, per il @thm:hax-crossbar, incontra il segmento $Q R_k$. Quindi ogni retta per $P$ diversa da $m$ incontra $\ell$.

(2) e (3) sono equivalenti per l'@exr:hax-rectangle.

(1) implica (4). Sia $ABC$ un triangolo e sia $M$ il punto medio di $AB$. Sia $k$ la retta per $M$ parallela a $BC$. Per l'assioma di Pasch applicato al triangolo $ABC$, $k$ incontra $AC$ in un punto $N$. Come nel primo passo, l'assioma di Playfair fa sì che gli angoli in $M$ e $N$ del triangolo $AMN$ siano congruenti agli angoli in $B$ e $C$ di $ABC$. Quindi i due triangoli sono simili. Non sono congruenti, poiché $AM$ è parte di $AB$ e C1 vieta $AM \cong AB$.

(4) implica (2). Siano $ABC$ e $DEF$ simili e non congruenti. Se $AB \cong DE$, il criterio LAL li renderebbe congruenti: quindi nessuna coppia di lati corrispondenti è congruente. Prendiamo $B'$ sulla semiretta da $A$ per $B$ con $AB' \cong DE$, e $C'$ sulla semiretta da $A$ per $C$ con $AC' \cong DF$. Per il criterio LAL, $AB'C' \cong DEF$, quindi il triangolo $AB'C'$ ha gli angoli di $ABC$. Supponiamo che $B'$ stia tra $A$ e $B$: l'altro caso è identico con i triangoli scambiati. Se $C$ stesse tra $A$ e $C'$, i segmenti $B'C'$ e $BC$ si incontrerebbero in un punto $X$, e il triangolo $B B' X$ avrebbe l'angolo $180 - B$ in $B'$ e l'angolo $B$ in $B$, contro la @prop:hax-two-angles. Quindi $C'$ sta tra $A$ e $C$. Il quadrilatero $B'BCC'$ ha angoli $180 - B$, $B$, $C$ e $180 - C$, con somma $360$. Una diagonale lo taglia in due triangoli, ciascuno con somma degli angoli al massimo $180$ per il @thm:hax-saccheri-legendre. Quindi entrambi hanno somma degli angoli $180$, e lo ha ogni triangolo.
:::

Quindi, in geometria neutra con una misura in gradi, l'assioma delle parallele è un enunciato su un singolo triangolo. Saccheri e Legendre [@legendre1794] sperarono entrambi di dimostrarlo a partire dagli altri assiomi e, lungo la strada, dimostrarono entrambi teoremi veri di geometria neutra.

::: check chk:hax-neutral
1. Un triangolo ha angoli $40$ e $75$ in $A$ e $B$. In un piano di Hilbert con una misura in gradi, che cosa puoi dire dell'angolo in $C$?
2. Nel @lem:hax-legendre-halving, parti da un triangolo con angoli $60$, $60$, $60$. Quali sono gli angoli del triangolo $AEC$ in $\mathbb{R}^2$?
3. Perché la dimostrazione del @thm:hax-saccheri-legendre ha bisogno che la misura degli angoli assuma valori reali?
:::
