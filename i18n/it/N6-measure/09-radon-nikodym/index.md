---
title: "Misure con segno e teorema di Radon-Nikodym"
source: content/N6-measure/09-radon-nikodym/index.md
source_hash: "0cea081b"
translator: agent
reviewed_by: ""
---

Una densità $f \ge 0$ definisce una misura $A \mapsto \int_A f \, d\mu$ (@prop:mct-density-measure). E se $f$ cambia segno? Considera $f(x) = \pi \cos \pi x + \frac12$ su $[0, 3]$, disegnata nella @fig:radn-opening. La funzione d'insieme $\nu(A) = \int_A f \, dx$ è ancora numerabilmente additiva, ma può assumere valori negativi. La sua funzione di ripartizione $F(x) = \sin \pi x + \frac{x}{2}$ cresce e decresce. In questo capitolo studiamo queste misure con segno e poi poniamo la domanda inversa: quali misure ammettono una densità?

::: figure fig:radn-opening {fig=n6-radn-opening width=0.95}
A sinistra: la densità $f(x) = \pi \cos \pi x + \frac12$ su $[0, 3]$. La regione tra $f$ e l'asse è colorata dove $f > 0$ e in grigio dove $f < 0$. A destra: $F(x) = \nu([0, x]) = \sin \pi x + \frac{x}{2}$. Cresce dove $f > 0$ e decresce dove $f < 0$. Le linee tratteggiate a destra indicano gli zeri $x_0 \approx 0.551$, $2 - x_0$ e $2 + x_0$ di $f$.
:::

Prima definiamo le misure con segno e i loro insiemi positivi e negativi (@sec:radn-signed). Ogni misura con segno scompone lo spazio in una parte positiva e una negativa (@sec:radn-hahn), ed è quindi differenza di due misure che vivono su insiemi disgiunti (@sec:radn-jordan). Una misura $\nu$ è assolutamente continua rispetto a $\mu$ quando non assegna massa agli insiemi di misura $\mu$ nulla (@sec:radn-absolute). Il teorema di Radon-Nikodym afferma che in tal caso $\nu$ ammette una densità $d\nu / d\mu$ (@sec:radn-theorem). In generale $\nu$ si scompone in una parte con densità e una parte singolare (@sec:radn-lebesgue-decomposition). Lo stesso teorema dà i valori attesi condizionati (@sec:radn-conditional) e dà a P1 le densità e il valore atteso condizionato generale (@sec:radn-link-p1).

## Obiettivi

Dopo questo capitolo potrai:

- determinare gli insiemi positivi e negativi, la decomposizione di Jordan e la variazione totale di una misura con segno;
- dimostrare i teoremi di Hahn e di Jordan e metterli in relazione con la decomposizione di Jordan di una funzione a variazione limitata;
- verificare se due misure sono assolutamente continue o mutuamente singolari;
- dimostrare il teorema di Radon-Nikodym con un funzionale su $L^2$ e usare la regola della catena per le derivate di misure;
- scomporre una misura su $\mathbb{R}$ nelle sue parti assolutamente continua, singolare continua e atomica;
- costruire il valore atteso condizionato rispetto a una σ-algebra e dimostrare che esiste ed è unico.

## Prerequisiti

Dal Capitolo 2 servono le misure, le misure σ-finite, l'unicità delle misure e gli insiemi di Borel della retta (@def:salg-measure, @thm:salg-continuity, @thm:salg-uniqueness, @cor:salg-line). Dal Capitolo 3 servono le misure di Lebesgue-Stieltjes, la misura di Cantor e la regolarità (@thm:omeas-stieltjes, @prop:omeas-cantor-measure, @thm:omeas-regularity). Dal Capitolo 5 servono le funzioni integrabili (@def:lint-integrable, @prop:lint-zero-ae, @prop:lint-translation), la continuità assoluta dell'integrale (@thm:lint-absolute-continuity) e gli integrali di Riemann e impropri (@thm:lint-riemann, @thm:lint-improper). Dal Capitolo 6 servono il teorema della convergenza monotona e la sua forma per le serie (@thm:mct-monotone, @cor:mct-series-signed), le misure con densità (@prop:mct-density-measure) e il primo lemma di Borel-Cantelli (@prop:mct-borel-cantelli). Dal Capitolo 8 servono la disuguaglianza di Hölder e i funzionali limitati su $L^2$ (@thm:lsp-holder, @prop:lsp-l2-functional). Da N3 servono le funzioni a variazione limitata (@thm:bv-jordan, @prop:bv-variation-continuous). Per la @sec:radn-link-p1 è utile conoscere le leggi, le densità e il valore atteso condizionato di P1 (@def:distribution, @def:density, @def:ce-general).
