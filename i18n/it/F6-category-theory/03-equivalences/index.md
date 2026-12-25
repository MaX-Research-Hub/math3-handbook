---
title: Equivalenze di categorie
source: content/F6-category-theory/03-equivalences/index.md
source_hash: "7ce81994"
translator: agent
reviewed_by: ""
---

Quando due categorie sono la stessa cosa? Il Capitolo 2 ha dato una prima risposta: un isomorfismo di categorie, cioè un funtore con un funtore inverso. Per le categorie piccole si tratta di un isomorfismo in $\mathsf{Cat}$. Questa risposta è troppo restrittiva per la maggior parte dei casi che interessano. La @fig:eqv-opening mostra l'esempio principale. La categoria $\mathrm{Mat}_K$ ha un oggetto $n$ per ogni dimensione, e una matrice è un morfismo. La categoria $\mathsf{FinVect}_K$ degli spazi di dimensione finita ha molti oggetti di ogni dimensione, tutti isomorfi tra loro. Un funtore dalla prima alla seconda non può avere un funtore inverso, eppure entrambe le categorie descrivono la stessa algebra lineare.

::: figure fig:eqv-opening {fig=f6-eqv-opening width=0.85}
A sinistra: la categoria $\mathrm{Mat}_K$, con un oggetto $n$ per ogni dimensione. A destra: la categoria $\mathsf{FinVect}_K$, dove ogni dimensione ha molti oggetti, qui raggruppati in classi di spazi isomorfi. Le frecce tratteggiate mandano $n$ in $K^n$. Il programma conta, sul campo con due elementi e per $m, n \le 2$, le applicazioni lineari $K^m \to K^n$, e verifica che ce ne sono $2^{mn}$, una per ogni matrice.
:::

Il rimedio è chiedere meno. Un'equivalenza di categorie è una coppia di funtori i cui composti non sono uguali ai funtori identità, ma sono naturalmente isomorfi a essi. Oggetti isomorfi possono così essere mandati a un solo oggetto, e un singolo oggetto può tornare come una qualsiasi delle sue copie isomorfe. Questo capitolo mostra che $\mathrm{Mat}_K$ e $\mathsf{FinVect}_K$ sono equivalenti, che un preordine è equivalente all'insieme parzialmente ordinato delle sue classi di elementi isomorfi, e che ogni categoria è equivalente a uno scheletro. Uno scheletro è una sottocategoria piena con un oggetto per ogni classe di oggetti isomorfi.

Un funtore fa parte di un'equivalenza esattamente quando è fedele e completa e ogni oggetto della destinazione è isomorfo a un'immagine. Questo criterio è lo strumento del capitolo. Un'equivalenza con una categoria opposta è una dualità. Gli insiemi finiti sono duali alle algebre di Boole finite, gli spazi di dimensione finita sono duali a sé stessi tramite $V \mapsto V^{*}$, e i gruppi abeliani finiti sono duali a sé stessi tramite i loro gruppi dei caratteri. L'ultima sezione chiede quali proprietà un'equivalenza conserva. La risposta è una regola per il resto del libro: una nozione di teoria delle categorie non dovrebbe cambiare quando si sostituisce una categoria con una equivalente.

Un pacchetto Go `equiv` classifica gli oggetti di una categoria finita in classi di oggetti isomorfi, costruisce uno scheletro, verifica il criterio e calcola con la controimmagine di sottoinsiemi.

## Obiettivi

Dopo questo capitolo saprai:

- decidere se un funtore è un isomorfismo di categorie, e dimostrare che $\mathsf{Ab}$ e $\mathsf{Mod}_{\mathbb{Z}}$ sono isomorfe;
- definire un'equivalenza di categorie tramite isomorfismi naturali $G \circ F \cong 1$ e $F \circ G \cong 1$, e dare esempi di equivalenze presi dall'algebra lineare, dagli ordini e dai gruppi;
- dimostrare che un funtore è un'equivalenza esattamente quando è fedele e completa e ogni oggetto della destinazione è isomorfo a un'immagine;
- costruire lo scheletro di una categoria, e usare gli scheletri per confrontare categorie;
- dimostrare che gli insiemi finiti sono duali alle algebre di Boole finite, e che gli spazi di dimensione finita e i gruppi abeliani finiti sono duali a sé stessi;
- elencare ciò che un'equivalenza conserva, e spiegare perché il numero degli oggetti non è una di queste cose.

## Prerequisiti

Dal Capitolo 1 servono gli [[category-isomorphism|isomorfismi in una categoria]], i [[groupoid|gruppoidi]], la categoria di un [[preorder|preordine]], la [[matrix-category|categoria delle matrici]], la [[opposite-category|categoria opposta]], le [[full-subcategory|sottocategorie piene]] e le [[small-category|categorie piccole]]. Dal Capitolo 2 servono i [[functor|funtori]], i [[contravariant-functor|funtori contravarianti]], i [[fully-faithful-functor|funtori pienamente fedeli]], gli [[natural-isomorphism|isomorfismi naturali]], la [[functor-category|categoria di funtori]] e la [[category-of-categories|categoria delle categorie piccole]]. Da A1 serve la [[dimension|dimensione]] (A1, Capitolo 5) e gli [[isomorphism|isomorfismi]] di spazi vettoriali (A1, Capitolo 6). Da A2 serve lo [[dual-space|spazio duale]], la [[dual-map|applicazione duale]] e il [[double-dual|biduale]] (A2, Capitolo 3). Da A3 servono i [[symmetric-group|gruppi simmetrici]] (A3, Capitolo 1) e i [[abelian-invariant-factors|fattori invarianti]] di un gruppo abeliano finito (A3, Capitolo 8). Da A4 servono i [[module|moduli]] (A4, Capitolo 8). Da F1 serve l'[[power-set|insieme delle parti]], l'[[preimage|controimmagine]], le [[equivalence-relation|relazioni di equivalenza]] e gli [[quotient-set|insiemi quoziente]] (F1, Capitolo 6).
