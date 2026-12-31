---
title: Principi variazionali
source: content/C8-classical-mechanics/03-variational-principles/index.md
source_hash: "3b675ec1"
translator: agent
reviewed_by: ""
---

Una perlina scorre senza attrito su un filo, partendo da ferma dall'origine verso un punto più in basso e di lato. Quale forma del filo dà il tempo più breve? La @fig:varp-opening mostra tre fili da $(0, 0)$ a $(\pi, 2)$, con $y$ misurato verso il basso. Il filo rettilineo è il più breve, ma la perlina impiega $1.18904$ s a percorrerlo. Su un arco di cicloide impiega $1.00303$ s. Questo capitolo dimostra che nessun altro grafico è più veloce.

::: figure fig:varp-opening {fig=c8-varp-opening width=0.75}
Tre guide dall'origine a $(\pi, 2)$, in metri, con $g = 9.81$ m/s$^2$: la retta, l'arco di circonferenza che parte verticalmente, e la cicloide $x = \theta - \sin\theta$, $y = 1 - \cos\theta$. I punti mostrano la perlina su ogni guida dopo $0.4$ s e $0.8$ s.
:::

Un tempo, una lunghezza o un'area che dipende da un'intera curva è un funzionale. Per trovarne il valore minimo facciamo ciò che il calcolo fa per una funzione: spostiamo un po' la curva e chiediamo che la prima variazione sia zero. Questa condizione è un'equazione differenziale per la curva. Per l'integrale della lagrangiana è l'equazione di Lagrange del Capitolo 2. Quindi i moti della meccanica sono soluzioni di un problema di questo tipo, e nessuna carta entra nel suo enunciato. La stessa idea mostra che i moti senza potenziale sono geodetiche, e che i moti a energia costante sono geodetiche di un'altra metrica.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare la prima variazione di un funzionale e dire quali curve sono stazionarie per esso;
- ricavare l'equazione di Euleroo-Lagrange e usare il suo primo integrale;
- risolvere il problema della brachistocrona e il problema della catenaria tra due anelli;
- enunciare e dimostrare il principio di Hamilton, e stabilire quando un moto dell'oscillatore rende minima l'azione;
- trovare le curve stazionarie di un funzionale sotto un vincolo integrale con un moltiplicatore;
- descrivere il moto libero come moto geodetico, e i moti a energia costante come geodetiche della metrica di Jacobi;
- confrontare il principio di Hamilton con i principi di Maupertuis e di Fermat;
- calcolare una curva stazionaria di un'azione discreta con il metodo di Newton.

## Prerequisiti

Dal Capitolo 2 servono le lagrangiane sul [[tangent-bundle|fibrato tangente]], le equazioni di Lagrange, i sistemi naturali e l'energia. Dal Capitolo 1 servono la conservazione dell'energia (il @thm:nwtn-energy) e le orbite di Keplero (il @thm:nwtn-kepler-orbit). Da N2 serve la derivazione sotto il segno di integrale (il @lem:li-differentiate-under) e il teorema della funzione implicita (il @thm:implicit-function-two-variables). Da N4 serve il teorema di Picard-Lindelöf (il @thm:exu-picard-lindelof). Da G4 servono le [[riemannian-metric|metriche riemanniane]] e la lunghezza di una curva (la @def:tlie-riemannian-metric, la @def:tlie-length).
