---
title: Dimostrazioni
source: content/F1-proofs/03-proofs/index.md
source_hash: "311aca25"
translator: agent
reviewed_by: ""
---

Somma due numeri dispari: $1 + 3 = 4$, $3 + 5 = 8$, $7 + 5 = 12$, $9 + 11 = 20$. Ogni volta la somma è pari. Un computer può controllare un milione di coppie in un secondo e trova la stessa cosa. Questo dimostra che la somma di due numeri dispari è sempre pari? No. Le coppie sono infinite e un milione di controlli lascia aperte tutte le altre. La @sec:counterexamples mostra una formula che dà un numero primo per ciascuno dei primi quaranta numeri e poi fallisce.

Ora rappresenta ogni numero come punti in coppie, come nella @fig:pf-even-odd. Un numero pari è una fila di coppie. Un numero dispari è una fila di coppie con un punto spaiato. Metti insieme due numeri dispari e i due punti spaiati formano un'altra coppia. Quindi la somma è una fila di coppie, senza punti spaiati: è pari.

::: figure fig:pf-even-odd {fig=f1-even-odd-dots width=0.9}
Numeri pari e dispari come punti in coppie. (a) Un numero pari è fatto di coppie di punti, e un numero dispari ha un punto spaiato. (b) La somma di due numeri dispari: i due punti spaiati formano una coppia, quindi la somma è pari.
:::

La figura non usa i numeri 7 e 5. Funziona allo stesso modo per due numeri dispari qualsiasi, quindi copre tutti gli infiniti casi in una volta sola. È questo che fa una dimostrazione: è una catena di ragionamenti che dimostra un enunciato per ogni caso di cui l'enunciato parla, non solo per i casi che hai controllato.

Questo capitolo ti insegna a scrivere catene di questo tipo. Comincia da che cos'è una dimostrazione e da che cosa può usare. Poi presenta quattro forme di dimostrazione: la dimostrazione diretta, la dimostrazione per contronominale, la dimostrazione per assurdo e la dimostrazione per casi. Con queste dimostri che nessuna frazione ha quadrato 2, un fatto che sorprese i Greci. Poi impari a mostrare che un enunciato è falso, con un controesempio. Alla fine vedi le stesse dimostrazioni in Lean, dove ogni passo di una dimostrazione è un comando.

## Obiettivi

Dopo questo capitolo saprai:

- dire che cosa una dimostrazione può usare: definizioni, assiomi e teoremi dimostrati prima;
- scrivere una dimostrazione diretta con interi pari e dispari, partendo dalle definizioni;
- dimostrare un enunciato tramite il suo contronominale, e dire quando questa forma è utile;
- dimostrare per assurdo che $\sqrt2$ è irrazionale;
- dividere una dimostrazione in casi, e verificare che i casi coprano tutte le possibilità;
- confutare un enunciato con un controesempio;
- leggere brevi dimostrazioni in Lean con `intro`, `exact`, `apply`, `rcases` e `by_contra`, e modificarne una riga.

## Prerequisiti

Ti servono i Capitoli 1 e 2: i connettivi, il contronominale, i quantificatori e la loro negazione. Dalla scuola ti servono gli interi $\mathbb{Z}$, le frazioni, le regole dell'algebra e il teorema di Pitagora. Ti serve anche la divisione con resto: per ogni intero $n$ esistono interi $q$ e $r$ con $n = 2q + r$ e $r$ uguale a 0 o 1. Il Capitolo 8 lo dimostra.
