---
title: Tracciare una retta di tendenza
source: content/S14-linear-functions/09-trend-lines/02-trd-line.md
source_hash: "1351da97"
translator: agent
reviewed_by: ""
---

I punti di braccia e altezze si trovano vicino a una retta, ma nessuna retta passa per tutti loro. Vogliamo una retta che segua il disegno dei punti. Persone diverse possono tracciare a occhio rette leggermente diverse. In questa sezione spieghiamo che cosa è una buona retta e diamo un metodo che produce sempre la stessa retta.

## Retta di tendenza

::: definition def:trd-line (Retta di tendenza) {lean="none: a line drawn to follow the pattern of the points of a scatter plot, judged by eye or by a method"}
Una **retta di tendenza** di un grafico a dispersione è una retta che segue il disegno dei suoi punti. Passa in mezzo alla nuvola dei punti, con circa lo stesso numero di punti sopra e sotto.
:::

Una retta di tendenza è una retta, quindi ha un'equazione $y = mx + b$. La sua pendenza ci dice quanto rapidamente $y$ cresce al crescere di $x$ secondo il disegno dei punti. La sua equazione trasforma il disegno in una regola con cui possiamo calcolare.

## Il metodo dei due gruppi

1. Ordina i punti per $x$ e dividili in un gruppo di sinistra e un gruppo di destra con lo stesso numero di punti.
2. Trova il punto delle medie di ciascun gruppo.
3. Traccia la retta per questi due punti e trova la sua equazione come nel Capitolo 4.

::: proposition prop:trd-groups (La retta dei due gruppi)
Consideriamo $2k$ punti divisi in due gruppi di $k$ punti ciascuno. Siano $A = (p_1, q_1)$ e $B = (p_2, q_2)$ i punti delle medie dei gruppi, con $p_1 \neq p_2$. Allora la retta per $A$ e $B$ passa per il punto delle medie di tutti i $2k$ punti.
:::

::: proof
I primi numeri del primo gruppo hanno somma $kp_1$, e quelli del secondo gruppo hanno somma $kp_2$. Quindi la media di tutti i primi numeri è $p = \frac{kp_1 + kp_2}{2k} = \frac{p_1 + p_2}{2}$. Allo stesso modo, $q = \frac{q_1 + q_2}{2}$.

La retta per $A$ e $B$ ha pendenza $m = \frac{q_2 - q_1}{p_2 - p_1}$ e equazione $y = q_1 + m(x - p_1)$. Per $x = p$ si ottiene
$$q_1 + m \times \frac{p_2 - p_1}{2} = q_1 + \frac{q_2 - q_1}{2} = \frac{q_1 + q_2}{2} = q.$$
Quindi il punto $(p, q)$ sta sulla retta.
:::

Il punto delle medie è il punto medio tra $A$ e $B$. La @fig:trd-groups mostra il metodo per gli otto studenti.

::: figure fig:trd-groups {fig=s14-trd-groups width=0.6}
Il gruppo di sinistra, di quattro studenti, ha punto delle medie $A = (156, 156)$ e il gruppo di destra ha $B = (168, 168)$. La retta di tendenza per $A$ e $B$ è $y = x$. Passa per il punto delle medie di tutti gli otto studenti, $M = (162, 162)$.
:::

::: example ex:trd-groups (Apertura delle braccia e altezza)
Trova una retta di tendenza per gli otto studenti con il metodo dei due gruppi.

Passo 1. Il gruppo di sinistra ha aperture delle braccia 150, 154, 158 e 162. Il gruppo di destra ha 164, 166, 168 e 174.

Passo 2. Nel gruppo di sinistra la somma delle aperture è 624, e quella delle altezze è $152 + 154 + 160 + 158 = 624$. Quindi $A = (156, 156)$. Nel gruppo di destra la somma delle aperture è 672, e quella delle altezze è $163 + 170 + 166 + 173 = 672$. Quindi $B = (168, 168)$.

Passo 3. La pendenza è $\frac{168 - 156}{168 - 156} = 1$ e la retta è $y = 156 + 1 \times (x - 156)$, cioè $y = x$.

La retta di tendenza dice che l'altezza è circa uguale all'apertura delle braccia. Per la @prop:trd-groups passa per $(162, 162)$. Tre punti stanno sopra, quattro stanno sotto e uno sta sulla retta.
:::

::: example ex:trd-bad-line (Un controesempio: una retta per due punti a un'estremità)
Tuan traccia la retta per i due punti più a sinistra, $(150, 152)$ e $(154, 154)$. La sua pendenza è $\frac{2}{4} = \frac{1}{2}$ e la sua equazione è $y = \frac{1}{2}x + 77$. Per $x = 174$ dà 164, ma lo studente più alto è di 173 cm. Degli altri sei punti, cinque stanno sopra questa retta e uno sta sulla retta. La retta passa per due dei punti, ma non segue il disegno dei punti, quindi non è una retta di tendenza.
:::

::: pitfall pit:trd-origin (Non per l'origine)
Mai traccia la sua retta di tendenza dal punto $(0, 0)$, come se ogni retta partisse da lì. Ma i dati sono vicino a $x = 160$, lontani da 0, e la retta deve seguire i punti là dove si trovano. Una retta di tendenza non deve per forza passare per l'origine. La sua intercetta $b$ si ricava dai dati, con il metodo dei due gruppi.
:::

::: check chk:trd-line
1. Trova la retta di tendenza dei punti $(1, 2)$, $(2, 4)$, $(3, 3)$, $(4, 6)$, $(5, 6)$ e $(6, 9)$ con il metodo dei due gruppi.
2. Verifica che la tua retta del Punto 1 passi per il punto delle medie dei sei punti.
3. Lan traccia una retta con tutti e otto i punti degli studenti sopra di essa. È una retta di tendenza? Spiega perché.
4. I due gruppi di una serie di dati hanno punti delle medie $(2, 10)$ e $(8, 4)$. Trova la retta di tendenza e usala per stimare $y$ a $x = 5$.
:::
