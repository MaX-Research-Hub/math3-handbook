---
title: Note
source: content/G3-curves-and-surfaces/11-minimal-surfaces/notes.md
source_hash: "9152f9ab"
translator: agent
reviewed_by: ""
---

## Storia

Lagrange pose nel 1760 il problema della superficie di area minima con un dato bordo, come esempio del suo nuovo metodo delle variazioni. Ricavò l'equazione delle superfici minime per grafici [@lagrange1760] (@exr:msf-lagrange-source). Come soluzioni trovò solo i piani. Meusnier trovò il catenoide e l'elicoide nel 1785 e capì che la condizione vuol dire che i due raggi principali di curvatura sono uguali e opposti [@meusnier1785] (@exr:msf-meusnier-source). Scherk trovò la sua superficie nel 1835 con la separazione delle variabili della @sec:msf-examples [@scherk1835], e Catalan dimostrò nel 1842 che l'elicoide è l'unica superficie rigata minima a parte il piano [@catalan1842].

Enneper nel 1864 e Weierstrass nel 1866 trovarono le formule della @sec:msf-weierstrass, che danno tutte le superfici minime a partire da funzioni complesse [@enneper1864; @weierstrass1866]. Plateau, un fisico, studiò per molti anni le lamine di sapone ed enunciò le leggi delle loro forme nel suo libro del 1873 [@plateau1873]. Bernstein dimostrò il suo teorema nel 1915 [@bernstein1915]. Radó e Douglas risolsero il problema di Plateau per tutte le curve nel 1930 e 1931 [@rado1930; @douglas1931], e Douglas ricevette uno dei primi due premi Fields per questo lavoro nel 1936 (@exr:msf-douglas-source).

L'articolo di Osserman del 1964 avviò la teoria globale delle superfici minime complete [@osserman1964]. Bombieri, De Giorgi e Giusti mostrarono nel 1969 che il teorema di Bernstein non vale per grafici su $\mathbb{R}^n$ con $n \ge 8$ [@bombieri1969]. Jorge e Meeks trovarono nel 1983 la formula che lega la curvatura totale alla topologia [@jorge1983]. Costa trovò nel 1984 il primo nuovo esempio di curvatura totale finita dopo il catenoide [@costa1984]. Hoffman e Meeks dimostrarono che non ha autointersezioni, con l'aiuto di immagini al computer [@hoffman1985] (@exr:msf-costa-source).

## Dove porta

Il volume sul calcolo delle variazioni calcola la seconda variazione dell'area e studia le superfici minime stabili, di cui il catenoide tra due anelli è il primo esempio. Dimostra anche la parte di esistenza del problema di Plateau. Il volume di analisi complessa dà le formule di Weierstrass-Enneper con dati olomorfi e meromorfi, in cui $g$ può avere poli e le superfici possono avere manici ed estremità. Il volume sui flussi geometrici studia il flusso per curvatura media, che muove una superficie con velocità $H$ lungo la normale. Per l'@eq:msf-first-variation questo flusso diminuisce l'area il più rapidamente possibile, e le superfici minime sono i suoi punti stazionari. In dimensione più alta le sottovarietà minime delle varietà riemanniane sono punti critici del volume e compaiono nelle dimostrazioni del teorema della massa positiva e della congettura di Willmore.

## Altri libri

[@docarmo2016, Sezione 3-5] tratta le superfici minime in coordinate isoterme, con il catenoide, l'elicoide, la superficie di Enneper e la superficie di Scherk. I suoi esercizi comprendono le formule di Weierstrass-Enneper e la famiglia associata. [@pressley2010, Capitolo 12] dimostra la prima variazione dell'area, il teorema sulle coordinate armoniche e il fatto che l'applicazione di Gauss è conforme, e dà molti esempi con figure. Mathlib contiene le funzioni armoniche sugli spazi con prodotto scalare come `InnerProductSpace.HarmonicOnNhd`, e le funzioni iperboliche con `Real.cosh_sq_sub_sinh_sq` [@mathlib2026]. Non contiene la curvatura media di una superficie.
