---
title: Funtori e trasformazioni naturali
source: content/F6-category-theory/02-functors/index.md
source_hash: "c46f0c3f"
translator: agent
reviewed_by: ""
---

Una categoria ha frecce tra i suoi oggetti. Questo capitolo mette frecce tra le categorie, e poi frecce tra quelle frecce. La @fig:fnt-functor mostra il primo tipo in un caso piccolo. La categoria $\mathsf{3}$ dell'ordine $0 < 1 < 2$ viene mandata nella categoria $\mathsf{2}$ dell'ordine $0 < 1$: ogni oggetto va in un oggetto, ogni freccia in una freccia, e identità e composti si conservano.

::: figure fig:fnt-functor {fig=f6-fnt-functor width=0.8}
Un funtore da $\mathsf{3}$ a $\mathsf{2}$. Gli oggetti $0, 1, 2$ vanno in $0, 1, 1$. Ogni freccia $x \to y$ va nella freccia dall'immagine di $x$ all'immagine di $y$, quindi la freccia $1 \to 2$ va nell'identità di $1$, disegnata come un cappio. Il programma verifica che le identità vadano in identità e i composti in composti.
:::

Una tale applicazione è un funtore. I funtori erano già ovunque nei libri precedenti, anche se senza nome. Un gruppo ha un insieme sottostante, e un omomorfismo ha un'applicazione sottostante: questo è un funtore da $\mathsf{Grp}$ a $\mathsf{Set}$. Un insieme $S$ dà il gruppo libero $F(S)$, e un'applicazione tra insiemi dà un omomorfismo tra gruppi liberi: questo è un funtore nel verso opposto. Uno spazio vettoriale $V$ dà il suo spazio duale $V^{*}$, e un'applicazione lineare $T$ dà la sua applicazione duale $T'$, che va nel verso opposto. Uno spazio dà il suo insieme delle componenti connesse per cammini, e un gruppo dà il suo massimo quoziente abeliano. Ciascuna di queste è una regola sugli oggetti che agisce anche sulle applicazioni e conserva identità e composti.

Il secondo tipo di freccia risponde a una vecchia domanda di A2. Lì, l'applicazione da uno spazio $V$ al suo biduale $V^{**}$ era stata definita senza una base, mentre ogni isomorfismo da $V$ a $V^{*}$ ne richiedeva una. La parola «naturale» per la prima applicazione riceve qui la sua definizione: una trasformazione naturale è una famiglia di applicazioni, una per ogni oggetto, che commuta con ogni morfismo. L'applicazione del biduale è naturale, e su $\mathbb{Q}$ nessun isomorfismo da $V$ a $V^{*}$ lo è. Il determinante, l'applicazione quoziente $G \to G/G'$ e l'applicazione $x \mapsto \{x\}$ nell'insieme delle parti sono anch'esse naturali.

I funtori da una categoria $\mathcal{C}$ a una categoria $\mathcal{D}$, con le trasformazioni naturali tra loro, formano una nuova categoria, la categoria di funtori. Un'azione di gruppo è un funtore uscente dalla categoria con un solo oggetto del gruppo, e un'applicazione equivariante è una trasformazione naturale, quindi le azioni di un gruppo formano una categoria di funtori. Il capitolo si conclude con la categoria $\mathsf{Cat}$ delle categorie piccole e con i funtori di due variabili, come $\operatorname{Hom}$.

Un pacchetto Go `functors` aggiunge i funtori al pacchetto `fincat` del Capitolo 1. Verifica le leggi di un funtore, stabilisce se un funtore è fedele o pieno, ed elenca le trasformazioni naturali tra due funtori.

## Obiettivi

Dopo questo capitolo saprai:

- verificare che una regola sugli oggetti e sui morfismi è un funtore, e descrivere i funtori dimenticanti, i funtori liberi, il funtore delle parti, l'abelianizzazione e il funtore delle componenti connesse per cammini;
- riconoscere un funtore contravariante, come lo spazio duale, la controimmagine e $\operatorname{Hom}(-, X)$, come funtore uscente dalla categoria opposta;
- stabilire se un funtore è fedele, pieno o pienamente fedele, e usare un funtore fedele verso $\mathsf{Set}$ per dire che una categoria è concreta;
- leggere un'azione di gruppo, una rappresentazione e un diagramma di insiemi come funtori;
- dimostrare che una famiglia di applicazioni è una trasformazione naturale, e dimostrare che l'applicazione del biduale è naturale mentre su $\mathbb{Q}$ nessun isomorfismo $V \to V^{*}$ lo è;
- comporre trasformazioni naturali verticalmente e orizzontalmente, e usare la legge di scambio;
- lavorare nella categoria di funtori $[\mathcal{C}, \mathcal{D}]$ e in $\mathsf{Cat}$, e usare funtori di due variabili.

## Prerequisiti

Dal Capitolo 1 servono [[category|categorie]], [[morphism|morfismi]], [[identity-morphism|identità]], [[commutative-diagram|diagrammi commutativi]], [[category-isomorphism|isomorfismi in una categoria]], la categoria $\mathsf{B}M$ di un [[monoid|monoide]], la categoria di un [[preorder|preordine]], la [[matrix-category|categoria delle matrici]], la [[opposite-category|categoria opposta]] e la [[product-category|categoria prodotto]]. Da A2 servono lo [[dual-space|spazio duale]], l'[[dual-map|applicazione duale]] e il [[double-dual|biduale]] (A2, Capitolo 3). Da A4 servono le [[ring-unit|unità]] di un anello (A4, Capitolo 1). Da A3 serve il [[general-linear-group|gruppo lineare generale]] (A3, Capitolo 1), il [[center-of-group|centro]] di un gruppo e l'[[abelianization|abelianizzazione]] (A3, Capitolo 3), e le [[group-action|azioni di gruppo]] (A3, Capitolo 4). Da A1 serve il [[determinant|determinante]] (A1, Capitolo 7). Da G1 servono le [[path-component|componenti connesse per cammini]] (G1, Capitolo 4). Da F1 serve l'[[power-set|insieme delle parti]] e la [[preimage|controimmagine]].
