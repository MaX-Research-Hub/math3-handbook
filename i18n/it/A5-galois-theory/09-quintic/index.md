---
title: L'equazione di quinto grado e il teorema di Abel-Ruffini
source: content/A5-galois-theory/09-quintic/index.md
source_hash: "73c413fd"
translator: agent
reviewed_by: ""
---

Il Capitolo 8 ha dimostrato il criterio di Galois: un polinomio è risolubile per radicali esattamente quando il suo gruppo di Galois è risolubile. Questo capitolo lo applica all'equazione di grado 5. Tre equazioni di quinto grado mostrano la varietà di ciò che può accadere (@fig:quin-opening). Il polinomio $x^5 - 4x + 2$ ha gruppo $S_5$, che non è risolubile, quindi nessuna formula per radicali dà le sue radici. Il polinomio $x^5 - 2$ si risolve con $\sqrt[5]{2}$ e le radici quinte dell'unità. Il polinomio minimo di $2\cos(2\pi/11)$ ha cinque radici reali e un gruppo ciclico di ordine 5.

::: figure fig:quin-opening {fig=a5-quin-opening width=0.95}
Le radici di tre equazioni di quinto grado nel piano complesso. A sinistra: $x^5 - 4x + 2$, tre radici reali e una coppia di coniugate, con gruppo $S_5$. Al centro: $x^5 - 2$, i vertici di un pentagono regolare, con il gruppo $F_{20}$ di ordine 20. A destra: $x^5 + x^4 - 4x^3 - 3x^2 + 3x + 1$, cinque radici reali $2\cos(2\pi k/11)$, con il gruppo ciclico di ordine 5. Solo le ultime due sono risolubili per radicali.
:::

Le immagini non mostrano quali equazioni di quinto grado siano risolubili. Lo dicono i gruppi. La prima metà del capitolo dimostra due enunciati di natura diversa. Il teorema di Abel-Ruffini afferma che l'equazione di quinto grado generale, i cui coefficienti sono indeterminate indipendenti, non ammette una formula per radicali. Esclude una formula come quella di Cardano per il grado 5 e oltre. Il secondo enunciato riguarda un singolo polinomio a coefficienti razionali: $x^5 - 4x + 2$ non è risolubile per radicali su $\mathbb{Q}$. Così si mantiene la promessa di A3 (@sec:solv-galois), dove due fatti erano presi da questo volume.

Nella seconda metà ci chiediamo quali equazioni di quinto grado siano risolubili. Ogni sottogruppo transitivo di $S_5$ è coniugato a uno di cinque gruppi, e quelli risolubili sono quelli contenuti in $F_{20}$. Galois ne ricavò un criterio sulle radici: un'equazione di quinto grado irriducibile è risolubile per radicali esattamente quando due qualsiasi delle sue radici generano il suo campo di spezzamento. Il capitolo termina con ciò che va oltre i radicali: la forma di Bring $x^5 + x + a$, la soluzione di Hermite e Kronecker con funzioni modulari e l'icosaedro di Klein.

In tutto il capitolo i campi hanno caratteristica 0. Le radici di un polinomio su $\mathbb{Q}$ sono prese in $\mathbb{C}$.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare il gruppo di Galois del polinomio generale di grado $n$ e spiegare perché è $S_n$;
- enunciare il teorema di Abel-Ruffini e dire che cosa afferma e che cosa non afferma su un singolo polinomio;
- dimostrare che $x^5 - 4x + 2$ ed equazioni di quinto grado simili hanno gruppo $S_5$, contando le radici reali con il teorema dei valori intermedi, il teorema di Rolle o le successioni di Sturm;
- costruire un polinomio irriducibile di qualsiasi grado primo $p$ con gruppo $S_p$;
- elencare i sottogruppi transitivi di $S_5$ e decidere quali sono risolubili;
- decidere la risolubilità di un'equazione di quinto grado con il criterio di Galois su due radici;
- spiegare come la forma di Bring e l'icosaedro entrino nella soluzione dell'equazione di quinto grado con altri metodi.

## Prerequisiti

Dal Capitolo 8 servono la [[solvable-by-radicals|risolubilità per radicali]] (@def:kumm-solvable-radicals), il [[galois-criterion|criterio di Galois]] (@thm:kumm-criterion) e il gruppo $F_{20}$ di $x^5 - 2$ (@prop:kumm-x5-minus-2). Dal Capitolo 6 servono il [[galois-group-of-polynomial|gruppo di Galois di un polinomio]], il teorema di Artin (@thm:ftgt-artin), il teorema fondamentale (@thm:ftgt-fundamental) e il fatto che un polinomio irriducibile ha gruppo transitivo (@prop:ftgt-transitive). Dal Capitolo 2 servono i [[elementary-symmetric-polynomial|polinomi simmetrici elementari]] e il teorema fondamentale sui [[symmetric-polynomial|polinomi simmetrici]] (@thm:splf-symmetric-fundamental). Da A3 servono le [[transitive-action|azioni transitive]] (@def:act-fixed-points), le [[transposition|trasposizioni]] e il fatto che generano $S_n$ (@prop:alt-transpositions-generate), il teorema di Cauchy (@thm:act-cauchy), il teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer) e i normalizzatori di sottogruppi. Da A3 servono anche i teoremi di Sylow (@thm:syl-second, @thm:syl-third), la [[simple-group|semplicità]] di $A_5$ (@thm:alt-a5-simple) e i gruppi simmetrici risolubili (@thm:solv-sn). Da A4 serve il [[eisenstein-criterion|criterio di Eisenstein]] (@thm:irrt-eisenstein). Da N1 servono il teorema dei valori intermedi (@thm:intermediate-value) e il teorema di Rolle (@thm:rolle).
