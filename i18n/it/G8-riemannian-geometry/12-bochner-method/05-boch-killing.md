---
title: Campi di Killing
source: content/G8-riemannian-geometry/12-bochner-method/05-boch-killing.md
source_hash: "0f9963c7"
translator: agent
reviewed_by: ""
---

Per le forme armoniche la curvatura entra con il segno $+$. Per i campi di Killing entra con il segno $-$, e il metodo funziona per $\operatorname{Ric} \le 0$.

## La formula

::: lemma lem:boch-killing (Il laplaciano grezzo di un campo di Killing)
Un [[killing-field|campo di Killing]] $X$ soddisfa $\operatorname{div} X = 0$ e
$$ \nabla^*\nabla X = \operatorname{Ric}(X) , \qquad \tfrac12 \Delta|X|^2 = |\nabla X|^2 - \operatorname{Ric}(X, X) . $$ {#eq:boch-killing}
:::

::: proof
Per la @prop:lcc-killing l'applicazione $v \mapsto \nabla_v X$ è antisimmetrica in ogni punto, quindi la sua traccia è $0$. Prendi un riferimento parallelo in $p$. Deriva $\langle \nabla_{e_i} X, e_j \rangle = -\langle \nabla_{e_j} X, e_i \rangle$ nella direzione $e_i$ e usa l'@eq:boch-commute:
$$ \langle \nabla^2_{ii} X, e_j \rangle = -\langle \nabla^2_{ij} X, e_i \rangle = -\langle \nabla^2_{ji} X, e_i \rangle - \langle R(e_i, e_j) X, e_i \rangle . $$
Somma su $i$. Il primo membro dà $-\langle \nabla^*\nabla X, e_j \rangle$. La prima somma a destra è $-e_j(\operatorname{div} X) = 0$, e la seconda è $-\operatorname{Ric}(e_j, X)$. L'ultima formula è l'@eq:boch-rough.
:::

Su $S^2$ il campo di rotazione $X = \partial_\theta$ ha $|X|^2 = \sin^2\varphi = 1 - z^2$. Al polo $X = 0$ e $|\nabla X|^2 = 2$, poiché lì $\nabla X$ è la rotazione di $90°$. Inoltre $\frac12 \Delta(1 - z^2) = -|\nabla z|^2 - z \Delta z = 3z^2 - 1$, che vale $2$ al polo. Quindi i segni sono corretti.

::: proposition prop:boch-killing-number (Il numero di campi di Killing)
Sia $M$ connessa. Un campo di Killing $X$ è determinato da $X_p$ e $(\nabla X)_p$ in un punto $p$. Quindi i campi di Killing di $M$ formano uno spazio di dimensione al più $n + \frac12 n(n-1) = \frac12 n(n+1)$.
:::

::: proof
Sia $X_p = 0$ e $(\nabla X)_p = 0$. Lungo una geodetica $\gamma$ da $p$ il campo $X$ è un campo di Jacobi con $J(0) = 0$ e $J'(0) = \nabla_{\gamma'(0)} X = 0$ (@prop:jac-killing). Quindi $X = 0$ lungo $\gamma$, e $X = 0$ in un intorno di $p$. Quindi l'insieme dei punti dove $X$ e $\nabla X$ sono nulli è aperto. È anche chiuso, e $M$ è connessa. Quindi $X = 0$. La coppia $(X_p, (\nabla X)_p)$ appartiene a $T_pM$ per le applicazioni antisimmetriche di $T_pM$.
:::

Le rotazioni di $S^n$ danno $\frac12 n(n+1)$ campi di Killing indipendenti. Quindi il limite è raggiunto.

## Curvatura di Ricci non positiva

::: theorem thm:boch-killing (Teorema di Bochner per i campi di Killing)
Sia $M$ una varietà riemanniana compatta e connessa con $\operatorname{Ric} \le 0$.

1. Ogni campo di Killing è parallelo. Quindi i campi di Killing formano uno spazio di dimensione al più $n$.
2. Se $\operatorname{Ric}(v, v) < 0$ per ogni $v \ne 0$ in un punto, allora $0$ è l'unico campo di Killing.
3. Nel caso 2 il gruppo di isometrie $\operatorname{Iso}(M)$ è finito.
:::

::: proof
1. L'integrale dell'@eq:boch-killing è
$$ \int_M |\nabla X|^2 \, dV_g = \int_M \operatorname{Ric}(X, X) \, dV_g \le 0 . $$ {#eq:boch-killing-integral}
Quindi $\nabla X = 0$. Un campo parallelo è noto dal suo valore in un punto.

2. Per la parte 1 la lunghezza $|X|$ è costante, e tutti e due i membri dell'@eq:boch-killing-integral sono $0$. Quindi $\operatorname{Ric}(X, X) = 0$ ovunque, e $X_p = 0$ nel punto dato.

3. Usiamo il fatto che la Sezione 6.8 enuncia senza dimostrazione: $\operatorname{Iso}(M)$ è un gruppo di Lie che agisce in modo liscio su $M$. Un sottogruppo a un parametro di questo è il flusso di un campo $X$ su $M$. Questo flusso è formato da isometrie, quindi $X$ è un campo di Killing, e per il 2 $X = 0$. Quindi $\operatorname{Iso}(M)$ non ha sottogruppi a un parametro tranne quello banale, e la sua dimensione è $0$. Per la @prop:hori-isometry-compact è compatto. Uno spazio compatto e discreto è finito.
:::

Vedi la @fig:boch-killing.

::: figure fig:boch-killing {fig=g8-boch-killing width=1.0}
Linee di flusso di campi di Killing. (a) La sfera ha uno spazio di dimensione $3$. Ecco una rotazione. Ha due zeri e la sua lunghezza varia. (b) Un toro di rotazione ha dimensione $1$. La lunghezza varia comunque. (c) Il toro piatto ha dimensione $2$. Tutti i campi di Killing sono paralleli e hanno lunghezza costante.
:::

::: example ex:boch-killing (Quattro superfici)
- Su $S^2$ i campi di Killing sono i campi di rotazione (@thm:tlie-killing-sphere). Ognuno ha uno zero, quindi nessuno è parallelo tranne $0$. Qui $\operatorname{Ric} > 0$.
- Un toro di rotazione ha i campi di Killing $c \, \partial_u$ (@ex:tlie-killing-tori). Non sono paralleli. Non è una contraddizione, poiché $K$ è positiva nella metà esterna.
- Sul toro piatto sono paralleli, come afferma il teorema.
- Una superficie compatta e connessa $\Sigma$ con $K < 0$ non ha campi di Killing tranne $0$, e $\operatorname{Iso}(\Sigma)$ è finito. Questo vale per ogni genere $\ge 2$ con una metrica iperbolica (@cor:scc-genus), e per ogni altra metrica con $K < 0$.
:::

Il gruppo finito può essere grande, e dipende dalla metrica. Una varietà con $\operatorname{Ric} < 0$ può comunque avere molte isometrie locali: $\mathbb{H}^n$ ha tanti campi di Killing quanti $S^n$. Non scendono a un quoziente compatto.

::: check chk:boch-killing
1. Dimostra che una varietà compatta e connessa $M$ con $\operatorname{Ric} \le 0$ e un campo di Killing $X \ne 0$ ha $\chi(M) = 0$. Puoi usare il fatto che un campo privo di zeri dà $\chi(M) = 0$.
2. Quale parte della dimostrazione non funziona per $M = \mathbb{H}^n$?
3. La circonferenza può agire su $\Sigma_2$ per isometrie di una qualche metrica, in modo che non tutti i suoi elementi agiscano come l'identità?
:::
