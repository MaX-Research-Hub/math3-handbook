---
title: Anelli noetheriani e teorema della base di Hilbert
source: content/A4-rings/11-noetherian-rings/index.md
source_hash: "cbbd6dc2"
translator: agent
reviewed_by: ""
---

In un dominio a ideali principali ogni ideale ha un generatore. L'anello $F[x, y]$ dei polinomi in due variabili non è di questo tipo: l'ideale $(x, y)$ richiede due generatori (@prop:pring-not-principal). Quanti generatori può richiedere un ideale di $F[x, y]$? L'ideale $(x, y)^n$ è generato dagli $n + 1$ monomi $x^n, x^{n-1}y, \dots, y^n$, e nessuno di essi si può eliminare. Quindi non esiste un limite. Ma ogni ideale di $F[x, y]$ ha un insieme finito di generatori. Questo è il teorema della base di Hilbert, e vale per polinomi in un numero qualsiasi di variabili.

Il caso più semplice mostra l'idea. Un ideale di $F[x, y]$ generato da monomi si rappresenta come un insieme di punti $(a, b)$ nel piano, uno per ogni monomio $x^a y^b$ che esso contiene. Con ogni punto contiene tutto il quarto di piano sopra e a destra. L'insieme ha l'aspetto di una scalinata, e i generatori che richiede sono gli angoli della scalinata (@fig:noeth-opening). Una scalinata nel quarto di piano ha solo un numero finito di angoli.

::: figure fig:noeth-opening {fig=a4-noeth-opening width=0.6}
L'ideale monomiale $I = (x^5, x^3y, xy^2, y^4)$ di $F[x, y]$. Un punto $(a, b)$ rappresenta il monomio $x^a y^b$. La regione ombreggiata contiene i monomi di $I$, e i suoi quattro angoli sono i quattro generatori. I dieci punti sotto la scalinata sono i monomi esterni a $I$, e le loro classi formano una base di $F[x, y]/I$.
:::

Il capitolo parte da una condizione che Noether pose alla base della teoria degli ideali. Un anello soddisfa la *condizione della catena ascendente* quando ogni catena ascendente di ideali si ferma. Questa condizione equivale a richiedere che ogni ideale sia finitamente generato. Il Capitolo 4 l'ha usata per i domini a ideali principali per dimostrare la fattorizzazione unica. Qui diventa la definizione di anello noetheriano, e si applica anche ai moduli.

Il resto del capitolo usa questa condizione. Il teorema della base di Hilbert dice che $R[x]$ è noetheriano quando $R$ lo è. Il lemma di Dickson dà la rappresentazione a scalinata per gli ideali monomiali. Una varietà, cioè l'insieme degli zeri comuni di alcuni polinomi, è l'insieme degli zeri di un numero finito di essi. In un dominio noetheriano ogni elemento si scompone in irriducibili, sebbene non sempre in un unico modo, e ogni ideale è un'intersezione di un numero finito di ideali primari. Il capitolo termina con la condizione della catena discendente e gli anelli artiniani. Un pacchetto Go calcola con ideali monomiali.

## Obiettivi

Dopo questo capitolo saprai:

- esporre le tre forme equivalenti della condizione della catena ascendente, e dimostrare che sono equivalenti;
- stabilire se un anello o un modulo è noetheriano, usando quozienti, sottomoduli, generazione finita e gli esempi del capitolo;
- dimostrare il teorema della base di Hilbert mediante gli ideali dei coefficienti direttori, e dedurre che $F[x_1, \dots, x_n]$ e $\mathbb{Z}[x_1, \dots, x_n]$ sono noetheriani;
- trovare i generatori minimali e la scalinata di un ideale monomiale, e usare il lemma di Dickson;
- descrivere l'insieme degli zeri di alcuni polinomi, e spiegare perché un numero finito di equazioni definisce ogni varietà;
- dimostrare che le scomposizioni in irriducibili esistono in un dominio noetheriano;
- riconoscere gli ideali primari, e scomporre un ideale di $\mathbb{Z}$ o un ideale monomiale in ideali primari;
- distinguere la condizione della catena ascendente da quella discendente, con esempi di ciascuna.

## Prerequisiti

Dai Capitoli 1 e 2 servono gli [[ideal|ideali]], gli [[generated-ideal|ideali generati]], gli [[quotient-ring|anelli quoziente]], gli [[prime-ideal|ideali primi]] e gli [[maximal-ideal|ideali massimali]], e il teorema di corrispondenza per gli ideali (@thm:rquo-correspondence). Dal Capitolo 4 servono i [[principal-ideal-domain|domini a ideali principali]], gli [[irreducible-element|elementi irriducibili]] e i [[unique-factorization-domain|domini a fattorizzazione unica]], con le catene di ideali principali del @lem:ufd-ascending-principal. Dal Capitolo 5 servono gli [[polynomial-ring|anelli di polinomi]] in una e più variabili. Dal Capitolo 8 servono i [[module|moduli]], i [[submodule|sottomoduli]] e i [[quotient-module|moduli quoziente]], con i teoremi di isomorfismo per i moduli (@thm:modh-isomorphism-theorems). Da A1 servono gli [[vector-space|spazi vettoriali]] e la [[dimension|dimensione]].
