---
title: Tre lati e i criteri che non funzionano
source: content/S12-geometry-and-transformations/05-congruent-shapes/04-cng-sss.md
source_hash: "89974e23"
translator: agent
reviewed_by: ""
---

Un triangolo fatto di tre aste conserva la sua forma, come abbiamo visto all'inizio di questo capitolo. Tre lati fissano un triangolo. Qui lo dimostriamo e lo usiamo per spiegare le costruzioni del Capitolo 3.

## Tre lati

::: theorem thm:cng-sss (Criterio LLL)
Siano $ABC$ e $DEF$ triangoli con
$$
AB = DE, \qquad BC = EF, \qquad CA = FD.
$$
Allora $ABC \cong DEF$.
:::

L'enunciato del @thm:cng-sss è il **criterio LLL**. La sua dimostrazione usa il @thm:cng-equidistant, quindi viene dopo il triangolo isoscele. La @fig:cng-sss-proof mostra l'idea.

::: figure fig:cng-sss-proof {fig=s12-cng-sss-proof width=0.85}
(a) Due triangoli con tre lati ordinatamente uguali. (b) Dopo i movimenti, $A$ è su $D$ e $B$ è su $E$. Se $C'$ non fosse $F$, la retta $DE$ sarebbe l'asse del segmento $C'F$, ma l'asse tratteggiato non passa per $D$ ed $E$.
:::

::: proof
Esegui i Passi da 1 a 3 della dimostrazione del @thm:cng-sas. Usano solo $AB = DE$. Ora $A$ è su $D$, $B$ è su $E$, e $C$ si trova in un punto $C'$ dalla stessa parte di $F$ rispetto alla retta $DE$. I movimenti conservano le lunghezze, quindi
$$
DC' = AC = DF, \qquad EC' = BC = EF.
$$
Supponiamo che $C' \ne F$. Allora $D$ è equidistante da $C'$ e da $F$, quindi $D$ sta sull'asse del segmento $C'F$, per il @thm:cng-equidistant. Allo stesso modo, $E$ sta sull'asse. Due punti diversi fissano una sola retta, quindi la retta $DE$ è l'asse del segmento $C'F$. Ma il segmento $C'F$ incontra il suo asse nel punto medio, quindi $C'$ e $F$ stanno da parti opposte della retta $DE$. Invece stanno dalla stessa parte, quindi $C' = F$. Come nella dimostrazione del @thm:cng-sas, i movimenti portano $ABC$ su $DEF$.
:::

::: example ex:cng-rigid (Perché un telaio triangolare conserva la sua forma)
All'inizio di questo capitolo, un telaio di tre aste conservava la sua forma, ma un telaio di quattro aste no. Spiega perché con il criterio LLL.

Passo 1. Le aste fissano i tre lati del triangolo. Qualsiasi forma il telaio possa assumere ha questi tre lati.

Passo 2. Per il @thm:cng-sss, ogni forma così ottenuta è congruente alla prima. Quindi gli angoli non possono cambiare e il telaio conserva la sua forma.

Passo 3. Quattro lati non fissano un quadrilatero. Il quadrato e il rombo deformato della pagina iniziale hanno gli stessi quattro lati, ma angoli diversi. Una quinta asta lungo una diagonale divide il telaio in due triangoli, e ciascuno di essi conserva la sua forma. Per questo i costruttori mettono diagonali di rinforzo nei cancelli e nelle capriate dei tetti.
:::

## Perché le costruzioni funzionano

Il Capitolo 3 ha dato diverse costruzioni e promesso le dimostrazioni. I criteri di questo capitolo le forniscono.

La copia di un angolo nell'@ex:ruc-copy-angle crea i triangoli $OAB$ e $PA'B'$ con gli stessi tre lati. Per il @thm:cng-sss sono congruenti, e per la @prop:cng-parts l'angolo in $P$ è uguale all'angolo in $O$. Questo dimostra la @prop:ruc-copy-angle.

La costruzione della bisettrice nell'@ex:ruc-angle-bisector crea i triangoli $OAC$ e $OBC$ con $OA = OB$, $AC = BC$ e il lato comune $OC$. Per il @thm:cng-sss, $OAC \cong OBC$, quindi gli angoli $AOC$ e $BOC$ sono uguali. La semiretta $OC$ dimezza l'angolo.

La costruzione dell'asse nell'@ex:ruc-perp-bisector dà due punti $P$ e $Q$, ciascuno equidistante da $A$ e da $B$. Per il @thm:cng-equidistant entrambi stanno sull'asse del segmento, quindi la retta $PQ$ è l'asse del segmento.

Il metodo della @prop:mov-find-centre per il centro di una rotazione si basa sulla @prop:ruc-equidistant. Ora il @thm:cng-equidistant dimostra quella proposizione, quindi il metodo è dimostrato a sua volta.

## Criteri che non funzionano

Non sempre tre parti di un triangolo lo fissano. La @fig:cng-not-tests mostra due casi.

::: figure fig:cng-not-tests {fig=s12-cng-not-tests width=0.9}
(a) Due triangoli con gli angoli $40^\circ$, $60^\circ$ e $80^\circ$, ma di dimensioni diverse. (b) I triangoli $ABC$ e $ABC'$ hanno $AB = 6$, $\angle A = 30^\circ$ e $BC = BC' = 4$, ma non sono congruenti.
:::

Tre angoli uguali non danno la congruenza. Una copia ingrandita di un triangolo ha gli stessi angoli, ma lati più lunghi. Il Capitolo 6 studia queste coppie, che hanno la stessa forma ma non le stesse dimensioni.

Due lati e un angolo che non è compreso tra essi non danno la congruenza. Nella @fig:cng-not-tests (b), la circonferenza di centro $B$ e raggio 4 incontra il lato dell'angolo in $A$ in due punti. Quindi due triangoli diversi hanno le parti date. Hai visto questo caso nella @fig:ruc-ssa.

Due angoli e un lato che non è compreso tra essi danno invece la congruenza. Per il @thm:asum-triangle-sum del Capitolo 2, la somma degli angoli di un triangolo è $180^\circ$. Quindi se due angoli di un triangolo sono uguali a due angoli di un altro, anche i terzi angoli sono uguali. Allora il lato dato è compreso tra due coppie di angoli uguali, e si applica il @thm:cng-asa. Lo chiamiamo criterio AAL.

::: pitfall pit:cng-ssa (LLA non è un criterio)
Uno studente vede $AB = DE$, $BC = EF$ e $\angle A = \angle D$, e scrive «i triangoli sono congruenti per LAL». Ma l'angolo $A$ non è compreso tra i lati $AB$ e $BC$. L'angolo deve essere quello nel vertice dove si incontrano i due lati dati.
:::

La tabella riassume i criteri.

| Parti uguali date | Congruenti? | Motivo |
| --- | --- | --- |
| tre lati (LLL) | sì | @thm:cng-sss |
| due lati e l'angolo compreso (LAL) | sì | @thm:cng-sas |
| un lato e gli angoli ai suoi estremi (ALA) | sì | @thm:cng-asa |
| due angoli e un altro lato (AAL) | sì | la somma degli angoli e ALA |
| tre angoli (AAA) | non sempre | @fig:cng-not-tests (a) |
| due lati e un altro angolo (LLA) | non sempre | @fig:cng-not-tests (b) |

::: check chk:cng-sss
1. Due triangoli hanno i lati 5, 6 e 7. Sono congruenti? Quale criterio si applica?
2. Nei triangoli $ABC$ e $DEF$, $\angle A = \angle D = 50^\circ$, $\angle B = \angle E = 70^\circ$ e $BC = EF$. Sono congruenti? Perché?
3. Disegna due triangoli con gli angoli $90^\circ$, $45^\circ$ e $45^\circ$ che non sono congruenti.
:::
