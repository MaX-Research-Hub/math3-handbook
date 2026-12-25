---
title: Formalizzare un capitolo di A1 dall'inizio alla fine
source: content/F4-formal-mathematics/09-formalizing-linear-maps/index.md
source_hash: "ceb01666"
translator: agent
reviewed_by: ""
---

I capitoli precedenti hanno insegnato le parti di Lean una alla volta. Questo capitolo le mette insieme su un pezzo di matematica reale. Prende il Capitolo 6 di A1, sulle applicazioni lineari, e trasforma le sue definizioni, i suoi teoremi e le sue dimostrazioni in un unico file Lean che il verificatore accetta. Lungo la strada incontra le domande proprie di ogni formalizzazione. Che cosa costruiamo e che cosa prendiamo dalla libreria? Come si enuncia un teorema in modo che dica quello che dice il libro? Come si trasforma una dimostrazione su carta in una dimostrazione che una macchina può verificare? La @fig:fla-opening mostra gli enunciati di A1 che il capitolo formalizza, e l'ordine in cui lo fa.

::: figure fig:fla-opening {fig=f4-fla-opening width=1.0}
Gli enunciati di A1, Capitolo 6 che questo capitolo formalizza, con una freccia da ogni enunciato a ogni enunciato usato nella sua dimostrazione. La piccola etichetta in un nodo indica la sezione di questo capitolo che lo dimostra, oppure Es. per un esercizio. I due nodi grigi provengono da A1, Capitolo 5, e il capitolo li prende da Mathlib. Il teorema rango-nullità sta al centro: tutti i corollari dipendono da esso.
:::

La Sezione 9.1 traccia il piano: gli enunciati, il loro ordine, che cosa costruisce il capitolo e che cosa prende da Mathlib, e la struttura del file. La Sezione 9.2 definisce le applicazioni lineari due volte, una volta come struttura nostra e una volta come applicazioni di Mathlib, e dimostra che le due coincidono. La Sezione 9.3 definisce il nucleo e l'immagine, e dimostra che sono sottospazi e che un'applicazione è iniettiva esattamente quando il suo nucleo è nullo. La Sezione 9.4 dimostra che ogni applicazione lineare da $K^n$ a $K^m$ è una matrice. La Sezione 9.5 spiega perché il capitolo prende la teoria della dimensione da Mathlib, e mostra l'estensione di una base. La Sezione 9.6 dimostra il teorema rango-nullità due volte, una volta seguendo la dimostrazione di A1 e una volta in cinque righe con un quoziente. La Sezione 9.7 dimostra i corollari e guarda l'intero file.

## Obiettivi

Dopo questo capitolo saprai:

- Dividere un capitolo di matematica in enunciati, trovare l'ordine in cui dipendono l'uno dall'altro e decidere che cosa costruire e che cosa prendere da Mathlib;
- Scrivere enunciati formali per definizioni e teoremi di un libro, con le ipotesi giuste, e verificarli prima di qualsiasi dimostrazione;
- Definire una struttura per una nozione algebrica, dimostrare che coincide con la nozione di Mathlib e passare dall'una all'altra;
- Usare `LinearMap.ker`, `LinearMap.range`, `Submodule`, `Matrix.mulVecLin` e `Module.finrank` negli enunciati e nelle dimostrazioni;
- Trasformare una dimostrazione su carta in una dimostrazione Lean, passo per passo con `have`, e scegliere oggetti che rendano la dimostrazione breve;
- Confrontare le tue dimostrazioni con quelle di Mathlib e trovare il lemma di Mathlib di cui un passo ha bisogno.

## Prerequisiti

Ti servono i Capitoli da 1 a 8 di questo libro. In particolare ti servono le strutture e le classi del Capitolo 4 (la @def:cls-subtype), la gerarchia delle classi algebriche del Capitolo 5, le ricerche del Capitolo 6, le tattiche del Capitolo 7 e i quozienti della Sezione 8.6. Dalla matematica ti servono A1, Capitoli da 4 a 6: spazi vettoriali, sottospazi, basi e dimensione (il @thm:basis-exists), e applicazioni lineari con il teorema rango-nullità (il @thm:rank-nullity-maps). La Sezione 9.6 usa gli spazi quoziente di A2, Capitolo 2 (la @def:quo-quotient-space), ma spiega ciò di cui ha bisogno.
