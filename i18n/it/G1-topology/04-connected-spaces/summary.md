---
title: Riepilogo
source: content/G1-topology/04-connected-spaces/summary.md
source_hash: "59be003c"
translator: agent
reviewed_by: ""
---

- Uno spazio è connesso quando non è l'unione di due aperti disgiunti e non vuoti (@def:tcon-connected). In modo equivalente, i suoi unici insiemi clopen sono $\varnothing$ e lo spazio stesso, e ogni applicazione continua in $\{ 0, 1 \}$ è costante (@prop:tcon-clopen).
- Le applicazioni continue mandano insiemi connessi in insiemi connessi (@thm:tcon-image). Insiemi connessi con un punto in comune o disposti a catena hanno unione connessa (@thm:tcon-union), e ogni insieme compreso tra un insieme connesso e la sua chiusura è connesso (@thm:tcon-closure). I quozienti di spazi connessi sono connessi.
- Ogni prodotto di spazi connessi è connesso nella topologia prodotto (@thm:tcon-products). Lo spazio $\mathbb{R}^\omega$ nella topologia box non è connesso (@prop:tcon-box).
- Le componenti sono i più grandi insiemi connessi (@def:tcon-component). Sono chiuse e formano una partizione dello spazio (@prop:tcon-components-partition). Le quasi-componenti sono intersezioni di insiemi clopen (@def:tcon-quasi-component), e ogni componente è contenuta in una quasi-componente, talvolta come sottoinsieme proprio (@prop:tcon-quasi).
- Uno spazio connesso per archi è connesso (@def:tcon-path-connected, @thm:tcon-paths). Le componenti per archi sono le classi della relazione «un cammino unisce $x$ a $y$» (@def:tcon-path-component). Lo spazio pettine è connesso per archi, mentre il pettine ridotto è connesso ma non connesso per archi (@prop:tcon-comb).
- La connessione locale e la connessione locale per archi richiedono intorni aperti connessi di ogni punto (@def:tcon-locally-connected, @def:tcon-locally-path-connected). In uno spazio così, le componenti degli insiemi aperti sono aperte, e in uno spazio localmente connesso per archi coincidono con le componenti per archi (@thm:tcon-open-path-connected).
- I punti di taglio e le componenti che restano dopo aver tolto dei punti distinguono gli spazi tra loro. Nessun insieme aperto non vuoto di $\mathbb{R}$ è omeomorfo a un insieme aperto di $\mathbb{R}^n$ con $n \ge 2$ (@prop:tcon-r-r2).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $C(x)$ | la componente di $x$ | @sec:tcon-components |
| $Q(x)$ | la quasi-componente di $x$ | @sec:tcon-components |
| $x \simeq y$ | un cammino unisce $x$ a $y$ | @sec:tcon-paths |
