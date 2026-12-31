---
title: Riepilogo
source: content/G6-riemann-surfaces/09-uniformization/summary.md
source_hash: "867ea062"
translator: agent
reviewed_by: ""
---

- I modelli $\mathbb{P}^1$, $\mathbb{C}$ e $\mathbb{D}$ sono semplicemente connessi e non sono biolomorfi tra loro. Ogni automorfismo di $\mathbb{P}^1$ ha un punto fisso, e gli automorfismi di $\mathbb{C}$ privi di punti fissi sono traslazioni (@prop:unfm-models).
- Una funzione subarmonica sta sotto la funzione armonica con gli stessi valori al bordo di un disco. Basta verificare la disuguaglianza della media su circonferenze piccole. Le funzioni subarmoniche soddisfano un principio del massimo, e i loro massimi e le loro modifiche di Poisson sono subarmonici (@def:unfm-subharmonic, @prop:unfm-maximum, @prop:unfm-max-subharmonic, @prop:unfm-poisson-modification).
- L'inviluppo di una famiglia di Perron è armonico o vale $\infty$ ovunque (@def:unfm-perron-family, @thm:unfm-perron). Questo dà il potenziale di un disco in un dominio con un buon bordo (@lem:unfm-domains, @lem:unfm-potential). Su una griglia il metodo è un'iterazione convergente (@alg:unfm-discrete-perron).
- $X$ ha una funzione di Green se e solo se ha funzioni di taglio piccole. Su una superficie con funzioni di taglio piccole le funzioni olomorfe limitate sono costanti. Le superfici compatte, anche private di un numero finito di punti, hanno funzioni di taglio piccole (@def:unfm-green, @prop:unfm-green-disc, @prop:unfm-compact-no-green, @lem:unfm-liouville, @thm:unfm-green).
- Ogni superficie di Riemann semplicemente connessa è biolomorfa a esattamente una tra $\mathbb{P}^1$, $\mathbb{C}$ e $\mathbb{D}$. L'applicazione viene dalle funzioni di Green se esistono, e altrimenti dalle funzioni dipolo (@thm:unfm-uniformization, @prop:unfm-dipole).
- Ogni superficie di Riemann è $M/\Gamma$ con un modello $M$ e $\Gamma \cong \pi_1(X)$. Il modello è $\mathbb{D}$, tranne per $\mathbb{P}^1$, $\mathbb{C}$, $\mathbb{C} \setminus \{ 0 \}$ e i tori (@lem:unfm-cover, @thm:unfm-quotients, @def:unfm-hyperbolic-surface, @prop:unfm-list).
- La curvatura di $\lambda \, |dz|$ è $- \Delta \log \lambda / \lambda^2$. Il disco e il semipiano hanno una metrica con $K = -1$ invariante per tutti gli automorfismi e nessuna applicazione olomorfa $\mathbb{D} \to \mathbb{D}$ la aumenta (@def:unfm-conformal-metric, @def:unfm-curvature, @prop:unfm-hyperbolic-metric, @prop:unfm-area, @alg:unfm-hyperbolic-distance). Ogni superficie di Riemann ha una metrica conforme con curvatura costante $1$, $0$ o $-1$ (@thm:unfm-curvature-metric).
- Una funzione intera che omette due valori è costante (@thm:unfm-picard).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $H$ | il semipiano superiore | @sec:unfm-models |
| $u_B$ | la modifica di Poisson di $u$ nel disco di carta chiuso $B$ | @sec:unfm-subharmonic |
| $\omega_\Omega$ | il potenziale di un disco $D$ in $\Omega$, con valore $1$ su $\partial D$ e $0$ su $\partial \Omega$ | @sec:unfm-perron |
| $G_p$ | la funzione di Green con polo $p$ | @sec:unfm-green |
| $\mathcal{F}_p$ | la famiglia di Perron il cui inviluppo è $G_p$ | @sec:unfm-green |
| $f_p$ | l'applicazione di una superficie semplicemente connessa con $f_p(p) = 0$ o con un polo semplice in $p$ | @sec:unfm-theorem |
| $m_{\mathbb{D}}$ | la metrica iperbolica del disco | @sec:unfm-metrics |
