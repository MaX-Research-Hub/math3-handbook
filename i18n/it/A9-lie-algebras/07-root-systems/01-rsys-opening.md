---
title: Quattro figure nel piano
source: content/A9-lie-algebras/07-root-systems/01-rsys-opening.md
source_hash: "26c515e1"
translator: agent
reviewed_by: ""
---

Guardiamo prima le figure e chiediamoci poi quali regole le governano.

## Radici che conosciamo

Nel Capitolo 6 le radici di tre algebre erano vettori in un piano.

- $\mathfrak{so}_4$ ha le quattro radici $\pm(\varepsilon_1 - \varepsilon_2)$ e $\pm(\varepsilon_1 + \varepsilon_2)$ su due rette ortogonali (@ex:rtsp-so4). Questa è la figura (a) della @fig:rsys-opening, a meno di una rotazione. Il suo nome è $A_1 \times A_1$.
- $\mathfrak{sl}_3$ ha sei radici, i vertici di un esagono regolare (@ex:rtsp-hexagon). Questa è la figura (b), con nome $A_2$.
- $\mathfrak{so}_5$ ha quattro radici corte sugli assi e quattro radici lunghe sulle diagonali (@ex:rtsp-so5). Questa è la figura (c), con nome $B_2$.

La figura (d) ha nome $G_2$. I suoi dodici vettori sono usciti da un calcolo con le stringhe nell'@exr:rtsp-g2. Non abbiamo ancora costruito un'algebra di Lie per essi, e il Capitolo 9 lo farà. Come insieme di vettori possiamo studiarla già ora.

## Specchi

Sia $\alpha$ uno dei vettori in una figura. La riflessione rispetto alla retta ortogonale a $\alpha$ manda la figura in sé stessa. Per $\mathfrak{so}_4$, $\mathfrak{sl}_3$ e $\mathfrak{so}_5$ questo è il punto 3 del @thm:rtsp-euclidean. La @fig:rsys-a2 mostra i tre specchi dell'esagono. Lo specchio di $\alpha$ è anche lo specchio di $-\alpha$, quindi sei radici danno tre rette.

::: figure fig:rsys-a2 {fig=a9-rsys-a2 width=0.5}
Le sei radici di $A_2$ e le tre rette specchio, tratteggiate. Il percorso punteggiato mostra la riflessione rispetto allo specchio di $\alpha$: essa manda $\beta$ in $\alpha + \beta$.
:::

L'esagono ha sei assi di simmetria. Solo tre di essi sono ortogonali a una radice. Gli altri tre passano per vertici opposti e non sono lo specchio di alcuna radice.

## Angoli e lunghezze

La tabella elenca ciò che possiamo misurare.

| Figura | Radici | Angolo minimo | Angoli tra radici | Rapporto tra lunghezze |
| --- | --- | --- | --- | --- |
| $A_1 \times A_1$ | $4$ | $90^\circ$ | multipli di $90^\circ$ | qualunque |
| $A_2$ | $6$ | $60^\circ$ | multipli di $60^\circ$ | $1$ |
| $B_2$ | $8$ | $45^\circ$ | multipli di $45^\circ$ | $1$ o $\sqrt2$ |
| $G_2$ | $12$ | $30^\circ$ | multipli di $30^\circ$ | $1$ o $\sqrt3$ |

Ogni angolo nella tabella è un multiplo di $30$ o di $45$ gradi. Anche un pentagono regolare ha i suoi specchi, e i dieci vettori verso i vertici di un decagono regolare vengono mandati in sé stessi da ciascuna delle loro riflessioni. Ma $36$ gradi non compare nella tabella, e nessuna algebra di Lie semisemplice possiede queste dieci radici. Che cosa le esclude? In un insieme di radici la riflessione sposta $\beta$ di un multiplo intero di $\alpha$. Nel decagono con vettori di lunghezza $1$, la riflessione rispetto ad $\alpha$ sposta un vicino $\beta$ di $2\cos36^\circ = 1.618\ldots$ volte $\alpha$.

Abbiamo quindi due domande.

- Quali assiomi producono queste figure ed escludono il decagono?
- Quante figure gli assiomi permettono, nel piano e in altre dimensioni?

La Sezione 7.2 risponde alla prima domanda, e la Sezione 7.4 risponde alla seconda per il piano. Il Capitolo 9 risponde in tutte le dimensioni.

::: check chk:rsys-opening
1. Nella figura di $B_2$, sia $\alpha = \varepsilon_1$ e $\beta = \varepsilon_1 + \varepsilon_2$. Trova le immagini di $\beta$ rispetto allo specchio di $\alpha$ e di $\alpha$ rispetto allo specchio di $\beta$.
2. Quali radici di $A_2$ giacciono su una retta specchio di $A_2$? Rispondi alla stessa domanda per $B_2$.
3. Gli otto vettori verso i vertici di un ottagono regolare hanno lunghezze uguali. Di quale multiplo di $\alpha$ lo specchio di $\alpha$ sposta un vicino di $\alpha$?
:::
