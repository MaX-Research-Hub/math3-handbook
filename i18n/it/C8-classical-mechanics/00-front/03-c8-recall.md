---
title: Che cosa C8 riprende da N4 e G4
source: content/C8-classical-mechanics/00-front/03-c8-recall.md
source_hash: "3da0965c"
translator: agent
reviewed_by: ""
---

Questo libro non ridefinisce ciò che hanno già definito N4, G4 e gli altri volumi da cui dipende. Questa pagina elenca ciò che riprende, con un breve capoverso per ogni gruppo di idee, nell'ordine in cui i capitoli le usano per la prima volta. Ogni capoverso riporta le etichette dei volumi precedenti, così puoi aprire la definizione o il teorema stesso. La pagina si conclude con i sistemi che attraversano il libro. Un breve programma Python ha controllato ogni numero di questa pagina.

## Usati dal Capitolo 1 in poi

**Flussi e primi integrali.** N4 ha dimostrato che $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ ha una soluzione per ogni dato iniziale quando $\mathbf{f}$ è localmente lipschitziana (per il @thm:exu-picard-lindelof). Le soluzioni formano il flusso $\varphi_t$ (la @def:exu-flow, il @thm:exu-flow), le cui curve sono le orbite (la @def:exu-orbit). Un equilibrio è uno zero di $\mathbf{f}$ (la @def:foe-equilibrium). Un primo integrale è una funzione $H$ tale che $\nabla H \cdot \mathbf{f} = 0$, quindi è costante lungo ogni soluzione (la @def:exu-first-integral). Ogni capitolo usa questi termini.

**Massa, velocità angolare e periodo.** I volumi scolastici misurano la massa (S4), la velocità angolare di un punto che gira (la @def:rad-angular-speed) e il periodo di una funzione periodica (la @def:wav-periodic). Il Capitolo 1 li usa per il moto di punti.

**Centro di massa e momento d'inerzia.** N2 ha definito il centro di massa di un corpo con densità assegnata e il suo momento d'inerzia rispetto a un asse (la @def:centre-of-mass, la @def:moment-of-inertia). Il Capitolo 1 usa il centro di massa di un sistema di punti, e il Capitolo 6 costruisce il tensore d'inerzia a partire dai momenti.

**Campi conservativi.** Un campo $\mathbf{F}$ è conservativo quando $\mathbf{F} = \nabla f$ per una funzione $f$, il suo potenziale (la @def:conservative-field). I suoi integrali di linea dipendono solo dagli estremi (per il @thm:conservative-iff-path-independent). Il Capitolo 1 prende la forza come $-\nabla U$ e dimostra che l'energia totale è costante.

**Sistemi conservativi nel piano.** N4 ha studiato $x'' = -V'(x)$ con la sua energia potenziale $V$ (la @def:phpl-conservative). L'energia è un primo integrale (per il @thm:phpl-energy). Un'orbita chiusa ha un periodo dato da un integrale (la @prop:phpl-period), e un minimo di $V$ è un centro (il @cor:phpl-minimum). Il ritratto di fase mostra le orbite di un sistema piano (la @sec:lsys-planar). Una separatrice è un'orbita che tende a un punto di sella (la @sec:phpl-portraits). I Capitoli 1, 7 e 10 usano il pendolo in questa forma.

**Il prodotto vettoriale.** A1 ha definito $\mathbf{u} \times \mathbf{v}$ in $\mathbb{R}^3$ (la @def:cross-product). Il Capitolo 1 costruisce con esso il momento angolare $M = m \, \mathbf{x} \times \mathbf{x}'$, e il Capitolo 6 la velocità angolare di un corpo rigido.

**Coniche.** S24 ha definito l'ellisse mediante i suoi due fuochi (la @def:con-ellipse), l'eccentricità mediante un fuoco e una direttrice (la @def:fdx-conic), e l'equazione polare $r = ep/(1 - e \cos\theta)$ di una conica con un fuoco nel polo (per il @thm:plr-conic). Il Capitolo 1 trova l'orbita di Keplero in questa forma. Il Capitolo 3 usa la cicloide (la @def:pmc-cycloid) e le curve parametriche (la @def:pmc-curve).

**Il metodo di Runge-Kutta.** N4 ha dato il metodo classico del quarto ordine (l'@alg:foe-rk4, la @prop:dep-rk4-order). I programmi dei Capitoli 1, 2 e 4 lo usano, e il Capitolo 8 lo confronta con i metodi simplettici.

## Usati dal Capitolo 2 in poi

**Sottovarietà e insieme di livello.** Un valore regolare $c$ di $F$ è un valore per cui $dF$ è suriettiva in ogni punto di $F^{-1}(c)$ (la @def:sie-regular-value). Allora $F^{-1}(c)$ è una sottovarietà regolare (la @def:sie-embedded-submanifold, per il @thm:sie-regular-level-set). Un punto in cui $dF$ non è suriettiva è un punto critico dell'applicazione liscia (la @def:sie-critical-point). Il Capitolo 2 descrive le posizioni di un sistema vincolato come un insieme di livello, e il Capitolo 10 trasforma in tori gli insiemi di livello degli integrali.

**Moltiplicatori di Lagrange.** N2 ha definito i moltiplicatori di Lagrange e la funzione di Lagrange di un problema vincolato (la @def:lagrange-multiplier) e ha dimostrato la regola dei moltiplicatori per più vincoli (per il @thm:lagrange-several-constraints). La funzione di Lagrange non è la lagrangiana del Capitolo 2. Il Capitolo 2 interpreta i moltiplicatori come le reazioni vincolari, e il Capitolo 3 li usa per problemi variazionali vincolati.

**Fibrati tangente e cotangente.** Il fibrato tangente $TM$ raccoglie le velocità in tutti i punti di $M$ (la @def:tgt-tangent-bundle). Lo spazio cotangente $T_p^*M$ è il duale di $T_pM$, e i suoi elementi sono i covettori (la @def:tgt-cotangent-space). Formano il fibrato cotangente $T^*M$ (la @def:tgt-cotangent-bundle). La lagrangiana vive su $TQ$ nel Capitolo 2, e la funzione hamiltoniana su $T^*Q$ nel Capitolo 7.

**Metriche e campi di Killing.** Una metrica riemanniana è un prodotto scalare liscio su ogni spazio tangente (la @def:tlie-riemannian-metric). La derivata di Lie misura la variazione di un tensore lungo un flusso (la @def:tlie-lie-derivative), e un campo di Killing preserva la metrica (la @def:tlie-killing). L'energia cinetica del Capitolo 2 è una metrica su $Q$. Il Capitolo 3 usa le sue lunghezze, e il Capitolo 5 i suoi campi di Killing.

**Il teorema di Frobenius.** Una distribuzione è involutiva quando la parentesi di due suoi campi le appartiene ancora (la @def:frb-involutive). Il teorema di Frobenius afferma che ciò avviene esattamente quando la distribuzione è integrabile (la @def:frb-integrable, per il @thm:frb-frobenius). Il Capitolo 2 lo usa per distinguere i vincoli sulle velocità dai vincoli sulle posizioni, e il Capitolo 10 lo usa di nuovo.

## Usati dal Capitolo 3 in poi

**Punti critici e funzioni convesse.** N2 ha definito i punti critici in $\mathbb{R}^n$ (la @def:critical-point) e le funzioni convesse (la @def:convex-function-rn), e ha dato il criterio della seconda derivata (per il @thm:second-derivative-test-rn). Il Capitolo 3 si chiede quando un punto critico dell'azione è un minimo. Il Capitolo 7 usa la convessità per l'applicazione di Legendre, e il Capitolo 10 il toro di N2 (la @sec:surf-parametrized).

## Usati dal Capitolo 4 in poi

**Linearizzazione.** La linearizzazione in un equilibrio $\mathbf{p}$ è $\mathbf{y}' = D\mathbf{f}(\mathbf{p}) \mathbf{y}$ (la @def:lzn-linearization). Determina il ritratto vicino a un equilibrio iperbolico (per il @thm:lzn-hartman-grobman), ma non in un centro (la @prop:lzn-center-fails). Il Capitolo 4 linearizza in un minimo del potenziale, e il Capitolo 6 in una rotazione stazionaria.

**Stabilità.** N4 ha definito un equilibrio stabile (la @def:lyap-stable) e ha dimostrato i teoremi di Ljapunov e Chetaev (per il @thm:lyap-stability, per il @thm:lyap-chetaev). Ha definito un sistema hamiltoniano in $\mathbb{R}^{2m}$ come $\mathbf{x}' = J \nabla H(\mathbf{x})$ e ha dimostrato che $H$ è un primo integrale (la @def:lyap-hamiltonian, la @prop:lyap-hamiltonian). I Capitoli 4, 6 e 7 usano le due cose.

**Sistemi lineari nel piano.** La traccia e il determinante determinano il tipo dell'origine di $\mathbf{x}' = A\mathbf{x}$ (per il @thm:lsys-classification), con il centro e la sella come due casi (la @def:lsys-center, la @def:lsys-saddle). L'ampiezza di un oscillatore forzato ha una curva di risonanza (la @prop:lsys-resonance). I Capitoli 4 e 11 usano questi fatti.

**Teoria di Floquet.** Un sistema lineare periodico ha una matrice di monodromia (la @def:lvar-monodromy) e moltiplicatori di Floquet (per il @thm:lvar-floquet, la @def:lvar-floquet-multiplier). L'equazione di Hill è stabile quando la traccia soddisfa $|\Delta| < 2$ e instabile quando $|\Delta| > 2$ (per il @thm:lvar-hill). L'equazione di Mathieu ha un diagramma di stabilità (l'@alg:lvar-mathieu-chart). Il Capitolo 4 li usa per la risonanza parametrica.

**Matrici simmetriche.** Una matrice reale simmetrica ha una base ortonormale di autovettori (per il @thm:spectral-real), i suoi assi principali (il @cor:principal-axes). Il quoziente di Rayleigh è compreso tra il più piccolo e il più grande autovalore (la @def:rayleigh-quotient, per il @thm:rayleigh). Il Capitolo 4 trova con essi i modi normali, e il Capitolo 6 i momenti principali d'inerzia.

**Forme dell'algebra lineare.** A2 ha definito la segnatura di una forma simmetrica (la @def:form-signature) e ha dimostrato che una forma alternata ammette una base simplettica, quindi il suo rango è pari (la @def:form-symplectic-basis, per il @thm:form-symplectic-basis). Il Capitolo 4 usa la segnatura, e il Capitolo 8 la base simplettica per il caso lineare del teorema di Darboux.

**Onde.** S19 ha nominato l'ampiezza e la sinusoide (la @def:wav-amplitude, la @def:wav-sinusoid). Il Capitolo 4 scrive ogni modo normale come una sinusoide.

## Usati dal Capitolo 5 in poi

**Gruppi di Lie.** G4 ha definito i gruppi di Lie (la @def:lgp-lie-group), le algebre di Lie (la @def:lgp-lie-algebra), i sottogruppi a un parametro (la @def:lgp-one-parameter-subgroup) e l'applicazione esponenziale (la @def:lgp-exponential). Un'azione liscia di $G$ su $M$ (la @def:lgp-smooth-action) trasforma ogni elemento dell'algebra di Lie in un campo su $M$, il suo generatore infinitesimale (la @sec:lgp-actions). L'algebra di Lie di $SO(3)$ è $\mathbb{R}^3$ con il prodotto vettoriale (la @prop:lgp-so3-cross). La formula di Rodrigues dà la sua esponenziale (la @prop:lgp-rodrigues), e $S^3$ ricopre $SO(3)$ due volte (per il @thm:lgp-su2-so3). Il Capitolo 5 costruisce con queste nozioni le applicazioni momento, e il Capitolo 6 fa ruotare i corpi rigidi.

## Usati dal Capitolo 7 in poi

**Volume nello spazio delle fasi.** L'equazione variazionale è la linearizzazione lungo una soluzione (la @def:dep-variational). La formula di Liouville dà $\det D\varphi_t$ come l'esponenziale dell'integrale della divergenza (per il @thm:dep-liouville), quindi un flusso privo di divergenza conserva il volume (la @prop:dep-volume). Il Capitolo 7 ne deduce il teorema di Liouville, e il Capitolo 8 usa di nuovo l'equazione variazionale.

**Forme e la forma simplettica.** G4 ha definito il prodotto interno (la @def:dfm-interior-product) e ha dimostrato la formula di Cartan $\mathcal{L}_X = d \, i_X + i_X \, d$ sulle forme (per il @thm:dfm-cartan). Su $T^*M$ ha costruito la forma tautologica (la @def:dfm-tautological-form) e la forma simplettica (la @def:dfm-symplectic-form). Il campo vettoriale hamiltoniano è determinato da $i_{X_H}\omega = dH$ (la @def:dfm-hamiltonian-field), e il suo flusso conserva $H$ e $\omega$ (per il @thm:dfm-hamiltonian-flow). I Capitoli 7, 8 e 10 si fondano su questi fatti.

**Integrazione.** Una forma di volume è una forma di grado massimo priva di zeri (la @def:stk-volume-form). Il teorema di Stokes afferma che $\int_M d\omega = \int_{\partial M} \omega$ (per il @thm:stk-stokes). Il gruppo di de Rham $H^1(T^2)$ ha per base $[d\theta], [d\varphi]$ (la @def:drc-de-rham-group, la @prop:drc-torus). Il Capitolo 7 usa il volume di Liouville, e il Capitolo 10 le azioni come integrali su cicli.

**Campi vettoriali e flussi.** G4 ha costruito il flusso di un campo vettoriale (la @def:vff-flow) e ha dimostrato che un campo su una varietà compatta è completo (la @def:vff-complete, per il @thm:vff-compact-complete). Il flusso di Kronecker sul toro è denso per una pendenza irrazionale (la @prop:vff-kronecker). Due campi completi hanno parentesi nulla esattamente quando i loro flussi commutano (la @def:vff-lie-bracket, per il @thm:vff-commuting-flows). Vicino a un punto in cui un campo non è nullo, una carta lo riduce a $\partial/\partial x^1$ (per il @thm:vff-flow-box). I Capitoli 7, 8 e 10 usano questi fatti.

## Usati dal Capitolo 10 in poi

**Orbite periodiche.** N4 ha definito le orbite periodiche (la @def:pbt-periodic-orbit) e l'applicazione di Poincaré di un'orbita periodica (la @def:pbt-poincare-map). I Capitoli 10 e 11 le usano, e il Capitolo 11 disegna l'applicazione di Poincaré del rotore a colpi.

## I sistemi ricorrenti

Sei sistemi attraversano il libro.

- **Il pendolo** $H = p^2/2 - \cos q$. Con l'ampiezza $\pi/2$ il suo periodo è $4K = 7.416299$, con $K = 1.854075$, contro $2\pi = 6.283185$ per oscillazioni piccole. La sua separatrice $p = \pm 2\cos(q/2)$ delimita l'area 16, quindi l'azione su di essa è $16/(2\pi) = 8/\pi = 2.546479$. I capitoli 1, 2, 3, 4, 7, 8, 10 e 11 lo usano.
- **L'oscillatore armonico** $H = (p^2 + q^2)/2$. Tutti i suoi moti hanno periodo $2\pi$. I capitoli 3, 4, 5, 7, 8, 9, 10 e 11 lo usano.
- **L'orbita di Keplero** con $GM = 1$ che parte alla distanza 1 con velocità 1.2 perpendicolarmente. Ha energia $E = -0.28$, semiasse maggiore $a = -1/(2E) = 1.785714$ ed eccentricità $e = 0.44$. Il suo periodo è $2\pi a^{3/2} = 14.9933$. Le sue distanze dal centro vanno da $a(1 - e) = 1$ a $a(1 + e) = 2.571429$. I capitoli 1, 3, 5, 7, 8, 9 e 10 lo usano.
- **Il pendolo doppio** con masse e lunghezze uguali e $g/l = 1$. Il suo spazio delle configurazioni è il toro $T^2$. Vicino alla posizione più bassa le sue pulsazioni proprie sono 0.765367 e 1.847759, le radici di $\nu^2 = 2 \mp \sqrt{2}$. I capitoli 2, 4 e 10 lo usano.
- **Il corpo rigido libero** con i momenti principali $(I_1, I_2, I_3) = (1, 2, 3)$. Il suo spazio delle configurazioni è $SO(3)$. Le rotazioni attorno agli assi di momento minore e maggiore sono stabili. Una rotazione con velocità angolare 1 attorno all'asse intermedio non lo è: piccoli errori crescono come $e^{0.577350 \, t}$, dove $0.577350 = 1/\sqrt{3}$. I capitoli 2, 6 e 10 lo usano.
- **Il pendolo sferico**, un punto su una sfera sotto gravità. Il suo spazio delle configurazioni è la sfera $S^2$, e l'energia e il momento angolare $M_z$ rispetto alla verticale sono suoi integrali. I capitoli 2, 5 e 7 lo usano.
