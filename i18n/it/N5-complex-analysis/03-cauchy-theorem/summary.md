---
title: Riepilogo
source: content/N5-complex-analysis/03-cauchy-theorem/summary.md
source_hash: "e216ddf5"
translator: agent
reviewed_by: ""
---

- Una curva nel piano è un'applicazione liscia a tratti $z(t)$, con lunghezza $\int |z'(t)| \, dt$ (@eq:cint-length).
- L'integrale lungo una curva $\int_\gamma f(z) \, dz = \int f(z(t)) z'(t) \, dt$ (@def:cint-contour-integral) è una coppia di integrali di linea di N2.
- Su una circonferenza, $\oint (z - c)^n \, dz$ vale $2\pi i$ per $n = -1$ e $0$ per tutti gli altri interi $n$ (@prop:cint-circle-powers).
- La stima con la lunghezza $|\int_\gamma f| \le M L(\gamma)$ (@thm:cint-estimate) permette di far passare limiti uniformi e serie sotto il segno di integrale (@prop:cint-uniform-limit), e i coefficienti di una serie di potenze sono integrali su circonferenze (@eq:cint-coefficients).
- Il metodo dei trapezi su una circonferenza (@alg:cint-trapezoid) ha un errore che decresce geometricamente con il numero di punti (@eq:cint-trapezoid-error).
- Una primitiva dà $\int_\gamma f = F(\text{fine}) - F(\text{inizio})$ (@thm:cint-primitive-integral). Una funzione continua su una regione ammette una primitiva esattamente quando i suoi integrali lungo curve chiuse si annullano (@thm:cint-primitive-exists).
- Teorema di Goursat (@thm:cint-goursat): l'integrale di una funzione olomorfa lungo il bordo di un triangolo è $0$. Si ammette un punto in cui $f$ è continua.
- Teorema di Cauchy su una regione stellata (@thm:cint-cauchy-disc): una funzione olomorfa ammette una primitiva e il suo integrale lungo ogni curva chiusa è $0$.
- L'indice $n(\gamma, a) = \frac{1}{2\pi i} \oint \frac{dz}{z - a}$ (@def:cint-index) è il numero di avvolgimento di N2. È un intero, costante sulle componenti di $\mathbb{C} \setminus \gamma^*$ e $0$ su quella non limitata (@thm:cint-index-integer).
- Curve chiuse omotope danno lo stesso integrale di una funzione olomorfa (@thm:cint-homotopy).
- Su una regione semplicemente connessa (@def:cint-simply-connected) ogni funzione olomorfa ammette una primitiva (@thm:cint-simply-connected), e ogni funzione olomorfa priva di zeri ammette un logaritmo e radici (@cor:cint-log-simply-connected). Le regioni stellate sono semplicemente connesse, mentre una corona circolare non lo è.
- Forma generale (@thm:cint-general): l'integrale di una funzione olomorfa lungo un ciclo è $0$ quando il ciclo ha indice $0$ rispetto a ogni punto esterno alla regione. Su una corona circolare, gli integrali lungo due circonferenze attorno al centro coincidono (@eq:cint-annulus).
