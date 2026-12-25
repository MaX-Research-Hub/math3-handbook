---
title: Tutto intorno
source: content/S7-shapes-area-and-volume/05-perimeter/01-perim-around.md
source_hash: "543d30f4"
translator: agent
reviewed_by: ""
---

Metti il dito su un vertice di questa pagina. Fallo scorrere lungo il bordo della pagina, tutto intorno, finché torna al vertice. Il dito ha percorso i quattro lati della pagina. La lunghezza di quel percorso è il perimetro della pagina.

## La lunghezza intorno a una figura

Il **perimetro** di una figura piana è la lunghezza del suo bordo, tutto intorno. Per trovarlo, parti da un punto del bordo, fai il giro della figura una volta e torna al punto di partenza. La lunghezza del percorso è il perimetro.

Il perimetro è una [[length|lunghezza]]. Quindi lo misuriamo in centimetri, in metri o in millimetri, come qualsiasi altra lunghezza. La parola viene dal greco: «peri» significa «intorno» e «metro» significa «misura».

Quando la figura è un [[polygon|poligono]], il suo bordo è formato da lati diritti. Il percorso intorno passa su ogni lato una volta. Quindi il perimetro di un poligono è la somma delle lunghezze dei suoi lati.

La @fig:perim-walk mostra una formica che cammina intorno a due figure. Parte dal punto e segue le frecce.

::: figure fig:perim-walk {fig=s7-perim-walk width=0.85}
Una formica cammina intorno a due figure: parte dal punto e segue le frecce. (a) Un triangolo con lati di 4 cm, 5 cm e 3 cm. (b) Una figura a forma di casa con lati di 4 cm, 2 cm, 2.5 cm, 2.5 cm e 2 cm.
:::

::: example ex:perim-triangle (Intorno a un triangolo)
Il triangolo nella @fig:perim-walk ha lati di 4 cm, 5 cm e 3 cm. La formica cammina per 4 cm lungo la base, poi 5 cm lungo il lato lungo, poi 3 cm fino al punto di partenza. Quindi il perimetro è $4 + 5 + 3 = 12$ cm.
:::

::: example ex:perim-house (Intorno a una casa)
La figura a forma di casa ha cinque lati: 4 cm, 2 cm, 2.5 cm, 2.5 cm e 2 cm. Sommali nell'ordine del percorso. I due lati del tetto sono di 2.5 cm ciascuno, e insieme fanno 5 cm, e gli altri tre lati fanno $4 + 2 + 2 = 8$ cm. Quindi il perimetro è $5 + 8 = 13$ cm.
:::

::: pitfall pit:perim-forgot-side (Un lato dimenticato)
Lan calcola il perimetro della figura a forma di casa. Fa $4 + 2 + 2.5 + 2.5 = 11$ cm. Ha dimenticato il lato sinistro di 2 cm, perché non ha segnato il punto di partenza. Metti un puntino all'inizio, come fa la formica. Segna ogni lato con una spunta quando lo aggiungi, e fermati quando torni al puntino. Il perimetro è 13 cm.
:::

## Figure curve e uno spago

Una foglia non ha lati diritti, quindi non puoi sommare i lati con un righello. Ma uno spago si può piegare. Appoggia lo spago lungo il bordo della foglia, dalla punta, tutto intorno, fino a tornare alla punta. Tieni lo spago con le dita nel punto dove incontra l'inizio. Poi tira lo spago diritto e appoggialo lungo un righello. Guarda la @fig:perim-string.

::: figure fig:perim-string {fig=s7-perim-string width=0.85}
(a) Uno spago, tratteggiato nel disegno, va tutto intorno a una foglia, dal punto fino a tornare al punto. (b) Lo stesso spago tirato diritto sopra un righello. Arriva alla tacca di 17 cm.
:::

Lo spago è lungo quanto il bordo della foglia. Arriva alla tacca di 17 cm, quindi il perimetro della foglia è circa 17 cm. Diciamo «circa», perché lo spago non segue il bordo proprio dappertutto.

Puoi misurare il perimetro di un piatto, di una moneta o di una lattina nello stesso modo. Il perimetro di un cerchio ha un nome tutto suo, la [[circumference>|circonferenza]], e nel Capitolo 8 trovi una regola per calcolarlo.

## Perimetro su carta quadrettata

Su carta quadrettata con quadratini di 1 cm, ogni lato di un quadratino è lungo 1 cm. Quindi quando una figura segue le linee della carta, puoi contare il suo perimetro. Conta i bordi dei quadratini che stanno sul contorno della figura: ogni bordo è un centimetro. Guarda la @fig:perim-edges (a).

::: figure fig:perim-edges {fig=s7-perim-edges width=0.9}
Un rettangolo di 4 per 3 quadratini su carta quadrettata con quadratini di 1 cm. (a) I 14 bordi lungo il contorno, numerati da 1 a 14. (b) Ben numera invece i 10 quadratini lungo il bordo.
:::

::: example ex:perim-count-edges (Conta i bordi)
Il rettangolo nella @fig:perim-edges (a) è lungo 4 quadratini e alto 3 quadratini. Parti dal vertice in basso a sinistra e cammina intorno. Ci sono 4 bordi lungo la base, 3 lungo il lato destro, 4 lungo il lato superiore e 3 lungo il lato sinistro. Quindi il perimetro è $4 + 3 + 4 + 3 = 14$ cm.
:::

::: pitfall pit:perim-count-squares (Conta i bordi, non i quadratini)
Ben conta i quadratini lungo il bordo del rettangolo, come nella @fig:perim-edges (b), e ottiene 10. Ma un perimetro è una lunghezza, quindi contiamo lunghezze di 1 cm, non quadratini. Un quadratino in un angolo ha due bordi sul contorno, uno per parte. Ben ha contato ogni quadratino d'angolo una volta sola, così gli mancano 4 bordi: $10 + 4 = 14$.
:::

::: check chk:perim-around
1. Un triangolo ha lati di 6 cm, 8 cm e 10 cm. Qual è il suo perimetro?
2. Una figura ha cinque lati: 3 cm, 4.5 cm, 2 cm, 3 cm e 1.5 cm. Qual è il suo perimetro?
3. Su carta quadrettata con quadratini di 1 cm, un rettangolo è lungo 5 quadratini e alto 2 quadratini. Conta il suo perimetro.
4. Una lattina tonda non ha lati diritti. Trova due modi per misurarne il perimetro.
:::
