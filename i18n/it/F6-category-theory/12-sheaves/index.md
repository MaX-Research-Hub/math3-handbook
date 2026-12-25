---
title: Fasci e prefasci su uno spazio topologico
source: content/F6-category-theory/12-sheaves/index.md
source_hash: "51acd206"
translator: agent
reviewed_by: ""
---

Un'applicazione continua su un aperto di $\mathbb{R}$ si restringe a ogni aperto più piccolo, e due applicazioni continue che coincidono dove i loro domini si sovrappongono si incollano in un'unica applicazione continua sull'unione. Una funzione limitata anch'essa si restringe, ma pezzi limitati possono incollarsi in una funzione non limitata.

La @fig:shv-opening mostra entrambi i comportamenti.

::: figure fig:shv-opening {fig=f6-shv-opening width=0.95}
Le funzioni che coincidono sulle intersezioni si incollano, ma una limitazione che vale su ogni pezzo di un ricoprimento non vale necessariamente sull'unione. A sinistra: la funzione $f(x) = x^2$ su $(-2, 1)$ e la funzione $g$ su $(-1, 2)$ con $g(x) = x^2$ per $x < 1$ e $g(x) = 2x - 1$ per $x \ge 1$. Coincidono sull'intersezione $(-1, 1)$, quindi si incollano in un'unica applicazione continua su $(-2, 2)$. A destra: le restrizioni della funzione $x$ agli intervalli $(n - 1, n + 1)$ per $n \in \mathbb{Z}$, disegnate per $|n| \le 2$. Ogni restrizione è limitata da $|n| + 1$, e due di esse coincidono dove sono entrambe definite, ma la funzione $x$ in cui si incollano non è limitata su $\mathbb{R}$.
:::

Un prefascio su uno spazio $X$ assegna un insieme a ogni aperto di $X$, con applicazioni di restrizione tra questi insiemi. Un fascio è un prefascio in cui i dati che coincidono sulle intersezioni si incollano in un solo modo. La continuità e la derivabilità sono condizioni locali, quindi le applicazioni continue e derivabili formano fasci. La limitatezza è una condizione globale, quindi le funzioni limitate non lo formano.

Il capitolo tratta i fasci con gli strumenti dei capitoli precedenti. Un prefascio è un funtore sulla categoria degli aperti, la condizione di fascio è un equalizzatore, una spiga è un colimite filtrante, e il fascio associato a un prefascio è una riflessione. Ogni fascio è il fascio delle sezioni di uno spazio su $X$, il suo spazio étalé. I fasci di gruppi abeliani formano una categoria abeliana, in cui un conucleo non si calcola aperto per aperto. Un'applicazione continua trasporta i fasci in entrambe le direzioni, mediante una coppia aggiunta di funtori.

Un pacchetto Go `sheaf` memorizza prefasci su spazi finiti, verifica la condizione di fascio su tutti i ricoprimenti e calcola spighe e fasci associati.

## Obiettivi

Dopo questo capitolo sei in grado di:

- descrivere un prefascio su uno spazio come funtore sulla sua categoria degli aperti, e determinarne le sezioni e le applicazioni di restrizione;
- verificare la condizione di fascio per un ricoprimento e scriverla come equalizzatore;
- stabilire se i prefasci di funzioni, di costanti e di sezioni sono fasci;
- descrivere i fasci su uno spazio discreto, sullo spazio di Sierpiński e su uno spazio finito;
- calcolare spighe e germi e verificare isomorfismi di fasci sulle spighe;
- costruire lo spazio étalé di un prefascio e passare tra fasci e omeomorfismi locali;
- calcolare il fascio associato a un prefascio, il fascio costante e i fasci grattacielo;
- spiegare perché il conucleo di un morfismo di fasci richiede il fascio associato;
- definire l'immagine diretta e la controimmagine lungo un'applicazione continua e usare la loro aggiunzione;
- verificare la condizione di fascio e calcolare fasci associati su spazi finiti con un programma.

## Prerequisiti

Il capitolo usa [[topological-space|spazi topologici]], [[top-open-set|aperti]] e [[top-neighbourhood|intorni]] da G1 (@def:tsp-topology, @def:tsp-neighbourhood), con le topologie sugli insiemi finiti (@alg:tsp-count). Usa [[continuous-map|applicazioni continue]] (@def:tmap-continuous, @def:mcont-continuous). Usa [[presheaf|prefasci]] su una categoria (@def:yon-presheaf), [[equalizer|equalizzatori]] (@def:lim-equalizer, @prop:lim-set) e [[filtered-colimit|colimiti filtranti]] (@def:lim-filtered, @prop:lim-filtered-set). Usa [[adjunction|aggiunzioni]] e [[reflective-subcategory|sottocategorie riflessive]] (@def:adj-adjunction, @def:adj-reflective), [[abelian-category|categorie abeliane]] (@def:abc-abelian) ed estensioni di Kan destre (@def:kan-right).
