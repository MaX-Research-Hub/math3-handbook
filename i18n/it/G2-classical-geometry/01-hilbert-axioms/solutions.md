---
title: Soluzioni
source: content/G2-classical-geometry/01-hilbert-axioms/solutions.md
source_hash: "e819d174"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hax-euclid
1. No. Un punto comune ha $y = x$ e $2x^2 = 1$, quindi $x^2 = 1/2$, e nessun numero razionale ha questo quadrato.
2. Esiste una retta $\ell$ e un punto $P$ non su $\ell$ tale che almeno due rette per $P$ siano parallele a $\ell$.
3. La prima: cose uguali a una stessa che cosa sono uguali tra loro. Trasforma $AC = AB$ e $BC = AB$ in $AC = BC$.
:::

::: answer chk:hax-incidence
1. Sì. Le coppie di $\{ 1, 2, 3 \}$ stanno sulla prima retta, e le coppie con $4$ stanno sulle altre tre, ciascuna su una retta. Ogni retta ha due punti, e $1$, $2$, $4$ non sono allineati. Non ci sono parallele: la prima retta incontra ciascuna delle altre, e le altre tre si incontrano in $4$.
2. La retta $\{ B, C \}$.
3. I1. Due punti antipodali, come i poli, stanno su infiniti massimi circonferenze.
:::

::: answer chk:hax-betweenness
1. I punti $(1, 1)$ e $(3, 3)$. Il punto $(-1, -1)$ non sta sulla semiretta, poiché $(0, 0)$ è fra esso e $(2, 2)$.
2. In $\mathbb{R}^2$ prendi $A = (0, 0)$, $B = (2, 0)$, $C = (0, 2)$ e la retta $y = x$. Incontra $AB$ e $AC$ in $A$ e $BC$ in $(1, 1)$. Il lemma suppone che la retta non passi per alcun vertice.
3. Stanno dalla stessa parte, poiché una retta ha solo due lati.
:::

::: answer chk:hax-congruence
1. C1. Dà esattamente un tale punto sulla semiretta, diverso da $C$.
2. $AB \cong AC$ e $BM \cong CM$. Gli angoli in $B$ e $C$ sono congruenti per il @thm:hax-isosceles, e sono gli angoli $\angle ABM$ e $\angle ACM$. Quindi il criterio LAL dà $ABM \cong ACM$.
3. L'angolo esterno in $C$ è il supplemento di un angolo retto, quindi è un angolo retto, e per il @thm:hax-exterior-angle è maggiore dell'angolo in $A$.
:::

::: answer chk:hax-neutral
1. La sua misura è al massimo $180 - 40 - 75 = 65$. In $\mathbb{R}^2$ è esattamente $65$.
2. L'angolo in $A$ è $\angle CAM = 30$, l'angolo in $E$ è congruente a $\angle BAM = 30$, e l'angolo in $C$ è $60 + 60 = 120$.
3. Serve un numero naturale $n$ con $\alpha / 2^n < \varepsilon$. Un tale $n$ esiste per i numeri reali positivi. In un campo con elementi positivi infinitesimi potrebbe non esistere.
:::

::: answer chk:hax-cartesian
1. $d_T = 3 + 2 = 5$, e la distanza euclidea è $\sqrt{9 + 4} = \sqrt{13}$.
2. Con $f(x, y) = 2x - y - 1$, $f(0, 0) = -1$ e $f(2, 1) = 2$. I segni sono opposti, quindi sì; il punto comune è $(2/3, 1/3)$.
3. La semiretta è $(s, 2s)$ con $s \ge 0$, e $d_T = 3s = 6$ dà $(2, 4)$.
:::

::: answer chk:hax-finite-models
1. $25$ punti, $30$ rette e $6$ rette per ogni punto.
2. La parallela ha pendenza $3$, quindi è $y = 3x + b$ con $2 = 3 + b$. Quindi $b = -1 = 4$, e la retta è $y = 3x + 4$.
3. $a \cdot a = a + 1$. Poi, $(a + 1)^2 = a^2 + 2a + 1 = a^2 + 1 = a$. Infine, $a(a + 1) = 1$, quindi l'inverso di $a$ è $a + 1$.
:::

## Esercizi

::: solution exr:hax-four-point
Sia $\{ X, Y \}$ una retta e $P$ un punto fuori di essa, e sia $Q$ il quarto punto. Le rette per $P$ sono $PX$, $PY$ e $PQ$. Le prime due incontrano $\{ X, Y \}$, mentre $\{ P, Q \}$ non lo fa. Quindi esiste esattamente una parallela. Le classi di rette parallele sono $\{ AB, CD \}$, $\{ AC, BD \}$ e $\{ AD, BC \}$.
:::

::: solution exr:hax-two-lines
Se due rette distinte avessero due punti comuni $A \ne B$, allora due rette conterrebbero sia $A$ sia $B$. Ciò contraddice l'unicità in I1.
:::

::: solution exr:hax-point-two-lines
Sia $P$ un punto. Per I3 esiste un punto $Q \ne P$, e I1 dà la retta $PQ$. Per I3 non tutti i punti stanno su $PQ$, quindi esiste un punto $R$ fuori di essa. La retta $PR$ è diversa da $PQ$, ed entrambe passano per $P$.
:::

::: solution exr:hax-f3-plane
Le rette per $(0, 0)$ sono $y = 0$ con $(0, 0)$, $(1, 0)$, $(2, 0)$; $y = x$ con $(0, 0)$, $(1, 1)$, $(2, 2)$; $y = 2x$ con $(0, 0)$, $(1, 2)$, $(2, 1)$; e $x = 0$ con $(0, 0)$, $(0, 1)$, $(0, 2)$. Per la seconda parte, $m = (0 - 1)/(2 - 1) = -1 = 2$ e $b = 1 - 2 = 2$, quindi la retta è $y = 2x + 2$, con i punti $(0, 2)$, $(1, 1)$, $(2, 0)$.
:::

::: solution exr:hax-seven-points
Sia $P$ un punto. Esiste una retta $\ell$ che non contiene $P$. Infatti, prendiamo tre punti $A$, $B$, $C$ che non sono allineati. Se le rette $AB$ e $AC$ contenessero entrambe $P \ne A$, sarebbero uguali. Quindi una delle rette $AB$, $AC$, $BC$ non contiene $P$, oppure $P = A$ e $BC$ non lo contiene.

Ogni retta per $P$ incontra $\ell$ in un punto, e due rette per $P$ incontrano $\ell$ in punti diversi, altrimenti sarebbero uguali. Ogni punto $Q$ di $\ell$ dà la retta $PQ$. Quindi esattamente tre rette passano per $P$. Ogni punto diverso da $P$ sta su esattamente una di esse, e ciascuna di esse ha due punti diversi da $P$. Quindi ci sono $1 + 3 \cdot 2 = 7$ punti. Ogni punto sta su tre rette e ogni retta ha tre punti, quindi il numero $L$ di rette soddisfa $3L = 7 \cdot 3$, e $L = 7$.
:::

::: solution exr:hax-isosceles-converse
Confronta $ABC$ con lo stesso triangolo letto come $ACB$. Il lato $BC$ corrisponde a $CB$, l'angolo in $B$ all'angolo in $C$, e l'angolo in $C$ all'angolo in $B$. Queste coppie sono congruenti, quindi il criterio ALA dà $ABC \cong ACB$. In particolare $AB \cong AC$.
:::

::: solution exr:hax-summit-angles
I triangoli $DAB$ e $CBA$ hanno $AD \cong BC$, il lato comune $AB$, e angoli retti in $A$ e $B$. Per il criterio LAL, $BD \cong AC$. I triangoli $ADC$ e $BCD$ hanno allora $AD \cong BC$, il lato comune $CD$, e $AC \cong BD$. Per il criterio LLL sono congruenti, quindi $\angle ADC \cong \angle BCD$.
:::

::: solution exr:hax-taxicab-circle
1. L'insieme è $\lvert x \rvert + \lvert y \rvert = 1$. Nel primo quadrante è il segmento $x + y = 1$ da $(1, 0)$ a $(0, 1)$, e gli altri quadranti danno gli altri tre lati. È un quadrato con vertici $(1, 0)$, $(0, 1)$, $(-1, 0)$, $(0, -1)$.
2. Prendi i centri $(0, 0)$ e $(1, 1)$. Entrambe le circonferenze contengono il segmento $x + y = 1$ con $0 \le x \le 1$: il primo per la parte 1, e il secondo perché lì $\lvert x - 1 \rvert + \lvert y - 1 \rvert = 2 - x - y = 1$.
:::

::: solution exr:hax-n-squared
Sia $P$ un punto. Per la parte 2, $n + 1$ rette passano per $P$, e per la parte 1 ciascuna ha $n - 1$ punti diversi da $P$. Due di queste rette condividono solo $P$, e ogni punto $Q \ne P$ sta sulla retta $PQ$. Quindi ci sono $1 + (n + 1)(n - 1) = n^2$ punti.
:::

::: solution exr:hax-crossbar-proof
Per B2 esiste un punto $E$ con $A$ fra $C$ ed $E$. La retta $AD$ non passa per nessuno di $E$, $B$, $C$, poiché essa incontra le rette $AC$ e $AB$ solo in $A$. Incontra il segmento $EC$ in $A$. Per l'assioma di Pasch essa incontra il segmento $EB$ o il segmento $BC$. Sia $r$ la semiretta da $A$ per $D$, e $r'$ la semiretta opposta.

I punti di $r$ diversi da $A$ stanno dal lato della retta $AB$ che contiene $D$, quindi $C$. I punti del segmento $EB$ diversi da $B$ stanno dalla parte di $AB$ che contiene $E$, che è l'altro lato. Quindi $r$ non incontra $EB$. I punti di $r'$ diversi da $A$ stanno dall'altro lato di $AB$ rispetto a $C$, e i punti di $BC$ diversi da $B$ stanno dalla parte di $C$; quindi $r'$ non incontra $BC$. Allo stesso modo, con la retta $AC$, $r'$ sta dall'altro lato rispetto a $B$, mentre $EB$ privato di $E$ sta dalla parte di $B$; quindi $r'$ non incontra $EB$.

Quindi la retta $AD$ incontra $BC$, in un punto di $r$. Questo punto non è $B$ né $C$, poiché nessuno dei due sta sulla retta $AD$, quindi è fra $B$ e $C$.
:::

::: solution exr:hax-summit-obtuse
La diagonale $AC$ taglia $ABCD$ nei triangoli $ABC$ e $ACD$. Poiché essa sta nell'interno degli angoli in $A$ e $C$, i quattro angoli di $ABCD$ hanno la stessa somma dei sei angoli dei due triangoli. Per il @thm:hax-saccheri-legendre questa somma è al massimo $360$. Gli angoli in $A$ e $B$ sono $90$, e gli angoli alla sommità sono congruenti per l'@exr:hax-summit-angles, con misura $\gamma$. Quindi $180 + 2\gamma \le 360$, e $\gamma \le 90$.
:::

::: solution exr:hax-rectangle
1. Come nell'@exr:hax-summit-obtuse, la somma degli angoli del quadrilatero è la somma per due triangoli, ora $360$. Quindi $180 + 2\gamma = 360$, e gli angoli alla sommità sono retti.
2. Una diagonale taglia il rettangolo in due triangoli. Le loro somme degli angoli sono al massimo $180$ ciascuna e danno in totale $360$, quindi entrambe valgono $180$. Per il fatto citato, ogni triangolo ha somma degli angoli $180$.
:::

::: solution exr:hax-pasch-independent
1. I punti e le rette sono quelli di $\mathbb{R}^2$, quindi valgono gli assiomi da I1 a I3. Su ogni retta, la relazione «stare fra» deriva dall'ordine di $\mathbb{R}$ attraverso una biiezione: il parametro sulle rette usuali, e $s \mapsto \varphi(s)$ su $m$. B1 e B3 sono fatti su tre numeri reali distinti. Per B2 su $m$, dati $P(r) \ne P(s)$, prendi $u$ con $\varphi(u) = 2\varphi(s) - \varphi(r)$, che esiste perché $\varphi$ è una biiezione.
2. La retta $\ell$ non passa per nessuno di $A$, $B$, $C$, ed essa incontra $AB$ in $(0, 0)$. La retta $BC$ è $y = -1$, che non incontra $\ell$. La retta $AC$ è $m$, con $A = P(0)$ e $C = P(2)$, ed essa incontra $\ell$ in $P(1)$. Ora $\varphi(1) = 3$ non è fra $\varphi(0) = 0$ e $\varphi(2) = 2$, quindi $P(1)$ non sta nel segmento $AC$.
:::

::: solution exr:hax-separation-collinear
Scrivi $\sim$ come nella dimostrazione del @thm:hax-plane-separation. Come là, scegli un punto $D$ di $\ell$ fuori da $m$ e un punto $E$ con $A$ fra $D$ ed $E$. Allora $A \sim E$ e $E$ è fuori da $m$. Poiché $A \not\sim B$ e $A \sim E$, la transitività dà $E \not\sim B$. I punti $E$, $B$, $C$ non sono allineati, e $\ell$ incontra $EB$ e $BC$, quindi per il @lem:hax-pasch-two-sides non incontra $EC$, e $E \sim C$. Allora $A \sim E \sim C$ dà $A \sim C$.
:::

::: hint exr:hax-affine-search
Un piano affine di ordine $3$ ha $12$ rette di $3$ punti. Aggiungi le rette una alla volta: la retta successiva contiene la prima coppia di punti che nessuna retta contiene ancora, e una retta viene rifiutata quando conterrebbe una coppia due volte. La ricerca trova $840$ piani sui punti da $0$ a $8$, e tutti sono isomorfi al piano su $\mathbb{F}_3$. Per l'ordine $4$, fissa prima le cinque rette per $0$ e una classe di parallele. La ricerca mostra allora che ogni piano di ordine $4$ è isomorfo al piano sul campo con quattro elementi.
:::

::: hint exr:hax-pasch-interior
Per il @thm:hax-crossbar, la semiretta da $A$ per $D$ incontra $BC$ in un punto $F$, e $D$ è fra $A$ e $F$. Se $F$ sta sulla retta, essa incontra $BC$. Altrimenti applica l'assioma di Pasch al triangolo $ABF$. Poi usa il @lem:hax-pasch-two-sides.
:::

::: hint exr:hax-saccheri-acute
Il criterio LAL per $DAM$ e $CBM$, e poi il criterio LLL per $DNM$ e $CNM$, mostrano che $MN$ è perpendicolare a $CD$, e anche ad $AB$. Quindi $AMND$ ha angoli retti in $A$, $M$, $N$ e un angolo acuto in $D$. Se $ND \cong MA$, allora $AMND$ è un quadrilatero di Saccheri con base $MN$, quindi i suoi angoli in $A$ e $D$ sono congruenti, il che è falso. Se $ND$ è più corto, prendi $A'$ fra $M$ e $A$ con $MA' \cong ND$. Nel quadrilatero di Saccheri $MNDA'$, l'angolo in $A'$ è un angolo esterno del triangolo $AA'D$, quindi è maggiore di un angolo retto. Ma esso è congruente a $\angle NDA'$, che è minore dell'angolo acuto in $D$.
:::

::: hint exr:hax-non-archimedean
1. Gli $n$ segmenti finiscono in $(n, 0)$, e $n < t$ per ogni $n$.
2. Usa l'induzione con $s_1 = 1/t$. Il passo da $s_k \le 2k/t$ a $s_{k+1} \le 2(k + 1)/t$ si riduce a $4k(k + 1) \le t^2$.
3. Una misura in gradi darebbe a $\alpha$ una misura $x > 0$. Gli angoli della parte 2 hanno tangente minore di $1$, quindi sono minori di $45$, e $kx < 45$ per ogni $k$. Nessun numero reale positivo ha questa proprietà.
:::
