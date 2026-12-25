---
title: Induzione e ricorsione sulle formule
source: content/F2-logic/01-propositional-formulas/03-plf-induction.md
source_hash: "92455878"
translator: agent
reviewed_by: ""
---

Le dimostrazioni della sezione precedente procedevano tutte nello stesso modo: verificare le formule atomiche, poi mostrare che l'affermazione passa da $\psi$ a $\neg \psi$ e da $\psi$ e $\chi$ a $(\psi \circ \chi)$. Questa sezione fa di quello schema un principio di dimostrazione. Accanto c'è un principio di definizione. Per definire una funzione su tutte le formule, si dà il suo valore sulle formule atomiche e si dice come i valori di $\neg \psi$ e $(\psi \circ \chi)$ derivano dai valori delle parti. Il valore di verità di una formula nella @sec:plf-valuations è la prima funzione che definiamo così.

## Induzione sulle formule

::: theorem thm:plf-induction-formulas (Induzione sulle formule)
Sia $P$ una proprietà delle formule. Supponiamo che:

1. $P(\alpha)$ vale per ogni formula atomica $\alpha$;
2. per ogni formula $\psi$, se $P(\psi)$, allora $P(\neg \psi)$;
3. per tutte le formule $\psi$ e $\chi$ e ogni connettivo binario $\circ$, se $P(\psi)$ e $P(\chi)$, allora $P((\psi \circ \chi))$.

Allora $P(\varphi)$ vale per ogni formula $\varphi$.
:::

::: proof
Sia $Q(n)$ l'affermazione che $P(\varphi)$ vale per ogni formula $\varphi$ di lunghezza $n$. Dimostriamo $Q(n)$ per ogni $n \geq 1$ per induzione forte (@thm:strong-induction). Sia $\varphi$ di lunghezza $n$ e supponiamo $Q(m)$ per ogni $m < n$. Per il @lem:plf-forms, $\varphi$ è atomica, oppure è $\neg \psi$, oppure è $(\psi \circ \chi)$, con $\psi$ e $\chi$ più corte di $\varphi$. Nel primo caso l'ipotesi 1 dà $P(\varphi)$. Negli altri casi l'ipotesi dà $P(\psi)$ e $P(\chi)$, e l'ipotesi 2 o 3 dà $P(\varphi)$.
:::

::: lean thm:plf-induction-formulas
:::

Una dimostrazione che usa questo teorema è una dimostrazione per **induzione sulle formule**. L'ipotesi 1 è il caso base, e le ipotesi 2 e 3 sono i passi induttivi, uno per ogni modo di costruire una formula. La dimostrazione del @lem:plf-parenthesis-count era di questo tipo, scritta come induzione sulla lunghezza.

::: example ex:plf-length (La lunghezza di una formula)
Sia $\varphi$ una formula con $b$ occorrenze di connettivi binari e $m$ occorrenze di $\neg$. Dimostriamo che $\varphi$ ha $b + 1$ occorrenze di formule atomiche e lunghezza $4b + m + 1$.

Caso base. Una formula atomica ha $b = m = 0$, un'occorrenza atomica e lunghezza 1.

Passo per $\neg$. Se $\psi$ ha $b$ connettivi binari e $m$ negazioni, allora $\neg \psi$ ne ha $b$ e $m + 1$. Ha le stesse occorrenze atomiche di $\psi$, che sono $b + 1$, e la sua lunghezza è $(4b + m + 1) + 1 = 4b + (m + 1) + 1$.

Passo per $\circ$. Sia $\psi$ con $b_1$ e $m_1$, e $\chi$ con $b_2$ e $m_2$. Allora $(\psi \circ \chi)$ ha $b = b_1 + b_2 + 1$ e $m = m_1 + m_2$. Le sue occorrenze atomiche sono $(b_1 + 1) + (b_2 + 1) = b + 1$, e la sua lunghezza è $(4b_1 + m_1 + 1) + (4b_2 + m_2 + 1) + 3 = 4b + m + 1$.
:::

## Ricorsione sulle formule

Una definizione ricorsiva sulle formule assegna un valore a ogni formula atomica e una regola a ogni connettivo. Il teorema di ricorsione di F1 (@thm:recursion-theorem) fa lo stesso per i numeri naturali, che sono costruiti da 0 con un'unica operazione, il successore. Le formule sono costruite da molte formule atomiche con cinque operazioni, una con un argomento e quattro con due.

::: theorem thm:plf-recursion-formulas (Ricorsione sulle formule)
Sia $X$ un insieme. Sia $a$ una funzione dalle formule atomiche a $X$, sia $g_\neg \colon X \to X$ e, per ogni connettivo binario $\circ$, sia $g_\circ \colon X \times X \to X$. Allora esiste esattamente una funzione $F$ dalle formule a $X$ tale che, per tutte le formule $\psi$, $\chi$ e ogni connettivo binario $\circ$,
$$ F(\alpha) = a(\alpha) \text{ per } \alpha \text{ atomica}, \qquad F(\neg \psi) = g_\neg(F(\psi)), \qquad F((\psi \circ \chi)) = g_\circ(F(\psi), F(\chi)) . $$ {#eq:plf-recursion}
:::

::: proof
Unicità. Supponiamo che $F$ e $F'$ soddisfino entrambe l'@eq:plf-recursion. Per induzione sulle formule, $F(\varphi) = F'(\varphi)$ per ogni $\varphi$. Le due concordano con $a$ sulle formule atomiche. Se concordano su $\psi$ e $\chi$, le equazioni danno lo stesso valore per $\neg \psi$ e per $(\psi \circ \chi)$.

Esistenza. Per ogni $n \geq 1$ definiamo una funzione $F_n$ sulle formule di lunghezza al massimo $n$ che soddisfa l'@eq:plf-recursion per quelle formule, in modo che $F_{n}$ estenda $F_{n-1}$. Sia $F_1 = a$, poiché le formule di lunghezza 1 sono quelle atomiche. Data $F_{n-1}$, sia $\varphi$ di lunghezza $n \geq 2$. Per il @thm:plf-unique-readability, $\varphi$ è $\neg \psi$ per un'unica $\psi$, oppure è $(\psi \circ \chi)$ per un'unica terna $\psi$, $\circ$, $\chi$, e queste parti sono più corte di $\varphi$. Possiamo dunque porre $F_n(\varphi) = g_\neg(F_{n-1}(\psi))$ nel primo caso e $F_n(\varphi) = g_\circ(F_{n-1}(\psi), F_{n-1}(\chi))$ nel secondo. Sulle formule più corte sia $F_n = F_{n-1}$. Ora definisci $F(\varphi) = F_n(\varphi)$, con $n$ la lunghezza di $\varphi$. Poiché ogni $F_n$ estende le precedenti, $F$ soddisfa l'@eq:plf-recursion.
:::

::: lean thm:plf-recursion-formulas
:::

La leggibilità unica è stata usata una volta, nella dimostrazione di esistenza, ed è il punto centrale. Le parti di $\varphi$ devono essere uniche, altrimenti «il valore delle parti» non ha senso. L'esempio successivo mostra che cosa va storto senza di essa.

::: example ex:plf-recursion-fails (Una ricorsione che non funziona)
Costruisci stringhe senza parentesi: ogni variabile lo è, e se $\sigma$ e $\tau$ sono tali stringhe, lo sono anche $\sigma \wedge \tau$ e $\sigma \vee \tau$. Cerca di definire un valore $F$ ponendo $F(p) = 1$, $F(q) = 1$, $F(r) = 0$, $F(\sigma \wedge \tau) = \min(F(\sigma), F(\tau))$ e $F(\sigma \vee \tau) = \max(F(\sigma), F(\tau))$. La stringa $p \vee q \wedge r$ è $\sigma \vee \tau$ con $\sigma = p$ e $\tau = q \wedge r$, quindi $F$ deve darle $\max(1, 0) = 1$. È anche $\sigma \wedge \tau$ con $\sigma = p \vee q$ e $\tau = r$, quindi $F$ deve darle $\min(1, 0) = 0$. Nessuna funzione soddisfa entrambe le equazioni.
:::

Una definizione di questo genere è una definizione per *ricorsione sulle formule*. Eccone tre che usiamo in tutto il libro.

::: definition def:plf-subformula (Sottoformula, lunghezza, profondità, variabili)
L'insieme $\operatorname{Sub}(\varphi)$ delle **sottoformule** di $\varphi$ è definito per ricorsione:
$$ \operatorname{Sub}(\alpha) = \{\alpha\}, \quad \operatorname{Sub}(\neg \psi) = \{\neg \psi\} \cup \operatorname{Sub}(\psi), \quad \operatorname{Sub}((\psi \circ \chi)) = \{(\psi \circ \chi)\} \cup \operatorname{Sub}(\psi) \cup \operatorname{Sub}(\chi) . $$
La *profondità* $d(\varphi)$ è definita da $d(\alpha) = 0$, $d(\neg \psi) = d(\psi) + 1$ e $d((\psi \circ \chi)) = \max(d(\psi), d(\chi)) + 1$. L'insieme $\operatorname{var}(\varphi)$ delle variabili di $\varphi$ è definito da $\operatorname{var}(p) = \{p\}$, $\operatorname{var}(\bot) = \varnothing$, $\operatorname{var}(\neg \psi) = \operatorname{var}(\psi)$ e $\operatorname{var}((\psi \circ \chi)) = \operatorname{var}(\psi) \cup \operatorname{var}(\chi)$.
:::

::: lean def:plf-subformula
:::

Ciascuna di queste è un'istanza del @thm:plf-recursion-formulas. Per $\operatorname{Sub}$, l'insieme $X$ è l'insieme di tutti gli insiemi finiti di formule, e $g_\circ(A, B) = \{(\psi \circ \chi)\} \cup A \cup B$. Questa $g_\circ$ dipende anche da $\psi$ e $\chi$, e il teorema con valori in coppie copre questo caso (@exr:plf-recursion-parts). Nell'albero, le sottoformule di $\varphi$ sono le stringhe dei sottoalberi, una per ogni nodo, e la profondità è la lunghezza del cammino più lungo dalla radice a una foglia. La lunghezza è il numero di simboli, come prima; per l'@ex:plf-length è data anche da una ricorsione.

::: example ex:plf-subformulas (Sottoformule di una formula)
Sia $\varphi = (\neg (p \wedge q) \leftrightarrow (\neg p \vee \neg q))$. Il suo albero nella @fig:plf-subformulas ha 10 nodi, e ogni nodo dà una sottoformula. Le variabili $p$ e $q$ etichettano ciascuna due foglie, quindi $\varphi$ ha 8 sottoformule:
$$ \varphi, \quad \neg (p \wedge q), \quad (p \wedge q), \quad (\neg p \vee \neg q), \quad \neg p, \quad \neg q, \quad p, \quad q . $$
La profondità è 3, la lunghezza è 16, e $\operatorname{var}(\varphi) = \{p, q\}$.
:::

::: figure fig:plf-subformulas {fig=f2-plf-subformulas width=0.9}
L'albero di $(\neg (p \wedge q) \leftrightarrow (\neg p \vee \neg q))$, con accanto a ogni nodo la sottoformula data dal suo sottoalbero. Il sottoalbero in ombra è la sottoformula $\neg (p \wedge q)$. Le foglie $p$ e $q$ compaiono ciascuna due volte, quindi 10 nodi danno 8 sottoformule.
:::

Le dimostrazioni sulle funzioni definite così procedono per induzione sulle formule. Per esempio, se $\psi \in \operatorname{Sub}(\varphi)$, allora $\operatorname{Sub}(\psi) \subseteq \operatorname{Sub}(\varphi)$. Fissa $\psi$ e dimostra per induzione su $\varphi$ l'affermazione «$\psi \in \operatorname{Sub}(\varphi)$ implica $\operatorname{Sub}(\psi) \subseteq \operatorname{Sub}(\varphi)$». Per $\varphi$ atomica, $\psi = \varphi$. Per $\varphi = \neg \varphi_1$, o $\psi = \varphi$, oppure $\psi \in \operatorname{Sub}(\varphi_1)$; nel secondo caso l'ipotesi dà $\operatorname{Sub}(\psi) \subseteq \operatorname{Sub}(\varphi_1) \subseteq \operatorname{Sub}(\varphi)$. Il caso binario è analogo.

In Lean, le equazioni dell'@eq:plf-recursion valgono per definizione su un tipo induttivo, come spiega F4. Per le stringhe, il teorema qui sopra è ciò che le fa valere.

::: check chk:plf-induction
1. Elenca le sottoformule di $((p \to q) \to (\neg p \vee r))$, e indica la sua profondità e la sua lunghezza.
2. Verifica l'@ex:plf-length su $(\neg (p \vee q) \leftrightarrow (\neg p \wedge \neg q))$.
3. Definisci per ricorsione il numero $n(\varphi)$ di occorrenze di $\neg$ in $\varphi$.
:::
