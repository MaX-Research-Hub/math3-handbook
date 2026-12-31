---
title: Un primo sguardo ai gruppi di Lie
source: content/G4-manifolds/12-lie-groups/index.md
source_hash: "6e04b711"
translator: agent
reviewed_by: ""
---

La circonferenza unitaria $S^1 \subset \mathbb{C}$ è una varietà liscia e un gruppo, e il prodotto $e^{is} e^{it} = e^{i(s + t)}$ è liscio nei due fattori. I quaternioni unitari formano la sfera $S^3$, anch'essa una varietà e un gruppo. Le rotazioni dello spazio formano $SO(3)$, che il Capitolo 1 ha rappresentato come una palla con punti di bordo opposti identificati (@fig:lgp-opening). Un gruppo che è una varietà, con operazioni lisce, è un gruppo di Lie. Il suo spazio tangente nell'identità ha una parentesi, e questo piccolo oggetto lineare controlla gran parte del gruppo.

::: figure fig:lgp-opening {fig=g4-lgp-opening width=1.0}
Tre gruppi di Lie. (a) La circonferenza $S^1$ dei numeri complessi di modulo $1$, con i punti $e^{2\pi i k/12}$, un sottogruppo di ordine $12$. (b) La sfera $S^3$ dei quaternioni unitari nell'immagine stereografica da $-1$, disegnata con le circonferenze di Hopf: ogni circonferenza è una classe laterale $q \, S^1$ del sottogruppo $\{ \cos t + \sin t \, i \}$. (c) Il gruppo delle rotazioni $SO(3)$ come palla di raggio $\pi$, con una coppia di punti di bordo opposti che rappresentano la stessa rotazione.
:::

La Sezione 12.1 definisce i gruppi di Lie, dà i primi esempi e dimostra che ogni gruppo di Lie è orientabile con fibrato tangente banale. La Sezione 12.2 raccoglie i gruppi di matrici del Capitolo 3 con le loro dimensioni e componenti, e mostra che $SU(2)$ è $S^3$. La Sezione 12.3 costruisce l'algebra di Lie dai campi vettoriali invarianti a sinistra e la calcola per i gruppi di matrici, dove la parentesi è il commutatore delle matrici. Si conclude con le forme invarianti, che calcolano i gruppi di de Rham di $T^n$ e $S^3$.

La Sezione 12.4 integra i campi invarianti a sinistra in sottogruppi a un parametro e definisce l'applicazione esponenziale. Per $SO(3)$ è la formula di Rodrigues, e per $SL(2, \mathbb{R})$ non è suriettiva. La Sezione 12.5 passa agli omomorfismi, dimostra $\det e^A = e^{\operatorname{tr} A}$ e dimostra il teorema dei sottogruppi chiusi per i gruppi di matrici. La Sezione 12.6 studia le azioni lisce e scrive le sfere, gli spazi proiettivi, le grassmanniane e il piano iperbolico come quozienti di gruppi. La Sezione 12.7 costruisce il rivestimento doppio $S^3 \to SO(3)$ e mostra che il laccio delle rotazioni di $2\pi$ non si può contrarre, mentre il doppio di quel laccio sì. La Sezione 12.8 confronta i gruppi di isometrie della sfera e del piano iperbolico studiati in G2.

## Obiettivi

Dopo questo capitolo potrai:

- verificare che un gruppo di matrici o di applicazioni è un gruppo di Lie, e determinarne la dimensione;
- calcolare i campi invarianti a sinistra di un gruppo piccolo e l'algebra di Lie di un gruppo di matrici, con le sue parentesi;
- calcolare esponenziali in $\mathfrak{so}(3)$, $\mathfrak{su}(2)$ e $\mathfrak{sl}(2, \mathbb{R})$, e stabilire se un elemento di $SL(2, \mathbb{R})$ è un esponenziale;
- usare la derivata di un omomorfismo, e determinare l'algebra di Lie di un sottogruppo chiuso;
- scrivere uno spazio omogeneo come quoziente $G/H$ e calcolare la sua dimensione;
- trasformare un quaternione unitario in una rotazione e viceversa, e spiegare perché $q$ e $-q$ danno la stessa rotazione;
- calcolare esponenziali di matrici e rotazioni con quaternioni al calcolatore, e controllarli con le formule.

## Prerequisiti

Capitolo 1: il gruppo delle rotazioni come palla e la formula di Rodrigues. Capitolo 3: submersioni, carte adattate e i gruppi di matrici come insiemi di livello. Capitolo 5: curve integrali, flussi, campi correlati e la parentesi di Lie. Capitolo 6: fibrati tangenti banali. Capitolo 11: il teorema di Frobenius globale, usato nell'idea di una dimostrazione. Da G1, gruppi topologici e connessione. Da G2, il modello dell'iperboloide e i gruppi di isometrie dei tre piani. Da A1, l'esponenziale di una matrice. Da A3, azioni di gruppi, orbite e stabilizzatori.
