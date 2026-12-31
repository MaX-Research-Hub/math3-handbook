---
title: Esercizi
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/exercises.md
source_hash: "b626c5d3"
translator: agent
reviewed_by: ""
---

::: exercise exr:cgeo-corners-count {level=1}
(a) Dimostra che l'inviluppo convesso di tre o più punti in posizione generale ha almeno tre vertici. (b) Per ogni $m$ da 3 a 8, trova 8 punti in posizione generale il cui inviluppo ha esattamente $m$ vertici.
:::

::: exercise exr:cgeo-chain-run {level=1}
Esegui l'@alg:cgeo-hull sui sei punti $(0, 0)$, $(2, 3)$, $(3, 1)$, $(5, 4)$, $(6, 0)$, $(1, 6)$. Scrivi ogni punto tolto, con il punto che lo fa uscire, e l'inviluppo che si ottiene.
:::

::: exercise exr:cgeo-regions-six {level=1}
Sei rette sono in posizione generale. Quante regioni determinano, quante di esse sono limitate e quante sono illimitate? Verifica che una settima retta in posizione generale aggiunge 7 regioni, e trova quante di queste sono limitate.
:::

::: exercise exr:cgeo-pick-check {level=1}
Il poligono a vertici interi a forma di L ha vertici $(0, 0)$, $(5, 0)$, $(5, 2)$, $(2, 2)$, $(2, 5)$ e $(0, 5)$. Conta $B$ e $I$, e verifica l'@eq:cgeo-pick con l'area che trovi usando due rettangoli.
:::

::: exercise exr:cgeo-visible-count {level=1}
Quanti dei 36 punti $(a, b)$ con $1 \le a, b \le 6$ sono visibili dall'origine? Elenca i punti nascosti con $a = 6$ e per ciascuno indica il punto visibile che lo nasconde.
:::

::: exercise exr:cgeo-comb-small {level=1}
(a) Dimostra che una guardia può sorvegliare qualsiasi poligono con 4 o 5 vertici. (b) Disegna un poligono con 6 vertici che richiede due guardie, e spiega perché una non basta.
:::

::: exercise exr:cgeo-convex-count {level=2}
Siano $n \ge 5$ punti in posizione generale. Dimostra che almeno $\binom{n}{5} / (n - 4)$ dei loro sottoinsiemi di 4 punti sono in posizione convessa. (Usa la @prop:php-klein per ogni insieme di cinque punti, e conta quante volte un insieme di quattro viene contato.)
:::

::: exercise exr:cgeo-two-colour-regions {level=2}
Un numero finito di rette è tracciato nel piano, in posizione qualsiasi. Dimostra che le regioni possono essere colorate con due colori in modo che due regioni con un lato comune di lunghezza positiva ricevano colori diversi. (Assegna a ogni retta una direzione, e conta le rette che hanno la regione alla loro sinistra.)
:::

::: exercise exr:cgeo-halving-count {level=2}
Sia $n$ pari, e prendi $n$ punti in posizione generale. Una **retta dimezzante** è una retta passante per due dei punti con $(n - 2)/2$ punti su ciascun lato. Dimostra che ogni punto appartiene a una retta dimezzante, e deduci che ci sono almeno $n/2$ rette dimezzanti.
:::

::: exercise exr:cgeo-windmill-hull {level=2}
Sia $P$ un vertice dell'inviluppo di $S$. Avvia un mulino a vento con una retta passante per $P$ che ha tutti gli altri punti di $S$ alla sua destra. (a) Dimostra che la retta non ha alcun punto alla sua sinistra ogni volta che passa per un solo punto. (b) Dimostra che i perni sono esattamente i vertici dell'inviluppo. (c) Deduci che questo avvio non funziona quando qualche punto di $S$ sta nell'interno dell'inviluppo.
:::

::: exercise exr:cgeo-angles {level=2}
Dimostra che ogni poligono ha almeno tre vertici ai quali il suo angolo è minore di $180°$. Dai due dimostrazioni: una con la somma degli angoli dopo il @thm:cgeo-triangulation, e una con l'inviluppo convesso dei vertici.
:::

::: exercise exr:cgeo-two-ears {level=2}
Un **orecchio** di una triangolazione è un triangolo con due dei suoi lati sul bordo del poligono. Dimostra che ogni triangolazione di un poligono con $n \ge 4$ vertici ha almeno due orecchi. (Conta i lati del poligono, e vedi quanti ne può contenere ciascun triangolo.)
:::

::: exercise exr:cgeo-pick-equilateral {level=2}
Dimostra che nessun triangolo equilatero ha tutti e tre i vertici in punti a coordinate intere. (Confronta l'area data dall'@eq:cgeo-pick con l'area $\frac{\sqrt{3}}{4} s^2$, dove $s^2$ è un intero.)
:::

::: exercise exr:cgeo-isosceles-small {level=2}
Usa il linguaggio della @prop:cgeo-isosceles per l'ottagono regolare, $m = 4$. (a) Quali terne di archi danno triangoli iso-buoni? (b) Trova una suddivisione con 4 triangoli iso-buoni che usa un triangolo con archi $3, 3, 2$. (c) Trova una suddivisione con 4 triangoli iso-buoni che non ne usa nessuno.
:::

::: exercise exr:cgeo-pick-cases {level=2}
Completa il Passo 3 della dimostrazione del @thm:cgeo-pick. (a) Dimostra che qualche vertice di un triangolo a vertici interi $T$ è un vertice del più piccolo rettangolo con lati sulle linee della griglia che contiene $T$. (b) Elenca i modi in cui $T$ può stare in questo rettangolo. In ogni caso scrivi il rettangolo come $T$ insieme a triangoli rettangoli con cateti sulle linee della griglia e al più un rettangolo più piccolo. (c) Deduci la formula di Pick per $T$ in ogni caso.
:::

::: exercise exr:cgeo-windmill-code {level=2 compute=true}
Usa la funzione `Windmill` di examples/D11/hull. Prendi 100 insiemi casuali di 8 punti in posizione generale. Per ogni insieme e ogni conteggio $k$ da 0 a 7, avvia il mulino a vento con $k$ punti a sinistra, e registra se tutti gli 8 punti sono perni entro un giro completo. Quali valori di $k$ funzionano per ogni insieme? Spiega la risposta con il @lem:cgeo-turn.
:::

::: exercise exr:cgeo-hull-code {level=2 compute=true}
Usa la funzione `Hull` di examples/D11/hull. Prendi $n$ punti casuali con coordinate in $\{0, 1, \dots, 10^6\}$ per $n = 10, 100, 1000, 10\,000, 100\,000$, e trova il numero medio di vertici su 20 insiemi per ogni $n$. Come cambia la media quando $n$ cresce di dieci volte?
:::

::: exercise exr:cgeo-chain-proof {level=3}
Dimostra che l'@alg:cgeo-hull è corretto per punti in posizione generale. Usa l'induzione sul numero di punti letti. Dimostra che la catena inferiore, dopo il $j$-esimo punto, elenca i vertici della parte inferiore dell'inviluppo dei primi $j$ punti, e fai lo stesso per la catena superiore.
:::

::: exercise exr:cgeo-lattice-pentagon {level=3}
Dimostra che ogni pentagono a vertici interi convesso ha un punto a coordinate intere al suo interno.
:::

::: exercise exr:cgeo-circle-three {level=3}
Siano dati $2n + 3$ punti, a tre a tre non allineati e a quattro a quattro non sulla stessa circonferenza. Dimostra che qualche circonferenza passante per tre dei punti ha esattamente $n$ dei punti al suo interno e $n$ all'esterno.
:::

::: exercise exr:cgeo-lines-triangles {level=3}
Siano $n \ge 3$ rette in posizione generale. Dimostra che ogni retta è un lato di almeno una regione che è un triangolo, e deduci che almeno $n/3$ regioni sono triangoli.
:::

::: exercise exr:cgeo-pentagon-nine {level=4 source=kalbfleisch1970}
Dimostra che ogni insieme di 9 punti in posizione generale contiene 5 punti in posizione convessa, e trova 8 punti in posizione generale senza 5 punti in posizione convessa. E. Makai dimostrò il primo enunciato; J. D. Kalbfleisch, J. G. Kalbfleisch e R. G. Stanton pubblicarono una dimostrazione nel 1970.
:::

::: exercise exr:cgeo-reeve {level=4 source=reeve1957}
Per un intero $r \ge 1$, sia $T_r$ il tetraedro con vertici $(0, 0, 0)$, $(1, 0, 0)$, $(0, 1, 0)$ e $(1, 1, r)$. Dimostra che $T_r$ non ha punti a coordinate intere oltre ai suoi vertici e che il suo volume è $r/6$. Deduci che il volume di un poliedro a vertici interi non è una funzione del suo numero di punti a coordinate intere interni e sul bordo. Questi tetraedri sono dovuti a J. E. Reeve.
:::

## Approfondimenti

- Diverse dimostrazioni di questo capitolo contano i punti sui due lati di una retta e osservano il conteggio mentre la retta si muove. Discuti con un amico di quali dimostrazioni si tratta, e di che cosa fa le veci della retta nel teorema di Pick.
- Insegna il teorema della galleria d'arte agli amici con un poligono di carta. Fai loro triangolare il poligono e colorare i vertici, poi metti monete sui vertici della classe di colore più piccola come guardie.
- Un piccolo progetto: estendi il programma examples/D11/hull per disegnare il mulino a vento come testo, passo per passo, e per contare quante volte ogni punto è un perno durante dieci giri completi.
