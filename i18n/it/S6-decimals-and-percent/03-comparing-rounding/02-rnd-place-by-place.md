---
title: Confronta cifra per cifra
source: content/S6-decimals-and-percent/03-comparing-rounding/02-rnd-place-by-place.md
source_hash: "065983bc"
translator: agent
reviewed_by: ""
---

Quale zucca è più pesante, quella di Lan da 2.3 kg o quella di Ben da 2.25 kg? Entrambi i numeri hanno 2 unità. Quindi confrontiamo le parti dopo la virgola: 0.3 e 0.25.

## Confronta con un disegno

Guarda la @fig:rnd-squares-compare. In (a), 0.3 sono 3 colonne intere del quadrato da cento. In (b), 0.25 sono 2 colonne intere e 5 caselle della terza colonna. 3 colonne intere sono più di 2 colonne intere e una parte di colonna. Quindi $0.3 > 0.25$, e $2.3 > 2.25$. La zucca di Lan è più pesante della zucca di Ben.

::: figure fig:rnd-squares-compare {fig=s6-rnd-squares-compare width=0.75}
Due quadrati da cento. (a) 0.3: 3 colonne intere sono colorate. (b) 0.25: 2 colonne intere e 5 caselle sono colorate. La parte colorata di (a) è più grande.
:::

Possiamo anche contare le caselle. 0.3 sono 30 caselle, perché $0.3 = 0.30$. E 0.25 sono 25 caselle. 30 caselle sono più di 25 caselle.

## Allinea le posizioni

Un disegno richiede tempo, quindi usiamo la tabella del valore posizionale. Guarda la @fig:rnd-chart-compare. Le masse delle tre zucche sono nella tabella, con le virgole una sotto l'altra. Il 2.3 non ha centesimi, quindi riempiamo la sua posizione dei centesimi con uno 0, in grigio. Ora ogni numero ha due cifre decimali.

::: figure fig:rnd-chart-compare {fig=s6-rnd-chart-compare width=0.8}
Una tabella del valore posizionale con le masse 2.30 (Lan), 2.25 (Ben) e 2.08 (Kim). Lo 0 grigio riempie la posizione vuota dei centesimi di 2.3. Il riquadro evidenzia i decimi: la prima posizione da sinistra in cui le cifre non sono uguali.
:::

Leggi la tabella da sinistra. Le unità sono uguali: 2, 2 e 2. Nei decimi, le cifre sono 3, 2 e 0. Non sono uguali, quindi decidono i decimi: $2.30 > 2.25 > 2.08$. Non serve guardare i centesimi. La zucca di Lan è la più pesante, e la zucca di Kim è la più leggera.

::: proposition prop:rnd-first-difference (Confronta cifra per cifra)
Per confrontare due numeri decimali, scrivili con lo stesso numero di cifre decimali. Poi confronta cifra per cifra, da sinistra. Alla prima posizione in cui le cifre non sono uguali, il numero con la cifra più grande è il numero più grande.
:::

::: proof (Perché funziona)
Prendi 2.30 e 2.25. Entrambi hanno 2 cifre decimali, quindi tutti e due contano centesimi: 2.30 sono 230 centesimi, e 2.25 sono 225 centesimi. Ora confrontiamo due numeri naturali, 230 e 225, nella stessa unità. In S2, Capitolo 2, hai confrontato numeri naturali cifra per cifra da sinistra: la prima posizione in cui le cifre non sono uguali decide. Qui quella posizione è le decine di 230 e 225, che sono i decimi di 2.30 e 2.25. Quindi $230 > 225$, e $2.30 > 2.25$.
:::

::: example ex:rnd-whole-first (La parte intera viene prima)
Confronta 12.5 e 9.87. Allinea le virgole: 12.50 e 09.87. La prima posizione è le decine: 1 e 0. Quindi $12.5 > 9.87$. Il numero 9.87 ha più cifre dopo la virgola, ma ha meno unità.
:::

::: example ex:rnd-three-places (Confronta in millesimi)
Confronta 0.407 e 0.47. Scrivi $0.47 = 0.470$, così tutti e due hanno tre cifre decimali. Le unità sono 0 e 0, e i decimi sono 4 e 4. I centesimi sono 0 e 7, e $0 < 7$. Quindi $0.407 < 0.47$.
:::

::: pitfall pit:rnd-longer-larger (Più cifre non significa più grande)
Ben ha detto che $2.25 > 2.3$, perché $25 > 3$. Ha letto le cifre dopo la virgola come un numero naturale. Ma il 25 sono 25 centesimi, e il 3 sono 3 decimi. Per confrontarli, scrivi $2.3 = 2.30$. Allora 30 centesimi sono più di 25 centesimi.
:::

::: pitfall pit:rnd-shorter-larger (Meno cifre non significa più grande)
Kim dice che $0.4 > 0.45$, «perché 0.4 ha decimi, e i decimi sono più grandi dei centesimi». Ma anche 0.45 ha 4 decimi, e in più 5 centesimi. Scrivi $0.4 = 0.40$. Allora 40 centesimi sono meno di 45 centesimi, quindi $0.4 < 0.45$.
:::

::: check chk:rnd-compare
1. Scrivi $<$, $>$ o $=$ nella casella. (a) $0.7 \;\square\; 0.68$ (b) $3.05 \;\square\; 3.5$ (c) $1.20 \;\square\; 1.2$ (d) $0.099 \;\square\; 0.1$
2. Kim dice che $5.9 < 5.10$, perché $9 < 10$. Ha ragione? Spiega.
3. Quale sacco è più pesante, uno da 1.5 kg o uno da 1.45 kg?
:::
