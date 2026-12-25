---
title: Sostituzione e rimpiazzo
source: content/F2-logic/01-propositional-formulas/06-plf-substitution.md
source_hash: "9ca7ff03"
translator: agent
reviewed_by: ""
---

F1 ha dimostrato la legge di De Morgan $\neg (p \wedge q) \equiv \neg p \vee \neg q$ per le lettere $p$ e $q$ (@prop:de-morgan-logic), e poi l'ha usata per enunciati qualsiasi al posto di $p$ e $q$. F1 ha anche riscritto una parte di una formula con una parte equivalente, e ha considerato il risultato equivalente al punto di partenza. Questa sezione dimostra che entrambi i passi sono corretti. Il primo è la sostituzione, il secondo è il rimpiazzo.

## Sostituzione

::: definition def:plf-substitution (Sostituzione)
Sia $\psi$ una formula e $p$ una variabile. Per ogni formula $\varphi$, la formula $\varphi[\psi/p]$ è definita per ricorsione su $\varphi$:
$$ p[\psi/p] = \psi, \qquad q[\psi/p] = q \text{ per ogni variabile } q \neq p, \qquad \bot[\psi/p] = \bot, $$
$$ (\neg \theta)[\psi/p] = \neg \theta[\psi/p], \qquad (\theta \circ \chi)[\psi/p] = (\theta[\psi/p] \circ \chi[\psi/p]) . $$
:::

::: lean def:plf-substitution
:::

A parole, $\varphi[\psi/p]$ è $\varphi$ con ogni occorrenza di $p$ sostituita dalla stringa $\psi$. Per esempio $(p \vee \neg p)[\psi/p]$ è $(\psi \vee \neg \psi)$. Allo stesso modo, $\varphi[\psi_1/p_1, \dots, \psi_n/p_n]$ sostituisce ogni $p_i$ con $\psi_i$ contemporaneamente, per variabili distinte $p_1, \dots, p_n$. Questo non equivale a $n$ sostituzioni una dopo l'altra: $(p \wedge q)[q/p, p/q]$ è $(q \wedge p)$, mentre $(p \wedge q)[q/p][p/q]$ è $(p \wedge p)$.

Il valore di $\varphi[\psi/p]$ rispetto a $v$ è il valore di $\varphi$ rispetto a un'assegnazione che dà a $p$ il valore di $\psi$.

::: lemma lem:plf-substitution-values (Valori di una sostituzione)
Sia $v$ un'assegnazione di verità e sia $w$ l'assegnazione con $w(p) = \overline{v}(\psi)$ e $w(q) = v(q)$ per ogni variabile $q \neq p$. Allora $\overline{v}(\varphi[\psi/p]) = \overline{w}(\varphi)$ per ogni formula $\varphi$.
:::

::: proof
Per induzione su $\varphi$. Se $\varphi = p$, entrambi i membri sono $\overline{v}(\psi)$. Se $\varphi$ è una variabile $q \neq p$, entrambi i membri sono $v(q)$. Se $\varphi = \bot$, entrambi valgono 0. Se $\varphi = \neg \theta$, allora $\overline{v}(\neg \theta[\psi/p]) = 1 - \overline{v}(\theta[\psi/p]) = 1 - \overline{w}(\theta) = \overline{w}(\neg \theta)$ per l'ipotesi induttiva su $\theta$. Il caso binario è analogo con le due parti.
:::

::: lean lem:plf-substitution-values
:::

::: proposition prop:plf-substitution (La sostituzione conserva la conseguenza)
Se $\Gamma \models \varphi$, allora $\Gamma[\psi/p] \models \varphi[\psi/p]$, dove $\Gamma[\psi/p]$ è l'insieme dei $\gamma[\psi/p]$ per $\gamma \in \Gamma$. In particolare, se $\varphi$ è una tautologia, allora anche $\varphi[\psi/p]$ lo è.
:::

::: proof
Sia $v$ un'assegnazione che soddisfa $\Gamma[\psi/p]$ e definiamo $w$ come nel @lem:plf-substitution-values. Per ogni $\gamma \in \Gamma$, il lemma dà $\overline{w}(\gamma) = \overline{v}(\gamma[\psi/p]) = 1$. Quindi $w$ soddisfa $\Gamma$ e $\overline{w}(\varphi) = 1$. Di nuovo per il lemma, $\overline{v}(\varphi[\psi/p]) = \overline{w}(\varphi) = 1$. La seconda affermazione è il caso $\Gamma = \varnothing$.
:::

::: lean prop:plf-substitution
:::

La stessa dimostrazione funziona per una sostituzione di $n$ formule contemporaneamente. Quindi ogni legge di F1 sulle lettere vale per tutte le formule. Da $\models \neg (p \wedge q) \leftrightarrow (\neg p \vee \neg q)$ si ottiene $\models \neg (\varphi \wedge \psi) \leftrightarrow (\neg \varphi \vee \neg \psi)$ per tutte le $\varphi$ e $\psi$, e quindi $\neg (\varphi \wedge \psi) \equiv \neg \varphi \vee \neg \psi$. Una legge con lettere è uno schema: una sola verifica su una tavola dimostra infinite tautologie.

Il viceversa non vale. La formula $(p \to q)[p/q]$ è $(p \to p)$, una tautologia, mentre $p \to q$ non lo è.

## Rimpiazzo

Il rimpiazzo cambia una parte di una formula. Prendi una formula $\varphi$ e un nodo del suo albero, il cui sottoalbero dà la sottoformula $\psi$. Metti una nuova variabile $p$, che non occorra in $\varphi$, al posto di quel sottoalbero; chiama il risultato $\chi$. Allora $\varphi = \chi[\psi/p]$, poiché $p$ occorre una sola volta in $\chi$, esattamente in quel nodo. Rimpiazzare questa occorrenza di $\psi$ con $\psi'$ significa formare $\chi[\psi'/p]$.

::: proposition prop:plf-replacement (Rimpiazzo)
Sia $\chi$ una formula e $p$ una variabile. Se $\psi \equiv \psi'$, allora $\chi[\psi/p] \equiv \chi[\psi'/p]$.
:::

::: proof
Sia $v$ un'assegnazione. Poiché $\psi \equiv \psi'$, si ha $\overline{v}(\psi) = \overline{v}(\psi')$, quindi le due assegnazioni costruite da $\psi$ e da $\psi'$ nel @lem:plf-substitution-values sono la stessa assegnazione $w$. Per il lemma, $\overline{v}(\chi[\psi/p]) = \overline{w}(\chi) = \overline{v}(\chi[\psi'/p])$. Ciò vale per ogni $v$.
:::

::: lean prop:plf-replacement
:::

::: example ex:plf-replacement (Rimpiazzo con De Morgan)
Sia $\varphi = \neg (p \wedge q) \to r$. La sua sottoformula $\neg (p \wedge q)$ è equivalente a $\neg p \vee \neg q$. Con $\chi = s \to r$ per una nuova variabile $s$, si ha $\varphi = \chi[\neg (p \wedge q)/s]$, e la @prop:plf-replacement dà $\varphi \equiv (\neg p \vee \neg q) \to r$. La @fig:plf-replacement mostra i due alberi: differiscono solo nei sottoalberi ombreggiati.
:::

::: figure fig:plf-replacement {fig=f2-plf-replacement width=0.95}
Rimpiazzo in un albero. Il sottoalbero ombreggiato $\psi = \neg (p \wedge q)$ di $\varphi$ viene sostituito con il sottoalbero equivalente $\psi' = \neg p \vee \neg q$. Il resto dell'albero non cambia, e la nuova formula $\varphi'$ è equivalente a $\varphi$.
:::

## Calcolo con le equivalenze

Sostituzione e rimpiazzo insieme giustificano l'algebra delle formule che F1 ha usato. Ogni passo di una catena come quella seguente sostituisce una sottoformula con una equivalente. L'equivalenza usata è una legge di F1 (@prop:implication-as-or, @prop:stmt-laws, @prop:de-morgan-logic) con formule sostituite alle lettere:
$$ p \to (q \to r) \ \equiv \ \neg p \vee (\neg q \vee r) \ \equiv \ (\neg p \vee \neg q) \vee r \ \equiv \ \neg (p \wedge q) \vee r \ \equiv \ (p \wedge q) \to r . $$
Poiché $\equiv$ è una relazione di equivalenza sulle formule (F1, Capitolo 6), le formule prima e ultima sono equivalenti. Il primo passo usa la @prop:implication-as-or due volte: una volta per l'intera formula e una volta all'interno, per la parte $q \to r$. Il Capitolo 2 porta avanti questa algebra. Tratta le classi di equivalenza delle formule come elementi di un'algebra di Boole.

::: check chk:plf-substitution
1. Calcola $((p \to q) \vee \neg p)[\neg q / p]$ e $((p \to q) \vee \neg p)[q/p, p/q]$.
2. La formula $(p \to q) \vee (q \to p)$ è una tautologia. Quale tautologia dà la @prop:plf-substitution per $\psi = (r \wedge s)$ al posto di $q$?
3. Mostra con una catena di rimpiazzi che $\neg (p \to q) \equiv p \wedge \neg q$.
:::
