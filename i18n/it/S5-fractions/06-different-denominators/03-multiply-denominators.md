---
title: Moltiplica i denominatori
source: content/S5-fractions/06-different-denominators/03-multiply-denominators.md
source_hash: "78b06248"
translator: agent
reviewed_by: ""
---

Torniamo ai nastri di Lan e Kim: $\frac{1}{2} + \frac{1}{3}$. Qui 3 non è un multiplo di 2, quindi non possiamo dividere le metà in terzi. Non possiamo dividere nemmeno i terzi in metà. Ci serve una parte di un'altra grandezza, che vada bene per tutte e due. Il modello dell'area la trova per noi.

## Taglia un quadrato in due modi

Disegna un quadrato, l'intero. Taglialo con una linea dall'alto in basso in 2 colonne uguali. Colora la colonna a sinistra: è $\frac{1}{2}$. Ora taglia lo stesso quadrato con linee orizzontali in 3 righe uguali. I tagli fanno $2 \times 3 = 6$ caselle uguali, quindi ogni casella è $\frac{1}{6}$ del quadrato. Guarda la @fig:common-area-halves-thirds.

::: figure fig:common-area-halves-thirds {fig=s5-common-area-halves-thirds width=0.95}
(a) La metà è la colonna a sinistra, 3 delle 6 caselle. (b) Il terzo è la riga in alto, 2 delle 6 caselle. (c) Insieme: 3 sesti e 2 sesti fanno 5 sesti.
:::

La metà colorata copre 3 caselle, quindi $\frac{1}{2} = \frac{3}{6}$. La riga in alto è un terzo del quadrato e copre 2 caselle, quindi $\frac{1}{3} = \frac{2}{6}$. Ora entrambe le frazioni sono in sesti e possiamo contare:

$$\frac{1}{2} + \frac{1}{3} = \frac{3}{6} + \frac{2}{6} = \frac{5}{6}$$

Il nastro di Lan e Kim è lungo $\frac{5}{6}$ m. È più di $\frac{1}{2}$ m, come deve essere. I sesti sono un [[common-denominator|denominatore comune]] delle metà e dei terzi: sia le metà sia i terzi si possono dividere in sesti.

## Perché il prodotto funziona sempre

Nel Capitolo 4 hai usato lo stesso quadrato per confrontare due frazioni. Funziona con qualsiasi coppia di denominatori. Taglia il quadrato in colonne per il primo denominatore e in righe per il secondo. Le caselle sono le parti della nuova grandezza. Il loro numero è il prodotto dei due denominatori. Ogni colonna contiene tante caselle quante sono le righe, quindi la prima frazione è fatta di caselle intere. Ogni riga contiene tante caselle quante sono le colonne, quindi anche la seconda frazione è fatta di caselle intere.

::: example ex:common-two-thirds-quarter (Due terzi e un quarto)
Calcola $\frac{2}{3} + \frac{1}{4}$. Taglia un quadrato in 3 colonne e 4 righe. Ci sono $3 \times 4 = 12$ caselle, quindi ogni casella è un dodicesimo. Nella @fig:common-area-proof (a), 2 delle 3 colonne sono colorate. Ogni colonna ha 4 caselle, quindi $\frac{2}{3} = \frac{2 \times 4}{3 \times 4} = \frac{8}{12}$. Nella (b), 1 delle 4 righe è tratteggiata. Ogni riga ha 3 caselle, quindi $\frac{1}{4} = \frac{1 \times 3}{4 \times 3} = \frac{3}{12}$. Poi $\frac{8}{12} + \frac{3}{12} = \frac{11}{12}$.
:::

::: figure fig:common-area-proof {fig=s5-common-area-proof width=0.95}
(a) Un quadrato in 3 colonne e 4 righe, con 2 colonne colorate: $\frac{2}{3} = \frac{8}{12}$. (b) Lo stesso quadrato con 1 riga tratteggiata: $\frac{1}{4} = \frac{3}{12}$. (c) Insieme: 8 dodicesimi e 3 dodicesimi fanno 11 dodicesimi.
:::

::: proposition prop:common-add-unlike (Sommare con il prodotto dei denominatori)
Siano $\frac{a}{b}$ e $\frac{c}{d}$ due frazioni. Allora
$$\frac{a}{b} + \frac{c}{d} = \frac{a \times d + c \times b}{b \times d}$$
Per esempio, $\frac{2}{3} + \frac{1}{4} = \frac{2 \times 4 + 1 \times 3}{3 \times 4} = \frac{11}{12}$.
:::

::: proof (Perché funziona)
Taglia un quadrato in $b$ colonne e $d$ righe, come nella @fig:common-area-proof. Ci sono $b \times d$ caselle uguali, quindi ogni casella è $\frac{1}{b \times d}$ del quadrato. La frazione $\frac{a}{b}$ è $a$ colonne. Ogni colonna ha $d$ caselle, quindi $\frac{a}{b}$ è $a \times d$ caselle. La frazione $\frac{c}{d}$ è $c$ righe. Ogni riga ha $b$ caselle, quindi $\frac{c}{d}$ è $c \times b$ caselle. Ora entrambe le frazioni sono contate in caselle della stessa grandezza. Insieme fanno $a \times d + c \times b$ caselle e ogni casella è $\frac{1}{b \times d}$. È proprio la frazione della proposizione.
:::

Non devi imparare la formula a memoria. Ricorda il quadrato: colonne per una frazione, righe per l'altra, e conta le caselle.

::: example ex:common-half-fifth (Una metà e un quinto)
Calcola $\frac{1}{2} + \frac{1}{5}$. Il prodotto dei denominatori è $2 \times 5 = 10$. Quindi contiamo in decimi: $\frac{1}{2} = \frac{5}{10}$ e $\frac{1}{5} = \frac{2}{10}$. La somma è $\frac{7}{10}$. Con la formula: $\frac{1 \times 5 + 1 \times 2}{2 \times 5} = \frac{7}{10}$.
:::

::: example ex:common-more-than-one (Una somma maggiore di uno)
Calcola $\frac{1}{2} + \frac{2}{3}$. Contiamo in sesti: $\frac{1}{2} = \frac{3}{6}$ e $\frac{2}{3} = \frac{4}{6}$. La somma è $\frac{7}{6}$. È un intero, $\frac{6}{6}$, più un sesto. Nella prima sezione abbiamo visto che questa somma deve essere più di 1, e lo è. Nel Capitolo 7 imparerai a scrivere $\frac{7}{6}$ come $1\frac{1}{6}$.
:::

::: pitfall pit:common-cells-not-columns (Conta le caselle, non le colonne)
In $\frac{1}{2} + \frac{1}{3}$, la metà è 1 colonna e il terzo è 1 riga. Non dire che la somma è «2 strisce». Colonne e righe non sono della stessa grandezza. Conta le caselle: 3 caselle e 2 caselle, quindi 5 caselle su 6.
:::

::: check chk:multiply-denominators
1. Disegna un quadrato per trovare $\frac{1}{3} + \frac{1}{5}$. Quante caselle ha? Qual è la somma?
2. Usa la formula per calcolare $\frac{3}{4} + \frac{1}{5}$.
3. Calcola $\frac{2}{5} + \frac{1}{3}$. La somma è minore di 1?
:::
