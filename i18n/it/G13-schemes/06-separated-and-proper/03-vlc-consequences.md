---
title: Che cosa dà la separazione
source: content/G13-schemes/06-separated-and-proper/03-vlc-consequences.md
source_hash: "41c61630"
translator: agent
reviewed_by: ""
---

## Intersezioni di aperti affini

Nel piano con due origini due aperti affini si intersecano nel piano privato dell'origine, e questo non è affine. In uno schema separato questo non può accadere.

::: proposition prop:vlc-affine-intersection (Gli aperti affini si intersecano in aperti affini) {lean="none: the proof is long and is left to a later pass"}
Sia $S = \operatorname{Spec} R$ e sia $X$ separato su $S$. Se $U$ e $V$ sono aperti affini di $X$, allora $U \cap V$ è affine. L'anello $\mathcal{O}_X(U \cap V)$ è generato dalle immagini di $\mathcal{O}_X(U)$ e $\mathcal{O}_X(V)$.
:::

::: proof
Scegli un ricoprimento di $X$ per aperti affini che contenga $U$ e $V$ tra i suoi elementi. Allora l'enunciato è una delle due implicazioni della @prop:vlc-cover.
:::

Quindi uno schema separato quasicompatto $X$ ammette un ricoprimento finito per aperti affini $U_i$ con intersezioni affini. Le funzioni su $X$ sono allora il nucleo della successione esatta
$$ 0 \to \Gamma(X, \mathcal{O}_X) \to \prod_i \mathcal{O}_X(U_i) \to \prod_{i < j} \mathcal{O}_X(U_i \cap U_j) , \qquad (a_i) \mapsto (a_i - a_j) $$ {#eq:vlc-sections}
di molti moduli su anelli che conosciamo. Useremo questo fatto nella @sec:vlc-proper. L'aumento dei termini a destra porta alla coomologia dei fasci (A10).

La base dev'essere affine. Il piano con due origini è separato su se stesso con l'identità, e i suoi due piani affini si intersecano in uno schema che non è affine.

## Grafi ed uguaglianza

Siano $X$ e $Y$ schemi su $S$. Il grafo di un $S$-morfismo $u : X \to Y$ è il morfismo $\Gamma_u = (\mathrm{id}_X, u) : X \to X \times_S Y$. nell'analisi il grafo di una funzione continua è un chiuso. Per gli schemi dipende dal codominio (@fig:vlc-graph).

::: figure fig:vlc-graph {fig=g13-vlc-graph width=0.95}
Due grafi sulla retta $X = \mathbb{A}^1$. A sinistra: il grafo di $x \mapsto x^2$ nel prodotto con la retta è chiuso. A destra: il grafo dell'inclusione di $X$ nella retta con due origini. Il prodotto ha due punti sopra la coppia degli origini, e il grafo contiene solo quello inferiore. Il cerchio aperto appartiene alla chiusura del grafo.
:::

::: proposition prop:vlc-graph (I grafi e gli equalizzatori sono chiusi) {lean="none: the proof is long and is left to a later pass"}
Siano $X$ e $Y$ schemi su $S$ con $Y$ separato su $S$, e siano $u, v : X \to Y$ $S$-morfismi.

1. Il grafo $\Gamma_u : X \to X \times_S Y$ è un'immersione chiusa.
2. Esiste un sottoschema chiuso $E$ di $X$ con la seguente proprietà. Un morfismo $h : T \to X$ si fattorizza attraverso $E$ esattamente quando $u \circ h = v \circ h$.
3. Il morfismo $u$ è la composizione
$$ X \xrightarrow{\ \Gamma_u\ } X \times_S Y \xrightarrow{\ q\ } Y $$ {#eq:vlc-graph}
di un'immersione chiusa e del cambio di base $q$ di $X \to S$.
:::

::: proof
Per l'@exr:fpr-graph il grafo $\Gamma_u$ è il cambio di base di $\Delta_Y$ lungo $u \times \mathrm{id}_Y : X \times_S Y \to Y \times_S Y$. Il cambio di base $E$ di $\Delta_Y$ lungo $(u, v) : X \to Y \times_S Y$ ha la proprietà della parte 2. Le immersioni chiuse si mantengono per cambio di base. La parte 3 vale perché la seconda componente di $\Gamma_u$ è $u$.
:::

La parte 3 è un metodo. Sia $\mathbf{P}$ una proprietà dei morfismi che le immersioni chiuse soddisfano e che si mantiene per composizione e cambio di base. Se $X \to S$ ha $\mathbf{P}$ e $Y$ è separato su $S$, allora ogni $S$-morfismo $X \to Y$ ha $\mathbf{P}$. Per esempio, ogni $S$-morfismo da uno schema finito su $S$ a uno schema separato su $S$ è finito. Useremo questo fatto per i morfismi propri nella @sec:vlc-proper.

La parte 1 dà anche le sezioni. Se $f : X \to S$ è separato e $s : S \to X$ soddisfa $f \circ s = \mathrm{id}_S$, allora $s$ è il grafo di un $S$-morfismo da $S$ a $X$. Quindi $s$ è un'immersione chiusa.

## Due morfismi che coincidono su un insieme denso

Due applicazioni continue in uno spazio di Hausdorff che coincidono su un insieme denso sono uguali. Questa è la versione per gli schemi.

::: proposition prop:vlc-agree (Uguaglianza su un insieme denso) {lean="none: the proof is long and is left to a later pass"}
Sia $T$ uno schema ridotto su $S$, sia $Y$ separato su $S$, e siano $u, v : T \to Y$ $S$-morfismi.

1. Se $u$ e $v$ coincidono su un sottoschema aperto denso di $T$, allora $u = v$.
2. Sia $T$ integro con punto generico $\eta$. Se $u$ e $v$ coincidono dopo composizione con $\operatorname{Spec}\kappa(\eta) \to T$, allora $u = v$.
:::

::: proof
Sia $E$ il sottoschema chiuso di $T$ della @prop:vlc-graph. Nel punto 1 l'inclusione del sottoschema aperto denso si fattorizza attraverso $E$. Nel punto 2 il morfismo $\operatorname{Spec}\kappa(\eta) \to T$ si fattorizza attraverso $E$. In entrambi casi il chiuso $E$ contiene un sottoinsieme denso di $T$, quindi coincide con tutto $T$. Su un aperto affine $\operatorname{Spec} A$ di $T$ il sottoschema $E$ è $\operatorname{Spec} A/I$ per un ideale $I$ contenuto in tutti i primi di $A$. Quindi gli elementi di $I$ sono nilpotenti. Poiché $A$ è ridotto, $I = 0$. Quindi $E = T$ e $u = v$.
:::

::: example ex:vlc-agree-fails (Entrambe le ipotesi sono necessarie)
1. *Il codominio.* Sia $Y$ la retta con due origini. Le inclusioni $\mathbb{A}^1_k \to Y$ dei due pezzi coincidono all'infuori dell'origine, ma sono diverse. Qui $\mathbb{A}^1_k$ è ridotto.
2. *Il dominio.* Sia $T = \operatorname{Spec} k[x, \varepsilon]/(\varepsilon^2, x\varepsilon)$, la retta con un punto incorporato nell'origine. Le funzioni $0$ e $\varepsilon$ danno due morfismi diversi $T \to \mathbb{A}^1_k$. Su $D(x)$ si ha $\varepsilon = x^{-1}(x\varepsilon) = 0$, quindi coincidono su questo aperto denso. Il codominio è separato.
:::

La proposizione risponde a una questione sulle applicazioni razionali. Un'applicazione razionale da uno schema integro $T$ a $Y$ è data da un morfismo su un aperto non vuoto $U$ di $T$. Se $Y$ è separato, allora due tali morfismi che coincidono su un aperto più piccolo coincidono ovunque siano entrambi definiti. Esiste quindi un aperto massimo su cui l'applicazione razionale è un morfismo, come per le varietà in G7 (@def:mrat-domain).

::: check chk:vlc-consequences
1. Sia $X$ separato e $U_1, \dots, U_n$ aperti affini. È affine l'intersezione $U_1 \cap \dots \cap U_n$?
2. Sia $u : \mathbb{A}^1_k \to \mathbb{A}^1_k$ dato da $x \mapsto x^2$. Trova l'ideale di $\Gamma_u$ in $k[x, y]$, e l'ideale del sottoschema $E$ per $u$ e $v = \mathrm{id}$.
3. Due $\mathbb{Z}$-morfismi $\operatorname{Spec}\mathbb{Z} \to X$ coincidono su $\operatorname{Spec}\mathbb{Q}$, e $X$ è separato. Perché sono uguali?
4. Dove nella dimostrazione della @prop:vlc-agree si usa che $Y$ è separato?
:::
