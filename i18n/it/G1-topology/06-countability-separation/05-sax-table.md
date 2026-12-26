---
title: Una tabella di spazi
source: content/G1-topology/06-countability-separation/05-sax-table.md
source_hash: "bb880b16"
translator: agent
reviewed_by: ""
---

Lynn Steen e Arthur Seebach hanno raccolto 143 spazi in un libro, ognuno con un elenco delle proprietà che ha e di quelle che non ha [@steen1978]. Una tabella così risponde a colpo d'occhio a domande come «esiste uno spazio separabile e regolare che non sia normale?». La @fig:sax-table è una piccola tabella di questo tipo, con quindici spazi di questo volume e le dieci proprietà dei Capitoli 5 e 6.

::: figure fig:sax-table {fig=g1-sax-table width=1.0}
Quindici spazi e dieci proprietà: $T_0$, $T_1$, Hausdorff ($T_2$), regolare (reg), normale (nor), primo numerabile (1C), secondo numerabile (2C), separabile (sep), Lindelöf (Lin) e compatto (cpt). Un quadratino pieno significa che lo spazio ha la proprietà, un quadratino vuoto significa che non ce l'ha.
:::

Quasi tutte le caselle seguono dai risultati del volume. Ecco i motivi per gli spazi meno immediati.

- Gli spazi $\mathbb{R}$, $\mathbb{Q}$ e il cubo di Hilbert della @def:cpt-hilbert-cube sono spazi metrici separabili. Quindi hanno tutte le proprietà della tabella tranne la compattezza, che ha solo il cubo di Hilbert (@prop:cpt-hilbert-cube).
- Uno spazio discreto non numerabile è uno spazio metrico con la metrica che vale $1$ per punti distinti. Non è separabile, poiché ogni sottoinsieme è chiuso.
- La topologia cofinita su $\mathbb{R}$ non è primo numerabile. Siano $B_1, B_2, \dots$ intorni di $x$. A ognuno manca solo un numero finito di punti, quindi qualche $y \ne x$ sta in tutti, e l'intorno $\mathbb{R} \setminus \{ y \}$ non contiene nessun $B_n$. Ogni insieme infinito è denso e ogni sottoinsieme è compatto.
- La topologia conumerabile su $\mathbb{R}$ non è primo numerabile per l'osservazione dopo il @thm:sax-sequence-lemma. È uno spazio di Lindelöf: a un insieme aperto non vuoto di un ricoprimento manca una quantità numerabile di punti, e una quantità numerabile di insiemi li ricopre. Non è separabile, poiché un insieme numerabile è chiuso. Non è compatto: se $x_1, x_2, \dots$ sono punti distinti, gli aperti $\mathbb{R} \setminus \{ x_n, x_{n+1}, \dots \}$ crescono con $n$ e ricoprono $\mathbb{R}$, ma un numero finito non basta mai.
- La retta con due origini è secondo numerabile: due copie di una base numerabile di $\mathbb{R}$, una per ogni copia della retta, danno una base numerabile.
- Per $[0, \omega_1)$ e $[0, \omega_1]$, sia $\gamma < \omega_1$ l'estremo superiore degli ordinali numerabili in un insieme numerabile. L'aperto $(\gamma, \omega_1)$ non è vuoto e non incontra l'insieme numerabile, quindi nessuno dei due spazi è separabile. L'@exr:sax-well-ordered-1c mostra che $[0, \omega_1)$ è primo numerabile e $[0, \omega_1]$ non lo è.
- Il quadrato ordinato dell'@ex:tsp-ordered-square ha un numero non numerabile di aperti disgiunti $\{ s \} \times (0, 1)$, quindi non è separabile. È compatto: la dimostrazione dell'@exr:tcpt-omega-one-closed vale anche con gli estremi superiori al posto degli elementi minimi. Per il @thm:sax-compact-normal è normale.

::: example ex:sax-table-reading (Leggere la tabella)
Uno spazio separabile, regolare e non normale non può essere di Lindelöf, per il @thm:sax-lindelof-normal. La tabella contiene due spazi di questo tipo, il piano di Sorgenfrey e il piano di Moore. Uno spazio compatto e non normale non può essere di Hausdorff, per il @thm:sax-compact-normal, come lo spazio di Sierpiński e la retta cofinita.
:::

Il programma che genera la figura confronta ogni riga con le implicazioni della @fig:sax-ladder prima di disegnare la tabella. Quindi nessuna riga della tabella può contraddire un teorema di questo capitolo. La tabella ha qualche buco: nessuno dei suoi spazi è uno spazio di Hausdorff non regolare. Lo spazio dell'@ex:sax-k-line riempie questo buco, e l'@exr:sax-k-line-row ti chiede di trovare la sua riga.

::: check chk:sax-table
1. Quali spazi della tabella sono primo numerabili e non secondo numerabili?
2. Trova nella tabella uno spazio separabile con un sottoinsieme chiuso discreto non numerabile. È normale?
3. Quali spazi della tabella sono spazi compatti di Hausdorff? Verifica che siano tutti normali.
:::
