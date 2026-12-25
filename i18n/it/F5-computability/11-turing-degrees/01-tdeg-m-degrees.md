---
title: Gli m-gradi
source: content/F5-computability/11-turing-degrees/01-tdeg-m-degrees.md
source_hash: "0fa729be"
translator: agent
reviewed_by: ""
---

Una riduzione confronta due insiemi. Gli insiemi che si riducono reciprocamente hanno la stessa difficoltà e li raggruppiamo in un'unica classe.

::: definition def:tdeg-m-degree (m-grado)
Gli insiemi $A, B \subseteq \mathbb{N}$ sono *m-equivalenti*, e si scrive $A \equiv_m B$, se $A \le_m B$ e $B \le_m A$. L'**m-grado** di $A$ è la classe $\deg_m(A) = \{ B : B \equiv_m A \}$. Scriviamo $\deg_m(A) \le \deg_m(B)$ se $A \le_m B$. Allo stesso modo $\le_1$ dà $A \equiv_1 B$ e gli $1$-gradi.
:::

::: lean def:tdeg-m-degree
:::

Per la @prop:rice-transitive, $\equiv_m$ è riflessiva e transitiva, ed è simmetrica per la sua stessa forma. Quindi è una relazione di equivalenza. L'ordine è ben definito: se $A \equiv_m A'$, $B \equiv_m B'$ e $A \le_m B$, allora $A' \le_m A \le_m B \le_m B'$. Per esempio, $K \equiv_1 K_0$ per la @prop:rice-k-k0, quindi $\deg_m(K) = \deg_m(K_0)$.

Il *join* di $A$ e $B$ è $A \oplus B = \{ 2x : x \in A \} \cup \{ 2x + 1 : x \in B \}$. Contiene una copia di $A$ sui numeri pari e una copia di $B$ sui numeri dispari.

::: proposition prop:tdeg-m-order (L'ordine degli m-gradi)
1. La relazione $\le$ è un ordine parziale sugli m-gradi.
2. $\deg_m(A \oplus B)$ è l'estremo superiore di $\deg_m(A)$ e $\deg_m(B)$.
3. $\deg_m(\emptyset) = \{ \emptyset \}$ e $\deg_m(\mathbb{N}) = \{ \mathbb{N} \}$. Se $A$ è decidibile e $B \ne \emptyset, \mathbb{N}$, allora $A \le_m B$.
4. Un insieme m-equivalente a un insieme r.e. è r.e. Tra gli m-gradi degli insiemi r.e., $\deg_m(K)$ è il più grande.
:::

::: proof
1. La riflessività e la transitività derivano dalla @prop:rice-transitive. Se $\deg_m(A) \le \deg_m(B) \le \deg_m(A)$, allora $A \equiv_m B$, quindi i due gradi sono uguali.
2. Le funzioni $x \mapsto 2x$ e $x \mapsto 2x + 1$ riducono $A$ e $B$ a $A \oplus B$. Sia $f$ una riduzione di $A$ in $C$ e $g$ una riduzione di $B$ in $C$. Poniamo $h(2x) = f(x)$ e $h(2x + 1) = g(x)$. Allora $h$ è totale e calcolabile, e $h$ riduce $A \oplus B$ a $C$.
3. Se $f$ riduce $B$ a $\emptyset$, allora $x \in B \iff f(x) \in \emptyset$, quindi $B = \emptyset$. Il caso di $\mathbb{N}$ è analogo. Ora sia $b \in B$ e $c \notin B$. La funzione $f(x) = b$ per $x \in A$ e $f(x) = c$ per $x \notin A$ è calcolabile, poiché $A$ è decidibile, e riduce $A$ a $B$.
4. La prima affermazione è la @prop:cenum-union. Ogni insieme r.e. è $\le_1 K$ per l'@exr:rice-k-complete, e $K$ è r.e. (@prop:cenum-k-ce).
:::

::: lean prop:tdeg-m-order
:::

Quindi gli m-gradi degli insiemi decidibili sono $\{ \emptyset \}$, $\{ \mathbb{N} \}$ e un unico grado per tutti gli altri, che si trova sotto ogni grado tranne i primi due. La @fig:tdeg-m-degrees rappresenta alcuni gradi del volume. $K$ e $\overline{K}$ sono incomparabili. Se $K \le_m \overline{K}$, allora $\overline{K} \le_m K$ per la @prop:rice-transitive, quindi $\overline{K}$ sarebbe r.e. per la @prop:cenum-union, in contraddizione con la @prop:cenum-k-ce. Il caso $\overline{K} \le_m K$ è analogo.

::: figure fig:tdeg-m-degrees {fig=f5-tdeg-m-degrees width=0.85}
Alcuni m-gradi, con una freccia da $\deg_m(A)$ a $\deg_m(B)$ quando $A \le_m B$. Le frecce che seguono dalle altre per transitività sono omesse. I gradi di $\emptyset$ e $\mathbb{N}$ si trovano in basso e sono incomparabili. I numeri pari rappresentano gli altri insiemi decidibili. $K$ e $\overline{K}$ sono incomparabili, $K \oplus \overline{K}$ è il loro join e $\mathrm{Tot}$ si trova sopra tutti loro per il @thm:ahier-tot.
:::

::: check chk:tdeg-m-degrees
1. $\{ 0 \}$ è m-equivalente all'insieme dei numeri pari?
2. $K \oplus \overline{K}$ è r.e.?
3. Perché la parte 3 della @prop:tdeg-m-order richiede $B \ne \emptyset, \mathbb{N}$?
:::
