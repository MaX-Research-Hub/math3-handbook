---
title: Riepilogo
source: content/N7-functional-analysis/06-lp-duals-reflexivity/summary.md
source_hash: "d7ea76bf"
translator: agent
reviewed_by: ""
---

- Per $1 < p < \infty$, ogni $f \ne 0$ in $L^p$ ha una funzione normante $u_f \in L^q$ con $\lVert u_f \rVert_q = 1$ e $\int f u_f = \lVert f \rVert_p$ (@def:refl-norming). Il funzionale $\varphi_g(f) = \int f g$ ha norma $\lVert g \rVert_q$, raggiunta esattamente in $u_g$ (@prop:refl-holder-norm). L'@alg:refl-norming calcola $u_f$ per una funzione a gradini.
- Per $1 < p < \infty$ e per ogni misura, l'applicazione $g \mapsto \varphi_g$ è un isomorfismo isometrico di $L^q$ su $(L^p)^*$ (@thm:refl-lp-dual). La dimostrazione usa il teorema di Radon-Nikodym per una misura finita, e poi passa alle misure σ-finite e a quelle arbitrarie. La densità di un funzionale si può determinare tramite $F(x) = \varphi(\mathbf{1}_{[0, x]})$ (@ex:refl-volterra-density).
- Per una misura σ-finita, il duale di $L^1$ è $L^\infty$ (@thm:refl-l1-dual), e senza questa ipotesi può non essere vero (@ex:refl-infinite-atom). Il duale di $L^\infty[0, 1]$ è più grande di $L^1[0, 1]$: un limite di Banach delle medie vicino a $0$ è un funzionale che non viene da nessuna $h \in L^1$ (@prop:refl-linfty-dual). Il duale di $L^\infty(\mu)$ è $\operatorname{ba}(\mu)$, le funzioni d'insieme additive limitate (@thm:refl-ba).
- Uno spazio normato è riflessivo quando l'immersione canonica $J$ è suriettiva su $X^{**}$ (@def:refl-reflexive). Gli spazi $L^p$ e $\ell^p$ con $1 < p < \infty$ sono riflessivi (@prop:refl-ellp). Il biduale di $c_0$ è $\ell^\infty$ (@prop:refl-c0-bidual). Uno spazio separabile riflessivo ha un duale separabile (@lem:refl-separable), e quindi $c_0$, $\ell^1$, $L^1[0, 1]$ e $C[0, 1]$ non sono riflessivi (@thm:refl-not-reflexive). Lo spazio di James è isometrico al proprio biduale ma non è riflessivo.
- Il lemma di Helly dà vettori di $X$ che coincidono con un vettore di $X^{**}$ su un numero finito di funzionali, con norma quasi uguale (@lem:refl-helly). Il modulo di convessità $\delta_X(\varepsilon)$ misura quanto è «tonda» la palla unitaria (@def:refl-modulus), e l'@alg:refl-modulus lo calcola per $\ell^p$ nel piano. Ogni spazio di Banach uniformemente convesso è riflessivo (@thm:refl-milman-pettis).
- Sottospazi chiusi, spazi isomorfi e quozienti di spazi riflessivi sono riflessivi (@thm:refl-subspace, @prop:refl-isomorphic, @cor:refl-quotient). Lo spazio $W^{1,p}$ delle funzioni assolutamente continue con derivata in $L^p$ è riflessivo per $1 < p < \infty$, e non lo è per $p = 1$ (@ex:refl-sobolev). Uno spazio di Banach è riflessivo esattamente quando lo è il suo duale (@thm:refl-dual-reflexive), quindi $\ell^\infty$ e $L^\infty[0, 1]$ non sono riflessivi.
- In uno spazio riflessivo ogni funzionale limitato raggiunge la sua norma sulla palla unitaria chiusa (@prop:refl-attain), e James dimostrò il viceversa. Su $C[0, 1]$ il funzionale $\int_0^{1/2} f - \int_{1/2}^1 f$ non raggiunge la sua norma. La distanza da $x_0$ a $\ker \varphi$ è $|\varphi(x_0)| / \lVert \varphi \rVert$, e viene raggiunta esattamente quando $\varphi$ raggiunge la sua norma (@prop:refl-no-nearest). L'@alg:refl-attain calcola dei quasi-massimizzatori su $C[0, 1]$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $u_f$ | la funzione normante di $f$ in $L^p$, la funzione $\lvert f \rvert^{p - 1} \operatorname{sgn} f$ divisa per la norma di $f$ elevata alla potenza $p - 1$ | @sec:refl-examples |
| $\varphi_g$ | il funzionale $f \mapsto \int f g$ su $L^p$, per una funzione $g$ in $L^q$ | @sec:refl-examples |
| $W^{1,p}$ | lo spazio delle funzioni assolutamente continue $f$ su $[0, 1]$ con $f'$ in $L^p$, munito della norma di $f$ più la norma di $f'$ in $L^p$ | @sec:refl-properties |
| $\operatorname{ba}(\mu)$ | lo spazio delle funzioni d'insieme additive limitate che si annullano sugli insiemi di misura nulla di una misura $\mu$, munito della variazione totale | @sec:refl-l1-dual |
| $\delta_X(\varepsilon)$ | il modulo di convessità di uno spazio normato $X$ | @sec:refl-milman-pettis |
