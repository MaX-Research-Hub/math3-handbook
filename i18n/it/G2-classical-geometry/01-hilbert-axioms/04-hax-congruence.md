---
title: Congruenza
source: content/G2-classical-geometry/01-hilbert-axioms/04-hax-congruence.md
source_hash: "1305f6a3"
translator: agent
reviewed_by: ""
---

Il terzo gruppo di assiomi contiene due relazioni non definite: la congruenza dei segmenti e la congruenza degli angoli. Entrambe si scrivono $\cong$. Scriviamo $AB \cong CD$ per i segmenti e $\angle ABC \cong \angle DEF$ per gli angoli.

::: definition def:hax-congruence (Assiomi della congruenza)
Gli assiomi della congruenza sono i seguenti sei enunciati.

- C1: per ogni segmento $AB$ e ogni semiretta $r$ con origine $C$, esiste esattamente un punto $D \ne C$ su $r$ tale che $AB \cong CD$.
- C2: la congruenza dei segmenti è una relazione di equivalenza.
- C3: se $B$ è compreso tra $A$ e $C$, $E$ è compreso tra $D$ e $F$, $AB \cong DE$ e $BC \cong EF$, allora $AC \cong DF$.
- C4: sia $\angle BAC$ un angolo, $r$ una semiretta con origine $D$ e $H$ un lato della retta che contiene $r$. Esiste esattamente una semiretta $s$ con origine $D$ sul lato $H$ tale che l'angolo formato da $r$ e $s$ sia congruente a $\angle BAC$.
- C5: la congruenza degli angoli è una relazione di equivalenza.
- C6 ([LAL]{.idx}): se $AB \cong DE$, $AC \cong DF$ e $\angle BAC \cong \angle EDF$, allora anche $BC \cong EF$, $\angle ABC \cong \angle DEF$ e $\angle ACB \cong \angle DFE$.
:::

::: lean def:hax-congruence
:::

C1 e C4 dicono che possiamo trasportare un segmento su una semiretta e un angolo su una semiretta, e che il risultato è unico. C3 permette di sommare i segmenti. Due triangoli $ABC$ e $DEF$ sono congruenti, $ABC \cong DEF$, quando le loro tre coppie di lati e le loro tre coppie di angoli sono congruenti in questo ordine. Quindi C6 dice che due lati e l'angolo compreso tra loro determinano un triangolo a meno di congruenza, come nella @fig:hax-sas.

::: figure fig:hax-sas {fig=g2-hax-sas width=1}
L'assioma LAL. I segni indicano $AB \cong DE$, $AC \cong DF$ e $\angle BAC \cong \angle EDF$. L'assioma dà allora $BC \cong EF$ e la congruenza delle altre due coppie di angoli.
:::

Euclide dimostra il criterio LAL sovrapponendo un triangolo all'altro. Hilbert lo assume come assioma, e la @sec:hax-cartesian mostra che ciò è necessario: gli altri assiomi valgono in un piano in cui il criterio LAL non vale.

::: definition def:hax-hilbert-plane (Piano di Hilbert)
Un **piano di Hilbert** è una geometria di incidenza con una relazione «stare fra» e due relazioni di congruenza che soddisfano gli assiomi da I1 a I3, da B1 a B4 e da C1 a C6.
:::

::: lean def:hax-hilbert-plane
:::

In un piano di Hilbert molti fatti della geometria della scuola richiedono una dimostrazione, e alcune di queste dimostrazioni sono lunghe. Usiamo quelle seguenti e rimandiamo a [@hartshorne2000, Capitolo 2] per le loro dimostrazioni. Gli angoli possono essere sommati e confrontati, così come i segmenti. L'angolo $\angle \alpha$ è minore di $\angle BAC$ quando $\angle \alpha \cong \angle BAD$ per un punto $D$ interno a $\angle BAC$. Dati due angoli, o uno è minore dell'altro o sono congruenti, e i casi si escludono. Due angoli che formano un angolo piatto, come $\angle ABD$ e $\angle DBC$ con $B$ compreso tra $A$ e $C$, sono supplementari; i supplementi di angoli congruenti sono congruenti, e gli angoli opposti al vertice sono congruenti. Un angolo retto è un angolo congruente al suo supplemento. Ogni segmento ha un punto medio, e da ogni punto passa una retta perpendicolare a una retta data [@hartshorne2000, Sezione 10].

## Criteri di congruenza

::: theorem thm:hax-isosceles (Triangoli isosceli)
In un triangolo $ABC$ con $AB \cong AC$, gli angoli in $B$ e $C$ sono congruenti.
:::

::: proof
Applichiamo il LAL al triangolo $ABC$ e allo stesso triangolo letto come $ACB$. Abbiamo $AB \cong AC$, $AC \cong AB$, e $\angle BAC$ è lo stesso angolo di $\angle CAB$. Quindi il LAL dà $\angle ABC \cong \angle ACB$.
:::

::: lean thm:hax-isosceles
:::

La dimostrazione di questo teorema da parte di Euclide, la Proposizione I.5, richiede rette ausiliarie e più triangoli. La dimostrazione qui sopra confronta il triangolo con sé stesso.

::: theorem thm:hax-asa (ALA) {lean="none: the proof is long and is left to a later pass"}
Se $\angle BAC \cong \angle EDF$, $AB \cong DE$ e $\angle ABC \cong \angle DEF$, allora i triangoli $ABC$ e $DEF$ sono congruenti.
:::

::: proof
Per C1 esiste un punto $F'$ sulla semiretta da $D$ per $F$ con $DF' \cong AC$. I triangoli $ABC$ e $DEF'$ soddisfano il LAL, poiché $\angle EDF'$ è l'angolo $\angle EDF$. Quindi $\angle DEF' \cong \angle ABC \cong \angle DEF$. I punti $F$ e $F'$ stanno dalla stessa parte della retta $DE$, perché stanno su una semiretta con origine $D$. Per l'unicità in C4, le semirette da $E$ per $F$ e per $F'$ coincidono. Quindi $F'$ sta sulla retta $EF$ e sulla retta $DF$. Queste rette si incontrano solo in $F$, quindi $F' = F$, e $DF \cong AC$. Ora il LAL completa la dimostrazione.
:::

::: theorem thm:hax-sss (LLL) {lean="none: the proof is long and is left to a later pass"}
Se $AB \cong DE$, $BC \cong EF$ e $CA \cong FD$, allora i triangoli $ABC$ e $DEF$ sono congruenti.
:::

::: proof
Dalla parte della retta $AB$ che non contiene $C$, C4 e C1 danno un punto $G$ con $\angle BAG \cong \angle EDF$ e $AG \cong DF$. Per LAL, $ABG \cong DEF$, quindi $BG \cong EF \cong BC$ e $AG \cong DF \cong AC$. Il segmento $CG$ incontra la retta $AB$ in un punto $H$. Trattiamo il caso in cui $H$ è compreso tra $A$ e $B$; gli altri casi richiedono gli stessi passi con una differenza di angoli al posto di una somma [@hartshorne2000, Sezione 10].

I triangoli $ACG$ e $BCG$ sono isosceli, quindi il @thm:hax-isosceles dà $\angle ACG \cong \angle AGC$ e $\angle BCG \cong \angle BGC$. Il punto $H$ è interno a $\angle ACB$ e a $\angle AGB$, quindi questi angoli sono somme di coppie congruenti, e $\angle ACB \cong \angle AGB$. Per LAL applicato ai triangoli $ACB$ e $AGB$, otteniamo $\angle CAB \cong \angle GAB \cong \angle EDF$. Ora il LAL per $ABC$ e $DEF$ conclude la dimostrazione.
:::

## Il teorema dell'angolo esterno

Sia $ABC$ un triangolo e sia $D$ un punto con $C$ compreso tra $B$ e $D$. L'angolo $\angle ACD$ è un angolo esterno del triangolo, e gli angoli in $A$ e $B$ sono i suoi angoli interni non adiacenti.

::: theorem thm:hax-exterior-angle (Teorema dell'angolo esterno) {lean="none: the proof is long and is left to a later pass"}
Un angolo esterno di un triangolo è maggiore di ciascuno dei suoi angoli interni non adiacenti.
:::

::: proof
Sia $E$ il punto medio di $AC$. Per B2 e C1 esiste un punto $F$ con $E$ compreso tra $B$ e $F$ e $EF \cong BE$. Gli angoli $\angle AEB$ e $\angle CEF$ sono opposti al vertice, quindi il LAL dà $AEB \cong CEF$, e $\angle BAC \cong \angle ECF$.

Il punto $F$ è interno a $\angle ACD$. Sta dalla parte della retta $AC$ che contiene $D$, poiché $B$ sta dalla parte opposta rispetto a entrambi. Infatti il segmento $BF$ incontra la retta $AC$ in $E$, e il segmento $BD$ la incontra in $C$. Sta dalla parte della retta $CD$ che contiene $A$, poiché i segmenti $FE$ ed $EA$ non incontrano quella retta. Quindi $\angle ACF$, che è congruente a $\angle BAC$, è minore di $\angle ACD$. Per l'angolo in $B$, prendiamo il punto medio di $BC$ e l'angolo opposto al vertice di $\angle ACD$; valgono gli stessi passi.
:::

Il [teorema dell'angolo esterno]{.idx} è la Proposizione I.16 di Euclide, e la sua dimostrazione è quella qui sopra. Non usa il quinto postulato. Ha due conseguenze che usiamo spesso.

::: proposition prop:hax-alternate-angles (Angoli alterni) {lean="none: the proof needs the exterior angle theorem, which this library has not stated yet"}
Sia $t$ una retta che incontra le rette $\ell$ e $m$ in due punti distinti $P$ e $Q$. Se gli angoli alterni che $t$ forma con $\ell$ e $m$ sono congruenti, allora $\ell \parallel m$. Quindi per ogni punto che non sta su una retta passa una retta parallela a essa.
:::

::: proof
Se $\ell$ e $m$ si incontrassero in un punto $R$, allora $PQR$ sarebbe un triangolo in cui uno dei due angoli alterni è un angolo esterno e l'altro è un angolo interno non adiacente. Sono congruenti, il che contraddice il @thm:hax-exterior-angle. Per la seconda affermazione, sia $P$ un punto fuori da $\ell$ e $Q$ un punto di $\ell$. Per C4 possiamo copiare in $P$, dall'altra parte della retta $PQ$, l'angolo che $\ell$ forma con $PQ$, e la nuova retta è parallela a $\ell$.
:::

::: proposition prop:hax-two-angles (Due angoli di un triangolo) {lean="none: the proof needs the exterior angle theorem, which this library has not stated yet"}
Ogni angolo di un triangolo è minore del supplemento di ciascun altro angolo. In particolare, un triangolo ha al massimo un angolo retto.
:::

::: proof
Il supplemento dell'angolo in $C$ è l'angolo esterno in $C$. Applichiamo il @thm:hax-exterior-angle. Un angolo retto è il suo stesso supplemento, quindi un secondo angolo retto sarebbe minore di un angolo retto.
:::

::: check chk:hax-congruence
1. Quale assioma fornisce il punto $D$ su una semiretta con $CD \cong AB$? Che cosa dice sul numero di tali punti?
2. In un triangolo $ABC$ con $AB \cong AC$, sia $M$ il punto medio di $BC$. Dimostra che $ABM \cong ACM$.
3. Usa il @thm:hax-exterior-angle per dimostrare che in un triangolo $ABC$ con un angolo retto in $C$, l'angolo in $A$ è minore di un angolo retto.
:::
