---
title: Riepilogo
source: content/G1-topology/08-filters-nets/summary.md
source_hash: "627b2202"
translator: agent
reviewed_by: ""
---

- Nella retta conumerabile e in $[0, \omega_1]$, le successioni non determinano la chiusura: $\omega_1$ appartiene alla chiusura di $[0, \omega_1)$, e nessuna successione di ordinali numerabili converge a $\omega_1$ (@prop:fil-omega-one). In uno spazio sequenziale gli insiemi sequenzialmente chiusi sono chiusi (@def:fil-sequential-space), e ogni spazio primo numerabile è sequenziale (@prop:fil-first-countable-sequential).
- Una rete è una funzione su un insieme diretto (@def:fil-directed-set, @def:fil-net). Converge a $x$ quando è definitivamente in ogni intorno di $x$ (@def:fil-net-limit). Le reti determinano la chiusura, la continuità e la proprietà di Hausdorff in ogni spazio (@thm:fil-closure-nets, @thm:fil-continuity-nets, @thm:fil-hausdorff-nets).
- Una sottorete prende i suoi indici da un nuovo insieme diretto (@def:fil-subnet). Un punto è punto di accumulazione di una rete se e solo se una sottorete converge a quel punto (@def:fil-cluster-point, @thm:fil-cluster-subnet).
- Una base di filtro genera un filtro (@def:fil-filter-base). Gli intorni di $x$ formano il filtro degli intorni $\mathcal{N}(x)$ (@def:fil-neighbourhood-filter), e un filtro converge a $x$ quando contiene $\mathcal{N}(x)$ (@def:fil-filter-limit). Un punto di accumulazione di un filtro è limite di un filtro più fine (@lem:fil-cluster-finer). I filtri determinano la chiusura, la continuità e la proprietà di Hausdorff senza l'assioma di scelta (@thm:fil-closure-filters).
- Una rete dà il suo filtro delle code, e un filtro dà la sua rete. I due hanno gli stessi limiti e gli stessi punti di accumulazione (@thm:fil-nets-filters). Mathlib usa i filtri per tutti i limiti, con `Filter.Tendsto` e `nhds`.
- Un ultrafiltro converge a ognuno dei suoi punti di accumulazione (@lem:fil-ultra-cluster), e la sua immagine tramite un'applicazione è un ultrafiltro (@prop:fil-image-ultrafilter). Le reti universali corrispondono agli ultrafiltri (@def:fil-universal-net).
- Uno spazio è compatto se e solo se ogni suo ultrafiltro converge (@thm:fil-compact-ultrafilters), e se e solo se ogni sua rete ha una sottorete convergente (@thm:fil-compact-nets).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{N}(x)$ | il filtro degli intorni di un punto $x$ | @sec:fil-filters |
