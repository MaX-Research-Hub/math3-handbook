---
title: Il lemma diagonale
source: content/F2-logic/11-incompleteness/04-inc-diagonal.md
source_hash: "791fc25d"
translator: agent
reviewed_by: ""
---

L'ragionamento diagonale di Cantor (@thm:cantor-diagonal) elenca le successioni $f(0), f(1), \dots$ e legge la tabella lungo la diagonale, $f(k)_k$. La stessa idea, con formule al posto delle successioni, dà enunciati che parlano del proprio numero di Gödel. Elenchiamo le formule $\chi(x)$ con una variabile libera secondo i loro numeri, e applichiamo ogni formula ai numerali di tutti i numeri. Sulla diagonale si applica la formula di numero $m$ al numerale $\bar{m}$, come fa la funzione $\mathrm{diag}$. La @fig:inc-diagonal mostra le due tabelle.

::: figure fig:inc-diagonal {fig=f2-inc-diagonal width=0.95}
Due diagonali. A sinistra: la tabella dell'argomento di Cantor, con la successione $f(k)$ nella riga $k$, e gli elementi diagonali $f(k)_k$ evidenziati. A destra: la tabella delle formule, con la formula $\chi_m(x)$ di numero $m$ nella riga $m$, l'enunciato $\chi_m(\bar{n})$ nella colonna $n$, e gli elementi diagonali $\chi_m(\bar{m})$ evidenziati. La funzione $\mathrm{diag}$ manda il numero di $\chi_m$ nel numero di $\chi_m(\bar{m})$.
:::

Cantor cambia ogni elemento diagonale e trova una riga che manca. Il lemma diagonale invece applica una formula $\psi$ alla diagonale, e trova una riga in cui l'elemento diagonale dice di sé proprio ciò che dice $\psi$.

::: theorem thm:inc-diagonal (Lemma diagonale)
Per ogni formula $\psi(y)$ di $\mathcal{L}_A$ con una variabile libera $y$, esiste un enunciato $\sigma$ tale che
$$ \mathsf{Q} \vdash \sigma \leftrightarrow \psi(\overline{\ulcorner \sigma \urcorner}) . $$
:::

La dimostrazione usa la formula $\mathrm{Diag}(x, y)$ della @sec:inc-representable, che rappresenta $\mathrm{diag}$ in $\mathsf{Q}$. Questo è l'unico punto della dimostrazione in cui si usa la @prop:inc-representability.

::: proof
Se necessario rinominiamo le variabili legate di $\psi$, in modo che $x$ non compaia in $\psi$. Sia
$$ \chi(x) = \exists y \, \bigl( \mathrm{Diag}(x, y) \wedge \psi(y) \bigr) , $$
sia $m = \ulcorner \chi \urcorner$, e sia $\sigma = \chi(\bar{m})$. Quindi $\sigma$ è l'enunciato $\exists y \, (\mathrm{Diag}(\bar{m}, y) \wedge \psi(y))$, e per la definizione di $\mathrm{diag}$,
$$ \mathrm{diag}(m) = \ulcorner \chi(\bar{m}) \urcorner = \ulcorner \sigma \urcorner . $$
Poiché $\mathrm{Diag}$ rappresenta $\mathrm{diag}$,
$$ \mathsf{Q} \vdash \forall y \, \bigl( \mathrm{Diag}(\bar{m}, y) \leftrightarrow y = \overline{\ulcorner \sigma \urcorner} \bigr) . $$
Lavoriamo in $\mathsf{Q}$. Supponiamo $\sigma$, e prendiamo $y$ con $\mathrm{Diag}(\bar{m}, y)$ e $\psi(y)$. Allora $y = \overline{\ulcorner \sigma \urcorner}$, quindi $\psi(\overline{\ulcorner \sigma \urcorner})$ per le regole dell'uguaglianza. Viceversa, supponiamo $\psi(\overline{\ulcorner \sigma \urcorner})$. Allora $y = \overline{\ulcorner \sigma \urcorner}$ soddisfa $\mathrm{Diag}(\bar{m}, y)$ e $\psi(y)$, quindi $\sigma$ vale per ${\exists}\mathrm{I}$. Con ${\to}\mathrm{I}$ e ${\wedge}\mathrm{I}$ queste due derivazioni danno $\mathsf{Q} \vdash \sigma \leftrightarrow \psi(\overline{\ulcorner \sigma \urcorner})$.
:::

L'enunciato $\sigma$ si chiama *punto fisso* di $\psi$. Non contiene il numerale del proprio numero di Gödel, e non potrebbe contenerlo: una stringa che contiene il numerale $\bar{n}$ ha più di $n$ simboli, quindi il suo numero di Gödel è maggiore di $n$. Contiene invece il numero $m$ di $\chi$ e una descrizione, $\mathrm{Diag}$, di come calcolare $\ulcorner \sigma \urcorner$ da $m$. Questo risultato è il **lemma diagonale**. Vale per ogni teoria che contiene $\mathsf{Q}$, e vale in $\mathfrak{N}$: $\mathfrak{N} \models \sigma$ se e solo se $\mathfrak{N} \models \psi[\ulcorner \sigma \urcorner]$.

Il lemma diagonale ha una versione per formule con più variabili libere, con la stessa dimostrazione: per ogni $\psi(y, z_1, \dots, z_j)$ esiste $\chi(z_1, \dots, z_j)$ tale che $\mathsf{Q} \vdash \chi \leftrightarrow \psi(\overline{\ulcorner \chi \urcorner}, z_1, \dots, z_j)$. Ci serve solo la versione per una variabile.

Un programma può fare la stessa cosa, cioè stampare il proprio testo: contiene un modello con un buco, e stampa il modello con il testo del modello citato nel buco. Il modello ha il ruolo di $\chi$, e riempire il buco con una citazione ha il ruolo di $\mathrm{diag}$.

::: check chk:inc-diagonal
1. Applica il lemma diagonale a $\psi(y) = (y = y)$. Che cosa dice il punto fisso, ed è vero in $\mathfrak{N}$?
2. La dimostrazione usa ${\exists}\mathrm{I}$ una volta. Quale termine mette al posto di $y$?
3. Dove la dimostrazione usa che $\mathsf{Q}$ dimostra i valori di $\mathrm{diag}$, e non solo che $\mathrm{Diag}$ definisce il suo grafo in $\mathfrak{N}$?
:::
