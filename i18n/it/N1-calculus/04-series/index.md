---
title: Serie di numeri
source: content/N1-calculus/04-series/index.md
source_hash: "ec98195d"
translator: agent
reviewed_by: ""
---

Somma $\tfrac12$, poi $\tfrac14$, poi $\tfrac18$, e continua. Dopo dieci termini il totale è $0.9990234375$ e nessun numero di termini lo fa superare 1. Ora somma $1$, poi $\tfrac12$, poi $\tfrac13$, poi $\tfrac14$. Anche questi termini si fanno piccoli, ma il totale supera 2 dopo quattro termini, 3 dopo undici e 10 dopo 12367. La @fig:ser-partial-sums disegna le due successioni di somme parziali come scale. La prima scala si appiattisce sotto la retta di altezza 1. La seconda continua a salire, con gradini sempre più piccoli, oltre ogni altezza.

::: figure fig:ser-partial-sums {fig=n1-partial-sums width=1}
Le somme parziali $s_n$ di due serie rappresentate come scale: il gradino all'indice $n$ ha altezza $s_n$ e il salto al gradino successivo è il termine successivo. (a) Per $\tfrac12 + \tfrac14 + \tfrac18 + \dots$ ogni salto è la metà della distanza che resta fino a 1, e la scala si appiattisce verso 1. (b) Per $1 + \tfrac12 + \tfrac13 + \dots$ i salti tendono a 0, ma la scala supera ogni altezza.
:::

Una somma infinita non ha significato finché non gliene diamo uno. In questo capitolo le diamo il significato che suggeriscono le figure: la somma di una serie è il limite della sua scala di somme parziali, quando tale limite esiste. Una serie è quindi una successione travestita, e per lei valgono gli strumenti dei Capitoli 2 e 3. Con questi dimostriamo criteri che stabiliscono se una serie converge senza calcolare la sua somma: il confronto con una serie che già conosciamo, il rapporto tra un termine e quello successivo e i segni dei termini. Vediamo anche quanti termini deve sommare un calcolatore per ottenere la somma con la precisione voluta. Le ultime due sezioni mostrano che l'ordine conta: alcune serie danno una somma diversa se sommiamo gli stessi termini in un altro ordine. Scopriremo quali serie si possono riordinare e moltiplicare senza rischi.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare la somma di una serie geometrica e di una serie telescopica e dimostrare dalla definizione che una serie converge o diverge;
- dimostrare che la serie armonica diverge e stabilire per quali $p$ la serie $\sum 1/n^p$ converge;
- scegliere e applicare i criteri del confronto, del confronto asintotico, di condensazione, del rapporto e della radice;
- dimostrare il criterio delle serie a segni alterni e usare la sua stima per sommare una serie con la precisione voluta;
- spiegare la differenza tra convergenza assoluta e convergenza condizionale e riordinare una serie convergente condizionalmente ottenendo un'altra somma;
- moltiplicare due serie assolutamente convergenti con il prodotto di Cauchy.

## Prerequisiti

Ti servono il limite di una successione con $\varepsilon$ e $N$ (@def:sequence-limit) e le regole per i limiti di somme e prodotti (@thm:limit-algebra) del Capitolo 2, insieme ai limiti $r^n \to 0$ per $|r| < 1$ (@prop:geometric-sequence-limit). Dal Capitolo 3 ti servono due fatti sulla completezza: una successione monotona e limitata converge (@thm:monotone-convergence) e una successione converge esattamente quando è di Cauchy (@thm:cauchy-criterion). La disuguaglianza triangolare $|x + y| \le |x| + |y|$ del Capitolo 1 (@thm:reals-triangle) compare in molte dimostrazioni. Le funzioni $\ln$, $\exp$ e $\sin$ compaiono solo negli esempi, ciascuno segnalato; il Capitolo 16 le definisce.
