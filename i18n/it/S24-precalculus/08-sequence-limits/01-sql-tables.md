---
title: "Successioni come tabelle e come punti"
source: content/S24-precalculus/08-sequence-limits/01-sql-tables.md
source_hash: "b0dd7cee"
translator: agent
reviewed_by: ""
---

Una successione $a_1, a_2, a_3, \dots$ assegna un numero $a_n$ a ogni numero intero $n \ge 1$, come in S20. A volte si parte da $n = 0$, come nel gioco della calcolatrice. Una successione può essere data da una formula, come $a_n = \frac{n + 1}{n}$, oppure da una regola ricorsiva, come $x_0 = 1$ e $x_{n+1} = \cos x_n$. Prima di definire dove va una successione, guardiamo molte successioni e descriviamo come si comportano.

## Successioni come punti

Una tabella di una successione elenca $a_1, a_2, a_3, \dots$. Un grafico mostra più cose in una volta. Per ogni $n$ disegniamo il punto $(n, a_n)$, con $n$ in orizzontale e $a_n$ in verticale. I punti non si uniscono con una curva, perché tra un numero intero e il successivo la successione non ha valori.

La @fig:sql-kinds mostra quattro tipi di comportamento. In (a) e (b) i punti si avvicinano alla linea tratteggiata in altezza 1, da una sola parte in (a) e da entrambe le parti in (b). In (c) i punti non si stabilizzano mai: saltano continuamente tra due valori. In (d) crescono lentamente, ma non restano sotto nessun valore: $\sqrt{n} > 100$ appena $n > 10\,000$. Diremo che le successioni (a) e (b) hanno limite 1, che (c) non ha limite e che (d) tende a infinito.

::: figure fig:sql-kinds {fig=s24-sql-kinds width=0.95}
Quattro successioni per $n = 1, \dots, 20$. (a) I termini $\frac{n+1}{n} = 1 + \frac1n$ tendono a 1. (b) I termini $1 + \frac{(-1)^n}{n}$ saltano da una parte all'altra di 1 e gli si avvicinano. (c) I termini $(-1)^n$ saltano tra $-1$ e 1 per sempre. (d) I termini $\sqrt{n}$ superano ogni valore.
:::

::: example ex:sql-describe (Leggere una successione)
Descrivi le successioni $a_n = \left(\frac12\right)^n$, $b_n = \frac{(-1)^n}{n}$ e $c_n = \frac{n^2}{n + 1}$.

I termini $a_n$ sono $\frac12, \frac14, \frac18, \dots$ Sono positivi, ciascuno è la metà del precedente e si avvicinano a 0. I termini $b_n$ sono $-1, \frac12, -\frac13, \frac14, \dots$ Cambiano segno a ogni passo e si avvicinano a 0 da entrambe le parti. I termini $c_n$ sono $\frac12, \frac43, \frac94, \frac{16}{5}, \dots$ Poiché $\frac{n^2}{n + 1} = n - 1 + \frac{1}{n + 1}$, sono leggermente sopra $n - 1$, quindi superano ogni valore.
:::

## Regole ricorsive e diagrammi a ragnatela

Il gioco della calcolatrice usa una regola della forma
$$ x_{n+1} = g(x_n), $$
con una funzione $g$ e un primo termine $x_0$. In S20 abbiamo incontrato regole di questo tipo per successioni di numeri. Qui $g$ è una delle nostre funzioni, e un grafico mostra dove vanno i termini.

::: definition def:sql-cobweb (Il diagramma a ragnatela di una regola ricorsiva)
Disegna il grafico di $y = g(x)$ e la retta $y = x$. Parti dal punto $(x_0, 0)$. Sali o scendi fino al grafico: arrivi nel punto $(x_0, x_1)$. Spostati in orizzontale fino alla retta $y = x$: arrivi in $(x_1, x_1)$. Ripeti: sali o scendi fino al grafico, spostati in orizzontale fino alla retta. Il percorso è il *diagramma a ragnatela* della regola, e i suoi vertici sulla retta sono i punti $(x_n, x_n)$.
:::

Il passo in orizzontale fino alla retta trasforma l'uscita $x_{n+1}$ nell'ingresso successivo. Se i termini si avvicinano a un numero $L$, il percorso si avvicina al punto $(L, L)$. Quel punto sta sul grafico e sulla retta, quindi $g(L) = L$.

Nella @fig:sql-cobweb (a), il grafico di $\cos x$ decresce dove interseca la retta e il percorso si avvolge attorno all'intersezione in una spirale quadrata. È per questo che i termini della calcolatrice saltano sopra e sotto $0.739$. In (b) il grafico cresce nell'intersezione e il percorso ci si avvicina da un lato, come una scala.

::: figure fig:sql-cobweb {fig=s24-sql-cobweb width=0.95}
(a) Il diagramma a ragnatela di $x_{n+1} = \cos x_n$ da $x_0 = 1$ si avvolge verso l'interno attorno all'intersezione in $0.739$. (b) Il diagramma a ragnatela della regola di Erone $x_{n+1} = \frac12\left(x_n + \frac{2}{x_n}\right)$ da $x_0 = 3$ scende a gradini verso l'intersezione in $\sqrt2$.
:::

## Il metodo di Erone per le radici quadrate

Erone di Alessandria, nel primo secolo, calcolava le radici quadrate con una regola usata ancora oggi nelle calcolatrici. Per trovare $\sqrt2$, parti da una stima $x > 0$. Se $x$ è troppo grande, allora $\frac{2}{x}$ è troppo piccolo, poiché il loro prodotto è 2. La loro media è una stima migliore.

::: example ex:sql-heron (La regola di Erone per la radice quadrata di 2)
Sia $x_0 = 1$ e $x_{n+1} = \frac12\left(x_n + \frac{2}{x_n}\right)$. Allora
$$ x_1 = 1.5, \quad x_2 = 1.416\,666\,7, \quad x_3 = 1.414\,215\,7, \quad x_4 = 1.414\,213\,562\,4. $$
Poiché $\sqrt2 = 1.414\,213\,562\,37\ldots$, la stima $x_4$, dopo quattro passi, ha 11 cifre decimali corrette.
:::

Come fa l'errore a ridursi così in fretta? Per ogni $x > 0$,
$$ \frac12\left(x + \frac{2}{x}\right) - \sqrt2 = \frac{x^2 - 2\sqrt2\,x + 2}{2x} = \frac{\left(x - \sqrt2\right)^2}{2x}. $$
Quindi
$$ x_{n+1} - \sqrt2 = \frac{\left(x_n - \sqrt2\right)^2}{2x_n}. $$
Il secondo membro non è mai negativo, quindi da $x_1$ in poi ogni stima è almeno $\sqrt2$, e allora $2x_n > 2$. Il nuovo errore è meno della metà del quadrato del precedente. Un errore di $0.002$ diventa meno di $0.000\,002$ e un errore di $10^{-6}$ diventa meno di $10^{-12}$. Il numero di cifre corrette raddoppia circa a ogni passo.

::: pitfall pit:sql-table (I primi termini possono ingannare)
Una tabella dei primi termini suggerisce dove va una successione, ma non dimostra nulla. I termini $a_n = \frac{1000^n}{n!}$ sono $1000$, $500\,000$, circa $1.7 \cdot 10^8$, e continuano a crescere fino a $n = 999$, dove hanno più di 430 cifre. Eppure da $n = 1000$ in poi ogni termine è minore del precedente, e vedremo nella @sec:sql-growth che si avvicinano a 0. Solo un ragionamento valido per ogni $n$ chiude la questione.
:::

::: check chk:sql-tables
1. Scrivi i primi cinque termini di $a_n = \frac{2n - 1}{n}$ e descrivi i punti.
2. Scrivi i primi cinque termini di $x_0 = 0$, $x_{n+1} = \sqrt{2 + x_n}$. A quale numero sembrano avvicinarsi i termini?
3. Usa la regola di Erone $x_{n+1} = \frac12\left(x_n + \frac{3}{x_n}\right)$ da $x_0 = 2$ per calcolare $x_1$ e $x_2$. Quale numero approssimano?
4. In un diagramma a ragnatela, a quale punto si avvicina il percorso quando i termini si avvicinano a $L$, e perché $g(L) = L$?
:::
