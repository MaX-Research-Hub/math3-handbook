---
title: Filtri e reti
source: content/G1-topology/08-filters-nets/index.md
source_hash: "fb03eaa5"
translator: agent
reviewed_by: ""
---

In uno spazio metrico, le successioni determinano la chiusura di un insieme, la continuità e la compattezza. In uno spazio generale non bastano più. Nei Capitoli 1 e 2 hai incontrato la retta conumerabile, dove la chiusura di un insieme può avere punti che nessuna successione dell'insieme raggiunge. Questo capitolo sostituisce la successione con una famiglia di punti indicizzata da un insieme ordinato più grande. La @fig:fil-opening mostra l'esempio principale: la rete ha un punto in ogni intorno di $p$, e gli intorni più piccoli vengono dopo nell'ordine.

::: figure fig:fil-opening {fig=g1-fil-opening width=0.8}
Una rete che converge a $p$. I suoi indici sono gli intorni di $p$, e un intorno più piccolo viene dopo. In ogni intorno $U$ la rete ha un punto $x_U$, disegnato fuori dall'insieme più piccolo che viene subito dopo. I punti degli indici successivi appartengono agli insiemi più piccoli, così si avvicinano a $p$.
:::

Ci sono due modi per rendere precisa questa idea. Una rete è una funzione da un insieme diretto, come nella figura. Un filtro è una famiglia di insiemi «grandi», come nel Capitolo 9 di F3, *Teoria degli insiemi*. I due danno la stessa teoria, e questo capitolo lo dimostra. Le reti sembrano successioni, quindi le dimostrazioni di N3 passano alle reti con poche modifiche. I filtri sono famiglie di insiemi, quindi non serve un insieme di indici, e Mathlib li prende come linguaggio per tutti i limiti.

L'ultima sezione usa gli ultrafiltri. Uno spazio è compatto se e solo se ogni suo ultrafiltro converge. Il Capitolo 9 dimostra il teorema di Tychonoff con questo criterio.

## Obiettivi

Dopo questo capitolo saprai:

- dare esempi di spazi dove le successioni non determinano la chiusura, e dimostrare che gli spazi primo numerabili sono sequenziali;
- riconoscere la chiusura, la continuità e la proprietà di Hausdorff con le reti e con i filtri;
- passare da una rete al suo filtro delle code e da un filtro alla sua rete, e dire perché i due danno gli stessi limiti;
- costruire una sottorete convergente da un punto di accumulazione;
- dimostrare che uno spazio è compatto se e solo se ogni suo ultrafiltro converge, e se e solo se ogni rete ha una sottorete convergente.

## Prerequisiti

Da F3 ti servono i filtri, gli ultrafiltri e la loro esistenza per il lemma di Zorn (@def:club-filter, @def:club-ultrafilter, @prop:club-ultrafilter-char, @thm:club-ultrafilter-exists), e il fatto che un insieme numerabile di ordinali numerabili ha un maggiorante minore di $\omega_1$ (@thm:cof-successor-regular, @lem:cof-bounded). Da N3 ti servono le successioni negli spazi metrici. Dai Capitoli 1 e 2 ti servono gli intorni, le successioni convergenti, la topologia d'ordine, la continuità in un punto e la chiusura per insiemi aperti (@def:tsp-neighbourhood, @def:tsp-convergence, @def:tsp-order-topology, @def:tmap-continuous-at, @prop:tsp-closure-limit-points). Dai Capitoli 5 e 6 ti servono la compattezza per insiemi chiusi, gli spazi di Hausdorff e gli spazi primo numerabili (@thm:tcpt-fip, @def:tcpt-hausdorff, @def:sax-first-countable, @thm:sax-sequence-lemma).
