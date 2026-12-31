---
title: "L'applicazione di Gauss e la seconda forma fondamentale"
source: content/G3-curves-and-surfaces/05-gauss-map/index.md
source_hash: "b46c82a1"
translator: agent
reviewed_by: ""
---

La prima forma fondamentale dice a una formica su una superficie come misurare, ma non dice come la superficie è collocata nello spazio. Un piano e un cilindro hanno la stessa prima forma, eppure uno è piatto e l'altro è curvo. La differenza si vede nelle normali. Sul piano sono tutte parallele, mentre sul cilindro ruotano mentre ci camminiamo attorno. La @fig:gmap-opening trasla le normali di una collina nell'origine, dove le loro punte tracciano una regione della sfera unitaria.

::: figure fig:gmap-opening {fig=g3-gmap-opening width=1.0}
A sinistra: una collina arrotondata con le sue normali unitarie nei punti di due circonferenze, e la circonferenza di massima pendenza (tratteggiata). A destra: l'applicazione di Gauss manda ogni punto nella punta della sua normale sulla sfera unitaria. L'immagine è una calotta, e la circonferenza di massima pendenza va nel suo bordo, dove l'applicazione si ripiega.
:::

Questa applicazione dalla superficie alla sfera è l'applicazione di Gauss. Il suo differenziale in un punto, a meno di un segno, è l'operatore di forma, un'applicazione lineare autoaggiunta del piano tangente, e la sua forma quadratica è la seconda forma fondamentale. La seconda forma dà la curvatura normale di ogni curva sulla superficie a partire solo dalla sua tangente: è il teorema di Meusnier. Il teorema spettrale dell'algebra lineare dà allora due curvature principali in direzioni ortogonali, e la formula di Eulero dà tutte le altre curvature normali a partire da queste. Da qui vengono le linee di curvatura e le curve asintotiche, gli ombelichi, i quattro tipi di punti e l'indicatrice di Dupin. L'ultima sezione calcola tutto questo in una carta e al computer.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare l'applicazione di Gauss di una superficie e descriverne l'immagine, e dimostrare che il suo differenziale manda ogni piano tangente in se stesso;
- dimostrare che l'operatore di forma è autoaggiunto, e calcolare i coefficienti $e$, $f$, $g$ della seconda forma fondamentale in una carta;
- trovare la curvatura normale di una curva su una superficie, e dimostrare e usare il teorema di Meusnier;
- trovare le curvature principali e le direzioni principali in un punto, dimostrare la formula di Eulero, e riconoscere i punti ombelicali;
- stabilire se una curva è una linea di curvatura o una curva asintotica, classificare i punti come ellittici, iperbolici, parabolici o piani, e disegnare l'indicatrice di Dupin;
- ricavare le equazioni di Weingarten, calcolare le curvature principali delle superfici di rotazione e del toro, e calcolarle al computer per una qualsiasi carta.

## Che cosa ti serve

Ti servono le superfici regolari del Capitolo 3, con il piano tangente (@def:rsf-tangent-plane), il differenziale di un'applicazione (@def:rsf-differential) e i campi di normali unitarie con l'orientazione (@def:rsf-orientable). Ti serve anche la prima forma fondamentale del Capitolo 4 con la sua matrice $M$ (@eq:ffm-matrix). Da N2 ti servono la [[curvature|curvatura]] e la [[osculating-circle|circonferenza osculatrice]] di una curva, la [[hessian-matrix|matrice hessiana]] con la formula di Taylor del secondo ordine (@thm:taylor-second-order-rn), e il [[frenet-frame|triedro di Frenet]] come nel Capitolo 1. Da A1 ti servono le [[quadratic-form|forme quadratiche]], il [[spectral-decomposition|teorema spettrale]] per le [[symmetric-matrix|matrici simmetriche]] (@thm:spectral-real) e il [[rayleigh-quotient|quoziente di Rayleigh]] (@thm:rayleigh). Da A2 ti servono gli [[self-adjoint-operator|operatori autoaggiunti]] (@def:cip-self-adjoint).
