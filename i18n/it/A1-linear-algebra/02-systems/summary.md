---
title: Riepilogo
source: content/A1-linear-algebra/02-systems/summary.md
source_hash: "f1ca05f7"
translator: agent
reviewed_by: ""
---

1. Un sistema lineare si può leggere in due modi. Nell'immagine per righe ogni equazione è una retta o un piano, e una soluzione è un punto che appartiene a tutte. Nell'immagine per colonne una soluzione è un elenco di pesi con cui la combinazione delle colonne è uguale al secondo membro.
2. Il sistema è $A\mathbf{x} = \mathbf{b}$, dove $A\mathbf{x}$ è la combinazione delle colonne di $A$ con le componenti di $\mathbf{x}$ come pesi. L'applicazione $\mathbf{x} \mapsto A\mathbf{x}$ rispetta somme e multipli.
3. Le tre operazioni per righe (scambiare due righe, moltiplicare una riga per un numero non nullo, aggiungere un multiplo di una riga a un'altra) sono invertibili e non modificano l'insieme delle soluzioni. L'eliminazione con queste operazioni, seguita dalla sostituzione all'indietro, risolve il problema del grano dell'inizio del capitolo: i tre raccolti rendono $9\frac{1}{4}$, $4\frac{1}{4}$ e $2\frac{3}{4}$ misure per fascio.
4. L'algoritmo di Gauss-Jordan porta ogni matrice alla forma a scala ridotta, e tale forma è unica. I suoi pivot sono i pivot della matrice e il loro numero è il rango.
5. Le incognite delle colonne pivot sono variabili pivot; le altre sono libere. Ogni variabile libera fornisce una soluzione speciale di $A\mathbf{x} = \mathbf{0}$, e ogni soluzione di $A\mathbf{x} = \mathbf{0}$ è una combinazione delle $n - \operatorname{rank} A$ soluzioni speciali in uno e un solo modo.
6. $A\mathbf{x} = \mathbf{b}$ ha una soluzione esattamente quando $\operatorname{rank}[A \mid \mathbf{b}] = \operatorname{rank} A$; altrimenti la riduzione per righe produce l'equazione $0 = 1$.
7. La soluzione generale di un sistema compatibile è una soluzione particolare più ogni soluzione di $A\mathbf{x} = \mathbf{0}$: $\mathbf{x} = \mathbf{x}_p + c_1\mathbf{s}_1 + \dots + c_k\mathbf{s}_k$. Quindi un sistema reale non ha soluzione, ne ha una, oppure ne ha infinite.
8. Un sistema omogeneo con più incognite che equazioni ha una soluzione diversa da $\mathbf{0}$. Una soluzione speciale registra come una colonna libera si costruisce dalle colonne pivot.
9. Le leggi di conservazione danno sistemi lineari: le leggi di Kirchhoff per le correnti, i flussi nei nodi, gli atomi in una reazione. Il rango conta le equazioni che portano informazione, e le variabili libere contano ciò che i dati non possono determinare.
10. L'eliminazione su $n$ equazioni costa circa $\frac{2}{3}n^3$ operazioni. Le frazioni esatte danno risposte esatte; l'aritmetica in virgola mobile arrotonda, il pivoting parziale tiene sotto controllo gli errori, e un sistema quasi singolare è sensibile in qualsiasi aritmetica.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $A\mathbf{x}$ | il prodotto matrice-vettore, una combinazione delle colonne di $A$ | @sec:two-pictures |
| $a_{ij}$ | l'elemento di $A$ nella riga $i$ e nella colonna $j$ | @sec:two-pictures |
| $[A \mid \mathbf{b}]$ | la matrice completa | @sec:elimination |
| $R_i \leftrightarrow R_j$ | scambia le righe $i$ e $j$ | @sec:elimination |
| $R_i \to cR_i$ | moltiplica la riga $i$ per $c \ne 0$ | @sec:elimination |
| $R_i \to R_i + cR_j$ | aggiunge $c$ volte la riga $j$ alla riga $i$ | @sec:elimination |
| $A \sim B$ | $A$ e $B$ sono equivalenti per righe | @sec:elimination |
| $\operatorname{rref}(A)$ | la forma a scala ridotta di $A$ | @sec:row-reduction |
| $\operatorname{rank} A$ | il rango di $A$, il numero dei pivot | @sec:row-reduction |
| $\mathbf{s}_f$ | la soluzione speciale per la variabile libera $x_f$ | @sec:row-reduction |
| $\mathbf{x}_p$ | una soluzione particolare | @sec:general-solution |
