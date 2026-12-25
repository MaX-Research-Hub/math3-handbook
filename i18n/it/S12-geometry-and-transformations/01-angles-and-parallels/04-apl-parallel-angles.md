---
title: Angoli su rette parallele
source: content/S12-geometry-and-transformations/01-angles-and-parallels/04-apl-parallel-angles.md
source_hash: "5b228370"
translator: agent
reviewed_by: ""
---

In S7 due linee rette su una pagina piana erano parallele quando non si incontravano mai, per quanto le prolungassimo (@fig:pla-meet-or-not). Ora rendiamo precisa questa idea e poi troviamo gli otto angoli di una trasversale che taglia due rette parallele.

## Rette parallele

::: definition def:apl-parallel (Rette parallele)
Due rette $l$ e $m$ sono parallele se sono due rette diverse e non hanno alcun punto in comune. Scriviamo $l \parallel m$.
:::

La definizione richiede due rette diverse. Una retta ha tutti i suoi punti in comune con sé stessa, quindi una retta non è parallela a sé stessa. Per due punti diversi passa una sola retta, quindi due rette diverse si incontrano in un solo punto oppure sono parallele. Se $l \parallel m$, allora $m \parallel l$.

In una figura, piccole frecce indicano le rette parallele. Una seconda coppia di rette parallele ha due frecce su ciascuna retta.

## Il fatto fondamentale

In S7 hai disegnato rette parallele con una squadretta e un righello. La @fig:apl-slide mostra di nuovo il metodo. La squadretta scorre lungo il righello senza ruotare. Quindi il suo lato forma lo stesso angolo con il righello nelle due posizioni, e le due linee lungo il lato sono parallele. Il righello è una trasversale delle due rette, e i due angoli uguali sono angoli corrispondenti.

::: figure fig:apl-slide {fig=s12-apl-slide width=0.75}
La squadretta scorre lungo il righello senza ruotare. Il suo lato forma $60^\circ$ con il righello nelle due posizioni, e le due linee lungo il lato sono parallele.
:::

Lo scorrimento suggerisce un fatto valido per ogni coppia di rette parallele. Lo accettiamo senza dimostrazione.

::: proposition prop:apl-corresponding (Il fatto fondamentale delle rette parallele)
Quando una trasversale taglia due rette parallele, gli angoli corrispondenti sono uguali.
:::

Perché senza dimostrazione? Nessuno dei fatti visti finora parla di rette che non si incontrano mai, quindi il primo fatto sulle rette parallele lo dobbiamo accettare. Euclide ebbe lo stesso problema circa 2300 anni fa e accettò un fatto di questo tipo come suo quinto postulato [@joyce1996c]. Un postulato è un fatto che accettiamo all'inizio, senza dimostrazione. In S16, *Geometria euclidea*, si ricostruiscono gli stessi risultati a partire da un elenco completo di assiomi. D'ora in poi, dimostriamo ogni fatto sulle rette parallele a partire dal fatto fondamentale.

## Angoli alterni interni e angoli coniugati interni

::: theorem thm:apl-alternate (Angoli alterni interni su rette parallele)
Quando una trasversale taglia due rette parallele, gli angoli alterni interni sono uguali.
:::

::: proof
La trasversale $t$ tagli le rette parallele $l$ e $m$ in $A$ e $B$, e sia $x$ un angolo in $B$ tra le rette, come nella @fig:apl-proofs (a). L'angolo in $A$ nella stessa posizione è il corrispondente di $x$, quindi vale $x$ per il fatto fondamentale. L'angolo in $A$ opposto al vertice di questo vale $x$ anche per il @thm:apl-vertically-opposite. Questo angolo si trova tra le rette, dall'altra parte di $t$, quindi è l'angolo alterno interno di $x$. Quindi gli angoli alterni interni sono uguali. L'altra coppia di angoli alterni interni è supplementare di questi due, quindi anche loro sono uguali.
:::

::: figure fig:apl-proofs {fig=s12-apl-proofs width=0.85}
(a) L'angolo $x$ in $B$ dà l'angolo corrispondente $x$ in $A$, e il suo angolo opposto al vertice è $x$. (b) L'angolo accanto a $x$ in $A$ sulla retta $t$ è $180^\circ - x$, ed è coniugato interno a $x$ in $B$.
:::

::: theorem thm:apl-co-interior (Angoli coniugati interni su rette parallele)
Quando una trasversale taglia due rette parallele, gli angoli coniugati interni hanno per somma $180^\circ$.
:::

::: proof
Sia $x$ l'angolo in $B$ nella @fig:apl-proofs (b). L'angolo corrispondente in $A$ è $x$, per il fatto fondamentale. L'angolo in $A$ sotto di esso ha un lato in comune con lui, e i due angoli stanno sulla retta $t$, quindi questo angolo è $180^\circ - x$. Si trova tra le rette, dalla stessa parte di $t$ rispetto a $x$, quindi è coniugato interno a $x$. La somma dei due angoli coniugati interni è $(180^\circ - x) + x = 180^\circ$. Per l'altra coppia di angoli coniugati interni il ragionamento è lo stesso, con $180^\circ - x$ in $B$ e $x$ in $A$.
:::

## Tutti e otto gli angoli da uno

Su due rette parallele, gli otto angoli di una trasversale hanno solo due misure. Quattro di essi valgono $x$ e quattro valgono $180^\circ - x$.

::: example ex:apl-opening-solved (L'angolo al secondo incrocio)
Nella @fig:apl-opening, via del Lago e via del Fiume sono parallele, e l'angolo $1$ in $A$ è $65^\circ$. Trova gli otto angoli, con un motivo per ciascuno.

In $A$: l'angolo $3$ è opposto al vertice dell'angolo $1$, quindi vale $65^\circ$. Gli angoli $2$ e $4$ sono supplementari di $65^\circ$, quindi valgono $115^\circ$. In $B$: ogni angolo è corrispondente all'angolo in $A$ nella stessa posizione, per il fatto fondamentale. Quindi gli angoli $5$ e $7$ valgono $65^\circ$, e gli angoli $6$ e $8$ valgono $115^\circ$. Il punto interrogativo in $B$ è sull'angolo $6$, quindi vale $115^\circ$. Mai può restare a casa.
:::

::: example ex:apl-parallel-equations (Equazioni su rette parallele)
Una trasversale taglia due rette parallele. Trova $x$ in ogni caso.

(a) Due angoli corrispondenti sono $(2x + 15)^\circ$ e $(3x - 20)^\circ$. Sono uguali per il fatto fondamentale: $2x + 15 = 3x - 20$. Togli $2x$ da entrambi i membri e aggiungi $20$: $35 = x$. Entrambi gli angoli valgono $85^\circ$.

(b) Due angoli coniugati interni sono $(x + 40)^\circ$ e $(2x + 20)^\circ$. Danno $180^\circ$ per il @thm:apl-co-interior: $(x + 40) + (2x + 20) = 180$. Allora $3x + 60 = 180$, $3x = 120$ e $x = 40$. Gli angoli valgono $80^\circ$ e $100^\circ$.
:::

::: pitfall pit:apl-co-interior-equal (Gli angoli coniugati interni non sono uguali)
Nell'@ex:apl-parallel-equations (b), uno studente scrive $x + 40 = 2x + 20$ e ottiene $x = 20$. Allora entrambi gli angoli valgono $60^\circ$ e la loro somma è $120^\circ$, non $180^\circ$. Gli angoli coniugati interni sono uguali solo quando entrambi sono angoli retti. Identifica prima la coppia, poi scegli il fatto: uguali per gli angoli corrispondenti e alterni interni, somma di $180^\circ$ per gli angoli coniugati interni.
:::

::: check chk:apl-parallel-angles
1. Una trasversale taglia due rette parallele e uno degli otto angoli è $112^\circ$. Quali sono le misure degli altri sette?
2. Due angoli alterni interni su rette parallele sono $(5x - 12)^\circ$ e $(3x + 20)^\circ$. Trova $x$ e l'angolo.
3. Due angoli coniugati interni su rette parallele sono $x^\circ$ e $(x + 30)^\circ$. Trova entrambi gli angoli.
4. Ben dice che il fatto fondamentale si ricava anche dal @thm:apl-alternate. Mostra come. Dimostra che gli angoli corrispondenti su rette parallele sono uguali, a partire dal @thm:apl-alternate e dal @thm:apl-vertically-opposite.
:::
