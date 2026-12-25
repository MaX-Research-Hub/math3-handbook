---
title: Il teorema di Tarski
source: content/F2-logic/11-incompleteness/05-inc-tarski.md
source_hash: "14163455"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 ha definito la verità in una struttura per ricorsione sulle formule (@def:fol-satisfaction). Quella definizione è scritta nel metalinguaggio. Il linguaggio $\mathcal{L}_A$ può definire da solo la verità in $\mathfrak{N}$, tramite i numeri di Gödel? Sia
$$ \mathrm{Tr} = \{ \ulcorner \sigma \urcorner : \sigma \text{ è un enunciato di } \mathcal{L}_A \text{ e } \mathfrak{N} \models \sigma \} . $$
La domanda è se $\mathrm{Tr}$ sia un insieme definibile in $\mathfrak{N}$ (@def:dfn-definable).

::: theorem thm:inc-tarski (Teorema di Tarski)
L'insieme $\mathrm{Tr}$ non è definibile in $\mathfrak{N}$: non esiste una formula $\mathrm{True}(y)$ di $\mathcal{L}_A$ tale che $\mathfrak{N} \models \mathrm{True}[n]$ se e solo se $n \in \mathrm{Tr}$, per ogni $n$.
:::

::: proof
Supponiamo che $\mathrm{True}(y)$ definisca $\mathrm{Tr}$. Applichiamo il lemma diagonale (@thm:inc-diagonal) a $\neg \mathrm{True}(y)$. Si ottiene un enunciato $\lambda$ tale che
$$ \mathsf{Q} \vdash \lambda \leftrightarrow \neg \mathrm{True}(\overline{\ulcorner \lambda \urcorner}) . $$
Ogni assioma di $\mathsf{Q}$ è vero in $\mathfrak{N}$, quindi per la correttezza (@thm:fnd-soundness) il bicondizionale è vero in $\mathfrak{N}$. Il valore del numerale $\overline{\ulcorner \lambda \urcorner}$ in $\mathfrak{N}$ è $\ulcorner \lambda \urcorner$. Dunque
$$ \mathfrak{N} \models \lambda \iff \mathfrak{N} \not\models \mathrm{True}[\ulcorner \lambda \urcorner] \iff \ulcorner \lambda \urcorner \notin \mathrm{Tr} \iff \mathfrak{N} \not\models \lambda , $$
dove il secondo passo usa che $\mathrm{True}$ definisce $\mathrm{Tr}$, e il terzo la definizione di $\mathrm{Tr}$. Questa è una contraddizione.
:::

L'enunciato $\lambda$ dice «io non sono vero». È il paradosso del mentitore, «questo enunciato è falso», reso esatto con i numeri di Gödel (@fig:inc-tarski). Nel linguaggio naturale il paradosso mostra che la parola «vero» va usata con prudenza. In aritmetica il ragionamento è una dimostrazione, e mostra che la formula $\mathrm{True}$ non esiste. Il risultato si chiama **indefinibilità della verità**.

::: figure fig:inc-tarski {fig=f2-inc-tarski width=0.95}
L'enunciato del mentitore. Il lemma diagonale, applicato a $\neg \mathrm{True}(y)$, dà un enunciato $\lambda$ che è equivalente a $\neg \mathrm{True}(\overline{\ulcorner \lambda \urcorner})$. Se $\lambda$ è vero, allora il suo numero non appartiene a $\mathrm{Tr}$, quindi $\lambda$ è falso; se $\lambda$ è falso, allora il suo numero appartiene a $\mathrm{Tr}$, quindi $\lambda$ è vero. Quindi nessuna formula $\mathrm{True}$ definisce $\mathrm{Tr}$.
:::

La dimostrazione usa solo il lemma diagonale e la correttezza di $\mathsf{Q}$ in $\mathfrak{N}$. Quindi funziona per ogni struttura in cui esiste un punto fisso. La verità per un linguaggio può essere definita in un linguaggio più forte, come il metalinguaggio la definisce nella @def:fol-satisfaction, ma non nel linguaggio stesso.

Il teorema di Tarski dà già una forma di incompletezza. Ogni insieme rappresentato in $\mathsf{Q}$ è definito in $\mathfrak{N}$ dalla stessa formula. Quindi $\mathrm{Tr}$ non è rappresentabile, e per la @prop:inc-representability nessun programma lo decide. Sia $T$ una teoria con un insieme decidibile di assiomi, i cui assiomi sono veri in $\mathfrak{N}$. L'insieme dei numeri di Gödel degli enunciati che $T$ dimostra è definibile in $\mathfrak{N}$, con una formula costruita a partire da $\mathrm{Prf}_T$ della @sec:inc-statements. È contenuto in $\mathrm{Tr}$, per la correttezza, e non è uguale a $\mathrm{Tr}$. Quindi qualche enunciato vero non è un teorema di $T$. La @sec:inc-statements ne trova uno e rinuncia all'ipotesi che $T$ sia vera in $\mathfrak{N}$.

::: check chk:inc-tarski
1. Dove la dimostrazione del @thm:inc-tarski usa che $\mathfrak{N}$ è un modello di $\mathsf{Q}$?
2. L'insieme dei numeri di Gödel degli enunciati limitati veri è decidibile, per l'@alg:pa-delta-zero. Perché ciò non contraddice il @thm:inc-tarski?
3. Sia $X$ l'insieme dei numeri di Gödel degli enunciati che sono falsi in $\mathfrak{N}$. $X$ è definibile in $\mathfrak{N}$?
:::
