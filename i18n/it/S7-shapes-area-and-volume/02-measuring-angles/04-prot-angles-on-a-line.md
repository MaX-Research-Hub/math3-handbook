---
title: Angoli su una retta e attorno a un punto
source: content/S7-shapes-area-and-volume/02-measuring-angles/04-prot-angles-on-a-line.md
source_hash: "eb7f6ef7"
translator: agent
reviewed_by: ""
---

A volte puoi trovare un angolo senza goniometro. Usi gli angoli che conosci, e fai addizioni o sottrazioni. In questa sezione trovi tre proprietà che ti aiutano.

## Angoli su una retta

Guarda la @fig:prot-on-a-line (a). Una semiretta parte da un punto di una retta. Divide l'angolo piatto in due angoli, $50^\circ$ e $130^\circ$. Insieme formano $50 + 130 = 180$ gradi.

::: figure fig:prot-on-a-line {fig=s7-prot-on-a-line width=1}
(a) Una semiretta che parte da un punto di una retta forma due angoli, e $50^\circ + 130^\circ = 180^\circ$. (b) Due semirette formano tre angoli: $40^\circ$, $75^\circ$ e un angolo sconosciuto.
:::

::: proposition prop:prot-on-a-line (Angoli su una retta)
Diverse semirette partono da un punto di una retta, tutte dalla stessa parte. Gli angoli tra loro riempiono l'angolo piatto. Allora questi angoli hanno somma $180^\circ$.
:::

::: proof (Perché funziona)
Gli angoli riempiono l'angolo piatto senza spazi vuoti e senza sovrapposizioni. Quindi insieme formano la stessa rotazione dell'angolo piatto. Un angolo piatto è mezzo giro, e mezzo giro è $180^\circ$.
:::

::: example ex:prot-third-angle (Il terzo angolo su una retta)
Nella @fig:prot-on-a-line (b), due dei tre angoli sono $40^\circ$ e $75^\circ$. Insieme formano $40 + 75 = 115$ gradi. I tre angoli formano $180^\circ$, quindi il terzo angolo è $180 - 115 = 65$ gradi. Controlla con il goniometro: anche lì leggi $65^\circ$.
:::

## Angoli attorno a un punto

Ora disegna alcune semirette che partono da un punto in tutte le direzioni, come nella @fig:prot-around. Gli angoli tra loro compiono un giro completo.

::: figure fig:prot-around {fig=s7-prot-around width=0.55}
Quattro semirette che partono da un punto formano quattro angoli: $100^\circ$, $70^\circ$, $80^\circ$ e un angolo sconosciuto.
:::

::: proposition prop:prot-around-point (Angoli attorno a un punto)
Diverse semirette partono da un punto. Gli angoli tra loro, uno dopo l'altro, compiono un giro completo attorno al punto. Allora questi angoli hanno somma $360^\circ$.
:::

::: proof (Perché funziona)
Gli angoli riempiono il giro completo senza spazi vuoti e senza sovrapposizioni. Un giro completo è $360^\circ$.
:::

::: example ex:prot-around (Il quarto angolo)
Nella @fig:prot-around tre angoli sono $100^\circ$, $70^\circ$ e $80^\circ$. Formano $100 + 70 + 80 = 250$ gradi. Quindi il quarto angolo è $360 - 250 = 110$ gradi. È ottuso e nella figura sembra ottuso, quindi la risposta ha senso.
:::

::: pitfall pit:prot-180-or-360 (180 o 360?)
Ben usa 180 per gli angoli attorno a un punto e ottiene come quarto angolo $180 - 250$, che è minore di 0. Chiediti prima: gli angoli riempiono mezzo giro o un giro completo? Gli angoli da una parte di una retta riempiono mezzo giro, $180^\circ$. Gli angoli che compiono un giro completo attorno a un punto riempiono un giro intero, $360^\circ$.
:::

## Angoli opposti

Apri un paio di forbici. Le due lame si incrociano come due rette e formano quattro angoli attorno alla vite. La @fig:prot-opposite mostra due rette che si incrociano. Gli angoli a e c stanno uno di fronte all'altro. Lo stesso vale per b e d. Due angoli così si chiamano angoli opposti al vertice, o più in breve angoli opposti.

::: figure fig:prot-opposite {fig=s7-prot-opposite width=0.6}
Due rette si incrociano e formano quattro angoli a, b, c e d. L'angolo a è opposto a c, e b è opposto a d.
:::

::: proposition prop:prot-opposite (Gli angoli opposti sono uguali)
Due rette si incrociano in un punto. Allora gli angoli opposti sono uguali: $a = c$ e $b = d$.
:::

::: proof (Perché funziona)
Gli angoli a e b sono affiancati su una retta, quindi $a + b = 180^\circ$. Gli angoli b e c sono affiancati sull'altra retta, quindi $b + c = 180^\circ$. Quindi sia a sia c sono ciò che manca a b per arrivare a $180^\circ$. Sono entrambi $180^\circ - b$, quindi $a = c$. Allo stesso modo, $b$ e $d$ sono entrambi $180^\circ - c$, quindi $b = d$.
:::

::: example ex:prot-scissors (Le forbici)
Lan apre le sue forbici in modo che le lame formino un angolo di $40^\circ$. Allora l'angolo opposto, tra i manici, è anche lui di $40^\circ$. Gli altri due angoli sono ciascuno di $180 - 40 = 140$ gradi. Controlla: $40 + 140 + 40 + 140 = 360$, come deve essere per gli angoli attorno a un punto.
:::

::: check chk:prot-line
1. Due angoli sono affiancati su una retta. Uno è $72^\circ$. Quanto è grande l'altro?
2. Tre angoli attorno a un punto sono $90^\circ$, $90^\circ$ e $135^\circ$. Quanto è grande il quarto?
3. Due rette si incrociano. Uno dei quattro angoli è $25^\circ$. Quanto sono grandi gli altri tre?
:::
