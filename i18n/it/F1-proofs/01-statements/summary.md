---
title: Riepilogo
source: content/F1-proofs/01-statements/summary.md
source_hash: "8a38dbca"
translator: agent
reviewed_by: ""
---

- Un enunciato è una frase che è vera o falsa, ma non entrambe le cose (@def:statement). Il suo valore di verità è V o F. Una domanda, un comando e una frase con una lettera libera come $x + 1 = 3$ non sono enunciati.
- I connettivi $\neg$, $\wedge$, $\vee$ costruiscono nuovi enunciati, e il valore di verità del risultato dipende solo dai valori di verità delle parti (@def:connective). La parola «o» in matematica è inclusiva.
- Una formula con $n$ lettere ha una tavola di verità con $2^n$ righe, una per ogni scelta dei valori di verità delle lettere.
- L'implicazione $p \Rightarrow q$ è falsa solo quando $p$ è vera e $q$ è falsa (@def:implication). Un'implicazione con un'ipotesi falsa è vera. «$p$ solo se $q$» e «$q$ è necessario per $p$» significano $p \Rightarrow q$.
- Il bicondizionale $p \Leftrightarrow q$ è vero quando $p$ e $q$ hanno lo stesso valore di verità. È equivalente a $(p \Rightarrow q) \wedge (q \Rightarrow p)$.
- Due formule sono logicamente equivalenti, $A \equiv B$, quando coincidono in ogni riga della tavola di verità (@def:logical-equivalence). Dimostriamo un'equivalenza con una tavola o con una catena di leggi.
- Leggi di De Morgan: $\neg(p \wedge q) \equiv \neg p \vee \neg q$ e $\neg(p \vee q) \equiv \neg p \wedge \neg q$ (@prop:de-morgan-logic). Inoltre $p \Rightarrow q \equiv \neg p \vee q$ e $\neg(p \Rightarrow q) \equiv p \wedge \neg q$ (@prop:implication-as-or).
- Un'implicazione è equivalente al suo contronominale $\neg q \Rightarrow \neg p$ (@prop:contrapositive), ma non al suo viceversa $q \Rightarrow p$ né alla sua contraria $\neg p \Rightarrow \neg q$.
- Una tautologia è vera in ogni riga, e una contraddizione è falsa in ogni riga (@def:tautology). Un ragionamento è valido quando la sua conclusione è vera in ogni riga in cui tutte le premesse sono vere. Il modus ponens, il modus tollens e la regola della catena sono validi. Affermare la tesi e negare l'ipotesi non lo sono.
- In Lean, `theorem nome : enunciato := dimostrazione` enuncia un risultato e lo dimostra, e Lean accetta la riga solo quando la dimostrazione è corretta.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\neg p$ | non $p$, la negazione di $p$ | @sec:not-and-or |
| $p \wedge q$ | $p$ e $q$, la congiunzione di $p$ e $q$ | @sec:not-and-or |
| $p \vee q$ | $p$ o $q$ (o entrambi), la disgiunzione di $p$ e $q$ | @sec:not-and-or |
| $p \Rightarrow q$ | se $p$, allora $q$; l'implicazione da $p$ a $q$ | @sec:if-then |
| $p \Leftrightarrow q$ | $p$ se e solo se $q$; il bicondizionale | @sec:if-then |
| $A \equiv B$ | le formule $A$ e $B$ sono logicamente equivalenti | @sec:equivalence |
| `¬ ∧ ∨ → ↔` | i connettivi in Lean | @sec:lean |
