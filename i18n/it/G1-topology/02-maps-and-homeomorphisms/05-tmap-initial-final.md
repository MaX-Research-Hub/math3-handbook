---
title: Topologie iniziale e finale
source: content/G1-topology/02-maps-and-homeomorphisms/05-tmap-initial-final.md
source_hash: "53c0cc94"
translator: agent
reviewed_by: ""
---

Spesso un insieme $X$ non ha ancora una topologia e ci sono applicazioni $f_i \colon X \to Y_i$ verso spazi. Per rendere tutte le $f_i$ continue, ogni insieme $f_i^{-1}(V)$ con $V$ aperto in $Y_i$ deve essere aperto. La topologia discreta su $X$ va bene, ed è la più fine. La scelta utile è la più grossolana.

::: definition def:tmap-initial (Topologia iniziale)
Sia $X$ un insieme e siano $f_i \colon X \to Y_i$, per $i \in I$, applicazioni verso spazi topologici. La **topologia iniziale** su $X$ è la topologia generata dalla sottobase degli insiemi $f_i^{-1}(V)$, per $i \in I$ e $V$ aperto in $Y_i$.
:::

::: lean def:tmap-initial
:::

Ogni $f_i$ è continua rispetto a questa topologia. Una topologia su $X$ per cui tutte le $f_i$ sono continue contiene la sottobase, quindi contiene la topologia che questa genera (@prop:tsp-subbasis-generates). Quindi la topologia iniziale è la topologia più grossolana su $X$ per cui tutte le $f_i$ sono continue. Serve anche a controllare la continuità delle applicazioni verso $X$, come nella @fig:tmap-initial-final (a).

::: theorem thm:tmap-initial-universal (Applicazioni verso una topologia iniziale)
Dai a $X$ la topologia iniziale delle applicazioni $f_i \colon X \to Y_i$. Un'applicazione $g \colon Z \to X$ è continua esattamente quando ogni composta $f_i \circ g$ è continua.
:::

::: lean thm:tmap-initial-universal
:::

L'@exr:tmap-initial-proof dimostra questo teorema con il criterio della sottobase, e mostra che la topologia iniziale è l'unica topologia su $X$ con questa proprietà. Il caso simmetrico parte da applicazioni che arrivano in un insieme.

::: definition def:tmap-final (Topologia finale)
Sia $Y$ un insieme e siano $g_i \colon X_i \to Y$, per $i \in I$, applicazioni da spazi topologici. La **topologia finale** su $Y$ ha come insiemi aperti gli insiemi $V \subseteq Y$ per cui $g_i^{-1}(V)$ è aperto in $X_i$ per ogni $i$.
:::

::: lean def:tmap-final
:::

Questi insiemi formano una topologia, poiché le controimmagini conservano le unioni e le intersezioni finite, e $g_i^{-1}(\varnothing) = \varnothing$ e $g_i^{-1}(Y) = X_i$. Ogni $g_i$ è continua. Se tutte le $g_i$ sono continue rispetto a una topologia $\mathcal{T}$ su $Y$, allora ogni $V \in \mathcal{T}$ ha controimmagini aperte, quindi è aperto nella topologia finale. Quindi la topologia finale è la topologia più fine su $Y$ per cui tutte le $g_i$ sono continue.

::: theorem thm:tmap-final-universal (Applicazioni da una topologia finale)
Dai a $Y$ la topologia finale delle applicazioni $g_i \colon X_i \to Y$. Un'applicazione $h \colon Y \to Z$ è continua esattamente quando ogni composta $h \circ g_i$ è continua.
:::

::: proof
Se $h$ è continua, ogni $h \circ g_i$ è continua per la @prop:tmap-composition. Viceversa, supponi che ogni $h \circ g_i$ sia continua e sia $W$ aperto in $Z$. Allora $g_i^{-1}(h^{-1}(W)) = (h \circ g_i)^{-1}(W)$ è aperto in $X_i$ per ogni $i$. Per la definizione di topologia finale, $h^{-1}(W)$ è aperto in $Y$.
:::

::: lean thm:tmap-final-universal
:::

::: figure fig:tmap-initial-final {fig=g1-tmap-initial-final width=0.85}
(a) $X$ ha la topologia iniziale delle applicazioni $f_i$, e $g$ è continua quando ogni composta tratteggiata $f_i \circ g$ lo è. (b) $Y$ ha la topologia finale delle applicazioni $g_i$, e $h$ è continua quando ogni composta tratteggiata $h \circ g_i$ lo è.
:::

Il Capitolo 3 costruisce nuovi spazi in questo modo. Per $A \subseteq X$, la topologia iniziale dell'inclusione $A \to X$ ha come insiemi aperti gli insiemi $U \cap A$, la topologia di sottospazio della @sec:tmap-building. Il prodotto degli spazi $X_i$ prende la topologia iniziale delle proiezioni sui fattori. Un quoziente di $X$ rispetto a una relazione di equivalenza prende la topologia finale dell'applicazione che manda ogni punto nella sua classe.

::: check chk:tmap-initial-final
1. Sia $f \colon X \to \mathbb{R}$ un'applicazione su un insieme $X$. Descrivi gli insiemi aperti della topologia iniziale di $f$.
2. Sia $f \colon \mathbb{R} \to \{ 0, 1 \}$ l'applicazione con $f(x) = 0$ per $x < 0$ e $f(x) = 1$ per $x \ge 0$. Trova la topologia finale di $f$ su $\{ 0, 1 \}$.
3. Qual è la topologia iniziale di una famiglia vuota di applicazioni su $X$? Qual è la topologia finale di una famiglia vuota?
:::
