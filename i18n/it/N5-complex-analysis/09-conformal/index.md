---
title: Applicazioni conformi e trasformazioni di Möbius
source: content/N5-complex-analysis/09-conformal/index.md
source_hash: "b06b8b1c"
translator: agent
reviewed_by: ""
---

Una funzione olomorfa con derivata non nulla conserva gli angoli. Vicino a un punto $a$ agisce come la moltiplicazione per $f'(a)$, che ruota il piano e lo dilata. Così due curve che si incontrano in $a$ con un certo angolo vanno in due curve che si incontrano in $f(a)$ con lo stesso angolo. Applicazioni di questo tipo si dicono conformi, e un'applicazione conforme di una regione su un'altra ci permette di spostare un problema da una regione in cui è difficile a una regione in cui è facile.

La @fig:conf-opening mostra un'applicazione di questo tipo che ha cambiato l'ingegneria. L'applicazione di Joukowski $z \mapsto z + \frac1z$ trasforma le circonferenze centrate in $0$ in ellissi. Trasforma una circonferenza che passa per $-1$ e racchiude $1$ in una curva chiusa con uno spigolo vivo, il profilo di un'ala. Il flusso d'aria attorno a una circonferenza è noto in forma chiusa, e l'applicazione lo trasporta nel flusso attorno all'ala.

::: figure fig:conf-opening {fig=n5-conf-opening width=0.66 panels=2}
(a) Circonferenze per $-1$ che racchiudono $1$, con centri $0.1 + 0.1i$, $0.15 + 0.2i$ e $0.05 + 0.25i$, e la circonferenza unitaria (tratteggiata). (b) Le loro immagini mediante l'applicazione di Joukowski $J(z) = z + \frac1z$, che trasforma la circonferenza unitaria nel segmento $[-2, 2]$ e le tre circonferenze in profili d'ala. Poiché $J'(-1) = 0$, ogni profilo ha uno spigolo vivo in $J(-1) = -2$.
:::

Le applicazioni conformi più semplici del piano esteso sono le trasformazioni di Möbius $z \mapsto \frac{az + b}{cz + d}$. Formano una famiglia chiusa per composizione e per inversione, e corrispondono a matrici $2 \times 2$. Trasformano circonferenze e rette in circonferenze e rette, e una di esse manda tre punti qualsiasi in tre punti qualsiasi. Tra di esse troviamo applicazioni conformi del disco su se stesso, e il lemma di Schwarz mostra che non ce ne sono altre. Il lemma fornisce inoltre una distanza sul disco che nessuna applicazione olomorfa del disco in se stesso può aumentare.

La seconda metà del capitolo è un catalogo. Le potenze, l'esponenziale, il seno e l'applicazione di Joukowski trasformano settori, strisce e semistrisce in semipiani e dischi. La formula di Schwarz-Christoffel manda il semipiano su poligoni, e un programma calcola l'applicazione su un rettangolo. L'ultima sezione sposta le funzioni armoniche e il problema di Dirichlet da una regione a un'altra.

## Obiettivi

Dopo questo capitolo potrai:

- decidere dove un'applicazione è conforme, e spiegare perché un'applicazione olomorfa con $f'(a) \ne 0$ conserva gli angoli;
- fare i conti con le trasformazioni di Möbius per mezzo delle matrici, trovare l'applicazione che manda tre punti in tre punti, e usare il birapporto e i punti simmetrici;
- scrivere le applicazioni conformi del disco e del semipiano su se stessi, e dimostrare il lemma di Schwarz e il lemma di Schwarz-Pick;
- classificare una trasformazione di Möbius con la sua traccia, e descriverne le iterate;
- costruire applicazioni conformi di settori, strisce, semidischi e poligoni, e usarle per risolvere problemi di Dirichlet.

## Prerequisiti

Dal Capitolo 1 servono il [[extended-complex-plane|piano complesso esteso]] e la [[riemann-sphere|sfera di Riemann]] (@def:hol-extended-plane, @thm:hol-stereographic-circles), le equazioni di Cauchy-Riemann (@thm:hol-cauchy-riemann) e le derivate di Wirtinger (@def:hol-wirtinger). Dal Capitolo 2 servono l'esponenziale, il logaritmo e le potenze (@prop:cps-exp-strip, @def:cps-principal-log, @def:cps-power). Dal Capitolo 4 servono il principio del modulo massimo (@thm:cif-maximum-modulus, @cor:cif-maximum-boundary) e le serie di potenze delle funzioni olomorfe (@thm:cif-analytic). Da N2 servono la [[jacobian-matrix|matrice jacobiana]], il teorema della funzione inversa (@thm:inverse-function) e le [[harmonic-function|funzioni armoniche]] (@def:harmonic). Da A1 servono le matrici $2 \times 2$, i loro prodotti e il [[determinant|determinante]].
