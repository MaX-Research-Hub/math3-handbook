---
title: Teorie indecidibili
source: content/F5-computability/09-incompleteness-theorems/05-ginc-undecidable.md
source_hash: "60ac0627"
translator: agent
reviewed_by: ""
---

Il @thm:ginc-undecidable riguarda le teorie che contengono $\mathsf{Q}$. Questa sezione porta l'indecidibilità oltre: alle teorie che sono soltanto coerenti con $\mathsf{Q}$, e tramite interpretazioni agli interi e ai razionali.

::: definition def:ginc-essentially-undecidable (Teoria indecidibile) {lean="none: Mathlib has no proof system for first order logic"}
Una teoria $T$ è **indecidibile** quando l'insieme dei suoi teoremi non è decidibile. Una teoria coerente $T$ è **essenzialmente indecidibile** quando ogni teoria coerente $T' \supseteq T$ nello stesso linguaggio è indecidibile.
:::

::: proposition prop:ginc-q-essentially ($\mathsf{Q}$ è essenzialmente indecidibile) {lean="none: Mathlib has no proof system for first order logic"}
$\mathsf{Q}$ è essenzialmente indecidibile. Inoltre, ogni teoria $T$ in $\mathcal{L}_A$ tale che $T \cup \mathsf{Q}$ sia coerente è indecidibile. In particolare l'insieme degli enunciati validi di $\mathcal{L}_A$ è indecidibile.
:::

::: proof
La prima affermazione è la parte 1 del @thm:ginc-undecidable. Per la seconda, sia $\bigwedge \mathsf{Q}$ la congiunzione degli otto assiomi di $\mathsf{Q}$. Allora $T \cup \mathsf{Q} \vdash \sigma$ esattamente quando $T \vdash \bigwedge \mathsf{Q} \to \sigma$. Se $T$ fosse decidibile, lo sarebbe anche $T \cup \mathsf{Q}$, che è coerente e contiene $\mathsf{Q}$. Per l'ultima affermazione prendi $T = \emptyset$.
:::

L'ultima affermazione è il teorema di Church (@thm:rice-church) per il linguaggio $\mathcal{L}_A$. Il Capitolo 7 l'ha dimostrato a partire dalle esecuzioni delle macchine di Turing, e qui deriva dall'aritmetica, come nel @cor:inc-church. La dimostrazione richiede che $\mathsf{Q}$ sia finita. Copre comunque $\mathsf{PA}$, poiché una teoria coerente con $\mathsf{PA}$ è coerente con $\mathsf{Q}$.

## Interpretazioni

Un'interpretazione di $\mathfrak{N}$ in una struttura $\mathfrak{A}$ (@def:dfn-interpretation) traduce ogni enunciato $\sigma$ di $\mathcal{L}_A$ in un enunciato $\sigma^*$ su $\mathfrak{A}$, e la traduzione è calcolabile. La @prop:dfn-interpretation-transfer dice che $\mathfrak{N} \models \sigma$ esattamente quando $\mathfrak{A} \models \sigma^*$.

::: proposition prop:ginc-interpretation (Le interpretazioni trasportano l'indecidibilità) {lean="none: Mathlib has no proof system for first order logic and no interpretations of one theory in another"}
Sia $\mathfrak{N}$ interpretabile in $\mathfrak{A}$. Allora ogni teoria $T$ con $\mathfrak{A} \models T$ è indecidibile. In particolare $\operatorname{Th}(\mathfrak{A})$ è indecidibile.
:::

::: proof
Sia $\chi$ la congiunzione delle traduzioni degli otto assiomi di $\mathsf{Q}$. Aggiungiamo a essa gli enunciati che dicono che le formule dell'interpretazione definiscono un dominio, una relazione di equivalenza compatibile con le altre formule, e le funzioni. Sia $C$ l'insieme dei $\sigma$ tali che $T \vdash \chi \to \sigma^*$. Se $\mathsf{Q} \vdash \sigma$, allora ogni modello $\mathfrak{M}$ di $T$ e $\chi$ interpreta un modello di $\mathsf{Q}$, che soddisfa $\sigma$, quindi $\mathfrak{M} \models \sigma^*$. Quindi $\sigma \in C$. Se $\mathsf{Q} \vdash \neg \sigma$, allora $\mathfrak{N} \models \neg \sigma$, quindi $\mathfrak{A} \models \chi \wedge \neg \sigma^*$, e $\sigma \notin C$ poiché $\mathfrak{A} \models T$. Se $T$ fosse decidibile, $C$ sarebbe decidibile, contro il @thm:ginc-undecidable.
:::

Per il teorema dei quattro quadrati di Lagrange, i numeri naturali sono gli interi della forma $a^2 + b^2 + c^2 + e^2$. Quindi la formula $\exists a \, \exists b \, \exists c \, \exists e \, (x = a \cdot a + b \cdot b + c \cdot c + e \cdot e)$ definisce $\mathbb{N}$ in $(\mathbb{Z}, +, \cdot)$. L'interpretazione richiede anche $0$, $S$ e $<$ senza parametri (@def:dfn-interpretation). Qui $0$ è l'$x$ tale che $x + x = x$, $1$ è l'unità, $S(x) = x + 1$, e $x < y$ dice $\exists a \, \exists b \, \exists c \, \exists e \, (y = x + 1 + a \cdot a + b \cdot b + c \cdot c + e \cdot e)$. Dalla proposizione segue che:

- $\operatorname{Th}(\mathbb{Z}, +, \cdot)$ è indecidibile.
- La teoria degli anelli commutativi è indecidibile, poiché $\mathbb{Z}$ ne è un modello.

::: proposition prop:ginc-robinson-q (J. Robinson; enunciato) {lean="none: the book states this result without a proof"}
L'insieme $\mathbb{Z}$ è definibile nel campo $(\mathbb{Q}, +, \cdot)$. Quindi $\operatorname{Th}(\mathbb{Q}, +, \cdot)$ e la teoria dei campi sono indecidibili [@robinson1949].
:::

La formula di Robinson usa l'aritmetica delle forme quadratiche su $\mathbb{Q}$, e questo capitolo non la dimostra. La @fig:ginc-interpretations raccoglie le teorie di questa sezione.

::: figure fig:ginc-interpretations {fig=f5-ginc-interpretations width=1.0}
Teorie indecidibili e decidibili. Una freccia da $\mathfrak{B}$ a $\mathfrak{A}$ significa che $\mathfrak{B}$ è interpretabile in $\mathfrak{A}$, e l'indecidibilità si trasferisce lungo la freccia. $\mathfrak{N}$ sta in $\mathbb{Z}$ per i quattro quadrati e $\mathbb{Z}$ in $\mathbb{Q}$ per la formula di Robinson. L'aritmetica di Presburger $\mathsf{Pr}$ e il campo reale sono decidibili.
:::

Dall'altra parte si trovano l'aritmetica di Presburger $\mathsf{Pr}$, nel linguaggio di $(\mathbb{N}, 0, S, +, <)$, che è decidibile (@thm:pa-presburger-complete), e la teoria di $(\mathbb{R}, +, \cdot)$, che Tarski dimostrò decidibile mediante eliminazione dei quantificatori [@tarski1951]. La moltiplicazione non è definibile a partire dall'addizione in $\mathbb{N}$ (@prop:pa-mul-not-definable), e in $\mathbb{R}$ gli interi non sono definibili. È quindi la combinazione di $+$ e $\cdot$ sugli interi a rendere l'aritmetica indecidibile. La dimostrazione del @thm:ginc-undecidable per $\mathsf{Pr}$ si ferma alla @prop:ginc-graph: la funzione $\beta$ richiede la moltiplicazione.

::: check chk:ginc-undecidable
1. La teoria vuota in $\mathcal{L}_A$ è essenzialmente indecidibile?
2. Indica una teoria coerente decidibile in $\mathcal{L}_A$ che contiene $\mathsf{Q}$, oppure spiega perché non esiste.
3. Perché l'interpretazione di $\mathfrak{N}$ in $\mathbb{Z}$ richiede la moltiplicazione?
:::
