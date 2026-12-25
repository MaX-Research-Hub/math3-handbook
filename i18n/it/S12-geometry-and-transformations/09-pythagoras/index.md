---
title: Il teorema di Pitagora
source: content/S12-geometry-and-transformations/09-pythagoras/index.md
source_hash: "504c3ddc"
translator: agent
reviewed_by: ""
---

Un parco ha la forma di un rettangolo, lungo 40 m e largo 30 m. Un sentiero corre lungo due dei suoi lati, dal cancello $A$ al cancello $C$, come nella @fig:pyth-opening. Il percorso lungo il sentiero è di $40 + 30 = 70$ m. Molti però attraversano il prato in linea retta. Quanto è lungo questo percorso diretto? 50 m, 60 m o un'altra lunghezza?

::: figure fig:pyth-opening {fig=s12-pyth-opening width=0.55}
Un parco di 40 m per 30 m. Il sentiero corre lungo il lato in basso e sale lungo quello a destra, 70 m in tutto. La linea tratteggiata che attraversa il prato da $A$ a $C$ ha una lunghezza incognita.
:::

Potresti disegnare il parco in scala e misurare la diagonale. Un disegno dà circa 50 m, ma un disegno non può dirci se la lunghezza è esattamente 50 m. In questo capitolo dimostri una regola che dà la lunghezza esatta a partire dai due lati. La regola è il teorema di Pitagora, uno dei teoremi più antichi della geometria. Mette in relazione i quadrati del Capitolo 7 con i triangoli rettangoli di S7.

::: note {for=teachers}
Il capitolo dimostra il teorema di Pitagora con quattro copie di un triangolo rettangolo in un quadrato, una dimostrazione che si può ritagliare dalla carta. Poi verifica che la figura interna è un quadrato, usando la somma degli angoli di un triangolo; molti libri omettono questo passo. L'inverso è dimostrato con il criterio LLL, e il criterio per gli angoli acuti e ottusi con due applicazioni del teorema. Due errori sono comuni: usare la regola in un triangolo senza angolo retto, e scrivere $\sqrt{a^2 + b^2}$ come $a + b$. A ciascuno è dedicato un riquadro. Kodaira [@kodaira1992b] colloca il teorema nel volume per la terza media del corso giapponese.
:::

## Obiettivi

Dopo questo capitolo saprai:

- nominare i cateti e l'ipotenusa di un triangolo rettangolo, anche quando il triangolo è ruotato;
- trovare l'area di un quadrato inclinato su carta a quadretti;
- enunciare e dimostrare il teorema di Pitagora, e spiegare ogni passo della dimostrazione;
- trovare il terzo lato di un triangolo rettangolo a partire dagli altri due, e dare la risposta esatta con una radice;
- stabilire dai tre lati se un triangolo ha un angolo retto, un angolo ottuso o solo angoli acuti;
- costruire terne pitagoriche, e disegnare $\sqrt{n}$ come lunghezza per ogni numero intero $n$.

## Prima di cominciare

Ti servono i [[right-triangle|triangoli rettangoli]] e l'[[area|area]] di un rettangolo e di un triangolo da S7. Un triangolo rettangolo con cateti $a$ e $b$ è la metà di un rettangolo di $a$ per $b$, quindi la sua area è $\frac{1}{2}ab$. Ti servono i [[square-number|quadrati perfetti]] e la [[square-root|radice quadrata]] dal Capitolo 7 (@sec:sqr-roots). Per il @thm:sqr-one-root, due lunghezze con lo stesso quadrato sono uguali. Il Capitolo 8 ha mostrato che alcune radici, come $\sqrt{2}$, non sono frazioni (@thm:irr-root-two). Dal Capitolo 2 ti serve la [[angle-sum-of-triangle|somma degli angoli di un triangolo]], $180^\circ$ (@thm:asum-triangle-sum). Dal Capitolo 5 ti serve il criterio LLL (@thm:cng-sss): due triangoli con gli stessi tre lati sono congruenti.
