---
title: Il grafico a torta
source: content/S8-patterns-rules-and-data/09-which-graph/01-wgr-pie.md
source_hash: "d4dc25e9"
translator: agent
reviewed_by: ""
---

Un **grafico a torta** è un cerchio diviso in fette, come una torta. Il cerchio intero è tutto il gruppo, e ogni fetta è una sua parte. Più grande è la parte, più grande è la fetta. La @fig:wgr-pie mostra di nuovo il grafico a torta della classe di Mai, con la frazione di ogni fetta.

::: figure fig:wgr-pie {fig=s8-wgr-pie width=0.5}
Il grafico a torta di come vengono a scuola i 24 bambini. Dentro ogni fetta c'è la frazione della classe, fuori c'è il numero di bambini.
:::

I bambini che vengono a piedi sono 12 su 24, cioè $\frac{12}{24} = \frac{1}{2}$ della classe. Quindi la loro fetta è metà del cerchio. La fetta dell'autobus è $\frac{6}{24} = \frac{1}{4}$, un quarto del cerchio. La fetta della macchina è $\frac{4}{24} = \frac{1}{6}$, e la fetta della bicicletta è $\frac{2}{24} = \frac{1}{12}$.

::: proposition prop:wgr-whole (Le fette fanno il tutto)
In un grafico a torta, le frazioni di tutte le fette sommate danno 1. I loro angoli sommati danno $360^\circ$, un giro completo.
:::

::: proof (Perché funziona)
Ogni bambino è in una fetta, e in una sola. Quindi i numeri delle fette sommati danno tutta la classe. Ogni frazione è il numero della fetta diviso per tutta la classe, quindi le frazioni sommate danno la classe divisa per sé stessa, che è 1. L'angolo di una fetta è la sua frazione del giro completo di $360^\circ$, quindi gli angoli sommati danno 1 giro completo.
:::

Controlla con la classe di Mai: $\frac{1}{2} + \frac{1}{4} + \frac{1}{6} + \frac{1}{12} = \frac{6}{12} + \frac{3}{12} + \frac{2}{12} + \frac{1}{12} = \frac{12}{12} = 1$.

::: example ex:wgr-read (Leggere un grafico a torta)
In un grafico a torta degli sport preferiti di 40 bambini, la fetta del nuoto è un quarto del cerchio. Un quarto di 40 è $40 \div 4 = 10$. Quindi 10 bambini hanno scelto il nuoto. Per leggere un numero da un grafico a torta, devi sapere quanto è il tutto.
:::

::: pitfall pit:wgr-two-wholes (Confrontare due torte con totali diversi)
Nella @fig:wgr-two-pies, la fetta del calcio della classe di Kim è metà del cerchio, e la fetta di tutta la scuola è solo un quarto. Ben dice: «Il calcio piace a più bambini nella classe di Kim.» Ma metà di 30 è 15, e un quarto di 400 è 100. Un grafico a torta mostra le parti, non le quantità. Prima di confrontare due grafici a torta, trova i numeri.
:::

::: figure fig:wgr-two-pies {fig=s8-wgr-two-pies width=0.72}
I bambini a cui piace di più il calcio: (a) 15 su 30 bambini della classe di Kim, (b) 100 su 400 bambini della scuola.
:::

::: check chk:wgr-pie
1. In un grafico a torta di 60 bambini, una fetta è un terzo del cerchio. Quanti bambini sono?
2. Un grafico a torta ha tre fette: $\frac{1}{2}$, $\frac{1}{3}$ e una terza. Che frazione è la terza fetta?
3. Un grafico a torta può avere le fette $\frac{1}{2}$, $\frac{1}{4}$ e $\frac{1}{2}$? Spiega.
:::
