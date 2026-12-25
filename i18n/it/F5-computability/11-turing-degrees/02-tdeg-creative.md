---
title: Insiemi creativi e produttivi
source: content/F5-computability/11-turing-degrees/02-tdeg-creative.md
source_hash: "52df77af"
translator: agent
reviewed_by: ""
---

$\overline{K}$ non è r.e., e la dimostrazione mostra di più. Per ogni insieme r.e. $W_e$ contenuto in $\overline{K}$, il numero $e$ è un elemento di $\overline{K}$ che $W_e$ non contiene. Post ha chiamato creativo un insieme r.e. il cui complementare ha questa proprietà [@post1944].

::: definition def:tdeg-creative (Insiemi produttivi e creativi)
Un insieme $Y \subseteq \mathbb{N}$ è **produttivo** se esiste una funzione calcolabile totale $p$ tale che per ogni $e$:
$$ W_e \subseteq Y \implies p(e) \in Y \setminus W_e . $$
Una tale $p$ è una *funzione produttiva* per $Y$. Un insieme r.e. $C$ è **creativo** se $\overline{C}$ è produttivo.
:::

::: lean def:tdeg-creative
:::

Un insieme produttivo $Y$ non è r.e.: se $Y = W_e$, allora $p(e) \in Y \setminus W_e = \emptyset$. Quindi un insieme creativo non è decidibile (@thm:cenum-complement). La @fig:tdeg-productive illustra la definizione.

::: figure fig:tdeg-productive {fig=f5-tdeg-productive width=0.8}
Un insieme produttivo $Y$ contenuto in $\mathbb{N}$. Per ogni insieme r.e. $W_e \subseteq Y$, la funzione produttiva fornisce un numero $p(e)$ in $Y$ fuori da $W_e$. Per $Y = \overline{K}$ si può prendere $p(e) = e$.
:::

::: proposition prop:tdeg-k-creative ($K$ è creativo)
1. $K$ è creativo, con funzione produttiva $p(e) = e$ per $\overline{K}$.
2. Se $Y$ è produttivo e $Y \le_m Z$, allora $Z$ è produttivo. Quindi se $C$ è creativo, $D$ è r.e. e $C \le_m D$, allora $D$ è creativo.
:::

::: proof
1. $K$ è r.e. per la @prop:cenum-k-ce. Sia $W_e \subseteq \overline{K}$. Se $e \in W_e$, allora $\varphi_e(e)$ è definito, quindi $e \in K$, il che contraddice $W_e \subseteq \overline{K}$. Quindi $e \notin W_e$, e $e \notin K$ per la stessa equivalenza $e \in W_e \iff e \in K$.
2. Sia $f$ una riduzione di $Y$ a $Z$, e sia $p$ una funzione produttiva per $Y$. Per il teorema s-m-n (@thm:halt-smn) esiste una funzione calcolabile totale $g$ tale che $P_{g(e)}$ su $x$ esegue $P_e$ su $f(x)$. Allora $W_{g(e)} = f^{-1}(W_e)$. Sia $W_e \subseteq Z$. Allora $W_{g(e)} \subseteq f^{-1}(Z) = Y$, quindi $z = p(g(e))$ appartiene a $Y \setminus W_{g(e)}$. Quindi $f(z) \in Z$, e $f(z) \notin W_e$, poiché $z \notin f^{-1}(W_e)$. Quindi $f \circ p \circ g$ è una funzione produttiva per $Z$. Per la seconda affermazione, $\overline{C} \le_m \overline{D}$ per la @prop:rice-transitive.
:::

::: lean prop:tdeg-k-creative
:::

Quindi ogni insieme r.e. $D$ con $K \le_m D$ è creativo, per esempio $K_0$. Il risultato successivo trova insiemi creativi in logica.

::: proposition prop:tdeg-theory-creative (I teoremi formano un insieme creativo) {lean="none: Mathlib has no proof system for first order logic"}
Sia $T \supseteq \mathsf{Q}$ una teoria coerente in $\mathcal{L}_A$ con un insieme r.e. di assiomi. Allora l'insieme $\mathrm{Thm}_T$ dei codici dei teoremi di $T$ è creativo.
:::

::: proof
$\mathrm{Thm}_T$ è r.e. per il @thm:cenum-theories. Siano $A = \{ d : \varphi_d(d) = 0 \}$ e $B = \{ d : \varphi_d(d) = 1 \}$. Sono r.e. e disgiunti, quindi la @prop:ginc-rosser fornisce una formula $\alpha(x)$ con $\mathsf{Q} \vdash \alpha(\bar{d})$ per $d \in A$ e $\mathsf{Q} \vdash \neg \alpha(\bar{d})$ per $d \in B$. Sia $P_{f(z, e)}$ il programma che, su qualsiasi ingresso, elenca $W_e$ e $\mathrm{Thm}_T$ a turno e attende il codice di $\alpha(\bar{z})$. Se il codice appare prima in $W_e$, restituisce $0$; se appare prima in $\mathrm{Thm}_T$, restituisce $1$. Per il teorema s-m-n, $f$ è totale e calcolabile. La @prop:cenum-parameters fornisce una funzione calcolabile totale $n$ con $\varphi_{n(e)} = \varphi_{f(n(e), e)}$. Sia $d = n(e)$, e sia $p(e)$ il codice di $\alpha(\bar{d})$.

Sia $W_e \subseteq \overline{\mathrm{Thm}_T}$. Se $p(e) \in W_e$, allora il codice non appare in $\mathrm{Thm}_T$, quindi $\varphi_d(d) = 0$. Allora $d \in A$, e $T \vdash \alpha(\bar{d})$, quindi $p(e) \in \mathrm{Thm}_T$, una contraddizione. Se $p(e) \in \mathrm{Thm}_T$, allora il codice non appare in $W_e$, quindi $\varphi_d(d) = 1$. Allora $d \in B$, e $T$ dimostra sia $\alpha(\bar{d})$ sia $\neg \alpha(\bar{d})$, in contraddizione con la coerenza. Quindi $p(e) \in \overline{\mathrm{Thm}_T} \setminus W_e$.
:::

Questo rafforza il @thm:ginc-undecidable: per il teorema successivo, $\mathrm{Thm}_T$ è difficile quanto $K$.

::: theorem thm:tdeg-myhill-creative (Myhill) {lean="none: the proof is long and is left to a later pass"}
Un insieme creativo $C$ è $1$-completo: $A \le_1 C$ per ogni insieme r.e. $A$. Quindi per un insieme r.e. $C$ le condizioni seguenti sono equivalenti: $C$ è creativo, $K \le_m C$ e $K \le_1 C$.
:::

Rendiamo prima iniettiva la funzione produttiva. Per il teorema s-m-n esiste una funzione calcolabile totale $g$ con $W_{g(e)} = W_e \cup \{ p(e) \}$. Se $W_e \subseteq Y$, allora per induzione su $k$, $W_{g^k(e)} = W_e \cup \{ p(g^j(e)) : j < k \} \subseteq Y$ per ogni $k$. Ciascun $p(g^k(e))$ appartiene a $Y \setminus W_{g^k(e)}$, quindi questi valori sono distinti a due a due e appartengono a $Y \setminus W_e$.

::: lemma lem:tdeg-injective (Una funzione produttiva iniettiva) {lean="none: the proof is long and is left to a later pass"}
Ogni insieme produttivo $Y$ ha una funzione produttiva iniettiva.
:::

::: proof
Sia $p$ una funzione produttiva per $Y$, e $g$ come sopra. Definiamo $q(e)$ per ricorsione su $e$: $q(e)$ è il primo tra $p(e), p(g(e)), \dots, p(g^e(e))$ che non è tra $q(0), \dots, q(e - 1)$. Se non esiste un tale valore, $q(e)$ è il più piccolo numero che non è tra $q(0), \dots, q(e - 1)$. Allora $q$ è totale, calcolabile e iniettiva. Se $W_e \subseteq Y$, gli $e + 1$ valori sono distinti, quindi uno di essi non è tra gli $e$ valori precedenti di $q$, e $q(e)$ è un valore $p(g^k(e)) \in Y \setminus W_e$.
:::

::: proof (del @thm:tdeg-myhill-creative)
Sia $p$ una funzione produttiva iniettiva per $\overline{C}$, e sia $A$ r.e. Per il teorema s-m-n esiste una funzione calcolabile totale $f$ tale che $P_{f(z, y)}$ su $x$ attende finché $y$ non appare in $A$, e poi si ferma se $x = p(z)$ e va in ciclo altrimenti. Quindi $W_{f(z, y)} = \{ p(z) \}$ se $y \in A$, e $W_{f(z, y)} = \emptyset$ se $y \notin A$. Prendiamo $n$ dalla @prop:cenum-parameters, in modo che $W_{n(y)} = W_{f(n(y), y)}$. La sua dimostrazione fornisce $n(y) = d(v(y))$, dove $d$ e $y \mapsto v(y) = s^1_1(b, y)$ sono iniettive (@exr:halt-smn-length). Quindi $h = p \circ n$ è totale, calcolabile e iniettiva.

Se $y \notin A$, allora $W_{n(y)} = \emptyset \subseteq \overline{C}$, quindi $h(y) \in \overline{C}$. Se $y \in A$, allora $W_{n(y)} = \{ h(y) \}$. Se $h(y) \in \overline{C}$, allora $W_{n(y)} \subseteq \overline{C}$, quindi $h(y) \notin W_{n(y)}$, una contraddizione. Quindi $h(y) \in C$. Quindi $h$ è una riduzione iniettiva di $A$ a $C$.

Per l'equivalenza: un insieme creativo è $1$-completo, quindi $K \le_1 C$; $K \le_1 C$ dà $K \le_m C$; e $K \le_m C$ con $C$ ricorsivamente enumerabile rende $C$ creativo per la @prop:tdeg-k-creative.
:::

::: check chk:tdeg-creative
1. $\mathbb{N}$ è produttivo? E $\emptyset$?
2. Dove la dimostrazione della @prop:tdeg-theory-creative usa la coerenza di $T$?
3. Nel @lem:tdeg-injective, perché i valori $p(g^k(e))$ sono distinti quando $W_e \subseteq Y$?
:::
