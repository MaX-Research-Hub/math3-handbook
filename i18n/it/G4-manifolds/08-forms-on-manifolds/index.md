---
title: Forme differenziali
source: content/G4-manifolds/08-forms-on-manifolds/index.md
source_hash: "78a43a9f"
translator: agent
reviewed_by: ""
---

Una $1$-forma misura un vettore tangente in ogni punto, come fa il differenziale $df$ di una funzione. Una $2$-forma misura un piccolo pezzo di superficie generato da due vettori tangenti, con il suo verso di rotazione. Su una varietà queste forme non hanno bisogno di coordinate né di metrica, e hanno un pullback con ogni applicazione liscia. La @fig:dfm-opening disegna una $1$-forma come fascio di linee di livello, la forma d'area di $S^2$ come campo di quadratini e una $2$-forma sul toro.

::: figure fig:dfm-opening {fig=g4-dfm-opening width=1.0}
Forme di grado $1$ e $2$. (a) La $1$-forma $df$ di $f(x, y) = x + y^2/4$ come fascio delle linee di livello $f = k/2$, con un vettore $v = (0.9, 0.6)$ in $p = (0.2, 0.5)$. Il valore $(df)_p(v) = 1.05$ è il numero di linee che $v$ attraversa, circa $2.1$, moltiplicato per il loro passo $1/2$. (b) La forma d'area di $S^2$ come campo di quadratini tangenti di area unitaria, ognuno con un arco che ruota da est a nord, il verso della normale esterna. (c) La forma $d\theta \wedge d\varphi$ su $T^2$, disegnata sul quadrato $[0, 2\pi]^2$ con i lati opposti incollati: sedici celle uguali con lo stesso arco antiorario.
:::

In N2 abbiamo costruito le forme differenziali e la derivata esterna $d$ sugli aperti di $\mathbb{R}^n$, e in A2 abbiamo costruito l'algebra esterna di uno spazio vettoriale. Questo capitolo porta le une e l'altra sulle varietà. Il pullback con un'applicazione liscia, il prodotto esterno e $d$ sono definiti senza carte, e vanno d'accordo tra loro. Così ogni formula di N2 vale su $M$, e la forma d'area di $S^2$, la forma angolare della circonferenza e le forme su $SO(3)$ e $\mathbb{R}P^2$ diventano esempi.

La derivata di Lie del Capitolo 7 misura come un flusso fa cambiare un campo tensoriale. Sulle forme ha un'espressione breve con $d$ e il prodotto interno, la formula di Cartan.

Una forma con $d\omega = 0$ non è necessariamente $d$ di un'altra forma. La forma angolare della circonferenza e la forma d'area della sfera sono i primi esempi, e il fatto che non siano esatte rivela la presenza di buchi. I Capitoli 9 e 10 rendono precisa questa idea. Le ultime due sezioni mostrano le forme all'opera in fisica. Le quattro equazioni di Maxwell dell'elettromagnetismo diventano $dF = 0$ e $d{\star}F = j$, in unità opportune, per una $2$-forma $F$ sullo spazio-tempo. Le equazioni di Hamilton della meccanica diventano $i_{X_H} \omega = dH$ per una forma simplettica $\omega$, e il pendolo è l'esempio guida.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare prodotti esterni e prodotti interni di tensori alternati, e svilupparli nella base dei prodotti esterni;
- scrivere forme differenziali su una varietà in carte, e cambiare le loro componenti da una carta all'altra;
- calcolare il pullback di forme con applicazioni lisce, come la carta stereografica e l'applicazione di Hopf;
- calcolare la derivata esterna su una varietà, e usare la sua formula invariante;
- calcolare derivate di Lie di forme con la formula di Cartan, e stabilire se un flusso conserva una forma di volume;
- distinguere forme chiuse da forme esatte sulla circonferenza, sul toro e sulla sfera;
- scrivere le equazioni di Maxwell con le forme differenziali, e trovare un potenziale e la sua libertà di gauge;
- trovare il campo vettoriale hamiltoniano di una funzione su una varietà simplettica, e dimostrare che il suo flusso conserva l'energia e il volume;
- calcolare prodotti esterni, $d$ e derivate di Lie di forme polinomiali con un programma.

## Prerequisiti

Dal Capitolo 1 servono le carte stereografiche (@eq:smf-stereographic), il toro (@ex:smf-torus), $SO(3)$ (@thm:smf-so3) e $\mathbb{R}P^2$ (@def:smf-real-projective-space). Dal Capitolo 2 servono il fibrato cotangente (@def:tgt-cotangent-bundle) e l'@eq:tgt-df-coordinates. Dal Capitolo 3 serve l'applicazione di Hopf (@prop:sie-hopf-map). Dal Capitolo 4 servono le funzioni a gobba (@def:pou-bump). Dal Capitolo 5 servono i flussi e la parentesi di Lie (@def:vff-flow, @def:vff-lie-bracket). Dal Capitolo 7 servono i campi tensoriali, i pullback di tensori e la derivata di Lie (@def:tlie-tensor-field, @eq:tlie-pullback-tensor, @def:tlie-lie-derivative, @thm:tlie-invariance). Da A2 servono le [[alternating-map|applicazioni alternate]], le [[exterior-power|potenze esterne]] e l'[[hodge-star|stella di Hodge]] (@def:wedge-alternating, @thm:wedge-basis, @def:wedge-hodge-star). Da N2 servono le [[differential-form|forme differenziali]], la [[exterior-derivative|derivata esterna]] e il [[pullback-form|pullback]] sugli aperti (@def:k-form, @def:exterior-derivative, @def:pullback-form), con il lemma di Poincaré (@thm:poincare-lemma-forms).
