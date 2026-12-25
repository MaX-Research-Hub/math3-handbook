---
title: "Collegamento: P e NP in D12"
source: content/F5-computability/14-time/04-pnp-link-d12.md
source_hash: "00246139"
translator: agent
reviewed_by: ""
---

## Le classi in D12 {#sec:pnp-link-classes link=D12}

Questa sezione rimanda a D12, Capitoli 11 e 12. La classe P è [[complexity-class-p|la classe P]] di D12 (@def:npc-class-p). Un verificatore della @def:pnp-np è un [[np-verifier|verificatore]] di D12 (@def:npc-verifier) con ingressi $x \# y$, quindi NP è [[complexity-class-np|la classe NP]] (@def:npc-class-np). $\le_p$ è la [[polynomial-time-reduction|riduzione in tempo polinomiale]] della @def:npc-reduction, e [[np-complete|NP-completo]] ha il significato della @def:npc-complete.

Nella @fig:pnp-opening, P corrisponde agli insiemi decidibili, NP agli insiemi r.e. per la @prop:pnp-np-sigma-one, e [[complexity-class-conp|coNP]] agli insiemi con complementare r.e.. Il [[cook-levin-theorem|teorema di Cook e Levin]] (@thm:ckl-cook-levin) corrisponde alla completezza di $K$ (@exr:rice-k-complete). Ma la diagonale dimostra che $K$ non è decidibile, mentre il problema [[p-versus-np|P contro NP]] è ancora aperto.

Il limite di Fischer e Rabin vale anche per macchine che indovinano [@fischer1974], quindi l'aritmetica di Presburger non è in NP (@fig:pnp-classes).

::: figure fig:pnp-classes {fig=f5-pnp-classes width=1.0}
P sta dentro NP, NP dentro gli insiemi decidibili, e questi dentro gli insiemi r.e.. I palindromi e $\mathrm{BH}$ sono in P. SAT è NP-completo. L'aritmetica di Presburger è decidibile e non è in NP. $K$ è r.e. e non è decidibile, e il suo complementare non è r.e..
:::
