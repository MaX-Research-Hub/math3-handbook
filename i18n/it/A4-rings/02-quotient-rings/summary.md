---
title: Riepilogo
source: content/A4-rings/02-quotient-rings/summary.md
source_hash: "bfd084d7"
translator: agent
reviewed_by: ""
---

- Per un ideale $I$ di $R$, le classi laterali $a + I$ formano l'anello quoziente $R/I$, con $(a + I) + (b + I) = (a + b) + I$ e $(a + I)(b + I) = ab + I$ (@def:rquo-quotient-ring). Il prodotto è ben definito esattamente quando $I$ è un ideale bilatero (@prop:rquo-well-defined). L'applicazione quoziente $R \to R/I$ è suriettiva con nucleo $I$, quindi gli ideali sono esattamente i nuclei.
- Primo teorema di isomorfismo: $R/\ker\varphi \cong \varphi(R)$ (@thm:rquo-first-isomorphism). Quindi $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$, $F[x]/(x - a) \cong F$, $\mathbb{Z}[x]/(x^2 - 2) \cong \mathbb{Z}[\sqrt 2]$ e $\mathbb{Z}[i]/(2 + i) \cong \mathbb{Z}/5$.
- Gli ideali di $R/I$ corrispondono agli ideali di $R$ che contengono $I$ (@thm:rquo-correspondence). Terzo teorema: $(R/I)/(J/I) \cong R/J$. Secondo teorema: $S/(S \cap I) \cong (S + I)/I$ per un sottoanello $S$.
- In un anello commutativo, $P$ è primo esattamente quando $R/P$ è un dominio d'integrità, e $M$ è massimale esattamente quando $R/M$ è un campo (@thm:rquo-prime-maximal). Gli ideali massimali sono primi. Gli ideali primi di $\mathbb{Z}$ sono $(0)$ e gli $(p)$. In $\mathbb{Z}[x]$, $(x)$ è primo ma non massimale, e $(2, x)$ è massimale.
- Ogni ideale proprio è contenuto in un ideale massimale, per il lemma di Zorn (@prop:rquo-maximal-exists). L'anello deve avere un $1$ perché ciò valga. Gli ideali massimali di $C[0, 1]$ sono gli ideali $M_c$ delle funzioni che si annullano in un punto.
- Per $f$ di grado $n$ su un campo $F$, il quoziente $F[x]/(f)$ è un campo esattamente quando $f$ è irriducibile. Contiene $F$, la classe $\alpha$ di $x$ è una radice di $f$, e $1, \alpha, \dots, \alpha^{n-1}$ è una base (@thm:rquo-adjoin-root). Questo fornisce $\mathbb{Q}(\sqrt 2)$, $\mathbb{F}_4$, $\mathbb{F}_8$ e $\mathbb{F}_9$. Gli inversi si ottengono con l'algoritmo di Euclide esteso (@alg:rquo-quotient-field).
- Spazi quoziente, gruppi quoziente e anelli quoziente sono un'unica costruzione, con i medesimi teoremi di isomorfismo. Per un operatore $T$, $F[T] \cong F[x]/(m_T)$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $R/I$ | l'anello quoziente di un anello $R$ modulo un ideale $I$ | @sec:rquo-quotients |
| $a + I$ | la classe di $a$ in $R/I$, la classe laterale dell'ideale $I$ che contiene $a$ | @sec:rquo-quotients |
