---
title: Moduli noetheriani
source: content/A4-rings/11-noetherian-rings/02-noeth-modules.md
source_hash: "74147113"
translator: agent
reviewed_by: ""
---

## Sottomoduli, quozienti ed estensioni

La condizione sulle catene si trasmette ai sottomoduli e ai quozienti, e da questi torna al modulo.

::: proposition prop:noeth-module-extension (Sottomoduli, quozienti ed estensioni)
Sia $N$ un sottomodulo di un $R$-modulo $M$. Allora $M$ è noetheriano esattamente quando $N$ e $M/N$ sono noetheriani.
:::

::: proof
Supponiamo che $M$ sia noetheriano. Una catena di sottomoduli di $N$ è una catena di sottomoduli di $M$, quindi si ferma. Per il teorema di corrispondenza (@thm:modh-isomorphism-theorems), i sottomoduli di $M/N$ sono i quozienti $L/N$ per i sottomoduli $L \supseteq N$ di $M$, e la corrispondenza conserva le inclusioni. Quindi una catena di sottomoduli di $M/N$ deriva da una catena di sottomoduli di $M$, e si ferma.

Supponiamo che $N$ e $M/N$ siano noetheriani, e sia $L_1 \subseteq L_2 \subseteq \cdots$ una catena di sottomoduli di $M$. Le catene $L_k \cap N$ in $N$ e $(L_k + N)/N$ in $M/N$ si fermano, quindi esiste un $n$ tale che per $m \geq n$
$$ L_m \cap N = L_n \cap N \quad \text{e} \quad L_m + N = L_n + N . $$
Mostriamo che $L_m = L_n$. Sia $x \in L_m$. Poiché $x \in L_m + N = L_n + N$, possiamo scrivere $x = y + z$ con $y \in L_n$ e $z \in N$. Allora $z = x - y$ appartiene a $L_m$, poiché $L_n \subseteq L_m$. Quindi $z \in L_m \cap N = L_n \cap N$, e $x = y + z \in L_n$. Quindi $L_m = L_n$ per $m \geq n$.
:::

::: lean prop:noeth-module-extension
:::

L'ultimo passo dimostra un piccolo fatto utile: se $L \subseteq L'$ sono sottomoduli con la stessa intersezione con $N$ e la stessa somma con $N$, allora $L = L'$.

::: corollary cor:noeth-direct-sum (Somme dirette finite)
Una somma diretta $M_1 \oplus \dots \oplus M_n$ di moduli noetheriani è noetheriana. Se $R$ è un anello noetheriano, allora $R^n$ è un modulo noetheriano.
:::

::: proof
Per $n = 2$, il modulo $M_1$ è un sottomodulo di $M_1 \oplus M_2$ con quoziente $M_2$, e la @prop:noeth-module-extension si applica. L'induzione su $n$ completa la dimostrazione.
:::

::: lean cor:noeth-direct-sum
:::

::: proposition prop:noeth-fg-module (Moduli finitamente generati su un anello noetheriano)
Sia $R$ un anello noetheriano. Ogni $R$-modulo finitamente generato è noetheriano. Quindi ogni sottomodulo di un $R$-modulo finitamente generato è finitamente generato.
:::

::: proof
Se $M$ è generato da $n$ elementi, allora $M$ è un quoziente di $R^n$ (@prop:modh-quotient-of-free). Il modulo $R^n$ è noetheriano per il @cor:noeth-direct-sum, e il suo quoziente $M$ è noetheriano per la @prop:noeth-module-extension.
:::

::: lean prop:noeth-fg-module
:::

Su un anello noetheriano, quindi, ogni modulo finitamente generato ha una presentazione mediante una matrice con un numero finito di colonne, nel senso della @def:modh-presentation. Il modulo delle relazioni è un sottomodulo di $R^n$, ed è finitamente generato. Su $\mathbb{Z}$ questo è il fatto che il Capitolo 9 utilizza. L'@exr:modh-not-finitely-generated mostra un anello per cui ciò non vale.

::: example ex:noeth-q-not-noetherian (Moduli non noetheriani)
Il $\mathbb{Z}$-modulo $\mathbb{Q}$ non è noetheriano. La catena
$$ \mathbb{Z} \subsetneq \tfrac12 \mathbb{Z} \subsetneq \tfrac14 \mathbb{Z} \subsetneq \tfrac18 \mathbb{Z} \subsetneq \cdots $$
non si ferma mai. Quindi un modulo su un anello noetheriano non è necessariamente noetheriano; la @prop:noeth-fg-module richiede la generazione finita. Poiché $\mathbb{Z}$ è un sottomodulo noetheriano e il quoziente $\mathbb{Q}/\mathbb{Z}$ contiene la catena delle immagini, nemmeno $\mathbb{Q}/\mathbb{Z}$ è noetheriano.
:::

## Anelli quoziente

::: proposition prop:noeth-quotient (Quozienti di un anello noetheriano)
Sia $R$ un anello noetheriano e $I$ un ideale. Allora $R/I$ è un anello noetheriano. Se $\varphi: R \to S$ è un omomorfismo di anelli suriettivo, allora $S$ è noetheriano.
:::

::: proof
Per il teorema di corrispondenza per gli anelli (@thm:rquo-correspondence), gli ideali di $R/I$ sono i quozienti $J/I$ per gli ideali $J \supseteq I$ di $R$, e la corrispondenza conserva le inclusioni. Una catena di ideali di $R/I$ deriva da una catena di ideali di $R$, che si ferma. Per la seconda parte, $S \cong R/\ker\varphi$ per il primo teorema di isomorfismo (@thm:rquo-first-isomorphism).
:::

::: lean prop:noeth-quotient
:::

Gli ideali di $R/I$ sono gli $R$-sottomoduli di $R/I$, quindi la proposizione è anche il caso $M = R$, $N = I$ della @prop:noeth-module-extension.

Un anello che è un modulo finitamente generato su un sottoanello noetheriano è noetheriano. Infatti, siano $R \subseteq S$ anelli, con $R$ noetheriano e $S$ finitamente generato come $R$-modulo. Ogni ideale di $S$ è un $R$-sottomodulo di $S$. Per la @prop:noeth-fg-module è finitamente generato come $R$-modulo, quindi è finitamente generato come ideale di $S$.

::: example ex:noeth-quadratic (Anelli di interi quadratici)
L'anello $\mathbb{Z}[\sqrt{-5}] = \{ a + b\sqrt{-5} : a, b \in \mathbb{Z} \}$ è generato come $\mathbb{Z}$-modulo da $1$ e $\sqrt{-5}$. Quindi è noetheriano, e ogni ideale è generato da al più due elementi: un ideale è un sottogruppo di $\mathbb{Z}^2$, e un sottogruppo di questo tipo è libero di rango al più $2$ (A3, @thm:fab-subgroup-free). Lo stesso ragionamento funziona per ogni anello di interi quadratici del Capitolo 3. Per esempio, l'ideale $(2, 1 + \sqrt{-5})$ non è principale, ma ha due generatori.
:::

::: check chk:noeth-modules
1. Dimostra che $\mathbb{Z}/4 \oplus \mathbb{Z}$ è un $\mathbb{Z}$-modulo noetheriano.
2. Il $\mathbb{Z}$-modulo $\mathbb{Z}[\tfrac12] = \{ a/2^k : a \in \mathbb{Z},\ k \geq 0 \}$ è noetheriano? L'anello $\mathbb{Z}[\tfrac12]$ è noetheriano? Suggerimento per l'anello: un ideale $J$ di $\mathbb{Z}[\tfrac12]$ è generato da $J \cap \mathbb{Z}$.
3. Sia $R$ noetheriano. Perché $R[x]/(x^3)$ è un anello noetheriano, senza usare il teorema di Hilbert?
:::
