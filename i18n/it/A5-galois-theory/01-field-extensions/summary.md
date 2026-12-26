---
title: Riepilogo
source: content/A5-galois-theory/01-field-extensions/summary.md
source_hash: "bffd43b6"
translator: agent
reviewed_by: ""
---

- Un'estensione di campi $L/K$ è un campo $L$ dotato di un sottocampo $K$ (@def:fext-extension). Allora $L$ è uno spazio vettoriale su $K$ e la sua dimensione è il grado $[L : K]$. L'estensione è finita quando lo è il grado. I campi intermedi formano il reticolo dei campi intermedi; $\mathbb{Q}(\sqrt 2, \sqrt 3)$ ne ha cinque.
- $K(S)$ è il più piccolo sottocampo di $L$ che contiene $K$ e $S$ (@def:fext-adjoin). È semplice quando $S$ è formato da un solo elemento. $\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2 + \sqrt 3)$ (@prop:fext-sqrt2-sqrt3).
- Un elemento $\alpha$ è algebrico su $K$ quando è radice di un polinomio non nullo a coefficienti in $K$, e trascendente in caso contrario (@def:fext-algebraic). Il suo polinomio minimo $m_\alpha$ è il generatore monico del kernel dell'applicazione $f \mapsto f(\alpha)$ ed è irriducibile.
- $K(\alpha) \cong K[x]/(m_\alpha)$, con base $1, \alpha, \dots, \alpha^{n-1}$, quindi $[K(\alpha) : K] = \deg m_\alpha$ (@thm:fext-simple-structure, @thm:fext-degree-minpoly). Per un $\alpha$ trascendente, $K(\alpha)$ è una copia del campo delle funzioni razionali.
- I prodotti in $K(\alpha)$ sono prodotti modulo $m_\alpha$ e gli inversi si ottengono con l'algoritmo di Euclide esteso: $1/(1 + \sqrt[3]{2} + \sqrt[3]{4}) = \sqrt[3]{2} - 1$.
- La moltiplicazione per $\alpha$ è un'applicazione lineare il cui polinomio minimo è $m_\alpha$; su $K(\alpha)$ la sua matrice è la matrice compagna di $m_\alpha$. Il suo determinante e la sua traccia sono rispettivamente la norma e la traccia (@def:fext-norm-trace). La norma è moltiplicativa e $N(1 + \sqrt[3]{2}) = 3$.
- La legge della torre $[L : K] = [L : E][E : K]$ dà una condizione di divisibilità sui gradi. Quindi $[\mathbb{Q}(\sqrt[3]{2}, \omega) : \mathbb{Q}] = 6$ e $\sqrt 2 + \sqrt[3]{3}$ ha grado 6. Il composto $EF$ soddisfa $[EF : F] \le [E : K]$ e $[EF : K] = [E : K][F : K]$ quando questi gradi sono coprimi (@prop:fext-compositum-degree).
- Un'estensione finita è algebrica (@thm:fext-finite-algebraic). Il polinomio minimo è la prima dipendenza lineare tra le potenze. Gli elementi algebrici formano un sottocampo (@thm:fext-algebraic-subfield), quindi i numeri algebrici formano un campo $\overline{\mathbb{Q}}$, che è algebrico ma non finito su $\mathbb{Q}$. Algebrico su algebrico è algebrico (@thm:fext-algebraic-tower).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $L/K$ | un'estensione di campi: un campo $L$ dotato di un sottocampo $K$ | @sec:fext-extensions |
| $[L : K]$ | il grado di $L$ su $K$, la dimensione di $L$ come spazio su $K$ | @sec:fext-extensions |
| $K(S)$, $K(\alpha)$ | il più piccolo sottocampo di $L$ che contiene $K$ e $S$, oppure $K$ e $\alpha$ | @sec:fext-adjoin |
| $m_\alpha$, $m_{\alpha, K}$ | il polinomio minimo di un elemento $\alpha$ su $K$ | @sec:fext-algebraic |
| $\mu_\beta$ | l'applicazione lineare $x \mapsto \beta x$ di $L$ su $K$ | @sec:fext-compute |
| $N_{L/K}(\beta)$ | la norma di $\beta$, il determinante della moltiplicazione per $\beta$ | @sec:fext-compute |
| $\operatorname{Tr}_{L/K}(\beta)$ | la traccia di $\beta$, la traccia della moltiplicazione per $\beta$ | @sec:fext-compute |
| $EF$ | il composto di due sottocampi $E$ e $F$ di un campo | @sec:fext-tower |
| $\overline{\mathbb{Q}}$ | il campo dei numeri algebrici in $\mathbb{C}$ | @sec:fext-finite-algebraic |
