---
title: Riepilogo
source: content/A2-advanced-linear-algebra/02-quotients/summary.md
source_hash: "e254c157"
translator: agent
reviewed_by: ""
---

- Una classe laterale di un sottospazio $W$ è un insieme $v + W$. Due classi laterali sono uguali o disgiunte, e $u + W = v + W$ esattamente quando $u - v \in W$ (@prop:quo-coset-equal). L'insieme delle soluzioni di un sistema risolvibile $Ax = b$ è una classe laterale di $\ker A$.
- Le classi laterali formano lo spazio quoziente $V/W$, con $(u + W) + (v + W) = (u + v) + W$ e $c(v + W) = cv + W$. Queste regole non dipendono dai rappresentanti. L'applicazione quoziente $q(v) = v + W$ è lineare e suriettiva, con nucleo $W$.
- Se una base di $W$ viene estesa a una base di $V$, le classi laterali dei nuovi vettori formano una base di $V/W$. In dimensione finita $\dim V/W = \dim V - \dim W$ (@thm:quo-dimension).
- In $F^n/W$ ogni classe laterale ha una forma normale unica, ottenuta per riduzione rispetto alla base a scala ridotta di $W$ (@alg:quo-normal-form).
- Un'applicazione lineare nulla su $W$ si fattorizza attraverso $V/W$ in un unico modo (@thm:quo-universal). Il primo teorema di isomorfismo: $V/\ker T \cong \operatorname{im} T$. Fornisce di nuovo il teorema del rango.
- Il secondo teorema di isomorfismo: $U/(U \cap W) \cong (U + W)/W$. Il terzo: $(V/U)/(W/U) \cong V/W$ per $U \subseteq W$. I sottospazi di $V/U$ corrispondono ai sottospazi di $V$ che contengono $U$.
- La codimensione di $W$ è $\dim V/W$. Può essere finita anche in dimensione infinita. I multipli di un polinomio $p$ hanno codimensione $\deg p$ in $F[x]$, e il resto è la forma normale.
- Una successione di applicazioni è esatta quando ogni immagine è il nucleo successivo. Ogni successione esatta breve $0 \to U \to V \to W \to 0$ di spazi vettoriali si spezza, quindi $\dim V = \dim U + \dim W$. Per i gruppi abeliani ciò può non valere.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $V/W$ | il quoziente di uno spazio vettoriale per un sottospazio | @sec:quo-quotient-space |
| $\operatorname{codim} W$ | la codimensione di un sottospazio | @sec:quo-codimension |
