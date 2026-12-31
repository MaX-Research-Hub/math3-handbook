---
title: Riepilogo
source: content/G4-manifolds/01-smooth-manifolds/summary.md
source_hash: "98b01baf"
translator: agent
reviewed_by: ""
---

- La sfera, il toro, il piano proiettivo e il gruppo delle rotazioni richiedono ognuno più di una carta. Dove due carte si sovrappongono, l'applicazione di transizione $\varphi_\beta \circ \varphi_\alpha^{-1}$ le mette in relazione. Per le due carte stereografiche di $S^2$ è l'inversione $\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$, con determinante jacobiano $-1/\lVert \mathbf{u} \rVert^4$ (@prop:smf-stereographic-transition).
- Due carte sono compatibili in modo liscio quando tutte e due le applicazioni di transizione sono lisce. Un atlante liscio è una famiglia di carte compatibili che copre una varietà topologica. Ogni atlante liscio è contenuto in un unico atlante massimale (@thm:smf-maximal-atlas), e una varietà liscia è una varietà topologica con un atlante massimale, la sua struttura liscia (@def:smf-smooth-manifold).
- La carta $t \mapsto t^3$ di $\mathbb{R}$ non è compatibile con l'identità, quindi fornisce una seconda struttura liscia (@prop:smf-cube-root). La retta con due origini soddisfa ogni condizione tranne la proprietà di Hausdorff (@prop:smf-two-origins).
- Il lemma delle carte per le varietà lisce costruisce una varietà a partire da un insieme e da applicazioni con immagini aperte, applicazioni di transizione lisce, un ricoprimento numerabile e una condizione di separazione (@thm:smf-chart-lemma).
- Gli insiemi aperti, come $\mathrm{GL}_n(\mathbb{R})$, i grafici di applicazioni lisce e i prodotti di varietà sono varietà. La sfera $S^n$ ha due carte stereografiche e $2n + 2$ carte grafico, e definiscono un'unica struttura liscia (@thm:smf-sphere).
- Lo spazio proiettivo reale $\mathbb{R}P^n$ ha le $n + 1$ carte affini, con applicazioni di transizione razionali (@thm:smf-projective). La grassmanniana $\mathrm{Gr}(k, \mathbb{R}^n)$ dei sottospazi di dimensione $k$ ha le carte date dai grafici di applicazioni lineari, ed è una varietà di dimensione $k(n - k)$ (@prop:smf-grassmannian-dimension).
- Il gruppo delle rotazioni $SO(3)$ è la palla chiusa di raggio $\pi$ con punti di bordo opposti identificati, cioè $\mathbb{R}P^3$ (@prop:smf-so3-ball). Le carte di Cayley ne fanno una varietà liscia compatta di dimensione $3$, e quattro di esse la coprono (@thm:smf-so3).
- Una varietà con bordo ha carte a valori nel semispazio superiore chiuso $\mathbb{H}^n$. Il suo bordo $\partial M$ è una varietà di dimensione $n - 1$ senza bordo, e il suo interno è una varietà di dimensione $n$ (@thm:smf-boundary-manifold). La palla chiusa ha bordo $S^{n-1}$, mentre il quadrato ha angoli che queste carte non ammettono.
- Ogni superficie regolare di G3 è una varietà liscia di dimensione $2$, con le sue parametrizzazioni come inverse delle carte (@prop:smf-regular-surface).
- Al computer si possono verificare un'applicazione di transizione e il suo jacobiano in molti punti. L'asse e l'angolo di una rotazione, il suo punto nella palla e il suo vettore di Cayley si possono calcolare (@alg:smf-transition, @alg:smf-axis-angle).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{R}P^n$ | lo spazio proiettivo reale di dimensione $n$ | @sec:smf-projective |
| $\mathrm{Gr}(k, \mathbb{R}^n)$ | la grassmanniana, l'insieme dei sottospazi di dimensione $k$ di uno spazio vettoriale, come $\mathrm{Gr}(k, V)$ | @sec:smf-projective |
| $\mathbb{H}^n$ | il semispazio superiore chiuso di $\mathbb{R}^n$, i punti con $x^n \geq 0$ | @sec:smf-boundary |
| $\partial M$ | il bordo di una varietà con bordo $M$ | @sec:smf-boundary |
| $\operatorname{Int} M$ | l'interno di una varietà con bordo $M$ | @sec:smf-boundary |
