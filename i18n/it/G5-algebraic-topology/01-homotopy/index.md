---
title: Omotopia ed equivalenza omotopica
source: content/G5-algebraic-topology/01-homotopy/index.md
source_hash: "b6c090b4"
translator: agent
reviewed_by: ""
---

Una vecchia barzelletta dice che un topologo non distingue una tazza da una ciambella. La tazza è un solido con un buco, il buco del manico. Immaginala in argilla morbida, spingi la tazza verso il manico e la tazza diventa un anello pieno. La @fig:htpy-opening mostra quattro stadi. La barzelletta riguarda l'omeomorfismo, ma questo capitolo pone una domanda più debole. Permettiamo allo spazio di essere schiacciato e ingrossato oltre che piegato, e allora molti più spazi risultano uguali. Un anello pieno si retrae sulla circonferenza al suo centro, e un disco si retrae nel suo centro. Due spazi che coincidono rispetto a questo tipo di deformazione hanno lo stesso tipo omotopico.

::: figure fig:htpy-opening {fig=g5-htpy-opening width=0.95}
Una tazza deformata in una ciambella in quattro stadi, vista in una sezione verticale. (a) La tazza, con il recipiente e il manico. (b) La tazza è più bassa e più larga. (c) La tazza è ora un disco piatto accanto al manico. (d) Il disco è entrato nel manico e il solido è un anello. Ogni stadio è omeomorfo al successivo, e l'anello si retrae sulla circonferenza disegnata al suo centro.
:::

La domanda di questo capitolo è come stabilire se due spazi hanno lo stesso tipo omotopico, e come vedere che non lo hanno. La Sezione 1.1 enuncia la domanda per le lettere maiuscole e richiama i sei spazi che attraversano il volume. Le Sezioni da 1.2 a 1.5 costruiscono gli strumenti: classi di omotopia di applicazioni, equivalenze omotopiche, retrazioni per deformazione, cilindri e coni. La Sezione 1.6 trasforma la contrazione di un sottospazio contraibile in un'equivalenza omotopica, e con essa un grafo diventa un wedge di circonferenze. La Sezione 1.7 tratta gli spazi finiti, dove un breve programma decide la domanda.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere omotopie e retrazioni per deformazione con formule, e verificarne la continuità sugli spazi quoziente;
- determinare il tipo omotopico delle lettere maiuscole, del piano forato, del nastro di Möbius, del toro forato e di un grafo finito;
- usare cilindri di applicazione, coni e sospensioni, e la proprietà di estensione dell'omotopia;
- ridurre uno spazio finito $T_0$ al suo nucleo, a mano e con il pacchetto Go `finitespace`, e stabilire se due spazi finiti hanno lo stesso tipo omotopico.

## Prerequisiti

Da G1 ti servono [[quotient-topology|spazi quoziente]] e il criterio per le applicazioni che partono da un quoziente (@thm:spq-quotient-universal, @prop:spq-closed-surjection), [[wedge-sum|wedge]] e [[adjunction-space|spazi di aggiunzione]] (@def:spq-wedge, @def:spq-adjunction), e la circonferenza e le sfere (@prop:spq-circle, @prop:tcpt-sphere). Ti servono anche gli spazi [[top-compact-space|compatti]], gli spazi [[hausdorff-space|di Hausdorff]] e il lemma del tubo (@thm:tcpt-homeomorphism, @thm:tcpt-tube), gli spazi connessi per archi, le [[path-component|componenti per archi]] e il pettine (@def:tcon-path-connected, @def:tcon-path-component, @prop:tcon-comb), e le [[homotopy|omotopie]] con la legge esponenziale (@def:fsp-homotopy, @thm:fsp-exponential-law). La Sezione 1.7 usa gli spazi [[t0-space|$T_0$]] (@def:sax-t0) e gli [[partial-order|ordinamenti parziali]] e i [[hasse-diagram|diagrammi di Hasse]] di F1. Da N3 ti servono i cammini (@def:mcon-path) e il lemma del numero di Lebesgue (@thm:cpt-lebesgue-number).
