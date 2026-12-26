---
title: Il teorema di Baire oltre gli spazi metrici
source: content/G1-topology/11-complete-baire/04-cplt-baire.md
source_hash: "fc34a69d"
translator: agent
reviewed_by: ""
---

La condizione della @def:baire-space usa solo insiemi aperti e insiemi densi. Quindi ha senso in ogni spazio topologico, e d'ora in poi uno spazio topologico è un [[baire-space|spazio di Baire]] quando ogni intersezione numerabile di insiemi aperti densi è densa. Per il @cor:cplt-baire ogni spazio completamente metrizzabile è uno spazio di Baire. Nella seconda grande classe non c'è una metrica.

::: lemma lem:cplt-lch-closures (Chiusure compatte piccole)
Sia $X$ uno spazio di Hausdorff localmente compatto, sia $W$ aperto in $X$ e sia $x \in W$. Allora esiste un insieme aperto $V$ con $x \in V$, $\overline{V}$ compatto e $\overline{V} \subseteq W$.
:::

::: proof
La compattificazione a un punto $X^*$ è uno spazio compatto di Hausdorff (@thm:tcpt-one-point), quindi è normale per il @thm:sax-compact-normal, e i suoi punti sono chiusi. L'insieme $W$ è aperto in $X^*$. Quindi esiste un insieme aperto $V$ di $X^*$ con $x \in V$ e chiusura in $X^*$ contenuta in $W$; quindi $V \subseteq W$, e $V$ è aperto in $X$. La sua chiusura in $X^*$ è un sottoinsieme chiuso di uno spazio compatto, quindi è compatta, e sta in $X$. Quindi è anche la chiusura di $V$ in $X$.
:::

::: lean lem:cplt-lch-closures
:::

::: theorem thm:cplt-baire-lch (Teorema di Baire per gli spazi localmente compatti)
Ogni spazio di Hausdorff localmente compatto è uno spazio di Baire.
:::

::: proof
Siano $U_1, U_2, \dots$ insiemi aperti densi di $X$, e sia $W$ un insieme aperto non vuoto. Cerchiamo un punto di $\bigcap_n U_n$ in $W$. L'insieme $W \cap U_1$ è aperto e non vuoto, poiché $U_1$ è denso. Per il @lem:cplt-lch-closures esiste un insieme aperto non vuoto $V_1$ con $\overline{V_1}$ compatto e $\overline{V_1} \subseteq W \cap U_1$. Dato $V_n$, l'insieme $V_n \cap U_{n + 1}$ è aperto e non vuoto: scegli un aperto non vuoto $V_{n + 1}$ con $\overline{V_{n + 1}} \subseteq V_n \cap U_{n + 1}$ (@fig:cplt-baire-lch). I chiusi $\overline{V_n}$ non sono vuoti, stanno uno dentro l'altro, e stanno nel compatto $\overline{V_1}$. Un numero finito di questi insiemi ha come intersezione il più piccolo, che non è vuoto. Quindi per il @thm:tcpt-fip hanno un punto comune $p$. Allora $p \in \overline{V_1} \subseteq W$, e $p \in \overline{V_{n + 1}} \subseteq U_{n + 1}$ per ogni $n$, e $p \in U_1$.
:::

::: lean thm:cplt-baire-lch
:::

::: figure fig:cplt-baire-lch {fig=g1-cplt-baire-lch width=0.75}
La dimostrazione del @thm:cplt-baire-lch. Ogni insieme aperto $V_{n + 1}$ ha la sua chiusura compatta dentro $V_n \cap U_{n + 1}$, dove l'insieme aperto denso $U_{n + 1}$ esclude le curve disegnate nella figura. La compattezza sostituisce la completezza: le chiusure, una dentro l'altra, hanno un punto comune $p$.
:::

La dimostrazione è quella del @thm:baire-category con la compattezza al posto della completezza. Le due classi sono diverse. Gli spazi compatti di Hausdorff $[0, \omega_1]$ e $[0, 1]^{\mathbb{R}}$ sono spazi di Baire e non sono metrizzabili, e lo spazio polacco $\mathcal{N}$ non è localmente compatto (@chk:cplt-polish). Ecco un uso del teorema in spazi senza metrica.

::: proposition prop:cplt-countable-lch (Spazi localmente compatti numerabili)
Uno spazio di Hausdorff localmente compatto, numerabile e non vuoto ha un punto isolato. Un gruppo topologico di Hausdorff, localmente compatto e numerabile, è discreto.
:::

::: proof
Sia $X = \{ x_1, x_2, \dots \}$. Ogni punto è chiuso, poiché $X$ è uno spazio di Hausdorff. Se nessun punto è isolato, allora ogni insieme $X \setminus \{ x_n \}$ è aperto e denso, e la loro intersezione è vuota. Questo contraddice il @thm:cplt-baire-lch. Per un gruppo $G$, qualche $\{ g \}$ è aperto. Per ogni $h \in G$ l'applicazione $x \mapsto h g^{-1} x$ è un omeomorfismo di $G$ che manda $g$ in $h$, quindi $\{ h \}$ è aperto.
:::

::: lean prop:cplt-countable-lch
:::

Quindi $\mathbb{Q}$, che non ha punti isolati, non è localmente compatto, e il gruppo $\mathbb{Q}/\mathbb{Z}$ con la topologia di sottospazio della circonferenza non è localmente compatto. Lo spazio $\mathbb{Q}$ non è nemmeno uno spazio di Baire: la dimostrazione appena vista vale anche qui, così com'è.

::: check chk:cplt-baire
1. Lo spazio $[0, \omega_1)$ è uno spazio di Baire? (Ogni intervallo $[0, \alpha]$ con $\alpha < \omega_1$ è compatto e aperto.)
2. Dove nella dimostrazione del @thm:cplt-baire-lch si usa che gli insiemi $U_n$ sono aperti?
3. Trova uno spazio compatto di Hausdorff numerabile con esattamente un punto non isolato.
:::
