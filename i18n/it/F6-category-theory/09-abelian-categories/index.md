---
title: Categorie additive e abeliane
source: content/F6-category-theory/09-abelian-categories/index.md
source_hash: "796b1902"
translator: agent
reviewed_by: ""
---

Nella categoria $\mathsf{Ab}$ dei gruppi abeliani, i morfismi tra due oggetti formano un gruppo abeliano. Due omomorfismi $f, g \colon A \to B$ hanno la somma $f + g$, e la composizione è distributiva rispetto a questa somma. Ogni omomorfismo ha un nucleo e un conucleo, e il primo teorema di isomorfismo identifica $A / \ker f$ con l'immagine di $f$. Le categorie $\mathsf{Mod}_R$ dei moduli hanno la stessa struttura. Una categoria abeliana è una categoria con questa struttura, espressa solo in termini di morfismi. In una categoria abeliana le successioni esatte hanno senso, e la @fig:abc-exact mostra due successioni esatte brevi di gruppi abeliani finiti.

::: figure fig:abc-exact {fig=f6-abc-exact width=0.9}
Successioni esatte brevi di gruppi abeliani finiti, dove l'ordine del gruppo centrale è il prodotto degli ordini dei gruppi esterni. A sinistra: la successione $0 \to \mathbb{Z}/4 \to \mathbb{Z}/12 \to \mathbb{Z}/3 \to 0$, dove la prima applicazione è $x \mapsto 3x$ e la seconda è la riduzione modulo $3$. Gli ordini sono $4$, $12$ e $3$, e $12 = 4 \cdot 3$. A destra: le successioni $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ e $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ hanno gli stessi ordini $2$, $4$ e $2$, ma $\mathbb{Z}/4$ ha un elemento di ordine $4$ e $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ no. Il programma verifica l'esattezza in ogni posizione elencando nuclei e immagini, e trova gli ordini degli elementi.
:::

Il capitolo costruisce la definizione per gradi. Un oggetto nullo dà i morfismi nulli. I gruppi abeliani di morfismi danno le categorie preadditive, e i biprodotti danno le categorie additive, dove un morfismo tra somme dirette è una matrice di morfismi. I nuclei e i conuclei sono limiti e colimiti di una forma speciale. Una categoria abeliana è una categoria additiva con nuclei e conuclei in cui coimmagine e immagine di ogni morfismo coincidono. Poi i funtori tra categorie abeliane possono conservare l'esattezza a sinistra, a destra o su entrambi i lati, e i funtori Hom e gli aggiunti sono i primi esempi.

L'ultima parte del capitolo dimostra il lemma dei cinque e il lemma del serpente con inseguimenti di diagrammi nei moduli. Il teorema di immersione di Freyd-Mitchell afferma che ogni categoria abeliana piccola si immerge in una categoria di moduli tramite un funtore esatto pienamente fedele. Quindi questi inseguimenti di diagrammi dimostrano i lemmi in ogni categoria abeliana.

Un pacchetto Go `abelian` calcola con omomorfismi tra gruppi abeliani finiti $\mathbb{Z}/n_1 \oplus \dots \oplus \mathbb{Z}/n_k$, dati tramite matrici intere. Trova nuclei e immagini e verifica l'esattezza. Calcola il nucleo e il conucleo di una matrice intera mediante la forma normale di Smith. Calcola anche l'applicazione di connessione del lemma del serpente e verifica il lemma dei cinque su esempi finiti.

## Obiettivi

Dopo questo capitolo sei in grado di:

- definire oggetti nulli e morfismi nulli, e trovarli negli insiemi puntati, nei gruppi e nei moduli;
- definire categorie preadditive e additive e biprodotti, e calcolare con i morfismi tra biprodotti come matrici;
- definire nuclei e conuclei tramite proprietà universali, calcolarli per matrici intere mediante la forma normale di Smith, e riconoscere i monomorfismi tramite i nuclei;
- definire le categorie abeliane, dimostrare che una categoria additiva con nuclei e conuclei è abeliana esattamente quando coimmagini e immagini coincidono, e mostrare che alcune categorie additive non sono abeliane;
- definire funtori esatti a sinistra, esatti a destra ed esatti, e dimostrare che i funtori Hom sono esatti a sinistra e che gli aggiunti conservano l'esattezza da un lato;
- dimostrare il lemma dei cinque, il lemma del serpente e il lemma tre per tre mediante inseguimenti di diagrammi;
- enunciare il teorema di immersione di Freyd-Mitchell, e spiegare perché gli inseguimenti di diagrammi nei moduli dimostrano i lemmi in ogni categoria abeliana.

## Prerequisiti

Il capitolo usa [[category|categorie]], [[functor|funtori]], [[monomorphism|monomorfismi]] ed [[epimorphism|epimorfismi]] (@def:cat-mono-epi), [[categorical-product|prodotti]] e [[coproduct|coprodotti]] (@def:lim-product), [[equalizer|equalizzatori]] e [[coequalizer|coequalizzatori]] (@def:lim-equalizer), e [[adjunction|aggiunzioni]] (@def:adj-adjunction). Gli esempi vengono da [[abelian-group|gruppi abeliani]] e [[module|moduli]] (A3 e A4). Il capitolo usa anche [[exact-sequence|successioni esatte]] di spazi vettoriali (@def:quo-exact-sequence), le [[split-exact-sequence|successioni esatte scisse]] di moduli (@def:modh-split) e la [[smith-normal-form|forma normale di Smith]] (@thm:snf-smith).
