---
title: Riepilogo
source: content/N1-calculus/01-real-numbers/summary.md
source_hash: "d89c1a04"
translator: agent
reviewed_by: ""
---

- I razionali hanno dei buchi: l'insieme dei razionali positivi con quadrato minore di 2 non ha estremo superiore in $\mathbb{Q}$ (@prop:reals-rationals-gap).
- Un campo ordinato soddisfa undici assiomi per $+$, $\cdot$ e $<$. Tutte le regole sulle disuguaglianze ne derivano. Il valore assoluto $\lvert x \rvert$ dà la distanza $\lvert x - y \rvert$, e $\lvert x - c \rvert < r$ significa $c - r < x < c + r$.
- La disuguaglianza triangolare $\lvert x + y \rvert \le \lvert x \rvert + \lvert y \rvert$ vale in ogni campo ordinato (@thm:reals-triangle).
- L'estremo superiore è il minimo dei maggioranti. $\mathbb{R}$ è un campo ordinato completo: ogni insieme non vuoto limitato superiormente ha un estremo superiore. Un numero $s$ è $\sup A$ quando è un maggiorante e per ogni $\varepsilon > 0$ qualche elemento di $A$ supera $s - \varepsilon$ (@prop:reals-sup-approx).
- I numeri naturali non sono limitati superiormente, quindi $1/n < \varepsilon$ per $n$ abbastanza grande (@thm:reals-archimedean). Ogni reale $x$ ha una parte intera $\lfloor x \rfloor$, e tra due reali si trova un razionale (@thm:reals-rationals-dense).
- Ogni $x > 0$ ha esattamente una radice $n$-esima positiva (@thm:reals-nth-root). La bisezione con razionali esatti calcola $\sqrt{2}$ con un numero qualsiasi di cifre decimali.
- Intervalli chiusi e limitati incapsulati hanno un punto in comune, ed esattamente uno quando le loro lunghezze tendono a 0 (@prop:reals-nested-intervals). Gli sviluppi decimali sono intervalli incapsulati di lunghezza $10^{-k}$.
- $\mathbb{R}$ non è numerabile (@thm:reals-uncountable), quindi la maggior parte dei numeri reali è irrazionale.
- I tagli di Dedekind o le successioni di Cauchy costruiscono $\mathbb{R}$ a partire da $\mathbb{Q}$, e due campi ordinati completi qualsiasi sono lo stesso campo, a meno di cambiare i nomi (@prop:reals-unique-field).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{R}$ | il campo dei numeri reali | @sec:completeness-axiom |
| $\lvert x \rvert$ | il valore assoluto di un numero reale | @sec:ordered-field |
| $\sup A$ | l'estremo superiore di un insieme, il minimo dei suoi maggioranti | @sec:completeness-axiom |
| $\inf A$ | l'estremo inferiore di un insieme, il massimo dei suoi minoranti | @sec:completeness-axiom |
| $\lfloor x \rfloor$ | la parte intera di un numero reale, il più grande intero minore o uguale a $x$ | @sec:archimedean |
| $\sqrt[n]{x}$ | la radice $n$-esima positiva di un numero reale positivo | @sec:real-roots |
| $[a, b]$ | l'intervallo chiuso da $a$ a $b$ | @sec:nested-intervals |
| $(a, b)$ | l'intervallo aperto da $a$ a $b$ | @sec:nested-intervals |
