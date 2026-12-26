---
title: Il completamento è piatto
source: content/A7-commutative-algebra/12-flatness/07-flt-completion.md
source_hash: "2d80440f"
translator: agent
reviewed_by: ""
---

Sia $\hat{A}$ il completamento $I$-adico di un anello $A$ (@def:acmp-completion). Per un modulo finitamente generato $M$ su un anello noetheriano, il Capitolo 8 ha dimostrato due fatti. Il completamento conserva le successioni esatte brevi di moduli finitamente generati (@thm:acmp-exact), e $\alpha_M : \hat{A} \otimes_A M \to \hat{M}$ è un isomorfismo (@prop:acmp-tensor). Nessuno dei due fatti si estende a tutti i moduli. Per esempio, prendiamo $A = \mathbb{Z}$ e $I = (p)$. Allora $\hat{A} \otimes \mathbb{Q} = \mathbb{Z}_p \otimes \mathbb{Q} \ne 0$, mentre $\hat{\mathbb{Q}} = 0$ perché $p^n\mathbb{Q} = \mathbb{Q}$. Eppure $\hat{A} \otimes_A -$ è esatto su tutti i moduli, perché la piattezza va verificata solo sugli ideali.

::: proposition prop:flt-completion (Il completamento è piatto)
Sia $A$ un anello noetheriano, $I$ un ideale e $\hat{A}$ il completamento $I$-adico di $A$.

1. $\hat{A}$ è piatto su $A$.
2. $\hat{A}$ è fedelmente piatto su $A$ esattamente quando $I$ è contenuto nel radicale di Jacobson di $A$, cioè in ogni ideale massimale.
:::

::: proof
1. Sia $J$ un ideale di $A$. È finitamente generato, poiché $A$ è noetheriano. Per il punto 2 del @thm:acmp-exact applicato a $0 \to J \to A \to A/J \to 0$, l'applicazione $\hat{J} \to \hat{A}$ è iniettiva. Il quadrato
$$ \begin{array}{ccc} \hat{A} \otimes_A J & \longrightarrow & \hat{A} \otimes_A A \\ \downarrow & & \downarrow \\ \hat{J} & \longrightarrow & \hat{A} \end{array} $$ {#eq:flt-completion-square}
commuta, e le sue applicazioni verticali $\alpha_J$ e $\alpha_A$ sono isomorfismi per la @prop:acmp-tensor. Quindi $\hat{A} \otimes_A J \to \hat{A}$ è iniettiva, e $\hat{A}$ è piatto per il @thm:flt-ideal-criterion.
2. Sia $\mathfrak{m}$ un ideale massimale. Per il @thm:tnsm-quotient e la @prop:acmp-tensor, $\hat{A}/\mathfrak{m}\hat{A}$ è il completamento $I$-adico di $A/\mathfrak{m}$. Se $I \subseteq \mathfrak{m}$, allora $I^n(A/\mathfrak{m}) = 0$ per $n \ge 1$, e il completamento è $A/\mathfrak{m} \neq 0$. Se $I \not\subseteq \mathfrak{m}$, allora $I(A/\mathfrak{m}) = A/\mathfrak{m}$, e il completamento è $0$. Quindi $\mathfrak{m}\hat{A} \ne \hat{A}$ vale per tutti gli $\mathfrak{m}$ esattamente quando $I$ è contenuto in tutti. Applichiamo il @thm:flt-faithful.
:::

::: lean prop:flt-completion
:::

Vediamo i due punti per $A = \mathbb{Z}$ e $I = (p)$. L'anello $\mathbb{Z}_p$ degli interi $p$-adici è piatto su $\mathbb{Z}$, e questo segue anche dal fatto che non ha torsione. Non è fedelmente piatto, poiché $\ell\mathbb{Z}_p = \mathbb{Z}_p$ per ogni primo $\ell \neq p$. L'applicazione $\mathbb{Z}_{(p)} \to \mathbb{Z}_p$ è fedelmente piatta. Quindi un sistema lineare su $\mathbb{Z}_{(p)}$ con una soluzione in $\mathbb{Z}_p$ ne ha una in $\mathbb{Z}_{(p)}$, per l'osservazione dopo l'@eq:flt-contract. Le equazioni non lineari si comportano diversamente: $x^2 = 2$ ha una soluzione in $\mathbb{Z}_7$, per il lemma di Hensel, e nessuna in $\mathbb{Z}_{(7)}$. Allo stesso modo $k[x] \to k[[x]]$ è piatto, perché è il completamento $(x)$-adico, e $k[x]_{(x)} \to k[[x]]$ è fedelmente piatto.

Sia $(A, \mathfrak{m})$ un anello locale noetheriano e $\hat{A}$ il suo completamento $\mathfrak{m}$-adico. È un anello locale noetheriano con ideale massimale $\mathfrak{m}\hat{A}$ (@thm:acmp-noetherian, @prop:acmp-local). Quindi $A \to \hat{A}$ è un omomorfismo locale piatto, e l'anello della sua fibra $\hat{A}/\mathfrak{m}\hat{A}$ è un campo. Perciò l'@eq:flt-dimension dà $\dim \hat{A} = \dim A$, fatto dimostrato nel Capitolo 9 con le funzioni di Hilbert-Samuel (@cor:hsam-completion). E l'@eq:flt-contract dà $J\hat{A} \cap A = J$ per ogni ideale $J$, come sapevamo già (@cor:acmp-embeds).

Nella dimostrazione serve un anello noetheriano per il @thm:acmp-exact, che si basa sul lemma di Artin-Rees, e per la @prop:acmp-tensor.

::: check chk:flt-completion
1. Sia $A = \mathbb{Z}/6$ e $I = (2)$. Trova $\hat{A}$ e verifica i due punti della @prop:flt-completion.
2. L'omomorfismo $k[x, y] \to k[[x, y]]$ è fedelmente piatto?
3. Perché il fatto che $\hat{\mathbb{Q}} = 0$ non contraddice il fatto che $\mathbb{Z}_p$ è piatto su $\mathbb{Z}$?
:::
