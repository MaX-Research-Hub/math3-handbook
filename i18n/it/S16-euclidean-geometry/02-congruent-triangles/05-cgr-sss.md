---
title: Il criterio LLL
source: content/S16-euclidean-geometry/02-congruent-triangles/05-cgr-sss.md
source_hash: "8adffde5"
translator: agent
reviewed_by: ""
---

Ora torniamo al problema delle aste. Tre aste fissano i tre lati di un triangolo. I tre lati fissano anche gli angoli?

::: theorem thm:cgr-sss (LLL)
Siano $ABC$ e $DEF$ triangoli con
$$ AB = DE, \qquad BC = EF, \qquad CA = FD. $$
Allora $\triangle ABC \cong \triangle DEF$.
:::

Questa volta nessun angolo è dato, quindi non possiamo usare subito LAL o ALA. L'idea è costruire una copia di $DEF$ sul lato $AB$, come nella @fig:cgr-sss, dalla parte opposta a $C$ rispetto alla retta $AB$. Allora la copia e $ABC$ formano due triangoli isosceli, e il teorema sugli angoli alla base fornisce l'angolo di cui LAL ha bisogno.

::: figure fig:cgr-sss {fig=s16-cgr-sss width=1.0}
La dimostrazione di LLL. Il triangolo $ABG$ è una copia di $DEF$ dall'altra parte della retta $AB$, quindi $AG = AC$ e $BG = BC$. Il segmento $CG$ interseca la retta $AB$ in $H$. (a) $H$ è compreso tra $A$ e $B$. (b) $H$ coincide con $A$. (c) $H$ è oltre $A$.
:::

::: proof
**Passo 1: la copia.** Prendi la parte della retta $AB$ che non contiene $C$. Per l'assioma del goniometro, la @def:prf-axiom-protractor, esiste una semiretta da $A$ in questa parte che forma l'angolo $\angle EDF$ con la semiretta $AB$. Per l'assioma del righello, la @def:prf-axiom-ruler, la semiretta ha un punto $G$ con $AG = DF$. Ora $AB = DE$, $\angle BAG = \angle EDF$ e $AG = DF$, quindi il criterio LAL dà $\triangle ABG \cong \triangle DEF$. In particolare $BG = EF$. Con i dati, ciò dà
$$ AG = DF = AC \qquad \text{e} \qquad BG = EF = BC. $$

**Passo 2: il punto $H$.** I punti $C$ e $G$ stanno da parti opposte della retta $AB$, quindi, per la @def:prf-axiom-plane, il segmento $CG$ interseca questa retta in un punto $H$. Dimostriamo che $\angle ACB = \angle AGB$. Ci sono cinque casi: $H$ è compreso tra $A$ e $B$; $H$ coincide con $A$; $H$ è oltre $A$; $H$ coincide con $B$; $H$ è oltre $B$. Gli ultimi due sono il secondo e il terzo con le lettere $A$ e $B$ scambiate. La @fig:cgr-sss mostra i primi tre.

**Caso (a): $H$ compreso tra $A$ e $B$.** Il triangolo $ACG$ ha $AC = AG$, quindi i suoi angoli alla base sono uguali: $\angle ACG = \angle AGC$, per il @thm:cgr-base-angles. Allo stesso modo il triangolo $BCG$ dà $\angle BCG = \angle BGC$. Il punto $H$ è interno all'angolo $\angle ACB$ e anche all'angolo $\angle AGB$. Quindi per la somma degli angoli dell'assioma del goniometro,
$$ \angle ACB = \angle ACG + \angle GCB = \angle AGC + \angle CGB = \angle AGB. $$

**Caso (b): $H$ coincide con $A$.** Allora $C$, $A$ e $G$ sono allineati, e $A$ è sul segmento $CG$. Il triangolo $BCG$ ha $BC = BG$, quindi i suoi angoli alla base sono uguali. L'angolo $\angle BCG$ è l'angolo $\angle BCA$, e $\angle BGC$ è $\angle BGA$, quindi $\angle ACB = \angle AGB$.

**Caso (c): $H$ oltre $A$.** Ora $A$ è compreso tra $H$ e $B$, e $A$ è interno all'angolo $\angle BCG$ e interno a $\angle BGC$. I due triangoli isosceli danno $\angle BCG = \angle BGC$ e $\angle ACG = \angle AGC$, come nel caso (a). Questa volta sottraiamo:
$$ \angle ACB = \angle BCG - \angle ACG = \angle BGC - \angle AGC = \angle AGB. $$

**Passo 3: la conclusione.** In ogni caso $CA = GA$, $\angle ACB = \angle AGB$ e $CB = GB$. Quindi LAL dà $\triangle CAB \cong \triangle GAB$, cioè $\triangle ABC \cong \triangle ABG$. Con $\triangle ABG \cong \triangle DEF$ del Passo 1 e la regola 3 dell'@rem:cgr-rules, si ottiene $\triangle ABC \cong \triangle DEF$.
:::

Questo risponde alla domanda iniziale del capitolo. Le lunghezze di tre aste determinano tutte e sei le parti del triangolo, anche i suoi angoli. Quindi un triangolo di aste non può cambiare forma se non cambia la lunghezza di un'asta. Quattro aste non determinano un quadrilatero: un quadrato e un rombo possono avere gli stessi quattro lati, come mostra la @fig:cgr-opening.

LLL ci fa guardare in un altro modo il triangolo isoscele. Il segmento dal vertice al punto medio della base lo divide in due metà congruenti.

::: corollary cor:cgr-isosceles-half (La retta dal vertice al punto medio della base)
Sia $ABC$ un triangolo con $AB = AC$, e sia $M$ il punto medio di $BC$. Allora $AM$ divide a metà l'angolo $\angle BAC$, e $AM$ è perpendicolare a $BC$.
:::

::: proof
| Enunciato | Motivo |
| --- | --- |
| 1. $AB = AC$ | ipotesi |
| 2. $BM = CM$ | $M$ è il punto medio di $BC$ |
| 3. $AM = AM$ | lo stesso segmento |
| 4. $\triangle ABM \cong \triangle ACM$ | LLL, @thm:cgr-sss, con 1, 2 e 3 |
| 5. $\angle BAM = \angle CAM$ | parti corrispondenti del 4 |
| 6. $\angle AMB = \angle AMC$ | parti corrispondenti del 4 |
| 7. $\angle AMB + \angle AMC = 180^\circ$ | $B$, $M$, $C$ su una retta: angoli adiacenti, @def:prf-axiom-protractor |
| 8. $\angle AMB = \angle AMC = 90^\circ$ | 6 e 7 |

La riga 5 dice che $AM$ divide a metà $\angle BAC$, e la riga 8 dice che $AM$ è perpendicolare a $BC$.
:::

::: check chk:cgr-sss
1. I triangoli $ABC$ e $XYZ$ hanno $AB = YZ$, $BC = ZX$ e $CA = XY$. Scrivi la congruenza data da LLL.
2. Nella dimostrazione di LLL, perché si costruisce la copia dalla parte opposta a $C$ rispetto alla retta $AB$?
3. Un telaio quadrilatero di quattro aste ha una quinta asta lungo una diagonale. Il telaio è rigido? Usa LLL.
:::
