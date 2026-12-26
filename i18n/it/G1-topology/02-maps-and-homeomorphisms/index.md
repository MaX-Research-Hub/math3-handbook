---
title: Applicazioni continue e omeomorfismi
source: content/G1-topology/02-maps-and-homeomorphisms/index.md
source_hash: "fb8d9fe0"
translator: agent
reviewed_by: ""
---

In N3 un'applicazione tra spazi metrici è continua quando i punti vicini a $x$ vanno in punti vicini a $f(x)$. Il Capitolo 5 di N3 dimostra che questo vale esattamente quando la controimmagine di ogni insieme aperto è aperta (@thm:mcont-open-preimage). La seconda forma usa solo gli insiemi aperti. Quindi ha senso in ogni spazio topologico, e questo capitolo la prende come definizione, come nella @fig:tmap-opening.

::: figure fig:tmap-opening {fig=g1-tmap-opening width=1}
L'applicazione $f(x, y) = x^2 + y^2$ dal piano a $\mathbb{R}$. La controimmagine dell'intervallo aperto $V = (1, 2.25)$ è l'anello aperto in colore. Ogni punto $p$ dell'anello ha un disco $B$ contenuto nell'anello, e $f(B)$ è un intervallo contenuto in $V$.
:::

Il capitolo dimostra prima che la definizione ha le stesse forme di quelle di N3: con gli insiemi chiusi, con gli intorni di ogni punto e con una base. Costruisce poi applicazioni continue a partire da applicazioni più piccole, per composizione, per restrizione e per incollamento di applicazioni su pezzi chiusi. Due spazi sono uguali per la topologia quando un omeomorfismo li collega, e il capitolo trova omeomorfismi tra la circonferenza unitaria senza un punto e la retta, e tra la retta e un intervallo. Trova anche una biiezione continua con inversa non continua.

Le applicazioni aperte e chiuse mandano insiemi aperti o chiusi in insiemi dello stesso tipo. Una famiglia di applicazioni determina la topologia più grossolana sul dominio, oppure la topologia più fine sul codominio, che rende continue tutte le applicazioni. Il Capitolo 3 costruisce sottospazi, prodotti e quozienti in questo modo. Il capitolo termina con le successioni: le applicazioni continue conservano i limiti, ma in generale il viceversa non vale.

## Obiettivi

Dopo questo capitolo saprai:

- dimostrare che un'applicazione tra spazi topologici è continua, con gli insiemi aperti, gli insiemi chiusi, gli intorni, una base o una sottobase;
- costruire applicazioni continue per composizione, restrizione e incollamento;
- dimostrare che due spazi sono omeomorfi in casi semplici, e trovare applicazioni che sono biiezioni continue ma non omeomorfismi;
- stabilire se un'applicazione è aperta o chiusa;
- descrivere la topologia iniziale e la topologia finale di una famiglia di applicazioni, e usare le loro proprietà universali;
- spiegare perché i limiti di successioni non decidono la continuità in uno spazio generale.

## Prerequisiti

Dal Capitolo 1 servono le topologie, gli insiemi chiusi, la chiusura, gli intorni, le successioni convergenti, le basi, le sottobasi e il confronto tra topologie (@def:tsp-topology, @def:tsp-closed, @def:tsp-closure, @def:tsp-neighbourhood, @def:tsp-convergence, @def:tsp-basis, @def:tsp-subbasis, @prop:tsp-subbasis-generates, @def:tsp-finer, @prop:tsp-cocountable-sequences). Da N3 servono le applicazioni continue e gli omeomorfismi tra spazi metrici (@def:mcont-continuous, @thm:mcont-open-preimage, @def:mcont-homeomorphism, @prop:mcont-sequential), e i sottoinsiemi connessi di $\mathbb{R}$ per due esercizi.
