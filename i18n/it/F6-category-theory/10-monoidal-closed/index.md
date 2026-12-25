---
title: Categorie monoidali e cartesiane chiuse
source: content/F6-category-theory/10-monoidal-closed/index.md
source_hash: "a4fc2969"
translator: agent
reviewed_by: ""
---

Il prodotto di insiemi si comporta come il prodotto di numeri. Gli insiemi $(A \times B) \times C$ e $A \times (B \times C)$ non sono uguali, ma $((a, b), c) \mapsto (a, (b, c))$ è una biiezione tra i due, e un insieme con un solo punto è un'unità a meno di biiezione. Una categoria monoidale ha un prodotto di oggetti che è associativo e ha un'unità a meno di isomorfismi dati, che soddisfano il pentagono e il triangolo. Anche le potenze dei numeri hanno un riscontro: un'applicazione $f \colon X \times Y \to Z$ è la stessa cosa di un'applicazione $\hat{f} \colon X \to Z^Y$ i cui valori sono applicazioni (@fig:mcc-curry).

::: figure fig:mcc-curry {fig=f6-mcc-curry width=0.9}
Un'applicazione di due variabili e la sua forma currificata, come due tabelle, per $X = \{0, 1\}$, $Y = \{0, 1\}$ e $Z = \{0, 1, 2\}$. A sinistra: la tabella di un'applicazione $f \colon X \times Y \to Z$, con una riga per ciascuna delle quattro coppie $(x, y)$. A destra: la tabella dell'applicazione currificata $\hat{f} \colon X \to Z^Y$, con una riga per ogni $x$. Ogni elemento è un'applicazione $Y \to Z$, scritta come la coppia dei suoi valori in $0$ e $1$. Il programma verifica che la currificazione è una biiezione dalle $3^4 = 81$ applicazioni $X \times Y \to Z$ alle $9^2 = 81$ applicazioni $X \to Z^Y$, e che l'operazione opposta è la sua inversa.
:::

Una categoria con prodotti finiti in cui ogni funtore $- \times A$ ha un aggiunto destro è cartesiana chiusa. Gli insiemi, le categorie piccole e i prefasci sono cartesiani chiusi, mentre gli spazi topologici non lo sono. Una categoria monoidale chiusa chiede lo stesso per $- \otimes A$, e gli spazi vettoriali con il prodotto tensoriale ne sono l'esempio principale.

Il capitolo definisce le categorie monoidali ed enuncia il teorema di coerenza di Mac Lane: ogni diagramma costruito con gli associatori e gli unitori commuta. Gli intrecci aggiungono un isomorfismo naturale $A \otimes B \to B \otimes A$. Un oggetto monoide è un monoide dentro una categoria monoidale, e le monadi del Capitolo 8 sono oggetti monoidi. Il capitolo si conclude con il $\lambda$-calcolo con tipi semplici, i cui termini sono i morfismi delle categorie cartesiane chiuse.

Un pacchetto Go `monoidal` calcola prodotti di Kronecker, verifica il pentagono e gli esagoni con matrici di permutazione segnate, e currifica applicazioni tra insiemi finiti.

## Obiettivi

Dopo questo capitolo sei in grado di:

- definire le categorie monoidali e dare la loro struttura per insiemi, spazi vettoriali, endofuntori e monoidi;
- enunciare il teorema di coerenza e definire funtori monoidali lassi e forti;
- definire categorie monoidali intrecciate e simmetriche e dare la regola dei segni sugli spazi vettoriali graduati;
- definire gli oggetti monoidi e identificarli in cinque categorie monoidali;
- definire le categorie monoidali chiuse e le categorie cartesiane chiuse e dimostrare che gli spazi vettoriali, gli insiemi e i prefasci sono chiusi;
- dimostrare che gli spazi topologici non sono cartesiani chiusi;
- leggere un $\lambda$-termine tipizzato come morfismo di una categoria cartesiana chiusa.

## Prerequisiti

Il capitolo usa le [[functor-category|categorie di funtori]] e la composizione orizzontale (@def:fnt-functor-category, @def:fnt-horizontal), gli [[natural-isomorphism|isomorfismi naturali]] (@def:fnt-natural-iso), i [[categorical-product|prodotti]] (@def:lim-product) e le [[adjunction|aggiunzioni]] (@def:adj-adjunction) con il loro caso esponenziale (@prop:adj-exponential). Usa il [[yoneda-lemma|lemma di Yoneda]] (@thm:yon-lemma) e le [[monad|monadi]] (@def:mnd-monad). Gli esempi vengono dal [[tensor-product|prodotto tensoriale]] di A2 (@thm:tp-universal) e dalla [[evaluation-map|applicazione di valutazione]] di G1 (@thm:fsp-exponential-law).
