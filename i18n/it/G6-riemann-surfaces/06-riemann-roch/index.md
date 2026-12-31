---
title: Il teorema di Riemann-Roch
source: content/G6-riemann-surfaces/06-riemann-roch/index.md
source_hash: "45521ff3"
translator: agent
reviewed_by: ""
---

Le funzioni meromorfe con al più i poli che un divisore $D$ consente formano uno spazio vettoriale $L(D)$ di dimensione finita $l(D)$. Per $\mathbb{P}^1$, un toro e $y^2 = x^5 - 1$ abbiamo trovato $l(D)$ nel Capitolo 5. La @fig:rroc-opening mostra il risultato: i punti sono lontani dalla retta $\deg D + 1 - g$ per gradi piccoli e stanno sulla retta per gradi grandi. Il teorema di Riemann-Roch afferma che la distanza dalla retta è la dimensione di un altro spazio dello stesso tipo, $l(K - D)$, dove $K$ è un divisore canonico. Con questa unica formula troviamo tutte le superfici di genere $0$, le equazioni di tutte le superfici di genere $1$ e punti speciali su ogni superficie di genere almeno $2$.

::: figure fig:rroc-opening {fig=g6-rroc-opening width=1}
La dimensione $l(n p)$ come funzione del grado $n$ (punti) e la retta $n + 1 - g$ (tratteggiata). (a) $\mathbb{P}^1$, $g = 0$. (b) Un toro, $g = 1$. (c) La superficie $y^2 = x^5 - 1$ con $p = \infty$, $g = 2$. Le barre verticali mostrano la distanza dalla retta, che è $l(K - n p)$.
:::

La Sezione 6.1 enuncia il problema con tabelle. La Sezione 6.2 dimostra la disuguaglianza di Riemann contando i differenziali. La Sezione 6.3 misura l'ostacolo a trovare una funzione con code di Laurent assegnate mediante uno spazio $H^1(D)$ e dimostra una prima forma del teorema. La Sezione 6.4 identifica questo spazio, attraverso i residui, con uno spazio di differenziali, e questo dà il teorema. La Sezione 6.5 trae conseguenze per il genere $0$ e $1$, per le curve piane e per divisori speciali. La Sezione 6.6 studia i possibili ordini di un polo in un punto. La Sezione 6.7 è un collegamento con le curve ellittiche.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare $l(D)$ da $\deg D$ e $l(K - D)$, e decidere quando il secondo termine è $0$;
- decidere con i residui se esiste una funzione meromorfa con parti principali assegnate;
- spiegare ogni passo della dimostrazione: la prima coomologia $H^1(D)$, il passo da $D$ a $D + p$, $h^1(0) = g$ e la dualità di Serre;
- dimostrare che una superficie di genere $0$ è $\mathbb{P}^1$ e trovare l'equazione cubica di una superficie di genere $1$;
- trovare i differenziali olomorfi di una curva piana liscia e usare la maggiorazione di Clifford per divisori speciali;
- trovare le lacune e il peso in un punto, a mano e con il pacchetto Go `riemannroch`, e individuare i punti di Weierstrass di superfici iperellittiche e di due quartiche.

## Prerequisiti

Dal Capitolo 1 servono il @thm:rsurf-compact-constant, la @prop:rsurf-onto e le curve proiettive piane lisce (@def:rsurf-projective-curve). Dal Capitolo 2 servono il grado di un'applicazione con il @cor:brc-simple-pole, la formula di Riemann-Hurwitz (@thm:brc-riemann-hurwitz), il genere di una curva piana (@prop:brc-plane-curve-genus), le superfici iperellittiche (@def:brc-hyperelliptic) e la quartica di Klein (@prop:brc-klein-automorphisms). Dal Capitolo 3 servono gli operatori $\partial$ e $\bar\partial$, il teorema di Stokes (@eq:sdf-stokes), i residui con il teorema dei residui (@def:sdf-residue, @thm:sdf-residue-theorem), il grado di un differenziale (@thm:sdf-degree) e i differenziali su curve piane (@thm:sdf-plane-curve-differentials). Dal Capitolo 4 servono $\dim \Omega(X) = g$ (@thm:hodg-dimension), il criterio per $\eta = \bar\partial f$ (@cor:hodg-dbar), i differenziali con poli dati (@thm:hodg-singularities) e la dimostrazione del @thm:hodg-functions-exist. Dal Capitolo 5 servono i divisori e l'equivalenza lineare (@def:divl-divisor, @def:divl-linear-equivalence), i divisori canonici (@def:divl-canonical), gli spazi $L(D)$ con il @thm:divl-dimension-bound, i punti base e l'applicazione di un sistema lineare (@thm:divl-linear-system-map). Da N5 serve la funzione $\wp$, come nel Capitolo 5.
