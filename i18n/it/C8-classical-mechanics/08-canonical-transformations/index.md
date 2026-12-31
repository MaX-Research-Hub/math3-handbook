---
title: Trasformazioni canoniche e parentesi di Poisson
source: content/C8-classical-mechanics/08-canonical-transformations/index.md
source_hash: "3dae1bb7"
translator: agent
reviewed_by: ""
---

L'oscillatore $H = \frac12(q^2 + p^2)$ si muove su circonferenze. In termini dell'angolo $\varphi$ e della variabile $I = \frac12(q^2 + p^2)$ della @fig:cano-opening le sue equazioni sono $\varphi' = 1$ e $I' = 0$. Non resta nulla da risolvere. Quali cambi di variabili $(q, p)$ possiamo fare, in modo che le equazioni di Hamilton conservino la loro forma per ogni $H$?

::: figure fig:cano-opening {fig=c8-cano-opening width=0.95}
L'oscillatore in due sistemi di coordinate canoniche. (a) Il piano di $q$ e $p$ privo dell'origine. (b) Il cilindro dell'angolo $\varphi$ e di $I > 0$, tagliato lungo $\varphi = \pm\pi$. Le circonferenze diventano le rette $I = \frac12, 1, \dots, \frac52$. Le celle colorate hanno la stessa area $0.4$ in tutti e due i disegni, e le frecce indicano la direzione del moto.
:::

La risposta è: esattamente i cambi che conservano la forma simplettica $\omega = dq \wedge dp$. La stessa forma dà un prodotto tra funzioni, la parentesi di Poisson $\{f, g\}$. Dice come $f$ varia lungo il flusso di $g$, e permette di trovare nuove costanti del moto a partire da quelle vecchie. Alla fine costruiamo metodi numerici i cui passi sono a loro volta cambi di questo tipo. Seguono un pianeta per mille rivoluzioni, e l'energia non si allontana dal suo valore.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire con una matrice, con le parentesi o con le forme se un'applicazione è canonica;
- calcolare parentesi di Poisson e usare l'identità di Jacobi;
- trovare un nuovo integrale a partire da due noti, e dire quando non lo è;
- calcolare le parentesi del momento angolare e del vettore di Runge-Lenz;
- sollevare un'applicazione di $Q$ a $T^*Q$, e trovare la funzione che genera una simmetria sollevata;
- trovare coordinate canoniche per una forma d'area nel piano, ed enunciare il teorema di Darboux;
- integrare un sistema separabile con il metodo di Eulero simplettico e il metodo di Störmer-Verlet, e dire cosa conservano e cosa no.

## Prerequisiti

Dal Capitolo 7 servono le equazioni di Hamilton su $T^*Q$ (@thm:hmec-hamilton-equations, @prop:hmec-coordinates). Questo capitolo prende le sue dimostrazioni da G4: la forma canonica $\omega$ (@thm:dfm-symplectic-canonical), i [[hamiltonian-vector-field|campi hamiltoniani]] e i loro flussi (@def:dfm-hamiltonian-field, @thm:dfm-hamiltonian-flow), i pullback (@def:dfm-pullback), la formula di Cartan (@thm:dfm-cartan) e la [[lie-bracket-vector-fields|parentesi]] di campi (@def:vff-lie-bracket). La Sezione 8.4 usa azioni lisce di [[lie-group|gruppi di Lie]] (@def:lgp-smooth-action). Da A2 servono le basi simplettiche (@thm:form-symplectic-basis), e da N4 i [[first-integral|primi integrali]] (@def:exu-first-integral). Dal Capitolo 1 di questo volume servono il problema di Keplero e il vettore di Runge-Lenz (@def:nwtn-runge-lenz).
