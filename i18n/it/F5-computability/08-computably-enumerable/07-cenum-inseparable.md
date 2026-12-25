---
title: Insiemi inseparabili
source: content/F5-computability/08-computably-enumerable/07-cenum-inseparable.md
source_hash: "6702bb33"
translator: agent
reviewed_by: ""
---

Due insiemi r.e. disgiunti $A$ e $B$ danno due programmi, uno che conferma l'appartenenza ad $A$ e uno a $B$. Se $A \cup B = \mathbb{N}$, il @thm:cenum-complement rende $A$ decidibile. In caso contrario, un insieme decidibile potrebbe comunque separarli, mettendo tutto $A$ da una parte e tutto $B$ dall'altra. Questa sezione mostra che non sempre è possibile.

::: definition def:cenum-inseparable (Insiemi ricorsivamente inseparabili)
Un insieme decidibile $C$ *separa* gli insiemi disgiunti $A, B \subseteq \mathbb{N}$ se $A \subseteq C$ e $B \cap C = \emptyset$. Gli insiemi $A$ e $B$ sono **ricorsivamente inseparabili** se nessun insieme decidibile li separa.
:::

::: lean def:cenum-inseparable
:::

Se $A$ non è decidibile, allora $A$ e $\overline{A}$ sono ricorsivamente inseparabili, poiché l'unico insieme che li separa è $A$. Il caso interessante è quello di due insiemi r.e. la cui unione lascia fuori infiniti numeri.

::: theorem thm:cenum-inseparable (Insiemi r.e. ricorsivamente inseparabili)
Gli insiemi
$$ A = \{ e : \varphi_e(e) = 0 \}, \qquad B = \{ e : \varphi_e(e) = 1 \} $$
sono r.e., disgiunti e ricorsivamente inseparabili.
:::

::: proof
$A$ è il dominio della funzione che esegue $P_e$ su $e$ e si ferma se l'uscita è $0$, e va in ciclo altrimenti. Quindi $A$ è r.e., e $B$ è r.e. nello stesso modo. Sono disgiunti, poiché $\varphi_e(e)$ ha al massimo un valore. Supponiamo che un insieme decidibile $C$ li separi. La funzione $\chi_C$ è totale e calcolabile; sia $c$ un indice di essa. Se $c \in C$, allora $\varphi_c(c) = 1$, quindi $c \in B$, che è disgiunto da $C$. Se $c \notin C$, allora $\varphi_c(c) = 0$, quindi $c \in A \subseteq C$. Entrambi i casi sono impossibili.
:::

::: lean thm:cenum-inseparable
:::

La dimostrazione è il ragionamento diagonale del @thm:halt-halting con una variante. Il programma $c$ viene interrogato su sé stesso, e l'insieme che separa prevede il contrario di ciò che $c$ fa. La @fig:cenum-inseparable lo rappresenta. Né $A$ né $B$ sono decidibili: un $A$ decidibile li separerebbe, così come il complementare di un $B$ decidibile.

::: figure fig:cenum-inseparable {fig=f5-cenum-inseparable width=0.85}
Gli insiemi $A = \{ e : \varphi_e(e) = 0 \}$ e $B = \{ e : \varphi_e(e) = 1 \}$ in $\mathbb{N}$, e un insieme decidibile $C$ che contiene $A$ ed evita $B$. L'indice $c$ di $\chi_C$ non può essere collocato: dentro $C$ restituisce $1$ su sé stesso e quindi appartiene a $B$, e fuori da $C$ restituisce $0$ e appartiene ad $A$.
:::

Il Capitolo 9 usa tali coppie per le teorie. Se una teoria coerente dimostra gli enunciati che dicono $e \in A$ per $e \in A$ e li confuta per $e \in B$, allora i suoi teoremi separerebbero $A$ da $B$ se fossero decidibili. Quindi la teoria è indecidibile, e se i suoi assiomi sono r.e., essa è incompleta. Il Capitolo 9 usa inoltre una tale coppia per dimostrare il teorema di Tennenbaum.

::: check chk:cenum-inseparable
1. $\{ e : \varphi_e(e) = 2 \}$ è disgiunto da $A$ e $B$? È r.e.?
2. Trova un insieme decidibile che separi i numeri pari da $\{ 1 \}$.
3. Perché $A \cup B$ non è decidibile?
:::
