---
title: "Funzioni massimali e teorema di differenziazione di Lebesgue"
source: content/N6-measure/10-differentiation/index.md
source_hash: "9ed06dcb"
translator: agent
reviewed_by: ""
---

Facciamo la media di una funzione $f$ su una finestra piccola attorno a $x$. Per una funzione continua $f$ la media tende a $f(x)$ quando la finestra si restringe. Il Capitolo 1 ha detto che per ogni $f$ integrabile questo vale per quasi ogni $x$ (@rem:riem-milestone). Questo capitolo lo dimostra. La @fig:ldiff-opening mostra le medie di una funzione a gradini, e la loro funzione massimale, cioè la media più grande in ogni punto, che regge la dimostrazione.

::: figure fig:ldiff-opening {fig=n6-ldiff-opening width=0.95}
A sinistra: la funzione a gradini $f$ con $f = 1$ su $[0, 1)$, $f = 2$ su $[1, 1.5]$ e $f = 0$ altrove (in nero), e le sue medie $A_r f$ sulle finestre $(x - r, x + r)$ per $r = 0.3$ (grigio) e $r = 0.05$ (a colori). A destra: la funzione massimale $Mf$, la più grande di tutte queste medie (a colori), con $f$ in nero. Lontano dai gradini $Mf(x)$ decade come $\frac{1}{|x|}$, e non è integrabile.
:::

Le medie si fanno su palle di $\mathbb{R}^n$ (@sec:ldiff-averages). Il lemma di ricoprimento di Vitali estrae palle disgiunte da una famiglia finita (@sec:ldiff-vitali-lemma). Da qui viene la disuguaglianza massimale di Hardy-Littlewood (@sec:ldiff-maximal), e da questa il teorema di differenziazione di Lebesgue e il teorema di densità (@sec:ldiff-theorem). Le palle possono essere sostituite da insiemi che si restringono bene, come gli intervalli diadici (@sec:ldiff-nicely). Sulla retta il teorema dà il teorema fondamentale del calcolo per l'integrale di Lebesgue e per le funzioni assolutamente continue (@sec:ldiff-ftc). Infine, ogni funzione monotona è derivabile quasi ovunque (@sec:ldiff-monotone).

## Obiettivi

Dopo questo capitolo potrai:

- calcolare medie su palle e funzioni massimali, e spiegare perché $Mf$ non è integrabile;
- dimostrare il lemma di ricoprimento di Vitali e la disuguaglianza massimale, e usarli per dimostrare il teorema di differenziazione;
- trovare i punti di Lebesgue di una funzione e i punti di densità di un insieme;
- calcolare limiti di medie su insiemi che si restringono bene e su identità approssimate;
- dimostrare il teorema fondamentale del calcolo per le funzioni assolutamente continue;
- dimostrare che le funzioni monotone e le funzioni a variazione limitata sono derivabili quasi ovunque.

## Prerequisiti

Dal Capitolo 3 servono l'estensione di una premisura, la regolarità, le misure di Lebesgue-Stieltjes e la misura di Lebesgue su $\mathbb{R}^n$ (@thm:omeas-extension, @thm:omeas-regularity, @thm:omeas-stieltjes, @prop:omeas-dilation). Dai Capitoli 5, 6 e 7 servono la disuguaglianza di Markov, la continuità assoluta dell'integrale, la convergenza dominata e il teorema di Tonelli (@prop:lint-markov, @thm:lint-absolute-continuity, @thm:mct-dominated, @thm:fub-tonelli). Dal Capitolo 8 servono le classi dense e i mollificatori (@thm:lsp-dense, @def:lsp-mollifier), e dal Capitolo 9 il teorema di Radon-Nikodym e la decomposizione di Lebesgue (@thm:radn-radon-nikodym, @thm:radn-lebesgue-decomposition). Da N3 servono le funzioni a variazione limitata e la funzione di Cantor (@thm:bv-jordan, @prop:bv-cantor-function).
