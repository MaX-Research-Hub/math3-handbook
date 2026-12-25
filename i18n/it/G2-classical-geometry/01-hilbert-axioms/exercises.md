---
title: Esercizi
source: content/G2-classical-geometry/01-hilbert-axioms/exercises.md
source_hash: "f1f78a3a"
translator: agent
reviewed_by: ""
---

::: exercise exr:hax-four-point {level=1}
Dimostra che il modello a quattro punti dell'@ex:hax-small-models è un piano affine. Dividi le sue sei rette in classi di rette parallele.
:::

::: exercise exr:hax-two-lines {level=1}
Dimostra dall'assioma I1 che due rette distinte di una geometria di incidenza hanno al massimo un punto comune.
:::

::: exercise exr:hax-point-two-lines {level=1}
Dimostra che in una geometria di incidenza ogni punto appartiene ad almeno due rette.
:::

::: exercise exr:hax-f3-plane {level=1}
Nel piano affine su $\mathbb{F}_3$, elenca le quattro rette per $(0, 0)$ con i loro punti. Trova la retta per $(1, 1)$ e $(2, 0)$.
:::

::: exercise exr:hax-seven-points {level=2}
Una geometria di incidenza ha queste due proprietà: ogni retta contiene esattamente tre punti, e due rette qualsiasi si incontrano. Dimostra che essa ha esattamente sette punti e sette rette.
:::

::: exercise exr:hax-isosceles-converse {level=2}
In un piano di Hilbert, sia $ABC$ un triangolo i cui angoli in $B$ e $C$ sono congruenti. Dimostra che $AB \cong AC$. Applica il criterio ALA ai triangoli $ABC$ e $ACB$.
:::

::: exercise exr:hax-summit-angles {level=2}
Dimostra che gli angoli alla sommità di un quadrilatero di Saccheri $ABCD$ sono congruenti. Applica il criterio LAL ai triangoli $DAB$ e $CBA$, e poi LLL.
:::

::: exercise exr:hax-taxicab-circle {level=2}
1. Disegna l'insieme dei punti $P$ con $d_T(O, P) = 1$, con $O = (0, 0)$. Dimostra che è un quadrato, e trova i suoi vertici.
2. Trova due di queste circonferenze del taxi di raggio $1$, con centri diversi, che hanno infiniti punti comuni.
:::

::: exercise exr:hax-n-squared {level=2}
Dimostra la parte 3 della @prop:hax-finite-affine-counts: un piano affine di ordine $n$ ha $n^2$ punti. Conta i punti sulle rette per un punto.
:::

::: exercise exr:hax-crossbar-proof {level=3}
Dimostra il @thm:hax-crossbar. Prendi un punto $E$ tale che $A$ sia fra $C$ e $E$, e applica l'assioma di Pasch al triangolo $EBC$ e alla retta $AD$.
:::

::: exercise exr:hax-summit-obtuse {level=3}
In un piano di Hilbert con una misura in gradi, dimostra che gli angoli alla sommità di un quadrilatero di Saccheri non sono ottusi. Supponiamo che la diagonale $AC$ stia nell'interno degli angoli in $A$ e $C$.
:::

::: exercise exr:hax-rectangle {level=3}
Lavora in un piano di Hilbert con una misura in gradi.

1. Supponiamo che ogni triangolo abbia somma degli angoli $180$. Dimostra che ogni quadrilatero di Saccheri è un rettangolo.
2. Supponiamo che esista un rettangolo. Dimostra che ogni triangolo ha somma degli angoli $180$. Usa il @thm:hax-saccheri-legendre e il fatto citato prima del @thm:hax-parallel-equivalents.
:::

::: exercise exr:hax-pasch-independent {level=3}
Questo esercizio mostra che l'assioma di Pasch non segue dagli assiomi da I1 a I3 e da B1 a B3. Prendi i punti e le rette di $\mathbb{R}^2$. Sulla retta $m$ dei punti $P(s) = (s, 1 - s)$, poni che $P(s)$ sia fra $P(r)$ e $P(u)$ quando $\varphi(s)$ è strettamente fra $\varphi(r)$ e $\varphi(u)$, dove $\varphi$ scambia $1$ e $3$ e fissa ogni altro numero reale. Su ogni altra retta tieni il solito «stare fra».

1. Dimostra che valgono gli assiomi da I1 a I3 e da B1 a B3.
2. Sia $A = (0, 1)$, $B = (0, -1)$, $C = (2, -1)$, e sia $\ell$ l'asse $x$. Dimostra che $\ell$ incontra il segmento $AB$ ma né $AC$ né $BC$.
:::

::: exercise exr:hax-separation-collinear {level=3}
Completa la dimostrazione del @thm:hax-plane-separation. Siano $A$, $B$, $C$ punti distinti di una retta $m$, nessuno dei quali su $\ell$, tali che $\ell$ incontri i segmenti $AB$ e $BC$. Dimostra che $\ell$ non incontra il segmento $AC$. Usa un punto $E$ fuori da $m$, come nella dimostrazione della transitività.
:::

::: exercise exr:hax-affine-search {level=3 compute=true}
Scrivi un programma che trovi tutti i piani affini di ordine $3$ sui punti $0, 1, \dots, 8$, e stabilisci quanti ce ne sono a meno di isomorfismo. Poi fai lo stesso per l'ordine $4$. Usa i conteggi della @prop:hax-finite-affine-counts per ridurre la ricerca, e fissa quante più rette puoi prima di iniziare.
:::

::: exercise exr:hax-pasch-interior {level=4 source=pasch1882}
In un piano di Hilbert, sia $D$ un punto interno a ciascun angolo del triangolo $ABC$. Dimostra che ogni retta per $D$ che non passa per alcun vertice incontra esattamente due lati del triangolo.
:::

::: exercise exr:hax-saccheri-acute {level=4 source=saccheri1733}
In un piano di Hilbert, sia $ABCD$ un quadrilatero di Saccheri con angoli alla sommità acuti. Dimostra che la sommità $CD$ è più lunga della base $AB$, cioè che $AB$ è congruente a una parte di $CD$. Usa i punti medi $M$ di $AB$ e $N$ di $CD$, e dimostra prima che la retta $MN$ è perpendicolare a entrambe.
:::

::: exercise exr:hax-non-archimedean {level=4 source=hilbert1902}
Hilbert costruì un campo ordinato $\Omega(t)$ di funzioni di $t$, in cui $t$ è maggiore di ogni numero naturale e $\sqrt{1 + \omega^2}$ esiste per ogni $\omega$. Il piano $\Omega(t)^2$, con le definizioni del @thm:hax-cartesian-model, è un piano di Hilbert [@hilbert1902, Sezione 12].

1. Dimostra che l'assioma di Archimede non vale per i segmenti da $(0, 0)$ a $(1, 0)$ e da $(0, 0)$ a $(t, 0)$.
2. Sia $\alpha$ l'angolo in $(0, 0)$ fra le semirette per $(1, 0)$ e $(t, 1)$, con tangente $u = 1/t$. Prendi come noto che un angolo con tangente $s$ e un $\alpha$ adiacente a esso danno un angolo con tangente $(s + u)/(1 - su)$. Dimostra che $k$ copie di $\alpha$ poste una accanto all'altra danno un angolo con tangente al massimo $2k/t$, per ogni $k$.
3. Deduci che questo piano non ammette una misura in gradi.
:::

## Parliamone

- Hilbert ha fatto del criterio LAL un assioma, mentre Euclide lo dimostrava sovrapponendo un triangolo. Che cosa direbbe un assioma sul movimento delle figure? Confronta la tua risposta con le isometrie del Capitolo 2.
- Nessuno mise in dubbio l'assioma di Pasch prima del 1882, eppure mancava dalla lista di Euclide. Perché un enunciato che tutti usano può mancare da una lista di assiomi?
- Progetto: elenca tutte le biiezioni dei sette punti del piano di Fano che mandano rette in rette, a mano con un ordine intelligente oppure con un programma. Quante ce ne sono, e quante fissano un dato punto?
