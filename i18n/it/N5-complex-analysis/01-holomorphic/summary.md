---
title: Riepilogo
source: content/N5-complex-analysis/01-holomorphic/summary.md
source_hash: "f83c813e"
translator: agent
reviewed_by: ""
---

- I numeri complessi sono le coppie di numeri reali con il prodotto dell'@eq:hol-product e formano un campo con $i^2 = -1$ (@def:hol-complex-field, @thm:hol-field). Coniugazione e modulo soddisfano $z\bar z = |z|^2$, $|zw| = |z||w|$ e la disuguaglianza triangolare (@def:hol-conjugate, @def:hol-modulus, @thm:hol-triangle). Nessun ordine su $\mathbb{C}$ è compatibile con le operazioni del campo (@prop:hol-no-order).
- Un argomento di $z \neq 0$ è un angolo $\theta$ tale che $z = |z|(\cos\theta + i\sin\theta)$, e l'argomento principale è quello in $(-\pi, \pi]$ (@def:hol-argument, @def:hol-principal-arg). Un prodotto moltiplica i moduli e somma gli argomenti (@prop:hol-polar-product), il che dà la formula di de Moivre e le $n$ radici di ogni $w \neq 0$ (@prop:hol-roots). L'argomento principale è continuo al di fuori dell'asse reale negativo e salta di $2\pi$ attraversandolo (@prop:hol-arg-continuous).
- Con la distanza $|z - w|$, $\mathbb{C}$ è lo spazio metrico completo $\mathbb{R}^2$. Una regione è un insieme aperto, non vuoto e connesso, e ogni regione è connessa per poligonali (@def:hol-region, @prop:hol-region-polygonal).
- Il piano esteso aggiunge il punto $\infty$ (@def:hol-extended-plane). La proiezione stereografica lo manda sulla sfera unitaria (@def:hol-stereographic). La distanza cordale lo rende uno spazio metrico compatto (@def:hol-riemann-sphere, @prop:hol-sphere-compact), e le circonferenze e le rette del piano vanno alle circonferenze della sfera (@thm:hol-stereographic-circles).
- Una funzione è derivabile in senso complesso in $a$ quando il rapporto incrementale con un incremento complesso ammette un limite (@def:hol-complex-differentiable). Valgono le regole (@prop:hol-rules), e $\bar z$ non è derivabile in senso complesso in nessun punto (@prop:hol-conjugate-nowhere).
- Una funzione è derivabile in senso complesso esattamente quando ha una derivata totale che è una rotazione e una dilatazione, cioè quando valgono le equazioni di Cauchy-Riemann (@thm:hol-cauchy-riemann). Derivate parziali continue che soddisfano le equazioni danno una derivata complessa (@thm:hol-cr-sufficient). Con le derivate di Wirtinger le equazioni si scrivono $\partial f / \partial \bar z = 0$ (@def:hol-wirtinger).
- Le funzioni olomorfe sono derivabili in senso complesso su un insieme aperto, e le funzioni intere su tutto $\mathbb{C}$ (@def:hol-holomorphic, @def:hol-entire). Su una regione, $f' = 0$, oppure una parte reale, una parte immaginaria o un modulo costante rendono $f$ costante (@thm:hol-zero-derivative, @prop:hol-modulus-constant). Le parti reale e immaginaria sono armoniche (@cor:hol-harmonic-parts).
- Le immagini delle linee della griglia e delle curve di livello mostrano una funzione di una variabile complessa nel piano (@alg:hol-grid-image). Dove $f' \neq 0$, le curve di livello delle parti reale e immaginaria si incontrano in angolo retto (@cor:hol-orthogonal-levels).
