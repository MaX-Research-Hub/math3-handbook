---
title: Esercizi
source: content/A1-linear-algebra/02-systems/exercises.md
source_hash: "083779d2"
translator: agent
reviewed_by: ""
---

::: exercise exr:two-by-two {level=1}
Risolvi ogni sistema per eliminazione e sostituzione all'indietro, e verifica la risposta in entrambe le equazioni.

(a) $x + 3y = 5$, $2x - y = 3$.

(b) $2x + 4y = 6$, $3x + 5y = 7$.

(c) Per il sistema della (a), disegna l'immagine per righe e l'immagine per colonne, come nella @fig:row-picture-2d e la @fig:column-picture-2d.
:::

::: exercise exr:three-by-three {level=1}
Risolvi per eliminazione e sostituzione all'indietro:

$$ \begin{aligned} x + 2y + z &= 3 \\ 2x + 5y + 3z &= 8 \\ -x + y + 4z &= 9 \end{aligned} $$

Scrivi ogni operazione per righe che usi.
:::

::: exercise exr:which-echelon {level=1}
Per ogni matrice, di' se è in forma a scala, in forma a scala ridotta, o in nessuna delle due forme. Per quelle in forma a scala, indica le colonne pivot.

$$ \text{(a)} \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & 3 \end{bmatrix} \quad \text{(b)} \begin{bmatrix} 1 & 4 & 2 \\ 0 & 2 & 1 \\ 0 & 0 & 0 \end{bmatrix} \quad \text{(c)} \begin{bmatrix} 0 & 1 & 2 \\ 1 & 0 & 3 \end{bmatrix} \quad \text{(d)} \begin{bmatrix} 1 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix} \quad \text{(e)} \begin{bmatrix} 1 & 2 & 0 & 1 \\ 0 & 0 & 1 & 4 \\ 0 & 0 & 0 & 0 \end{bmatrix} \quad \text{(f)} \begin{bmatrix} 0 & 0 \\ 0 & 0 \end{bmatrix} $$
:::

::: exercise exr:reduce-and-solve {level=1}
Riduci per righe la matrice completa del sistema $x_1 + 2x_2 - x_3 = 1$, $2x_1 + 4x_2 + x_3 = 5$ alla forma a scala ridotta. Indica le variabili pivot e le variabili libere, e scrivi tutte le soluzioni.
:::

::: exercise exr:read-solution-sets {level=1}
Ogni matrice è la forma a scala ridotta della matrice completa di un sistema. Di' se il sistema non ha soluzioni, ne ha esattamente una, o ne ha infinite, e scrivi la soluzione generale quando esiste.

$$ \begin{gathered} \text{(a)} \left[\begin{array}{rrr|r} 1 & 0 & 0 & 3 \\ 0 & 1 & 0 & -1 \\ 0 & 0 & 1 & 2 \end{array}\right] \quad \text{(b)} \left[\begin{array}{rrr|r} 1 & 0 & 2 & 1 \\ 0 & 1 & -1 & 4 \\ 0 & 0 & 0 & 1 \end{array}\right] \\[6pt] \text{(c)} \left[\begin{array}{rrrr|r} 1 & -3 & 0 & 0 & 2 \\ 0 & 0 & 1 & 0 & 5 \\ 0 & 0 & 0 & 1 & -1 \end{array}\right] \quad \text{(d)} \left[\begin{array}{rrr|r} 1 & 0 & -1 & 0 \\ 0 & 1 & 2 & 0 \\ 0 & 0 & 0 & 0 \end{array}\right] \end{gathered} $$
:::

::: exercise exr:special-solutions {level=1}
Trova la forma a scala ridotta, il rango e le soluzioni speciali di

$$ A = \begin{bmatrix} 1 & 2 & 0 & -1 \\ 2 & 4 & 1 & 1 \end{bmatrix}. $$

Verifica ogni soluzione speciale $\mathbf{s}$ calcolando $A\mathbf{s}$ come combinazione delle colonne di $A$.
:::

::: exercise exr:parameter-two {level=2}
Per quali valori di $h$ e $k$ il sistema $x + hy = 2$, $4x + 8y = k$ non ha soluzioni, ne ha esattamente una, o ne ha infinite? Descrivi ogni caso nell'immagine per righe.
:::

::: exercise exr:parameter-three {level=2}
Per quali valori di $a$ il sistema

$$ \begin{aligned} x + y + az &= 1 \\ x + ay + z &= 1 \\ ax + y + z &= 1 \end{aligned} $$

non ha soluzioni, ne ha esattamente una, o ne ha infinite? Dai la soluzione quando ce n'è esattamente una.
:::

::: exercise exr:balance {level=2}
Bilancia ogni equazione chimica con i più piccoli numeri interi positivi, impostando un sistema omogeneo e risolvendolo.

(a) $x_1\,\mathrm{Fe} + x_2\,\mathrm{O_2} \to x_3\,\mathrm{Fe_2O_3}$ (il ferro arrugginisce).

(b) $x_1\,\mathrm{C_2H_6} + x_2\,\mathrm{O_2} \to x_3\,\mathrm{CO_2} + x_4\,\mathrm{H_2O}$ (l'etano brucia).
:::

::: exercise exr:interpolation {level=2 compute=true}
Una parabola $y = a + bx + cx^2$ passa per i punti $(1, 2)$, $(2, 3)$ e $(3, 6)$.

(a) Scrivi le tre condizioni come sistema lineare nelle incognite $a$, $b$, $c$, e risolvelo.

(b) Siano $x_1$, $x_2$, $x_3$ tre numeri distinti. Dimostra che il sistema omogeneo per una parabola passante per $(x_1, 0)$, $(x_2, 0)$ e $(x_3, 0)$ ha solo la soluzione banale. Concludi che per tre punti qualsiasi con prime coordinate distinte passa esattamente una curva $y = a + bx + cx^2$.

(c) Verifica la (a) con `RREFRat` degli esempi, o con un qualsiasi programma che riduce per righe frazioni.
:::

::: exercise exr:consistency-condition {level=2}
Sia $A = \begin{bmatrix} 1 & 2 \\ 2 & 5 \\ 3 & 7 \end{bmatrix}$. Trova la condizione su $\mathbf{b} = (b_1, b_2, b_3)$ affinché $A\mathbf{x} = \mathbf{b}$ abbia una soluzione. Esiste una soluzione per $\mathbf{b} = (1, 1, 2)$? Per $\mathbf{b} = (1, 1, 1)$? Che cosa dice la condizione nell'immagine per colonne?
:::

::: exercise exr:roundabout {level=2}
Tre strade a senso unico formano un triangolo con incroci $A$, $B$, $C$. La strada 1 va da $A$ a $B$, la strada 2 da $B$ a $C$, la strada 3 da $C$ ad $A$. Ogni ora 300 auto entrano nel triangolo ad $A$, 100 escono a $B$ e 200 escono a $C$. Scrivi un'equazione per ogni incrocio, trova la soluzione generale per i flussi $x_1$, $x_2$, $x_3$, e trova il flusso minimo possibile su ogni strada.
:::

::: exercise exr:reversible {level=3}
(a) Dimostra che se un'operazione per righe trasforma una matrice $A$ in $B$, allora un'operazione per righe dello stesso tipo trasforma $B$ in $A$. Scrivi gli elementi delle righe prima e dopo ogni passo.

(b) Dimostra che $\sim$ è una relazione di equivalenza sulle matrici di una data dimensione.

(c) La definizione di $R_i \to R_i + cR_j$ richiede $i \ne j$. Mostra con un esempio che «$R_i \to R_i + cR_i$» può cambiare l'insieme delle soluzioni di un sistema.
:::

::: exercise exr:more-unknowns-induction {level=3 lean=true}
Dimostra il @cor:more-unknowns senza usare la forma a scala ridotta, per induzione sul numero $m$ di equazioni. Se nessuna equazione contiene $x_1$, trova subito una soluzione non nulla. Altrimenti usa un'equazione per eliminare $x_1$ dalle altre.
:::

::: exercise exr:all-rref-2x3 {level=3}
Trova tutte le matrici $2 \times 3$ in forma a scala ridotta. Ordinale secondo le colonne pivot, e usa lettere per gli elementi che possono essere numeri qualsiasi.
:::

::: exercise exr:one-for-all {level=3}
Sia $A$ una matrice $n \times n$. Dimostra che se $A\mathbf{x} = \mathbf{b}$ ha esattamente una soluzione per un secondo membro $\mathbf{b}$, allora $A\mathbf{x} = \mathbf{c}$ ha esattamente una soluzione per ogni secondo membro $\mathbf{c}$. Vale lo stesso per una matrice $3 \times 2$?
:::

::: exercise exr:lights-out {level=4 compute=true source=anderson1998}
Il gioco Lights Out si gioca su una scacchiera $5 \times 5$ di luci. Premere una luce cambia lo stato (accesa o spenta) suo e delle vicine sopra, sotto, a sinistra e a destra, come nella @fig:lights-out. L'obiettivo è spegnere tutte le luci.

(a) Dimostra che l'ordine delle pressioni non conta, e che premere due volte una luce non fa nulla. Quindi una soluzione è un insieme di luci da premere, un vettore $\mathbf{x}$ con 25 elementi pari a 0 o 1.

(b) Scrivi il gioco come sistema lineare $A\mathbf{x} = \mathbf{b}$ con 25 equazioni nel campo con due elementi, dove $1 + 1 = 0$. Qui $\mathbf{b}$ è la scacchiera iniziale.

(c) Riduci per righe $A$ con un programma, lavorando modulo 2, e trova il suo rango. Quali scacchiere si possono spegnere? La scacchiera della @fig:lights-out (a) è una di queste, e quante pressioni richiede la soluzione più breve?

(d) Quale frazione delle $2^{25}$ scacchiere si può spegnere?

Anderson e Feil [@anderson1998] risolvono il gioco in questo modo.
:::

::: figure fig:lights-out {fig=a1-lights-out width=0.5}
Lights Out su una scacchiera $5 \times 5$. Premendo la casella segnata in (a) cambiano stato lei e le quattro vicine, e si ottiene la scacchiera (b).
:::

::: exercise exr:gauss-jordan-count {level=4 compute=true source=trefethenbau1997}
La @prop:elimination-count conta l'eliminazione seguita dalla sostituzione all'indietro. Conta le operazioni dell'@alg:gauss-jordan su una matrice completa $n \times (n + 1)$ con pivot non nulli e senza scambi, quando non esegue aritmetica sugli elementi che sa già diventare 0 o 1. Mostra che il conteggio è $n^3$ più termini di grado inferiore in $n$, contro $\frac{2}{3}n^3$ più termini inferiori per l'eliminazione con sostituzione all'indietro, e spiega da dove viene la metà in più. Poi misura il tempo di entrambi su sistemi casuali con un programma e confronta con i tuoi conteggi. Trefethen e Bau [@trefethenbau1997, Lezione 20] discutono il conteggio.
:::

## Parliamone

1. Spiega a un amico perché un sistema con più incognite che equazioni non ha mai esattamente una soluzione. Poi trovate insieme un sistema con più equazioni che incognite che ha esattamente una soluzione, e uno che ne ha infinite.
2. Per due equazioni in due incognite, quale immagine trovi più utile, quella per righe o quella per colonne? Per cinque equazioni in cinque incognite? Discuti con un compagno o una compagna che cosa ciascuna può mostrare che l'altra non può.
3. Un programma al calcolatore restituisce una soluzione di un sistema con 1000 incognite. Discuti come la verificheresti. Che cosa ti dice se $A\mathbf{x}$ è vicino a $\mathbf{b}$, e che cosa non ti dice? Usa la @fig:roundoff.
4. Spiega l'idea principale della @sec:elimination a qualcuno che conosce l'algebra della scuola: perché, se a un'equazione aggiungiamo un multiplo di un'altra, le soluzioni restano le stesse? Usa le due rette della @fig:row-op-pencil, e al massimo una formula.
5. Progetto: scrivi un breve programma, in qualsiasi linguaggio o in un foglio di calcolo, che riduca per righe una matrice di frazioni. Provalo con il problema del grano dell'apertura del capitolo e con due sistemi tuoi, poi usalo, lavorando modulo 2, per risolvere una scacchiera di Lights Out che un amico prepara. Mostra al tuo amico le pressioni e come il programma le ha trovate.
