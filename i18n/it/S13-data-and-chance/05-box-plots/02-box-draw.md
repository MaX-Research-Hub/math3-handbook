---
title: Disegnare un diagramma a scatola
source: content/S13-data-and-chance/05-box-plots/02-box-draw.md
source_hash: "678b879f"
translator: agent
reviewed_by: ""
---

Un elenco di cinque numeri è breve, ma un'immagine si legge più in fretta. Disegniamo la sintesi a cinque numeri sopra una scala, come nella @fig:box-build. La metà centrale dei dati diventa una scatola, e il quarto inferiore e il quarto superiore diventano due linee.

::: figure fig:box-build {fig=s13-box-build width=1}
I libri letti da 11 alunni. Sotto: il diagramma a punti. Sopra: il diagramma a scatola sulla stessa scala, disegnato dalla sintesi a cinque numeri 2, 5, 8, 12, 21.
:::

## Scatola e baffi

::: definition def:box-plot (Diagramma a scatola) {lean="none: a school picture of the five-number summary above a scale"}
Un **diagramma a scatola** di dati quantitativi si disegna sopra una scala a partire dalla sintesi a cinque numeri. Una scatola va da $Q_1$ a $Q_3$, con una linea che la attraversa in corrispondenza della mediana. Due linee, i baffi, vanno dagli estremi della scatola al valore minimo e al valore massimo.
:::

Un diagramma a scatola si chiama anche diagramma a scatola e baffi, o box plot. Può stare lungo la scala, come in questo libro, oppure in verticale accanto a una scala.

::: example ex:box-draw (Disegnare il diagramma a scatola dei libri)
Disegna il diagramma a scatola dei libri dell'@ex:box-books.

Passo 1. La sintesi a cinque numeri è 2, 5, 8, 12, 21.

Passo 2. Disegna una scala che copra tutti i valori, da 0 a 24, con passi uguali.

Passo 3. Sopra la scala, disegna una scatola da 5 a 12, e una linea che attraversa la scatola a 8.

Passo 4. Disegna un baffo da 2 fino all'estremo sinistro della scatola, e un baffo dall'estremo destro della scatola fino a 21. Scrivi il nome della scala: libri letti in un anno.
:::

## Leggere un diagramma a scatola

Le quattro parti di un diagramma a scatola sono il baffo sinistro, le due parti della scatola e il baffo destro. Ogni parte contiene circa un quarto dei dati. La scatola contiene circa metà dei dati, la metà centrale. La sua lunghezza è lo scarto interquartile. Il diagramma intero, dall'estremo di un baffo all'estremo dell'altro, è lungo quanto il campo di variazione.

Le parti possono avere lunghezze diverse. Nella @fig:box-build il baffo destro, da 12 a 21, è più lungo del baffo sinistro, da 2 a 5. Entrambi i baffi rappresentano circa un quarto degli alunni. Il baffo lungo dice che i valori del quarto superiore sono sparsi, da 12 a 21 libri. Quello corto dice che i valori del quarto inferiore sono vicini tra loro. Un diagramma a scatola con la parte destra lunga mostra dati [[skewed-data|asimmetrici]] a destra.

::: example ex:box-not-bar (Un controesempio: una barra per la media)
Sam disegna una sola barra da 0 fino a 9.2, la media dei libri. Questa barra mostra il centro, ma non dice nulla sulla dispersione. Non mostra i quartili, il valore minimo né il valore massimo. È una barra per un solo numero, non un diagramma a scatola.
:::

Un diagramma a scatola è breve perché conserva solo cinque numeri. Il resto dei dati va perso. Quindi dati diversi possono dare la stessa immagine.

::: proposition prop:box-same-plot (Dati diversi, stesso diagramma a scatola)
Esistono due insiemi di dati diversi con lo stesso diagramma a scatola.
:::

::: proof
La @fig:box-same mostra due insiemi di dati di 11 valori. I dati A sono 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, e i dati B sono 0, 2, 2, 2, 2, 5, 8, 8, 8, 8, 10. Entrambi hanno il valore minimo 0, la mediana 5 al sesto posto e il valore massimo 10. La metà inferiore di A è 0, 1, 2, 3, 4, e la metà inferiore di B è 0, 2, 2, 2, 2, quindi entrambi hanno $Q_1 = 2$. La metà superiore di A è 6, 7, 8, 9, 10, e la metà superiore di B è 8, 8, 8, 8, 10, quindi entrambi hanno $Q_3 = 8$. Le sintesi a cinque numeri sono uguali, quindi i diagrammi a scatola sono uguali.
:::

::: figure fig:box-same {fig=s13-box-same width=1}
I dati A e i dati B hanno diagrammi a punti diversi, ma la stessa sintesi a cinque numeri 0, 2, 5, 8, 10, e quindi lo stesso diagramma a scatola.
:::

I dati A sono sparsi in modo uniforme, mentre i dati B si ammucchiano in due gruppi, a 2 e a 8. Il diagramma a scatola non può mostrarlo. Quando la forma conta, disegna anche un diagramma a punti o un istogramma.

::: pitfall pit:box-long-part (Una parte più lunga non contiene più valori)
Ben vede il baffo destro lungo dei libri e dice: «La maggior parte degli alunni legge tra 12 e 21 libri.» È sbagliato. Ognuna delle quattro parti contiene circa un quarto degli alunni, qualunque sia la sua lunghezza. Una parte lunga significa che i suoi valori sono sparsi, e una parte corta significa che sono raggruppati.
:::

::: check chk:box-plots
1. Un diagramma a scatola ha baffi da 12 a 20 e da 35 a 50, e una scatola da 20 a 35 con la mediana a 26. Scrivi la sintesi a cinque numeri e lo scarto interquartile.
2. Nel diagramma a scatola della domanda 1, circa quale frazione dei valori sta tra 12 e 20? Quale frazione sta tra 20 e 50?
3. Il baffo destro di un diagramma a scatola è lungo tre volte il baffo sinistro. Ci sono più valori nel baffo destro?
4. Puoi leggere la moda da un diagramma a scatola? Usa la @fig:box-same.
:::
