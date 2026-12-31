---
title: Riepilogo
source: content/G13-schemes/01-locally-ringed-spaces/summary.md
source_hash: "c4b0231c"
translator: agent
reviewed_by: ""
---

- Una retta taglia la parabola $y = x^2$ in un anello di dimensione $2$ su $k$. Una retta tangente dà $k[x]/(x^2)$, dove una funzione non nulla può avere come unico valore $0$ (@ex:lrs-parabola, @pit:lrs-values).
- Un fascio su una base chiusa per intersezioni finite si estende a un unico fascio, con le stesse spighe. Anche i morfismi si estendono (@thm:lrs-basis).
- I fasci sugli insiemi di un ricoprimento aperto si incollano quando gli isomorfismi sulle intersezioni soddisfano la condizione di cociclo (@thm:lrs-glue-sheaves). Due fasci isomorfi su ogni insieme di un ricoprimento possono non essere isomorfi (@ex:lrs-twisted).
- Il supporto di una sezione è chiuso (@prop:lrs-support).
- La spiga di $f^{-1}\mathcal{G}$ in $x$ è $\mathcal{G}_{f(x)}$, quindi $f^{-1}$ è esatto. L'immagine diretta $f_\ast$ è esatta a sinistra, ed è esatta per l'inclusione di un sottoinsieme chiuso (@prop:lrs-exact).
- Uno spazio localmente anellato è uno spazio con un fascio di anelli le cui spighe sono anelli locali. Il pullback di una funzione con valore $0$ in $f(x)$ ha valore $0$ in $x$ (@prop:lrs-vanish).
- Gli spazi localmente anellati e i loro morfismi si incollano lungo aperti (@thm:lrs-glue-spaces, @prop:lrs-glue-morphisms).
- L'insieme $X_f$ è il più grande aperto su cui $f$ ha un inverso (@prop:lrs-invertible).
- Gli idempotenti di $\Gamma(X, \mathcal{O}_X)$ corrispondono ai sottoinsiemi aperti e chiusi di $X$ (@prop:lrs-idempotents).
- Su uno spazio finito le sezioni su un aperto sono il nucleo di una matrice (@alg:lrs-sections).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $k[\varepsilon]$ | l'anello $k[x]/(x^2)$, dove $\varepsilon$ è la classe di $x$ | @sec:lrs-opening |
| $\Gamma(U, \mathcal{F})$ | le sezioni di $\mathcal{F}$ su $U$ | @sec:lrs-basis |
| $s_x$ | il germe della sezione $s$ in $x$ | @sec:lrs-basis |
| $\{s, \eta\}$ | lo spazio con un punto chiuso $s$ e un punto aperto $\eta$ | @sec:lrs-basis |
| $\varphi_{ij}$ | un isomorfismo dal pezzo $i$ al pezzo $j$ | @sec:lrs-gluing |
| $\mathcal{T}$ | la forma attorta di $\underline{\mathbb{Z}}$ su una circonferenza | @sec:lrs-gluing |
| $\operatorname{supp} s$ | il supporto di $s$ | @sec:lrs-gluing |
| $\mathcal{O}_X$, $\mathcal{O}_{X,x}$ | il fascio strutturale, e la sua spiga in $x$ | @sec:lrs-ringed |
| $f^\flat$, $f^\flat_x$ | il pullback di un morfismo $f$, e la sua applicazione sulle spighe | @sec:lrs-ringed |
| $\mathcal{C}_X$ | il fascio delle funzioni reali continue | @sec:lrs-ringed |
| $\mathfrak{m}_x$, $\kappa(x)$ | l'ideale massimale di $\mathcal{O}_{X,x}$, e il campo residuo, che contiene i valori $h(x)$ | @sec:lrs-local |
| $X_f$ | l'aperto dei punti $x$ con $f(x) \ne 0$ | @sec:lrs-values |
| $U_x$ | il più piccolo intorno aperto di $x$ in uno spazio finito | @sec:lrs-computing |
| $r_{xy}$ | la matrice della restrizione da $U_x$ a $U_y$ | @sec:lrs-computing |
