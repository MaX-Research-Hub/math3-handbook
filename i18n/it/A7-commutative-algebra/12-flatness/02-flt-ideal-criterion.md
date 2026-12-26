---
title: Il criterio degli ideali
source: content/A7-commutative-algebra/12-flatness/02-flt-ideal-criterion.md
source_hash: "104d93ff"
translator: agent
reviewed_by: ""
---

La definizione di piattezza riguarda tutte le applicazioni iniettive. Basta controllare le inclusioni $I \subseteq A$ di ideali finitamente generati. Per un ideale $I$ e un modulo $M$, sia
$$ \mu_I : I \otimes_A M \to M, \qquad a \otimes m \mapsto am . $$ {#eq:flt-mu}
Si tratta di $I \otimes_A M \to A \otimes_A M$ seguita dall'isomorfismo $A \otimes_A M \cong M$, e la sua immagine è $IM$. Quindi $\mu_I$ è iniettiva esattamente quando $I \otimes_A M \to IM$ è un isomorfismo (@fig:flt-ideal-criterion).

::: theorem thm:flt-ideal-criterion (Il criterio degli ideali)
Per un modulo $M$ su un anello $A$ le condizioni seguenti sono equivalenti.

1. $M$ è piatto.
2. $\mu_I : I \otimes_A M \to M$ è iniettiva per ogni ideale $I$ di $A$.
3. $\mu_I$ è iniettiva per ogni ideale finitamente generato $I$ di $A$.
:::

::: proof
La piattezza applicata a $I \to A$ dà il punto 2, e il punto 2 contiene il punto 3.

*3 implica 2.* Sia $z = \sum_i a_i \otimes m_i \in I \otimes_A M$ con $\mu_I(z) = 0$, e sia $I_0$ l'ideale generato dagli $a_i$, che sono in numero finito. L'elemento $z_0 = \sum_i a_i \otimes m_i$ di $I_0 \otimes_A M$ soddisfa $\mu_{I_0}(z_0) = 0$, quindi $z_0 = 0$ per il punto 3. L'applicazione $I_0 \otimes_A M \to I \otimes_A M$ manda $z_0$ in $z$, quindi $z = 0$.

*2 implica 1.* Sia $M^+ = \operatorname{Hom}_{\mathbb{Z}}(M, \mathbb{Q}/\mathbb{Z})$ il modulo dei caratteri (@def:injf-character-module). Per la @prop:injf-lambek, $M$ è piatto quando $M^+$ è iniettivo. Per il criterio di Baer (@thm:injf-baer) basta estendere ogni applicazione $A$-lineare $f : I \to M^+$ ad $A$. Definiamo
$$ \chi : I \otimes_A M \to \mathbb{Q}/\mathbb{Z}, \qquad \chi(a \otimes m) = f(a)(m) . $$ {#eq:flt-chi}
Il secondo membro è additivo in $a$ e in $m$, e $f(ra)(m) = (rf(a))(m) = f(a)(rm)$, quindi $\chi$ esiste per il @thm:tnsm-universal. Poiché $\mu_I$ è iniettiva, $\mu_I^+ : M^+ \to (I \otimes_A M)^+$ è suriettiva (@prop:injf-character). Esiste quindi $\psi \in M^+$ con $\chi = \psi \mu_I$, cioè $f(a)(m) = \psi(am) = (a\psi)(m)$. Dunque $f(a) = a\psi$ per ogni $a \in I$, e $r \mapsto r\psi$ estende $f$ ad $A$.
:::

::: lean thm:flt-ideal-criterion
:::

::: figure fig:flt-ideal-criterion {fig=a7-flt-ideal-criterion width=0.85}
Il criterio per un ideale. L'applicazione $\mu_I$ è $I \otimes_A M \to A \otimes_A M$ seguita da un isomorfismo. La piattezza rende nullo il nucleo a sinistra. In basso, il caso $A = \mathbb{Z}$, $I = (2)$, $M = \mathbb{Z}/2$: il nucleo è tutto $I \otimes_A M \cong \mathbb{Z}/2$.
:::

Se $A$ è un dominio a ideali principali e $I = (a)$ con $a \ne 0$, allora $I \otimes_A M \cong M$ tramite $a \otimes m \mapsto m$, e $\mu_I$ è la moltiplicazione per $a$. Quindi $M$ è piatto esattamente quando non ha torsione, come nel @thm:injf-flat-torsion-free. Una delle due implicazioni vale su ogni dominio. Un modulo piatto su un dominio non ha torsione, come si vede con gli ideali $(a)$. Il viceversa può non valere.

::: example ex:flt-maximal-ideal (Un modulo senza torsione che non è piatto)
Sia $A = k[x, y]$ e $M = \mathfrak{m} = (x, y)$, un sottomodulo di $A$ e quindi senza torsione. Prendiamo $z = x \otimes y - y \otimes x$ in $\mathfrak{m} \otimes_A \mathfrak{m}$. Allora $\mu_{\mathfrak{m}}(z) = xy - yx = 0$. Per vedere che $z \ne 0$, usiamo l'applicazione bilineare $\mathfrak{m} \times \mathfrak{m} \to k$ che manda $(f, g)$ in $f_x g_y$, dove $f_x$ è il coefficiente di $x$ in $f$ e $g_y$ quello di $y$ in $g$. È $A$-bilineare quando $x$ e $y$ agiscono su $k$ come $0$, poiché $xf$ e $yf$ non hanno parte lineare. L'applicazione indotta manda $z$ in $1 \cdot 1 - 0 \cdot 0 = 1$. Quindi $\mu_{\mathfrak{m}}$ non è iniettiva e $\mathfrak{m}$ non è piatto.
:::

Su un dominio di Dedekind, un dominio noetheriano integralmente chiuso di dimensione al più $1$ (@def:dede-dedekind), le due nozioni coincidono. Non serve che l'anello sia a ideali principali.

::: proposition prop:flt-dedekind (Su un dominio di Dedekind, piatto significa senza torsione)
Sia $A$ un dominio di Dedekind. Un $A$-modulo $M$ è piatto esattamente quando il suo unico elemento di torsione è $0$.
:::

::: lean prop:flt-dedekind
:::

La dimostrazione è nell'@exr:flt-dedekind. Gli anelli localizzati $A_{\mathfrak{m}}$ sono campi o anelli di valutazione discreta (@prop:dede-local), quindi sono a ideali principali. Lì i moduli senza torsione sono piatti, e la piattezza si può verificare negli ideali massimali (@prop:flt-local, la cui dimostrazione non usa questa). In particolare ogni ideale di $\mathbb{Z}[\sqrt{-5}]$ è piatto, anche l'ideale $(2, 1 + \sqrt{-5})$, che non è libero.

::: check chk:flt-ideal-criterion
1. Sia $A = k[x]/(x^2)$ e $M = k = A/(x)$. Trova $\mu_I$ per $I = (x)$. $M$ è piatto?
2. Perché $\mu_I$ è iniettiva per $I = 0$ e per $I = A$?
3. L'ideale $(2, x)$ di $\mathbb{Z}[x]$ è un modulo piatto?
:::
