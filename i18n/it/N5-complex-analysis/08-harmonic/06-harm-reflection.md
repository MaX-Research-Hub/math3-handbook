---
title: Il teorema inverso e la riflessione
source: content/N5-complex-analysis/08-harmonic/06-harm-reflection.md
source_hash: "5ec70e9d"
translator: agent
reviewed_by: ""
---

Le funzioni armoniche godono della proprietà del valor medio. Qui dimostriamo che vale anche il viceversa, e lo usiamo per estendere funzioni armoniche e olomorfe attraverso una retta.

## I valori medi rendono armonica una funzione

::: theorem thm:harm-mean-value-converse (Inverso del teorema del valor medio) {lean="none: rests on thm:harm-dirichlet-disc"}
Sia $u$ continua su un insieme aperto $U$ con la proprietà del valor medio. Allora $u$ è armonica su $U$.
:::

::: proof
Sia $\bar D(a, r) \subseteq U$. Per il @thm:harm-dirichlet-disc, trasportato sul disco $D(a, r)$, esiste una funzione $w$ continua su $\bar D(a, r)$, armonica su $D(a, r)$ e uguale a $u$ sulla circonferenza. Poniamo $h = u - w$. È continua su $\bar D(a, r)$, vale $0$ sulla circonferenza e ha la proprietà del valor medio su $D(a, r)$, poiché l'hanno sia $u$ sia $w$.

Sia $M$ il massimo di $h$ su $\bar D(a, r)$ e supponiamo $M > 0$. Allora l'insieme $E = \{ z \in D(a, r) : h(z) = M \}$ non è vuoto ed è chiuso in $D(a, r)$. È anche aperto. In ogni $b \in E$, la media di $M - h \ge 0$ su ogni piccola circonferenza centrata in $b$ è $0$, quindi $h = M$ su un piccolo disco centrato in $b$. Poiché $D(a, r)$ è connesso, $E = D(a, r)$ e per continuità $h = M$ sulla circonferenza. Ma sulla circonferenza $h = 0$, una contraddizione. Dunque $h \le 0$ e con lo stesso ragionamento $h \ge 0$. Così $u = w$ su $D(a, r)$ e $u$ è armonica lì.
:::

Il teorema fornisce una seconda dimostrazione che un limite localmente uniforme di funzioni armoniche è armonico: la proprietà del valor medio passa al limite. Rende anche semplice verificare l'armonicità attraverso una retta, dove le derivate di una funzione non sono note in anticipo.

## Riflessione delle funzioni armoniche

Sia $U$ una regione simmetrica rispetto all'asse reale: $z \in U$ esattamente quando $\bar z \in U$. Poniamo $U^+ = \{ z \in U : \operatorname{Im} z > 0 \}$, $U^- = \{ z \in U : \operatorname{Im} z < 0 \}$ e $I = U \cap \mathbb{R}$. La @fig:harm-reflection mostra una regione di questo tipo.

::: figure fig:harm-reflection {fig=n5-harm-reflection width=0.5}
Una regione $U$ simmetrica rispetto all'asse reale. La parte superiore $U^+$ e la parte inferiore $U^-$ sono immagini speculari e si incontrano lungo il segmento $I$ dell'asse reale, disegnato in grassetto. Un punto $z \in U^+$ e il suo punto speculare $\bar z \in U^-$ sono segnati. In $\bar z$ la funzione riflessa vale $-v(z)$ per una $v$ armonica, e $\overline{f(z)}$ per una $f$ olomorfa.
:::

::: theorem thm:harm-schwarz-reflection (Principio di riflessione di Schwarz) {lean="none: rests on thm:harm-mean-value-converse"}
Siano $U$, $U^+$, $U^-$ e $I$ come sopra.

1. Sia $v$ continua su $U^+ \cup I$, armonica su $U^+$ e nulla su $I$. Allora la funzione $V$ con $V = v$ su $U^+ \cup I$ e $V(z) = -v(\bar z)$ su $U^-$ è armonica su $U$.
2. Sia $f$ continua su $U^+ \cup I$, olomorfa su $U^+$ e reale su $I$. Allora la funzione $F$ con $F = f$ su $U^+ \cup I$ e $F(z) = \overline{f(\bar z)}$ su $U^-$ è olomorfa su $U$.
:::

::: proof
1. Le due parti di $V$ valgono $0$ su $I$, quindi $V$ è continua su $U$. Su $U^-$ la funzione $V$ è armonica, poiché la riflessione $(x, y) \mapsto (x, -y)$ non altera il laplaciano. Dunque $V$ ha la proprietà del valor medio nei punti di $U^+$ e $U^-$. Sia $a \in I$ e $D(a, \rho) \subseteq U$. Per $0 < r < \rho$ il punto $a + re^{-it}$ è il punto speculare di $a + re^{it}$, quindi $V(a + re^{-it}) = -V(a + re^{it})$. L'integrale di $V(a + re^{it})$ su $(\pi, 2\pi)$ si cancella con quello su $(0, \pi)$ e la media è $0 = V(a)$. Per il @thm:harm-mean-value-converse, $V$ è armonica su $U$.

2. La funzione $F$ è olomorfa su $U^+$ e su $U^-$ per l'@exr:harm-reflection-proof. Sia $a \in I$ e $D = D(a, \rho) \subseteq U$. Il punto 1 si applica a $v = \operatorname{Im} f$ e fornisce una funzione armonica $V$ su $U$ con $V(\bar z) = -V(z)$. Per il @thm:harm-conjugate-exists esiste una funzione olomorfa $h$ su $D$ con $\operatorname{Re} h = V$. Poniamo $G = ih$, così che $\operatorname{Im} G = V$.

Su $D \cap U^+$, $G - f$ è olomorfa con parte immaginaria $0$, quindi è una costante reale (@prop:hol-modulus-constant). Sottrai questa costante a $G$; allora $G = f$ su $D \cap U^+$. La funzione $\tilde G(z) = \overline{G(\bar z)}$ è olomorfa su $D$ con $\operatorname{Im} \tilde G(z) = -V(\bar z) = V(z)$. Quindi $G - \tilde G$ è una costante reale su $D$, e in $z = a$ vale $2i \operatorname{Im} G(a) = 2i V(a) = 0$. Così $G(z) = \overline{G(\bar z)}$ su $D$. Su $D \cap U^-$ ciò dà $G(z) = \overline{f(\bar z)} = F(z)$, e su $D \cap I$ si ottiene $G = F$ per continuità. Quindi $F = G$ è olomorfa su $D$.
:::

Il punto 2 è il **principio di riflessione** nella sua forma abituale. Una funzione olomorfa su un lato di un segmento, reale sul segmento, si estende attraverso di esso. Nel Capitolo 9 le trasformazioni di Möbius mandano l'asse reale in circonferenze, e il principio permette allora di riflettere le funzioni attraverso archi di circonferenza.

::: example ex:harm-reflect-real (Funzioni reali sull'asse reale)
Sia $f$ intera e reale su $\mathbb{R}$. Allora $g(z) = \overline{f(\bar z)}$ è intera per il punto 2 e coincide con $f$ su $\mathbb{R}$. Per il [[identity-theorem|teorema d'identità]], $f(\bar z) = \overline{f(z)}$ per ogni $z$. Per $f = \sin$ si ottiene $\sin \bar z = \overline{\sin z}$. Una funzione di questo tipo assume dunque valori coniugati in punti coniugati, e i suoi zeri non reali sono a coppie coniugate.
:::

Un secondo esempio mostra a che cosa serve l'ipotesi «reale su $I$». La funzione $f(z) = \sqrt z$, con il ramo principale, è continua sul semipiano superiore chiuso ed olomorfa in quello aperto. È reale su $[0, \infty)$ ma non su $(-\infty, 0)$. Il principio la estende attraverso l'asse reale positivo, al ramo principale sul piano tagliato, ma non attraverso l'asse reale negativo.

::: check chk:harm-reflection
1. Sia $v = \operatorname{Im}(z^2) = 2xy$ sul semipiano superiore. Qual è la funzione riflessa $V$ sul semipiano inferiore?
2. Sia $f$ olomorfa nel semidisco superiore $\{ z \in \mathbb{D} : \operatorname{Im} z > 0 \}$, continua fino a $(-1, 1)$ e reale lì. Dimostra che se $f$ ha infiniti zeri in $[-1/2, 1/2]$, allora $f = 0$.
3. Perché la proprietà del valor medio non si può verificare nei punti di $I$ con le derivate di $V$?
:::
