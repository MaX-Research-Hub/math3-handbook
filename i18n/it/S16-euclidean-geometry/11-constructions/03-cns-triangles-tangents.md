---
title: Triangoli e tangenti
source: content/S16-euclidean-geometry/11-constructions/03-cns-triangles-tangents.md
source_hash: "4e016b5f"
translator: agent
reviewed_by: ""
---

## Un triangolo dai suoi dati

La @prop:cns-sss-exists costruisce un triangolo a partire da tre lati. Anche altre due terne di dati fissano un triangolo, e i criteri di congruenza dei Capitoli 2 e 3 dicono che il triangolo costruito è l'unico, a meno di congruenza.

::: proposition prop:cns-sas-asa (Un triangolo da LAL e da ALA)
(a) Siano $b, c > 0$ e sia $0^\circ < \alpha < 180^\circ$. Esiste un triangolo $ABC$ con $AC = b$, $AB = c$ e $\angle A = \alpha$, e due triangoli qualsiasi con queste proprietà sono congruenti.

(b) Sia $a > 0$, e siano $\beta, \gamma > 0$ con $\beta + \gamma < 180^\circ$. Esiste un triangolo $ABC$ con $BC = a$, $\angle B = \beta$ e $\angle C = \gamma$, e due triangoli qualsiasi con queste proprietà sono congruenti.
:::

::: proof
(a) Traccia una semiretta $AX$ e costruisci un angolo $\angle XAY = \alpha$ con la @prop:cns-copy-angle applicata a un angolo dato di misura $\alpha$. Segna $B$ sulla semiretta $AX$ con $AB = c$ e $C$ sulla semiretta $AY$ con $AC = b$. Allora $ABC$ ha le parti richieste. Due triangoli così costruiti sono congruenti per il criterio LAL (@def:cgr-axiom-sas).

(b) Traccia un segmento $BC$ di lunghezza $a$ e, da una parte della retta $BC$, costruisci le semirette $BX$ e $CY$ con $\angle CBX = \beta$ e $\angle BCY = \gamma$. La retta $BC$ è una trasversale delle rette $BX$ e $CY$, e gli angoli coniugati interni da questa parte hanno somma $\beta + \gamma < 180^\circ$. Per il quinto postolato di Euclide (@thm:pll-euclid-fifth) le due rette si incontrano in un punto $A$ da quella parte. Allora $ABC$ ha le parti richieste. Due triangoli così costruiti sono congruenti per il criterio ALA (@thm:cgr-asa).
:::

Se $\beta + \gamma \ge 180^\circ$ non esiste alcun triangolo, per il teorema della somma degli angoli. Supponiamo ora che i dati siano due lati e un angolo che non è compreso tra loro. Allora la circonferenza determinata dal terzo lato può incontrare una retta in due punti, in uno o in nessuno, e il numero dei triangoli cambia di conseguenza.

::: example ex:cns-ssa (Due lati e un altro angolo)
Costruisci un triangolo $ABC$ con $\angle A = 30^\circ$, $AB = 10$ e $BC = 7$. Traccia l'angolo di $30^\circ$ in $A$ e segna $B$ su un lato con $AB = 10$. Il punto $C$ deve stare sull'altro lato, a distanza 7 da $B$. Disegna quindi la circonferenza di centro $B$ e raggio 7 (@fig:cns-ssa).

Sia $F$ il piede della perpendicolare da $B$ all'altro lato. Il triangolo $ABF$ ha angoli $30^\circ$, $60^\circ$ e $90^\circ$ e ipotenusa 10, quindi $BF = 5$ per la @prop:pyt-special. Poiché $5 < 7$, la circonferenza incontra la retta $AF$ in due punti $C_1$ e $C_2$ (@prop:cir-line-distance), con $FC_1 = FC_2 = \sqrt{49 - 25} = \sqrt{24} \approx 4.9$. Inoltre $AF = 5\sqrt3 \approx 8.7$, quindi entrambi i punti stanno sul lato, alle distanze $AC_1 \approx 3.8$ e $AC_2 \approx 13.6$ da $A$. Esistono due triangoli, $ABC_1$ e $ABC_2$, e non sono congruenti.

Con $BC = 4$ non esiste alcun triangolo, perché $4 < 5$. Con $BC = 5$ ne esiste uno, con un angolo retto in $C$. Con $BC = 12$ c'è di nuovo un solo triangolo: il secondo punto della circonferenza sta sulla semiretta opposta al lato.
:::

::: figure fig:cns-ssa {fig=s16-cns-ssa width=0.65}
L'angolo di $30^\circ$ in $A$, con $AB = 10$. La circonferenza di centro $B$ e raggio 7 taglia l'altro lato in $C_1$ e $C_2$, perché la distanza $BF = 5$ è minore di 7.
:::

Questa è la costruzione alla base del @pit:cgr-ssa del Capitolo 2: due lati e un angolo che non è compreso tra loro non fissano sempre un triangolo.

## La circonferenza per tre punti

Siano $A$, $B$ e $C$ tre punti non allineati. Per la @prop:cir-three-points gli assi di $AB$ e di $BC$ si incontrano nel centro $O$ dell'unica circonferenza per i tre punti. Quindi la circonferenza si costruisce in tre passi: due assi con la @prop:cns-perp-bisector, poi la circonferenza di centro $O$ per $A$. Il Capitolo 9 usa questa circonferenza per ogni triangolo.

## Tangenti

In un punto $T$ di una circonferenza di centro $O$, la tangente è la retta per $T$ perpendicolare a $OT$ (@thm:cir-tangent-radius). La costruiamo con la @prop:cns-perpendiculars (a). Da un punto esterno alla circonferenza si tracciano due tangenti. Il Capitolo 8 ha dimostrato che i segmenti di tangente sono uguali, e ha rimandato a questo capitolo l'esistenza delle tangenti.

::: theorem thm:cns-tangents (Le tangenti da un punto esterno)
Sia $P$ un punto esterno a una circonferenza di centro $O$ e raggio $r$, e sia $M$ il punto medio di $OP$. La circonferenza di diametro $OP$ incontra la circonferenza data esattamente in due punti $T_1$ e $T_2$. Le rette $PT_1$ e $PT_2$ sono tangenti alla circonferenza, e sono le uniche tangenti per $P$ (@fig:cns-tangents).
:::

::: figure fig:cns-tangents {fig=s16-cns-tangents width=0.6}
La circonferenza di diametro $OP$ (tratteggiata) incontra la circonferenza data in $T_1$ e $T_2$. Gli angoli in $T_1$ e $T_2$ sono retti, quindi $PT_1$ e $PT_2$ sono le tangenti da $P$.
:::

::: proof
La circonferenza di diametro $OP$ ha centro $M$ e raggio $\frac12 OP$, e la distanza dei centri è $OM = \frac12 OP$. Sia $p = OP$, quindi $p > r$. Verifichiamo la condizione dell'Assioma 8 per i raggi $r$ e $\frac12 p$ e per la distanza $\frac12 p$: $\frac12 p < r + \frac12 p$ è verificato, $\frac12 p - r < \frac12 p$ è verificato, e $r - \frac12 p < \frac12 p$ è verificato perché $r < p$. Per la @prop:cns-two-circles le circonferenze hanno esattamente due punti comuni $T_1$ e $T_2$.

Il punto $T_1$ sta sulla circonferenza di diametro $OP$ e non è $O$ né $P$, quindi $\angle O T_1 P = 90^\circ$ per il @cor:cir-semicircle (a). Quindi la retta $P T_1$ è perpendicolare al raggio $O T_1$ al suo estremo, e per il @thm:cir-tangent-radius (a) è una tangente. Lo stesso vale per $T_2$.

Viceversa, una tangente per $P$ tocchi la circonferenza in $T$. Per il @thm:cir-tangent-radius (b), $\angle OTP = 90^\circ$, e per il @cor:cir-semicircle (b), $T$ sta sulla circonferenza di diametro $OP$. Quindi $T$ è un punto comune delle due circonferenze, e $T = T_1$ oppure $T = T_2$.
:::

Quindi le due tangenti del @thm:cir-equal-tangents esistono sempre, e non ce ne sono altre. Per quel teorema, $PT_1 = PT_2$, e per il teorema di Pitagora nel triangolo $O T_1 P$, ogni segmento di tangente ha lunghezza $\sqrt{OP^2 - r^2}$.

::: check chk:cns-triangles-tangents
1. Costruisci un triangolo con $BC = 6$, $\angle B = 100^\circ$ e $\angle C = 85^\circ$. Che cosa non va?
2. Nell'@ex:cns-ssa, quanti triangoli ci sono con $BC = 10$?
3. Un punto $P$ dista 13 cm dal centro di una circonferenza di raggio 5 cm. Quanto misurano i segmenti di tangente da $P$?
:::
