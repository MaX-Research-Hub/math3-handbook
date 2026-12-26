---
title: "Funzioni misurabili"
source: content/N6-measure/04-measurable-functions/index.md
source_hash: "f77974e9"
translator: agent
reviewed_by: ""
---

L'idea di Lebesgue nel Capitolo 1 era di tagliare l'immagine di una funzione, non il suo dominio. Taglia le altezze di $f \ge 0$ in strati di altezza $2^{-n}$ e arrotonda ogni valore di $f$ per difetto alla base del suo strato. Il risultato è una funzione a gradini $\varphi_n$ che sta sotto il grafico di $f$, come nella @fig:mfn-opening, e che assume ogni valore su un insieme della forma $\{a \le f < b\}$. Per dare un'area alla funzione a gradini dobbiamo misurare questi insiemi. Una funzione i cui insiemi $\{f > t\}$ sono misurabili è una funzione misurabile, e questo capitolo riguarda funzioni di questo tipo.

::: figure fig:mfn-opening {fig=n6-mfn-opening width=0.95}
La funzione $f(x) = 1 + \sin(3x)/2 + x/4$ su $[0, 3]$ e, da sinistra a destra, le funzioni a gradini $\varphi_1$, $\varphi_2$ e $\varphi_3$ sotto il suo grafico. La funzione a gradini $\varphi_n$ arrotonda ogni valore di $f$ per difetto a un multiplo di $2^{-n}$. Ogni gradino di $\varphi_n$ sta sopra un insieme $\{k 2^{-n} \le f < (k + 1) 2^{-n}\}$, che può essere un'unione di più intervalli.
:::

Una funzione misurabile riporta insiemi misurabili a insiemi misurabili e per funzioni reali basta verificare gli insiemi $\{f > t\}$ (@sec:mfn-measurable). Somme, prodotti e limiti puntuali di funzioni misurabili sono misurabili, quindi non si esce mai dalla classe prendendo limiti (@sec:mfn-operations). Ogni funzione misurabile $f \ge 0$ è il limite di una successione crescente di funzioni semplici, le funzioni a gradini della figura (@sec:mfn-simple). Le modifiche su un insieme di misura nulla non contano, e le misure complete semplificano le cose (@sec:mfn-ae). Due teoremi dicono poi che le funzioni misurabili sono quasi buone come le migliori. La convergenza puntuale è quasi uniforme (@sec:mfn-egorov) e una funzione misurabile è quasi continua (@sec:mfn-lusin). Infine, una funzione misurabile trasporta una misura in una nuova misura, la misura immagine (@sec:mfn-image). In probabilità questa è la legge di una variabile casuale (@sec:mfn-link-p1).

## Obiettivi

Dopo questo capitolo potrai:

- verificare se una funzione è misurabile tramite gli insiemi $\{f > t\}$ e dimostrare che le funzioni continue e monotone sono misurabili secondo Borel;
- dimostrare che somme, prodotti, estremi e limiti puntuali di funzioni misurabili sono misurabili;
- scrivere una funzione semplice in forma standard e costruire le funzioni a gradini crescenti di una funzione misurabile $f \ge 0$;
- spiegare perché una modifica su un insieme di misura nulla lascia misurabile una funzione quando la misura è completa;
- enunciare e dimostrare i teoremi di Egorov e di Lusin, e dare esempi in cui le loro ipotesi non valgono;
- calcolare l'immagine di una misura tramite una funzione e la funzione di distribuzione $t \mapsto \mu\{|f| > t\}$.

## Prerequisiti

Dal Capitolo 2 servono le σ-algebre (@def:salg-sigma-algebra), le σ-algebre generate (@def:salg-generated), gli insiemi di Borel e i loro generatori (@def:salg-borel, @prop:salg-borel-generators), le misure e la loro continuità (@def:salg-measure, @thm:salg-continuity), gli insiemi di misura nulla e le misure complete (@def:salg-null-set, @def:salg-complete). Dal Capitolo 3 servono la misura di Lebesgue (@def:omeas-lebesgue-measure) e la sua regolarità (@thm:omeas-regularity, @cor:omeas-borel-modulo-null). Da N1 servono la convergenza uniforme (@def:uniform-convergence) e il limsup di una successione (@def:limsup). Da G1 serve il teorema di estensione di Tietze (@thm:ury-tietze-unbounded).
