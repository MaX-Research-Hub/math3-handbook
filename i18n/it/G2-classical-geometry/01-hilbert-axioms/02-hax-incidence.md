---
title: Incidenza
source: content/G2-classical-geometry/01-hilbert-axioms/02-hax-incidence.md
source_hash: "e313cd1e"
translator: agent
reviewed_by: ""
---

Hilbert non dice che cosa siano punti e rette. Prende «punto», «retta» e «appartiene a» come termini non definiti, e gli assiomi sono i soli fatti su di essi che una dimostrazione può usare. Seguiamo la forma moderna usuale, in cui una retta è un [[set|insieme]] di punti e «appartiene a» significa «è un elemento di» [@hartshorne2000, Capitolo 2]. Alcuni punti sono allineati quando una retta li contiene tutti.

::: definition def:hax-incidence-geometry (Geometria di incidenza)
Una **geometria di incidenza** è un insieme i cui elementi si chiamano punti, dotato di una famiglia di sottoinsiemi chiamati rette, tale che:

- I1: per ogni coppia di punti distinti $A$ e $B$ esiste esattamente una retta che li contiene entrambi;
- I2: ogni retta contiene almeno due punti;
- I3: esistono tre punti non allineati.
:::

::: lean def:hax-incidence-geometry
:::

Quando $A \ne B$, chiamiamo $AB$ la retta per $A$ e $B$. Per I1 due rette distinte hanno al massimo un punto in comune (@exr:hax-two-lines). Due rette sono parallele, $\ell \parallel m$, quando non hanno alcun punto in comune.

## Modelli

Gli assiomi sono enunciati su termini non definiti. Quando diamo un significato ai termini, ogni assioma diventa un enunciato vero o falso.

::: definition def:hax-model (Modello)
Un **modello di un sistema di assiomi** è una scelta di un significato per ogni termine non definito tale che ogni assioma diventi un enunciato vero.
:::

::: lean def:hax-model
:::

Il piano $\mathbb{R}^2$ con le sue rette usuali è un modello degli assiomi da I1 a I3, e la @sec:hax-cartesian dimostra che è un modello di tutti gli assiomi di Hilbert. I piccoli modelli della @fig:hax-models e della @fig:hax-fano sono più utili per le nostre prime domande.

::: example ex:hax-small-models (Tre piccoli modelli)
Ciascuno di questi è una geometria di incidenza. La verifica di I1 consiste nel controllare ogni coppia di punti, mentre I2 e I3 si vedono dagli elenchi.

- Il modello a tre punti: i punti $A$, $B$, $C$, e le tre rette $\{ A, B \}$, $\{ B, C \}$, $\{ A, C \}$.
- Il modello a quattro punti: i punti $A$, $B$, $C$, $D$, e le sei rette di due punti ciascuna.
- Il [piano di Fano]{.idx}: i punti $0, 1, \dots, 6$, e le sette rette $\{ 0, 1, 4 \}$, $\{ 0, 2, 5 \}$, $\{ 0, 3, 6 \}$, $\{ 1, 2, 6 \}$, $\{ 2, 3, 4 \}$, $\{ 1, 3, 5 \}$, $\{ 4, 5, 6 \}$.
:::

::: figure fig:hax-models {fig=g2-hax-models width=1}
(a) Il modello a tre punti, con tre rette. (b) Il modello a quattro punti, con sei rette. I segmenti nelle figure mostrano solo quali punti formano una retta; una retta di un modello non ha altri punti.
:::

::: figure fig:hax-fano {fig=g2-hax-fano width=0.45}
Il piano di Fano. Le sue sette rette sono i tre lati, le tre mediane e la circonferenza inscritta. Ogni retta ha tre punti, e ogni punto appartiene a tre rette.
:::

## Parallele nei modelli

I tre modelli danno tre risposte alla questione delle parallele. Nel modello a tre punti, prendi la retta $\{ A, B \}$ e il punto $C$. Le rette per $C$ sono $\{ A, C \}$ e $\{ B, C \}$, ed entrambe incontrano $\{ A, B \}$. Quindi non esiste una parallela. Nel modello a quattro punti, le rette per $C$ sono $\{ A, C \}$, $\{ B, C \}$ e $\{ C, D \}$, e solo $\{ C, D \}$ non incontra $\{ A, B \}$. Ogni retta e ogni punto fuori di essa si comportano allo stesso modo, quindi il modello a quattro punti soddisfa l'assioma di Playfair con esattamente una parallela. Nel modello a cinque punti con tutte le dieci rette di due punti, la retta $\{ A, B \}$ ha le due parallele $\{ C, D \}$ e $\{ C, E \}$ per $C$.

::: proposition prop:hax-fano-no-parallels (Il piano di Fano non ha parallele)
Nel piano di Fano due rette qualsiasi si incontrano.
:::

::: proof
L'elenco mostra che ogni punto appartiene a esattamente tre rette. Sia $\ell$ una retta e $P$ un punto non su $\ell$. Per ciascuno dei tre punti $Q$ di $\ell$, I1 dà la retta $PQ$ per $P$ e $Q$. Queste tre rette sono distinte: se una retta contenesse $P$ e due punti di $\ell$, sarebbe $\ell$ per I1, ma $P$ non sta su $\ell$. Quindi le tre rette per $P$ incontrano tutte $\ell$, e nessuna retta per $P$ è parallela a $\ell$. Due rette distinte $\ell$ e $m$ danno sempre una tale coppia, se $P$ è un punto di $m$ non su $\ell$, quindi $m$ incontra $\ell$.
:::

::: lean prop:hax-fano-no-parallels
:::

## Coerenza e indipendenza

Un modello risponde a due domande su un sistema di assiomi. La prima è la coerenza. Se dagli assiomi seguisse una contraddizione, la contraddizione sarebbe vera in ogni modello, il che è impossibile. Quindi un sistema di assiomi che ammette un modello è coerente, purché la matematica in cui costruiamo il modello sia coerente. Il modello a tre punti è un insieme finito, quindi gli assiomi di incidenza sono coerenti se lo è l'aritmetica degli insiemi finiti.

La seconda domanda è l'indipendenza. Un enunciato $S$ è indipendente da un sistema di assiomi quando dagli assiomi non segue né $S$ né la sua negazione. Per dimostrarlo, diamo un modello degli assiomi in cui $S$ vale e uno in cui non vale.

::: proposition prop:hax-parallels-independent (Parallele e assiomi di incidenza)
Ciascuno di questi tre enunciati è indipendente da I1, I2 e I3. (a) Non esistono parallele. (b) Per un punto esterno a una retta passa esattamente una parallela. (c) Per un certo punto esterno a una certa retta passano almeno due parallele.
:::

::: proof
Ciascun enunciato vale in alcuni dei modelli visti sopra e non vale in altri. L'enunciato (a) vale nel modello a tre punti e nel piano di Fano, (b) nel modello a quattro punti, e (c) nel modello a cinque punti.
:::

::: lean prop:hax-parallels-independent
:::

Quindi gli assiomi di incidenza lasciano aperta la questione delle parallele. Il piano di Euclide, la sfera del Capitolo 7 con i punti antipodali identificati, e il disco del Capitolo 11 soddisfano tutti gli assiomi da I1 a I3, con una, nessuna e molte parallele rispettivamente.

Due modelli sono isomorfi quando differiscono solo nei nomi dei loro punti. Un isomorfismo tra geometrie di incidenza è una biiezione tra i loro insiemi di punti che manda ogni retta su una retta, e la cui inversa fa lo stesso. Ogni geometria di incidenza a tre punti è isomorfa al modello a tre punti, e l'@exr:hax-seven-points conta i punti e le rette di ogni geometria con lo stesso aspetto del piano di Fano.

::: check chk:hax-incidence
1. Siano i punti $1, 2, 3, 4$ e le rette $\{ 1, 2, 3 \}$, $\{ 1, 4 \}$, $\{ 2, 4 \}$, $\{ 3, 4 \}$. Questa è una geometria di incidenza? Ha rette parallele?
2. Nel modello a quattro punti, quale retta per $B$ è parallela a $\{ A, D \}$?
3. Siano i punti di una sfera e le rette i suoi massimi circonferenze. Quale assioma di incidenza non vale?
:::
