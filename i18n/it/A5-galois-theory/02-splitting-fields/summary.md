---
title: Riepilogo
source: content/A5-galois-theory/02-splitting-fields/summary.md
source_hash: "75aaece0"
translator: agent
reviewed_by: ""
---

- Un polinomio $f \in K[x]$ di grado $n$ si spezza su $L$ quando è una costante per $n$ fattori lineari su $L$ (@def:splf-splits). Un campo di spezzamento di $f$ è un'estensione su cui $f$ si spezza, generata dalle sue radici (@def:splf-splitting-field).
- La costruzione di Kronecker aggiunge una radice alla volta, come classe in $K_{i-1}[x]/(p)$. Così ogni polinomio ha un campo di spezzamento, di grado al più $n!$ (@thm:splf-existence); il grado divide addirittura $n!$. Un campo di spezzamento è un'estensione finita, e quindi algebrica.
- Su $\mathbb{Q}$: $x^3 - 2$ dà $\mathbb{Q}(\sqrt[3]{2}, \omega)$ di grado 6, $x^4 - 2$ dà $\mathbb{Q}(\sqrt[4]{2}, i)$ di grado 8, $x^p - 1$ dà $\mathbb{Q}(\zeta_p)$ di grado $p - 1$, $x^4 + 1$ dà $\mathbb{Q}(\zeta_8) = \mathbb{Q}(i, \sqrt 2)$ di grado 4, e $x^3 - 3x + 1$ dà $\mathbb{Q}(2\cos\frac{2\pi}{9})$ di grado 3.
- Un isomorfismo $\sigma \colon K \to K'$ si estende a $K(\alpha) \to K'(\alpha')$ esattamente quando $\alpha'$ è una radice di $m_\alpha^\sigma$, in un modo per ciascuna di queste radici (@thm:splf-extension). Per induzione si estende ai campi di spezzamento, in al più $[L : K]$ modi, e in esattamente $[L : K]$ modi quando le radici sono distinte (@thm:splf-uniqueness). Quindi i campi di spezzamento sono unici a meno di isomorfismo.
- Un $K$-automorfismo di $L$ permuta le radici in $L$ di ogni polinomio su $K$, e su un campo di spezzamento è determinato da tale permutazione (@prop:splf-roots-permuted). Per un campo di spezzamento, $\lvert\operatorname{Aut}(L/K)\rvert \le [L : K]$, con uguaglianza per radici distinte (@thm:splf-aut-bound).
- $\operatorname{Aut}(\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}) \cong V_4$, con i cambi di segno, $\operatorname{Aut}(\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}) = 1$, e $\operatorname{Aut}(\mathbb{Q}(\sqrt[3]{2}, \omega)/\mathbb{Q}) \cong S_3$, le simmetrie del triangolo delle radici cubiche (@prop:splf-cbrt2-s3).
- Ogni polinomio simmetrico è un unico polinomio nei polinomi simmetrici elementari $e_1, \dots, e_n$ (@thm:splf-symmetric-fundamental). La dimostrazione elimina il termine direttore con $c\,e_1^{a_1 - a_2}\cdots e_n^{a_n}$. Così un'espressione simmetrica nelle radici di $f \in K[x]$ appartiene a $K$; per esempio $x^3 + y^3 + z^3 = e_1^3 - 3e_1e_2 + 3e_3$.
- Le identità di Newton $p_m - e_1p_{m-1} + \dots + (-1)^m m\,e_m = 0$ danno le somme di potenze a partire dagli $e_k$ e viceversa (@prop:splf-newton-identities).
- Il risultante $\operatorname{Res}(f, g) = a^n\prod g(\alpha_i)$ è 0 esattamente quando $f$ e $g$ hanno una radice comune, ed è il determinante della matrice di Sylvester. $\operatorname{Res}_x(f(x), g(y - x)) = \prod(y - \alpha_i - \beta_j)$ (@prop:splf-resultant-sum), il che dà $y^6 - 6y^4 - 6y^3 + 12y^2 - 36y + 1$ per $\sqrt 2 + \sqrt[3]{3}$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $f^\sigma$ | il polinomio $f$ con $\sigma$ applicata a ogni coefficiente | @sec:splf-extend |
| $\operatorname{Aut}(L/K)$ | il gruppo dei $K$-automorfismi di un'estensione di campi $L/K$ | @sec:splf-automorphisms |
| $e_k$ | il $k$-esimo polinomio simmetrico elementare in $x_1, \dots, x_n$ | @sec:splf-symmetric |
| $p_k$ | la somma di potenze $x_1^k + \dots + x_n^k$ | @sec:splf-symmetric |
| $\operatorname{Res}(f, g)$ | il risultante di due polinomi $f$ e $g$ | @sec:splf-symmetric |
| $S(f, g)$ | la matrice di Sylvester di due polinomi $f$ e $g$ | @sec:splf-symmetric |
