---
title: Riepilogo
source: content/A4-rings/01-rings-ideals/summary.md
source_hash: "a62d405b"
translator: agent
reviewed_by: ""
---

- Un anello è un gruppo abeliano $(R, +)$ con una moltiplicazione associativa che ha un'identità $1$ e è distributiva rispetto all'addizione da entrambi i lati (@def:rng-ring). È commutativo quando $ab = ba$. Le regole $0a = 0$, $(-a)b = -(ab)$ e $(-a)(-b) = ab$ seguono dagli assiomi, e $1 = 0$ solo nell'anello nullo.
- Gli esempi principali sono gli anelli dei numeri, $\mathbb{Z}/n$, gli anelli delle matrici $M_n(R)$, gli anelli dei polinomi $R[x]$ e gli anelli delle funzioni. Altri esempi sono $\mathbb{Z}[i]$, $\mathbb{Z}[\sqrt{2}]$, i quaternioni $\mathbb{H}$, l'anello dei sottoinsiemi di un insieme e i prodotti $R \times S$.
- Un elemento invertibile ha un inverso da entrambi i lati, e gli elementi invertibili formano il gruppo $R^{\times}$ (@prop:rng-units-group). Un divisore dello zero è un elemento non nullo $a$ tale che $ab = 0$ o $ba = 0$ per un certo $b \neq 0$, e non è mai un elemento invertibile. In $\mathbb{Z}/n$ ogni elemento non nullo $a$ è invertibile quando $\gcd(a, n) = 1$ ed è un divisore dello zero altrimenti (@prop:rng-zn-unit-or-zero-divisor), e l'algoritmo di Euclide esteso determina l'inverso (@alg:rng-classify).
- Un elemento nilpotente soddisfa $a^m = 0$, e un elemento idempotente soddisfa $e^2 = e$. In $\mathbb{Z}/n$ i nilpotenti sono i multipli del prodotto dei primi di $n$.
- Un campo è un anello commutativo con $1 \neq 0$ i cui elementi non nulli sono tutti invertibili, e un anello a divisione è la versione non commutativa. I quaternioni sono un anello a divisione che non è un campo, e un anello a divisione finito è un campo.
- Un sottoanello contiene $1$ ed è chiuso rispetto alle differenze e ai prodotti (@prop:rng-subring-test). Il centro $Z(R)$ è un sottoanello, e il centro di $M_n(F)$ è l'insieme delle matrici scalari.
- Un omomorfismo di anelli rispetta somme, prodotti e $1$ (@def:rng-homomorphism). Esempi sono la riduzione modulo $n$, la valutazione in un punto, la coniugazione complessa e l'unico omomorfismo da $\mathbb{Z}$. È iniettivo esattamente quando il suo nucleo è $0$, e la sua immagine è un sottoanello.
- Un ideale è un sottogruppo additivo chiuso rispetto alla moltiplicazione per ogni elemento dell'anello su entrambi i lati (@def:rng-ideal). I nuclei degli omomorfismi sono ideali (@thm:rng-kernel-ideal). Un ideale che contiene un elemento invertibile è l'intero anello.
- In un anello commutativo, $(a_1, \dots, a_n)$ è il più piccolo ideale che contiene $a_1, \dots, a_n$, e $(a)$ è un ideale principale. Somme, intersezioni e prodotti di ideali sono ideali, con $IJ \subseteq I \cap J$.
- Ogni ideale di $\mathbb{Z}$ è $n\mathbb{Z}$ (@thm:rng-ideals-of-z), e gli ideali di $\mathbb{Z}/n$ sono gli ideali $(d)$ per i divisori $d$ di $n$ (@alg:rng-ideals). In $\mathbb{Z}$, $(m) + (n) = (\gcd(m, n))$ e $(m) \cap (n) = (\operatorname{lcm}(m, n))$.
- Un anello commutativo con $1 \neq 0$ è un campo esattamente quando i suoi unici ideali sono $0$ e l'anello stesso (@thm:rng-field-ideals). Quindi un omomorfismo da un campo a un anello non nullo è iniettivo. L'anello delle matrici $M_n(F)$ ha solo questi due ideali bilateri, ma possiede altri ideali sinistri, e non è un campo.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{Z}/n$ | l'anello degli interi modulo $n$ | @sec:rng-rings |
| $M_n(R)$ | le matrici $n \times n$ a coefficienti in un anello $R$ | @sec:rng-examples |
| $R[x]$ | i polinomi in $x$ a coefficienti in un anello commutativo $R$ | @sec:rng-examples |
| $\mathbb{Z}[i]$ | i interi gaussiani $a + bi$ con $a$ e $b$ interi | @sec:rng-examples |
| $\mathbb{H}$ | i quaternioni $a + bi + cj + dk$ con $a$, $b$, $c$, $d$ reali | @sec:rng-examples |
| $R^{\times}$ | il gruppo degli elementi invertibili di un anello $R$ | @sec:rng-units |
| $Z(R)$ | il centro di un anello $R$ | @sec:rng-subrings |
| $\ker \varphi$ | il nucleo di un omomorfismo di anelli | @sec:rng-homomorphisms |
| $\operatorname{im} \varphi$ | l'immagine di un omomorfismo di anelli | @sec:rng-homomorphisms |
| $(a)$ | l'ideale principale generato da $a$ | @sec:rng-ideals |
| $(a_1, \dots, a_n)$ | l'ideale generato da $a_1, \dots, a_n$ | @sec:rng-ideals |
