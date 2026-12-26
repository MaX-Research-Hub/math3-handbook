---
title: "Prime applicazioni alle equazioni differenziali"
source: content/N8-fourier-analysis/12-applications-to-differential-equations/index.md
source_hash: "adbf21f6"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 non ha integrato due volte per risolvere $u - u'' = f$ sulla retta. Ha usato le trasformate, ha diviso per $1 + 4\pi^2 \xi^2$ ed è tornato indietro. La @fig:fpde-opening mostra questo percorso. In questo capitolo lo applichiamo a quattro equazioni della fisica: il calore, le onde, una temperatura stazionaria in un semipiano e il moto di una particella quantistica libera.

::: figure fig:fpde-opening {fig=n8-fpde-opening width=0.9}
Due modi di applicare $\Delta$. Il metodo diretto deriva. L'altro calcola la trasformata, moltiplica per $-4\pi^2 |\xi|^2$ e calcola la trasformata inversa.
:::

Dopo la trasformata, ogni equazione diventa un'equazione differenziale ordinaria nel tempo $t$, con un'equazione per ogni frequenza $\xi$. Il fattore per il calore, $e^{-4\pi^2 t |\xi|^2}$, rende piccole le frequenze alte. I fattori per le onde conservano l'energia, e il fattore per l'equazione di Schrödinger ha valore assoluto $1$.

## Obiettivi

Dopo questo capitolo potrai:

- risolvere l'equazione del calore su $\mathbb{R}^n$ con dati in $\mathcal{S}$, $L^p$, $L^\infty$ e $\mathcal{S}'$, e dire in che senso la soluzione tende al dato;
- dimostrare l'unicità per soluzioni a crescita polinomiale;
- risolvere l'equazione delle onde, ricavare la formula di d'Alembert e dimostrare che l'energia è costante;
- trovare la funzione armonica limitata in un semipiano con dati al bordo assegnati, e la sua coniugata;
- definire moltiplicatori di Fourier su $\mathcal{S}'$ e su $L^2$, e dimostrare che $u - \Delta u = f$ guadagna due derivate nella scala $H^s$;
- risolvere l'equazione di Schrödinger libera e dimostrare che le sue soluzioni si attenuano mentre la loro norma $L^2$ resta costante.

## Prerequisiti

Dal Capitolo 5 ti servono l'inversione (@thm:ftr-inversion), il teorema della convoluzione (@thm:ftr-convolution) e il nucleo gaussiano (@eq:ftr-gauss-kernel). Dal Capitolo 6 ti servono il teorema di Plancherel (@thm:plch-plancherel) e la trasformata di Hilbert (@def:plch-hilbert). Dal Capitolo 8 ti servono le distribuzioni temperate (@def:tdis-tempered), le funzioni a crescita temperata (@def:tdis-temperate-growth), le regole per la trasformata (@prop:tdis-rules, @thm:tdis-isomorphism) e gli spazi di Sobolev (@def:tdis-sobolev) con la loro immersione (@thm:tdis-sobolev-embedding). La Sezione 4.5 risolve l'equazione del calore sulla circonferenza.

Da N2 ti servono l'[[heat-equation|equazione del calore]] e il [[laplacian|laplaciano]]. Da N5 ti servono le funzioni armoniche con il principio di riflessione (@thm:harm-schwarz-reflection), il teorema di Liouville (@cor:harm-liouville) e il teorema d'identità (@thm:cif-identity). Da N6 ti servono la convergenza dominata (@thm:mct-dominated), la derivazione sotto il segno di integrale (@thm:mct-parameter-derivative), la disuguaglianza di Young (@prop:lsp-young-convolution) e la continuità della traslazione in $L^p$ (@prop:lsp-translation).
