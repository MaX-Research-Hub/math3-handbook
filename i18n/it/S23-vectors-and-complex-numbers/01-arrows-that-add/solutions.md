---
title: Soluzioni
source: content/S23-vectors-and-complex-numbers/01-arrows-that-add/solutions.md
source_hash: "5db87b9b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:moves-and-arrows
1. Sì. Entrambi vanno 3 passi a sinistra e 2 in basso.
2. $\overrightarrow{AB} = \overrightarrow{DC}$ e $\overrightarrow{AD} = \overrightarrow{BC}$ sono veri. $\overrightarrow{AB} = \overrightarrow{CD}$ è falso: $\overrightarrow{CD}$ punta nel verso opposto.
3. $\overrightarrow{PQ} = \overrightarrow{RS}$, per la @prop:equal-arrows-midpoint con i punti $P$, $Q$, $R$, $S$ nei ruoli di $A$, $B$, $C$, $D$.
:::

::: answer chk:adding-arrows
1. $\overrightarrow{PP} = \mathbf{0}$.
2. $\overrightarrow{AB}$, per l'@eq:difference.
3. 10 N, poiché $\sqrt{6^2 + 8^2} = 10$.
4. No. Siano $\lVert \mathbf{u} \rVert = 2$ e $\lVert \mathbf{v} \rVert = 5$. Le frecce di $\mathbf{u}$, $\mathbf{v}$ e $\mathbf{u} + \mathbf{v}$, disegnate una in coda all'altra, formano un triangolo (possibilmente degenere), quindi $5 \le 2 + \lVert \mathbf{u} + \mathbf{v} \rVert$, e la somma ha modulo almeno 3.
:::

::: answer chk:stretching-arrows
1. $\lVert -3\mathbf{v} \rVert = 6$ e $\lVert \tfrac{1}{4}\mathbf{v} \rVert = \tfrac{1}{2}$.
2. Sì: $2\mathbf{u} - 6\mathbf{v} = -2(-\mathbf{u} + 3\mathbf{v})$.
3. $-\mathbf{u} + 9\mathbf{v}$.
4. Sulla retta $AB$, dalla parte di $A$ opposta a $B$, a una distanza da $A$ doppia di quella di $B$.
:::

::: answer chk:combinations
1. $\mathbf{u} + 1.5\,\mathbf{v}$.
2. $a - 1 = 3$ e $2 = b$, quindi $a = 4$ e $b = 2$, per l'unicità del @thm:two-directions.
3. $\tfrac{1}{2}(\mathbf{b} + \mathbf{c})$.
4. $\sqrt{5^2 - 3^2} = 4$ km/h.
:::

## Esercizi

::: solution exr:read-arrows-grid
(a) $\overrightarrow{GH} = -\overrightarrow{AB}$: va 3 a sinistra e 2 in basso, lo spostamento opposto.

(b) No. Per la @prop:collinear-points, le frecce che partono da $A$ e sono multipli di $\overrightarrow{AB}$ terminano sulla retta $AB$, i cui punti della griglia si trovano 3 a destra e 2 in alto, 6 a destra e 4 in alto, e così via. La freccia $\overrightarrow{EF}$ che parte da $A$ termina 2 a destra e 3 in alto, e questo punto non è sulla retta.

(c) $X$ si trova 2 passi a destra e 3 in alto rispetto ad $A$.
:::

::: solution exr:vector-or-point
(a) Un punto. (b) Un vettore: il percorso ha un modulo e una direzione, e può iniziare ovunque. (c) Un numero. (d) Un vettore. (e) Un punto. (f) Un vettore. (g) Un punto. (h) Un vettore.

Chi corregge cerca il motivo in (b) e (h): uno spostamento non dice da dove inizia.
:::

::: solution exr:simplify-sums
(a) $\overrightarrow{AD}$, applicando due volte la regola del triangolo.

(b) $\overrightarrow{CB}$, per l'@eq:difference con $A$ nel ruolo di $O$.

(c) Riordina: $\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CA} = \overrightarrow{AA} = \mathbf{0}$.

(d) $\overrightarrow{OA} - \overrightarrow{OB} = \overrightarrow{BA}$, e $\overrightarrow{BA} + \overrightarrow{AC} = \overrightarrow{BC}$.
:::

::: solution exr:solve-for-x
Sottrai $\mathbf{u}$ da entrambi i membri: $2\mathbf{x} = 4\mathbf{u} - 3\mathbf{v}$. Moltiplica per $\tfrac{1}{2}$: $\mathbf{x} = 2\mathbf{u} - \tfrac{3}{2}\mathbf{v}$. Verifica: $2(2\mathbf{u} - \tfrac{3}{2}\mathbf{v}) + \mathbf{u} = 4\mathbf{u} - 3\mathbf{v} + \mathbf{u} = 5\mathbf{u} - 3\mathbf{v}$.
:::

::: solution exr:hexagon-vectors
I sei triangoli $OAB$, $OBC$, ... sono equilateri, quindi $OABC$ è un rombo, e perciò un parallelogramma. Per la regola del parallelogramma, $\overrightarrow{OA} + \overrightarrow{OC} = \overrightarrow{OB}$, quindi $\overrightarrow{OC} = \mathbf{v} - \mathbf{u}$. Per l'@eq:difference, $\overrightarrow{AB} = \overrightarrow{OB} - \overrightarrow{OA} = \mathbf{v} - \mathbf{u}$. Il vertice $D$ è opposto ad $A$, quindi $\overrightarrow{OD} = -\mathbf{u}$ e $\overrightarrow{AD} = -\mathbf{u} - \mathbf{u} = -2\mathbf{u}$. Il vertice $E$ è opposto a $B$, quindi $\overrightarrow{OE} = -\mathbf{v}$ e $\overrightarrow{EC} = \overrightarrow{OC} - \overrightarrow{OE} = 2\mathbf{v} - \mathbf{u}$.
:::

::: solution exr:quadrilateral-midpoints
Fissa un punto $O$ e indica con $\mathbf{a}$, $\mathbf{b}$, $\mathbf{c}$, $\mathbf{d}$ le frecce da $O$ ad $A$, $B$, $C$, $D$. Per l'@eq:midpoint e l'@eq:difference,
$$ \overrightarrow{PQ} = \tfrac{1}{2}(\mathbf{b} + \mathbf{c}) - \tfrac{1}{2}(\mathbf{a} + \mathbf{b}) = \tfrac{1}{2}(\mathbf{c} - \mathbf{a}), \qquad \overrightarrow{SR} = \tfrac{1}{2}(\mathbf{c} + \mathbf{d}) - \tfrac{1}{2}(\mathbf{d} + \mathbf{a}) = \tfrac{1}{2}(\mathbf{c} - \mathbf{a}). $$
Quindi $\overrightarrow{PQ} = \overrightarrow{SR}$. Entrambi valgono anche $\tfrac{1}{2}\overrightarrow{AC}$, quindi i due lati $PQ$ e $SR$ sono paralleli alla diagonale $AC$.
:::

::: solution exr:collinear-check
$\overrightarrow{AC} = \overrightarrow{OC} - \overrightarrow{OA} = 2\mathbf{a} - 2\mathbf{b} = -2(\mathbf{b} - \mathbf{a}) = -2\overrightarrow{AB}$. Per la @prop:collinear-points, $C$ appartiene alla retta $AB$. Poiché $t = -2 < 0$, il punto $C$ sta dalla parte di $A$ opposta a $B$, e $AC = 2AB$.
:::

::: solution exr:ratio-point
Poiché $AP : PB = 1 : 2$, il punto $P$ si trova a un terzo del percorso da $A$ a $B$, quindi $\overrightarrow{AP} = \tfrac{1}{3}\overrightarrow{AB}$. Allora
$$ \overrightarrow{OP} = \overrightarrow{OA} + \tfrac{1}{3}\left(\overrightarrow{OB} - \overrightarrow{OA}\right) = \tfrac{2}{3}\overrightarrow{OA} + \tfrac{1}{3}\overrightarrow{OB}. $$
Per $AP : PB = m : n$, gli stessi passi con $\overrightarrow{AP} = \tfrac{m}{m + n}\overrightarrow{AB}$ danno $\overrightarrow{OP} = \tfrac{n}{m + n}\overrightarrow{OA} + \tfrac{m}{m + n}\overrightarrow{OB}$. Nota che il coefficiente davanti a $\overrightarrow{OA}$ è il numero $n$, relativo alla parte lontana.
:::

::: solution exr:four-points-identity
Porta il secondo membro al primo: $\overrightarrow{AB} + \overrightarrow{CD} - \overrightarrow{AD} - \overrightarrow{CB} = \overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} + \overrightarrow{DA}$, che è un percorso chiuso e vale $\mathbf{0}$ per l'@ex:closed-path.
:::

::: solution exr:river-time
(a) La barca attraversa a 5 km/h, quindi l'attraversamento richiede $0.6 / 5 = 0.12$ h, cioè 7.2 minuti. In questo tempo la corrente la sposta di $3 \times 0.12 = 0.36$ km, quindi approda 360 m a valle.

(b) Come nell'@ex:river-heading, la rotta forma un angolo $\theta$ con la sponda, verso monte, con $\cos\theta = \tfrac{3}{5}$, quindi $\theta \approx 53.1^\circ$. La barca attraversa a $\sqrt{5^2 - 3^2} = 4$ km/h, e l'attraversamento richiede $0.6 / 4 = 0.15$ h, cioè 9 minuti.
:::

::: solution exr:zero-multiple
Per l'@eq:length-of-multiple, $\lVert t\mathbf{v} \rVert = |t| \, \lVert \mathbf{v} \rVert$. L'unico vettore di modulo $0$ è $\mathbf{0}$. Quindi $t\mathbf{v} = \mathbf{0}$ esattamente quando $|t| \, \lVert \mathbf{v} \rVert = 0$, cioè quando $t = 0$ oppure $\lVert \mathbf{v} \rVert = 0$, e il secondo caso significa $\mathbf{v} = \mathbf{0}$.
:::

::: solution exr:centroid-sum
Nel @thm:medians-meet il punto $O$ può essere qualsiasi punto. Prendi $O = G$: allora $\overrightarrow{GG} = \tfrac{1}{3}(\overrightarrow{GA} + \overrightarrow{GB} + \overrightarrow{GC})$, e $\overrightarrow{GG} = \mathbf{0}$. Moltiplica per 3.
:::

::: hint exr:cevians-meet
Sia $\mathbf{a} = \overrightarrow{OA}$ e $\mathbf{b} = \overrightarrow{OB}$. Scrivi $\overrightarrow{OP}$ in due modi: una volta con $\overrightarrow{BP} = s\overrightarrow{BM}$, una volta con $\overrightarrow{AP} = r\overrightarrow{AN}$. Poi confronta i coefficienti di $\mathbf{a}$ e di $\mathbf{b}$.
:::

::: solution exr:cevians-meet
Con il suggerimento, $\overrightarrow{OP} = \mathbf{b} + s(\tfrac{1}{2}\mathbf{a} - \mathbf{b}) = \tfrac{s}{2}\mathbf{a} + (1 - s)\mathbf{b}$ e $\overrightarrow{OP} = \mathbf{a} + r(\tfrac{2}{3}\mathbf{b} - \mathbf{a}) = (1 - r)\mathbf{a} + \tfrac{2r}{3}\mathbf{b}$. I vettori $\mathbf{a}$ e $\mathbf{b}$ non sono paralleli, poiché $OAB$ è un triangolo, quindi per il @thm:two-directions si ha $\tfrac{s}{2} = 1 - r$ e $1 - s = \tfrac{2r}{3}$. Allora $r = 1 - \tfrac{s}{2}$ e $1 - s = \tfrac{2}{3} - \tfrac{s}{3}$, da cui $s = \tfrac{1}{2}$ e $r = \tfrac{3}{4}$. Quindi $P$ è il punto medio di $BM$, con $BP : PM = 1 : 1$, e $AP : PN = 3 : 1$.
:::

::: hint exr:trapezium-midline
Scrivi $\overrightarrow{MN}$ due volte: una lungo $M$, $A$, $B$, $N$ e una lungo $M$, $D$, $C$, $N$, e somma.
:::

::: solution exr:trapezium-midline
Per la regola del triangolo, $\overrightarrow{MN} = \overrightarrow{MA} + \overrightarrow{AB} + \overrightarrow{BN}$ e $\overrightarrow{MN} = \overrightarrow{MD} + \overrightarrow{DC} + \overrightarrow{CN}$. Poiché $M$ e $N$ sono punti medi, $\overrightarrow{MA} + \overrightarrow{MD} = \mathbf{0}$ e $\overrightarrow{BN} + \overrightarrow{CN} = \mathbf{0}$. Sommando si ottiene $2\overrightarrow{MN} = \overrightarrow{AB} + \overrightarrow{DC}$. Nel trapezio, $AB$ e $DC$ sono paralleli e puntano nello stesso verso, quindi $\overrightarrow{DC} = k\overrightarrow{AB}$ con $k > 0$. Allora $\overrightarrow{MN} = \tfrac{1 + k}{2}\overrightarrow{AB}$, che è parallelo ad $AB$, con modulo $\tfrac{1}{2}(AB + k \, AB) = \tfrac{1}{2}(AB + DC)$.
:::

::: hint exr:three-forces
Disegna le tre forze una in coda all'altra.
:::

::: solution exr:three-forces
Chiama le forze $\mathbf{f}_1$, $\mathbf{f}_2$, $\mathbf{f}_3$, di modulo 3 N, 4 N e 5 N. Disegnale una in coda all'altra a partire da un punto $A$: $\mathbf{f}_1 = \overrightarrow{AB}$, $\mathbf{f}_2 = \overrightarrow{BC}$, $\mathbf{f}_3 = \overrightarrow{CD}$. La somma è $\overrightarrow{AD} = \mathbf{0}$, quindi $D = A$ e $ABC$ è un triangolo di lati 3, 4 e 5. Poiché $3^2 + 4^2 = 5^2$, il viceversa del teorema di Pitagora dà un angolo retto in $B$. L'angolo tra $\mathbf{f}_1$ e $\mathbf{f}_2$, disegnate da uno stesso punto, è $180^\circ$ meno l'angolo $ABC$ del triangolo, quindi anche questo è di $90^\circ$. Chi corregge cerca proprio quest'ultimo passo: l'angolo del triangolo in $B$ è compreso tra $\overrightarrow{BA} = -\mathbf{f}_1$ e $\overrightarrow{BC} = \mathbf{f}_2$.
:::

::: hint exr:polygon-sum
Ruota l'intera figura attorno a $O$ di $360^\circ / n$. Che che cosa succede a ciascuna freccia $\overrightarrow{OA_k}$, e quindi alla somma?
:::

::: solution exr:polygon-sum
Sia $\mathbf{s}$ la somma, disegnata da $O$. Una rotazione attorno a $O$ di $360^\circ / n$ porta $A_k$ in $A_{k + 1}$ (e $A_n$ in $A_1$). Una rotazione attorno a $O$ trasforma i parallelogrammi in parallelogrammi, quindi per la regola del parallelogramma trasforma la freccia da $O$ di una somma nella somma delle frecce ruotate. Le frecce ruotate sono di nuovo le frecce $\overrightarrow{OA_k}$, in un ordine diverso, quindi la freccia di $\mathbf{s}$ da $O$ viene trasformata in sé stessa. Una rotazione di un angolo compreso tra $0^\circ$ e $360^\circ$ sposta ogni punto diverso da $O$, quindi l'estremo di questa freccia è $O$ e $\mathbf{s} = \mathbf{0}$.
:::

::: hint exr:swimmer-drift
Disegna la corrente $\mathbf{c}$ dal punto di partenza $P$ a un punto $C$. L'estremo di $\mathbf{h} + \mathbf{c}$ sta sulla circonferenza di centro $C$ e raggio 2. La deriva a valle è minima quando il percorso da $P$ è il più ripido possibile, cioè quando è tangente a questa circonferenza.
:::

::: solution exr:swimmer-drift
Con il suggerimento, il percorso più ripido da $P$ è tangente alla circonferenza in un punto $T$. Il raggio $CT$ è la freccia $\mathbf{h}$, ed è perpendicolare al percorso $PT$, che è la freccia $\mathbf{h} + \mathbf{c}$. Nel triangolo rettangolo $PTC$, l'ipotenusa è $PC = 3$ e il cateto $CT$ vale 2. La rotta $\mathbf{h}$ forma un angolo $\theta$ con la sponda, verso monte, con $\cos\theta = \tfrac{2}{3}$, quindi $\theta \approx 48.2^\circ$. Il nuotatore finisce a valle di $\sqrt{5}/2 \approx 1.12$ volte la larghezza del fiume.
:::

::: hint exr:ceva-vectors
Sia $P$ il punto in cui si incontrano $BE$ e $CF$, e poni $\mathbf{b} = \overrightarrow{AB}$, $\mathbf{c} = \overrightarrow{AC}$. Esprimi $\overrightarrow{AP}$ per mezzo di $\mathbf{b}$ e $\mathbf{c}$ come nell'@exr:cevians-meet. La retta $AP$ incontra $BC$ nel punto $D'$ con $BD' : D'C$ uguale al coefficiente di $\mathbf{c}$ diviso per quello di $\mathbf{b}$; dovresti trovare $\tfrac{1}{qr}$. I tre segmenti si incontrano in un unico punto esattamente quando $D' = D$.
:::
