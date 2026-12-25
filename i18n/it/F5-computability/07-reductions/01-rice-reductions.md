---
title: Riduzioni molti-uno
source: content/F5-computability/07-reductions/01-rice-reductions.md
source_hash: "ed8f28fe"
translator: agent
reviewed_by: ""
---

Il Capitolo 6 ha mostrato che $K_0$ non è decidibile trasformando ogni domanda «è $e \in K$?» nella domanda «è $\pi(e, e) \in K_0$?», con la stessa risposta (@prop:halt-pairs). Questa sezione dà un nome a quel tipo di applicazione.

::: definition def:rice-many-one (Riduzione molti-uno e uno-uno)
Siano $A, B \subseteq \mathbb{N}$.

1. Una **riduzione molti-uno** da $A$ a $B$ è una funzione calcolabile totale $f \colon \mathbb{N} \to \mathbb{N}$ tale che $x \in A \iff f(x) \in B$ per ogni $x$. Se esiste una tale funzione, $A$ è *m-riducibile* a $B$, e si scrive $A \le_m B$.
2. Una **riduzione uno-uno** è una riduzione molti-uno iniettiva. Se esiste una tale funzione, si scrive $A \le_1 B$.
:::

::: lean def:rice-many-one
:::

Il nome molti-uno dice che $f$ può mandare molte domande in una sola. Una riduzione uno-uno implica una riduzione molti-uno, quindi $A \le_1 B$ implica $A \le_m B$. La @fig:rice-reduction disegna una riduzione come due scatole: prima c'è l'applicazione $f$, poi una procedura di decisione per $B$. Gli insiemi di parole o di coppie si riducono nello stesso modo, attraverso i loro codici.

::: figure fig:rice-reduction {fig=f5-rice-reduction width=0.9}
Una riduzione molti-uno $f$ da $A$ a $B$. A sinistra, $f$ manda $A$ in $B$ e il resto di $\mathbb{N}$ nel resto. A destra, una procedura di decisione per $A$ costruita a partire da $f$ e da una procedura di decisione per $B$: la risposta per $f(x)$ è la risposta per $x$.
:::

::: proposition prop:rice-transitive (Le riduzioni si compongono)
Per tutti gli insiemi $A$, $B$ e $C$:

1. $A \le_m A$, e se $A \le_m B$ e $B \le_m C$, allora $A \le_m C$;
2. $A \le_m B$ vale esattamente quando $\mathbb{N} \setminus A \le_m \mathbb{N} \setminus B$.

Lo stesso vale per $\le_1$.
:::

::: proof
1. L'identità riduce $A$ a $A$. Se $f$ riduce $A$ a $B$ e $g$ riduce $B$ a $C$, allora $g \circ f$ è totale e calcolabile, e $x \in A \iff f(x) \in B \iff g(f(x)) \in C$. L'identità e $g \circ f$ sono iniettive quando $f$ e $g$ lo sono.
2. $x \in A \iff f(x) \in B$ equivale a $x \notin A \iff f(x) \notin B$, quindi la stessa $f$ va bene.
:::

::: lean prop:rice-transitive
:::

::: proposition prop:rice-down (La decidibilità si propaga all'indietro)
Sia $A \le_m B$. Se $B$ è decidibile, allora anche $A$ lo è. Quindi se $A$ non è decidibile, nemmeno $B$ lo è.
:::

::: proof
Sia $f$ una riduzione da $A$ a $B$. Allora $\chi_A = \chi_B \circ f$, una composizione di funzioni calcolabili totali (@def:rgm-decidable).
:::

::: lean prop:rice-down
:::

La seconda affermazione della @prop:rice-down è il modo in cui il resto del capitolo usa le riduzioni. Per dimostrare che $B$ è indecidibile, si riduce un insieme indecidibile noto, di solito $K$, *a* $B$. La direzione è importante. Una riduzione di $B$ a $K$ dice soltanto che $B$ non è più difficile di $K$, e ogni insieme decidibile ne ammette una (@exr:rice-decidable-reduces).

## $K$ e $K_0$

L'applicazione $e \mapsto \pi(e, e)$ è iniettiva, quindi la dimostrazione della @prop:halt-pairs dà $K \le_1 K_0$. I due insiemi si riducono anche nella direzione opposta, grazie al teorema s-m-n.

::: proposition prop:rice-k-k0 ($K$ e $K_0$ sono equivalenti)
$K \le_1 K_0$ e $K_0 \le_1 K$.
:::

::: proof
La prima disuguaglianza è stata dimostrata sopra. Per la seconda, sia $P_c$ il programma con due ingressi che, su $(z, y)$, ignora $y$, calcola $e$ e $x$ con $z = \pi(e, x)$ ed esegue $\Phi(e, x)$. È un programma per il @thm:halt-universal e il @thm:rgm-pairing-computable. Sia $f(z) = s^1_1(c, z)$. Per ogni ingresso $y$, $P_{f(z)}$ su $y$ fa ciò che $P_c$ fa su $(z, y)$. Quindi
$$ f(z) \in K \iff \varphi_{f(z)}(f(z)) \downarrow \iff \Phi(e, x) \downarrow \iff z \in K_0. $$
La funzione $f$ è ricorsiva primitiva per il @thm:halt-smn, ed è iniettiva per l'@exr:halt-smn-length.
:::

::: lean prop:rice-k-k0
:::

La dimostrazione mostra lo schema che ricorre in questo capitolo. Per fare domande su un insieme $B$ a partire da $K$, si costruisce da $e$ un programma il cui comportamento dipende dal fatto che $P_e$ si fermi o no su $e$, e si lascia che il teorema s-m-n ne calcoli il numero. Il programma $P_{f(z)}$ non ha bisogno del proprio ingresso, ed è solo il fatto che si fermi o no a portare la risposta.

Mathlib definisce entrambe le relazioni per insiemi di un tipo qualsiasi con una codifica, come `ManyOneReducible` e `OneOneReducible` con le notazioni `≤₀` e `≤₁`. I lemmi `ManyOneReducible.trans`, `manyOneReducible_refl` e `OneOneReducible.to_many_one` fanno parte della @prop:rice-transitive, e `ComputablePred.computable_of_manyOneReducible` è la @prop:rice-down.

::: check chk:rice-reductions
1. L'insieme dei numeri pari è m-riducibile all'insieme $\{ 0 \}$? $\{ 0 \}$ è m-riducibile a $\emptyset$?
2. Sia $A \le_m B$, e sia $B$ finito. $A$ deve essere finito?
3. Perché l'applicazione $e \mapsto \pi(e, e)$ è una riduzione uno-uno, e non solo una riduzione molti-uno?
:::
