---
title: Riepilogo
source: content/G13-schemes/06-separated-and-proper/summary.md
source_hash: "12d60cd0"
translator: agent
reviewed_by: ""
---

- $X \to S$ è separato se il suo morfismo diagonale è un'immersione chiusa. Basta che l'immagine della diagonale sia chiusa (@prop:vlc-diagonal). La retta con due origini non è separata su $k$.
- I morfismi affini, le immersioni e $\mathbb{P}^n_S \to S$ sono separati (@prop:vlc-examples). Le composizioni e i cambi di base di morfismi separati sono separati.
- In uno schema separato su una base affine l'intersezione di due aperti affini è affine (@prop:vlc-affine-intersection). Due morfismi da uno schema ridotto a uno schema separato che coincidono su un aperto denso sono uguali (@prop:vlc-agree).
- Un morfismo quasicompatto ha immagine chiusa esattamente quando l'immagine è stabile per specializzazione (@thm:vlc-closed-image). Ogni specializzazione proviene da un anello di valutazione (@prop:vlc-valuation).
- Un morfismo quasiseparato è separato esattamente quando ogni diagramma valutativo ammette al più un sollevamento (@thm:vlc-separated).
- Proprio significa separato, di tipo finito e universalmente chiuso. I morfismi finiti sono propri, mentre $\mathbb{A}^n_S \to S$ non lo è (@prop:vlc-finite-proper).
- Un morfismo quasiseparato di tipo finito è proprio esattamente quando ogni diagramma valutativo ammette esattamente un sollevamento (@thm:vlc-proper). Quindi $\mathbb{P}^n_S$ è proprio su $S$.
- Se $X$ è non vuoto, proprio su $k$, geometricamente connesso e geometricamente ridotto, allora $\Gamma(X, \mathcal{O}_X) = k$ (@prop:vlc-constants).
- Un morfismo da una parte aperta non vuota di una curva normale a uno schema proprio si estende alla curva (@thm:vlc-extend). Per $X$ proprio su un dominio di Dedekind $A$ con campo delle frazioni $K$ si ha $X(A) = X(K)$ (@prop:vlc-dedekind).
- Per trovare un limite in $\mathbb{P}^n$, dividi per una componente di valore minimo e riduci (@alg:vlc-limit, @alg:vlc-reduce).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Delta_X$ | il morfismo diagonale $X \to X \times_S X$ | @sec:vlc-separated |
| $\Gamma_u$ | il grafico $X \to X \times_S Y$ di un $S$-morfismo $u : X \to Y$ | @sec:vlc-consequences |
| $X_R$ | il cambio di base di $X$ allo spettro di un anello di valutazione $R$ | @sec:vlc-valuative-separated |
