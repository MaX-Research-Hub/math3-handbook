---
title: Le decomposizioni paradossali
source: content/N6-measure/01-riemann-not-enough/06-riem-paradoxes.md
source_hash: "c4d3ba09"
translator: agent
reviewed_by: ""
---

L'insieme di Vitali viola l'additività numerabile. In tre dimensioni cede anche l'additività finita: una palla può essere tagliata in un numero finito di pezzi che, per movimenti rigidi, formano due palle della stessa grandezza. Vediamo prima il meccanismo su un albero di parole, dove si può disegnare.

## Parole con due lettere

Una parola ridotta nelle lettere $a$, $b$, $a^{-1}$, $b^{-1}$ è una stringa finita in cui nessuna lettera è adiacente alla sua inversa, come $a b^{-1} a a$; la parola vuota è $e$. Le parole si moltiplicano scrivendole una dopo l'altra e semplificando, come in $(a b) \cdot (b^{-1} a) = a a$. Questo dà il gruppo libero $F$ generato da $a$ e $b$. La @fig:riem-free-group disegna le parole come un albero, dove ogni parola è collegata a quelle con una lettera in più.

::: figure fig:riem-free-group {fig=n6-riem-free-group width=0.95}
Le parole ridotte di lunghezza al più $4$ come albero: da $w$ l'arco verso $wa$ va a destra, verso $w a^{-1}$ a sinistra, verso $wb$ in alto e verso $w b^{-1}$ in basso. A sinistra: le parole che iniziano con $a$, $a^{-1}$, $b$ e $b^{-1}$ formano i quattro pezzi $W(a)$, $W(a^{-1})$, $W(b)$, $W(b^{-1})$ attorno alla parola vuota $e$. A destra: moltiplicando $W(a^{-1})$ a sinistra per $a$ si ottiene $a W(a^{-1})$, cioè ogni parola che non inizia con $a$; con $W(a)$ si ha tutto l'albero.
:::

Sia $W(x)$ l'insieme delle parole ridotte che iniziano con la lettera $x$. Allora $F$ è l'unione disgiunta
$$ F = \{e\} \cup W(a) \cup W(a^{-1}) \cup W(b) \cup W(b^{-1}) . $$
Ora moltiplichiamo il pezzo $W(a^{-1})$ a sinistra per $a$. Una parola $a^{-1} w$ diventa $w$, e $w$ è una parola ridotta qualsiasi che non inizia con $a$, inclusa $e$. Quindi $a W(a^{-1})$ è l'insieme di tutte le parole che non iniziano con $a$, e
$$ F = W(a) \cup a W(a^{-1}) = W(b) \cup b W(b^{-1}) , $$ {#eq:riem-free-halves}
la seconda in modo analogo. Abbiamo raddoppiato il gruppo dividendolo in quattro pezzi e spostando due di essi.

## Insiemi paradossali

Lo stesso schema può presentarsi in qualunque insieme su cui agisce un gruppo. Sia $X$ un insieme e $G$ un gruppo di biezioni di $X$, cioè un insieme di biezioni che contiene l'inversa di ogni suo elemento e la composizione di due qualsiasi.

::: definition def:riem-paradoxical (Decomposizione paradossa)
Un insieme $E \subseteq X$ ha una **decomposizione paradossale** rispetto a $G$ se esistono insiemi disgiunti $A_1, \dots, A_n, B_1, \dots, B_k \subseteq E$ e applicazioni $g_1, \dots, g_n, h_1, \dots, h_k \in G$ tali che
$$ E = g_1 A_1 \cup \dots \cup g_n A_n = h_1 B_1 \cup \dots \cup h_k B_k . $$
L'insieme $E$ è allora detto paradossale.
:::

Per l'@eq:riem-free-halves il gruppo libero $F$ è paradossale rispetto alle moltiplicazioni a sinistra per i suoi elementi. Un insieme paradossale non può avere una grandezza ragionevole.

::: proposition prop:riem-paradox-no-measure (Gli insiemi paradossali non hanno grandezza)
Sia $m$ definita su tutti i sottoinsiemi di $X$ con valori in $[0, \infty]$, finitamente additiva e invariante rispetto a $G$: $m(gA) = m(A)$ per ogni $g \in G$ e $A \subseteq X$. Se $E$ è paradossale rispetto a $G$, allora $m(E) = 0$ oppure $m(E) = \infty$.
:::

::: proof
L'additività finita dà la monotonia, come nella @prop:riem-wish-consequences, e $m(C \cup D) \le m(C) + m(D)$ per ogni $C$ e $D$, poiché $C \cup D$ è l'unione disgiunta di $C$ e $D \setminus C$. Con gli insiemi della @def:riem-paradoxical,
$$ m(E) \ge \sum_{i=1}^{n} m(A_i) + \sum_{j=1}^{k} m(B_j) = \sum_{i=1}^{n} m(g_i A_i) + \sum_{j=1}^{k} m(h_j B_j) \ge m(E) + m(E) . $$
Quindi $m(E) \ge 2 m(E)$, e restano solo $0$ e $\infty$.
:::

## Il teorema di Banach e Tarski

Nel 1914 Hausdorff trovò due rotazioni dello spazio che si comportano come $a$ e $b$: nessuna parola ridotta non vuota formata con queste rotazioni è l'identità [@hausdorff1914]. L'[[axiom-of-choice|assioma di scelta]] sceglie un punto da ciascuna orbita delle rotazioni sulla sfera, ogni orbita viene tagliata come viene tagliato l'albero, e Banach e Tarski estendono il risultato alla palla [@banachtarski1924].

::: theorem thm:riem-banach-tarski (Banach-Tarski)
La palla unitaria chiusa di $\mathbb{R}^3$ ammette una decomposizione paradossale rispetto al gruppo dei movimenti rigidi, le rotazioni e le traslazioni di $\mathbb{R}^3$ e le loro composizioni. Bastano cinque pezzi.
:::

[@tomkowiczwagon2016] fornisce una dimostrazione completa. Con la @prop:riem-paradox-no-measure se ne ricava:

::: corollary cor:riem-no-volume-on-all-sets (Nessun volume su tutti i sottoinsiemi dello spazio)
Nessuna funzione finitamente additiva su tutti i sottoinsiemi di $\mathbb{R}^3$, invariante rispetto ai movimenti rigidi, assegna alla palla unitaria una grandezza in $(0, \infty)$.
:::

Sulla retta e nel piano funzioni di questo tipo esistono [@banach1923]. La differenza sta nei gruppi: le traslazioni della retta commutano, mentre $ab \ne ba$, quindi non contengono una copia di $F$, mentre le rotazioni dello spazio sì, per il teorema di Hausdorff.

Quindi in $\mathbb{R}^3$ neppure l'additività finita sopravvive su tutti i sottoinsiemi, e dal Capitolo 2 in poi lavoriamo soltanto con insiemi misurabili.

::: check chk:riem-paradoxes
1. Calcola $(a b^{-1} a) \cdot (a^{-1} b a)$ e la sua inversa.
2. Elenca le parole di $b W(b^{-1})$ di lunghezza al più $1$ e spiega perché $b W(b^{-1})$ e $W(b)$ sono disgiunti.
3. Nell'@eq:riem-free-halves, quale dei cinque insiemi $\{e\}$, $W(a)$, $W(a^{-1})$, $W(b)$, $W(b^{-1})$ non viene usato? Ha importanza per la @def:riem-paradoxical?
:::
