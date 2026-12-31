---
title: "Metriche riemanniane"
source: content/G8-riemannian-geometry/01-riemannian-metrics/index.md
source_hash: "de0bb077"
translator: agent
reviewed_by: ""
---

Prendi un quadrato e incolla i lati opposti. Il risultato è un toro con la geometria del piano vicino a ogni punto: un piccolo triangolo su di esso ha somma degli angoli $\pi$. Anche la superficie di un salvagente è un toro, ma la sua curvatura gaussiana $K$ assume valori positivi e negativi (@fig:rmet-opening). I due sono diffeomorfi, ma nessuna applicazione fra loro conserva tutte le lunghezze. Le lunghezze sono quindi una struttura aggiuntiva su una varietà liscia, una metrica riemanniana.

::: figure fig:rmet-opening {fig=g8-rmet-opening width=0.95}
Due metriche sul toro. (a) La superficie di rotazione con i raggi $2$ e $0.8$. La sua curvatura passa da $K = 0.4464$ sulla circonferenza esterna a $K = -1.0417$ sulla circonferenza interna. (b) Il quadrato di lato $2\pi$ con i lati opposti incollati, con $K = 0$ in ogni punto. La retta chiusa su di esso ha pendenza $2$.
:::

G4 ha definito le metriche riemanniane, la lunghezza di una curva e la distanza di due punti. Questo capitolo costruisce gli esempi del volume, con prodotti, prodotti distorti e quozienti per gruppi di isometrie.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere una metrica in una carta e in un riferimento ortonormale;
- stabilire se una metrica rotazionale $dr^2 + f(r)^2 d\theta^2$ è liscia in $r = 0$;
- portare una metrica sulla base di una submersione le cui fibre sono orbite di isometrie;
- mettere metriche sugli spazi proiettivi, sugli spazi lenticolari e sui tori, e stabilire quando due tori piatti sono isometrici;
- passare da un modello all'altro fra i tre modelli dello spazio iperbolico;
- riconoscere varietà omogenee e isotrope, e costruire una metrica biinvariante su un gruppo di Lie compatto;
- calcolare volumi senza un orientamento, e distanze su una griglia.

## Prerequisiti

Da G4 servono le metriche riemanniane, le lunghezze, le distanze e le isometrie (@def:tlie-riemannian-metric, @def:tlie-length, @def:tlie-riemannian-distance, @def:tlie-isometry), le submersioni (@def:sie-submersion), l'integrale delle forme (@def:stk-integral) e i gruppi di Lie con le loro azioni (@def:lgp-lie-group, @def:lgp-smooth-action). Da G5 servono le applicazioni di rivestimento e le azioni che le danno (@def:covr-covering, @def:covr-action). Da G3 servono la curvatura gaussiana e il piano iperbolico (@thm:egr-theorema-egregium, @def:ccs-hyperbolic-plane).

In questo volume $M$ è una varietà liscia connessa di dimensione $n \ge 1$ senza bordo, salvo diversa indicazione, e $g$ è una metrica riemanniana su di essa. Scrivi $\langle X, Y \rangle = g(X, Y)$ e $|X| = \sqrt{\langle X, X \rangle}$. La sfera di raggio $r$ centrata in $0$ in $\mathbb{R}^{n+1}$ è $S^n(r)$, con la metrica indotta, e $S^n = S^n(1)$. Il differenziale di $F$ in $p$ è $dF_p$, oppure $dF$ se il punto è chiaro.
