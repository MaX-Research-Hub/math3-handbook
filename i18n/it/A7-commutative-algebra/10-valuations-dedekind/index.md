---
title: Anelli di valutazione, anelli di valutazione discreta e domini di Dedekind
source: content/A7-commutative-algebra/10-valuations-dedekind/index.md
source_hash: "8ed92f09"
translator: agent
reviewed_by: ""
---

In $\mathbb{Z}[\sqrt{-5}]$ il numero $6$ è $2 \cdot 3$, ed è anche $(1 + \sqrt{-5})(1 - \sqrt{-5})$. I quattro fattori sono irriducibili, quindi lì la scomposizione di un numero in irriducibili non è unica. A4 ha enunciato senza dimostrazione un rimedio: scomporre gli ideali al posto dei numeri. Gli ideali che servono sono reticoli (@fig:dede-opening). Perché la scomposizione degli ideali funziona? Per quali anelli? E quanto sono lontani gli ideali dall'essere numeri?

::: figure fig:dede-opening {fig=a7-dede-opening width=0.95}
Due ideali di $\mathbb{Z}[\sqrt{-5}]$ come sottoreticoli, disegnati nel piano complesso. A sinistra: i punti pieni formano $P = (2, 1 + \sqrt{-5})$, metà di tutti i punti. A destra: i punti pieni formano $Q = (3, 1 + \sqrt{-5})$, un terzo di tutti i punti. I punti vuoti sono il resto dell'anello.
:::

La risposta ha due parti. Vicino a un primo l'anello è un anello di valutazione discreta: ogni elemento non nullo è il prodotto di un elemento invertibile per una potenza di un elemento fissato, quindi un ideale è determinato da un esponente. Un dominio di Dedekind è un dominio noetheriano che ha questa proprietà in ogni primo non nullo. Lì ogni ideale non nullo è un prodotto di primi in un solo modo, e gli esponenti si leggono un primo alla volta. Il gruppo delle classi di ideale misura gli ideali che non sono principali. Per $\mathbb{Z}[\sqrt{-5}]$ ha due elementi, e i fattori ideali di $6$ stanno tutti nella classe non banale. Alla fine il gruppo delle classi classifica anche i moduli finitamente generati privi di torsione.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un anello è un anello di valutazione, determinarne il gruppo dei valori, e dimostrare che la chiusura integrale è un'intersezione di anelli di valutazione;
- dimostrare che un dominio locale noetheriano di dimensione $1$ è un anello di valutazione discreta esattamente quando è integralmente chiuso;
- stabilire se un dominio è di Dedekind, e dimostrare che gli anelli degli interi lo sono;
- invertire un ideale non nullo, e scomporlo in primi con le valutazioni;
- calcolare il gruppo delle classi di $\mathbb{Z}[\sqrt{-5}]$ con un vettore corto di un reticolo;
- dimostrare il teorema di Steinitz sui moduli finitamente generati privi di torsione su un dominio di Dedekind.

## Prerequisiti

Da A4 servono l'anello $\mathbb{Z}[\sqrt{-5}]$ con la sua [[ring-norm|norma]] (Capitolo 3), gli ideali $P$, $Q$ e $Q'$ con i [[principal-ideal-domain|domini a ideali principali]] (Capitolo 4). Servono anche il teorema cinese dei resti (Capitolo 7), l'indice e la forma normale di Smith (Capitolo 9). Da A6 servono i [[projective-module|moduli proiettivi]] (Capitolo 3), gli [[local-ring|anelli locali]] (Capitolo 9) e il lemma di Nakayama (Capitolo 12). Da questo volume servono la [[krull-dimension|dimensione di Krull]] (Capitolo 1), la [[ring-localization|localizzazione]] (Capitolo 2), gli anelli noetheriani (Capitolo 3), e i [[integrally-closed-domain|domini integralmente chiusi]] con il teorema di finitezza (Capitolo 5). Una soluzione usa la decomposizione primaria (Capitolo 4). Da A5 servono le [[separable-extension|estensioni separabili]] (Capitolo 4), e i campi ciclotomici (Capitolo 7) per l'@exr:dede-kummer. La Sezione 10.2 usa il [[zorns-lemma|lemma di Zorn]] di A2.
