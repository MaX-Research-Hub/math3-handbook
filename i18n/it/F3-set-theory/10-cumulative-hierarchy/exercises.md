---
title: Esercizi
source: content/F3-set-theory/10-cumulative-hierarchy/exercises.md
source_hash: "64d9bbbb"
translator: agent
reviewed_by: ""
---

::: exercise exr:cum-list-stages {level=1}
Elenca gli elementi di $V_2$ e di $V_3$ e dai il codice di Ackermann di ciascuno. Disegna gli elementi di $V_3$ come alberi.
:::

::: exercise exr:cum-small-ranks {level=1}
Trova il rango di ogni insieme.

1. $\{\{\{\emptyset\}\}\}$.
2. $\{\emptyset, \{\emptyset, \{\emptyset\}\}\}$.
3. $\{5, \{3\}\}$, dove $3$ e $5$ sono numeri di von Neumann.
4. $\{\omega\}$ e $\omega + 1$.
5. $\omega \times \omega$.
:::

::: exercise exr:cum-v4-size {level=1}
Quanti elementi ha $V_4$? Quanti di essi hanno rango esattamente $3$? Quanti elementi di $V_5$ hanno esattamente due elementi?
:::

::: exercise exr:cum-stage-transitive {level=2}
Dimostra che un insieme $x$ è transitivo esattamente quando $\mathcal{P}(x)$ è transitivo. Usa questo risultato per dare una seconda dimostrazione del punto 1 della @prop:cum-stage-transitive.
:::

::: exercise exr:cum-rank-powerset {level=2}
Dimostra che $\operatorname{rank}(\mathcal{P}(x)) = \operatorname{rank}(x) + 1$, che $\operatorname{rank}(\bigcup x) \le \operatorname{rank}(x)$ e che $\operatorname{rank}(\{x\}) = \operatorname{rank}(x) + 1$. Dai un insieme $x$ tale che $\operatorname{rank}(\bigcup x) = \operatorname{rank}(x)$.
:::

::: exercise exr:cum-subset-rank {level=2}
Dimostra che $x \subseteq V_\alpha$ esattamente quando $\operatorname{rank}(x) \le \alpha$. Deduci che $x \subseteq y$ implica $\operatorname{rank}(x) \le \operatorname{rank}(y)$ e che $\operatorname{rank}(V_\alpha) = \alpha$.
:::

::: exercise exr:cum-v-omega-countable {level=2}
Dimostra che $V_\omega$ è numerabile, senza usare l'assioma della scelta. Poi dimostra che $|V_{\omega + \alpha}| = \beth_\alpha$ per ogni ordinale $\alpha$. A quale passo serve la scelta?
:::

::: exercise exr:cum-compute-sizes {level=2 compute=true}
Usa l'@alg:cum-stage per calcolare $|V_n|$ per $n \le 5$. Per ogni $n \le 5$, conta gli elementi di $V_n$ di ciascun rango e confronta con $|V_{r+1}| - |V_r|$.
:::

::: exercise exr:cum-compute-rank {level=2 compute=true}
Usa l'@alg:cum-rank per calcolare i ranghi degli insiemi con i codici da $0$ a $20$ e dei codici $1000$, $65535$ e $2^{40}$. Per quali codici $c$ si ha $\operatorname{rank}(c)$ uguale alla lunghezza in bit di $c$?
:::

::: exercise exr:cum-compute-closure {level=2 compute=true}
Usa l'@alg:cum-transitive-closure per calcolare $\operatorname{TC}(x)$ per i codici $x = 4, 16, 100, 1000$. Quali codici minori di $64$ sono transitivi? Confrontali con i codici dei numeri di von Neumann $0, 1, 2, 3, 4$.
:::

::: exercise exr:cum-foundation-converse {level=3}
Lavora in ZF senza l'assioma di fondazione e sia $\mathrm{WF} = \bigcup_\alpha V_\alpha$. Dimostra che la fondazione vale esattamente quando ogni insieme appartiene a $\mathrm{WF}$. Una direzione è il @thm:cum-foundation-hierarchy; per l'altra, mostra che ogni insieme non vuoto di elementi di $\mathrm{WF}$ ha un elemento di rango minimo.
:::

::: exercise exr:cum-omega-one {level=3}
Dimostra che $V_{\omega_1}$ non è un modello dell'assioma di rimpiazzamento. Usa le relazioni che sono buoni ordinamenti di $\omega$: ciascuna è un elemento di $V_{\omega + 2}$ e il suo tipo d'ordine è un ordinale numerabile.
:::

::: exercise exr:cum-inaccessible-model {level=3}
Sia $\kappa$ inaccessibile.

1. Scrivi le dimostrazioni dell'assioma dell'insieme delle parti e dello schema di rimpiazzamento in $V_\kappa$, e indica dove si usa ciascuna proprietà di $\kappa$.
2. Sia $\kappa$ un cardinale più che numerabile tale che $V_\kappa$ è un modello di ZFC. Dimostra che $\kappa$ è un limite forte.
:::

::: exercise exr:cum-reflection-one {level=3}
Sia $\psi(x, y)$ una formula i cui quantificatori sono tutti limitati, e sia $\varphi(x) = \exists y\, \psi(x, y)$. Dimostra il @thm:cum-reflection solo per $\varphi$, con il ragionamento della chiusura ma senza induzione sulle formule. Poi mostra che gli ordinali limite $\alpha$ con la proprietà di chiusura per $\varphi$ formano una classe chiusa: anche un limite di ordinali di questo tipo ha la proprietà.
:::

::: exercise exr:cum-zermelo-paper {level=4 source=zermelo1930}
L'articolo di Zermelo del 1930 costruisce la gerarchia cumulativa su un insieme di atomi, oggetti che non sono insiemi, e il suo titolo cita i «numeri di confine» (Grenzzahlen). Leggi l'articolo e spiega come i suoi numeri di confine sono legati ai cardinali inaccessibili della @def:cum-inaccessible e con il @thm:cum-inaccessible-model.
:::

::: exercise exr:cum-levy-paper {level=4 source=levy1960}
L'articolo di Lévy del 1960 studia i principi di riflessione e gli schemi di assiomi di infinità forte. Enuncia uno dei suoi principi e confrontalo con il @thm:cum-reflection: quale dei due è un teorema di ZF e quale è un nuovo assioma?
:::
