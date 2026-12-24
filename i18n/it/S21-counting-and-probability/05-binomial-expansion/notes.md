---
title: Note
source: content/S21-counting-and-probability/05-binomial-expansion/notes.md
source_hash: "f2e47dc2"
translator: agent
reviewed_by: ""
---

## Storia

Gli sviluppi di $(a + b)^n$ per piccoli $n$ sono antichi. Al-Karaji, che lavorò a Baghdad intorno all'anno 1000, calcolò $(a + b)^3$ e $(a + b)^4$ e costruì una tabella dei coefficienti che somiglia al triangolo di Tartaglia coricato [@oconnor1999ka]. Conosciamo questo lavoro grazie agli scritti posteriori di al-Samaw'al, che descrive come al-Karaji compilò la tabella, partendo dagli uni. Al-Karaji passò da $n = 1$ a $n = 2$, e così via fino a circa $n = 5$, e poi disse che il processo può continuare senza fine. Questo non è ancora una dimostrazione per induzione, ma è un passo in quella direzione [@oconnor1999ka].

Blaise Pascal scrisse il suo trattato sul triangolo aritmetico nel 1654. Dimostrò alcune proprietà dei suoi numeri con un ragionamento che oggi chiamiamo induzione [@edwards2002]. Il libro di Edwards racconta la storia del triangolo prima e dopo Pascal.

Isaac Newton andò oltre. Nel giugno 1676 scrisse una lettera a Henry Oldenburg e descrisse il teorema binomiale generale, che aveva trovato dodici anni prima. In questa lettera scrisse esponenti frazionari e negativi nella notazione moderna [@miller2026o]. Il suo lavoro sul teorema binomiale usò i metodi di interpolazione che John Wallis aveva pubblicato nella sua *Arithmetica infinitorum* del 1656 [@oconnor2002w; @wallis1656].

## Dove porta questo capitolo

Il Capitolo 12 usa il teorema binomiale con $a = 1 - p$ e $b = p$: le probabilità di 0, 1, ..., $n$ successi in $n$ prove sono i termini di $\left((1 - p) + p\right)^n = 1$, quindi la loro somma è 1. La somma della @prop:bnt-chair dà il numero medio di successi. In S24, per la pendenza della curva $y = x^n$ serve $(x + h)^n = x^n + n x^{n-1} h + \dots$, i primi due termini del teorema. N1, *Analisi*, estende il teorema a $(1 + x)^r$ per ogni numero reale $r$, come somma infinita quando $|x| < 1$. È il teorema generale che trovò Newton. D1, *Matematica discreta*, usa $(1 + x)^n$ come primo esempio di funzione generatrice, un polinomio che conserva un'intera riga di conteggi.

## Altri libri

Patrick [@patrick2007] presenta il teorema binomiale con molti brevi problemi di gara, nell'ordine di questo capitolo. Graham, Knuth e Patashnik [@graham1994, Capitolo 5] raccolgono un gran numero di identità dei coefficienti binomiali e le dimostrano per via algebrica. Benjamin e Quinn [@benjamin2003] dimostrano queste identità con un conteggio, come fa la @prop:bnt-chair, e forniscono molte altre dimostrazioni di questo tipo.
