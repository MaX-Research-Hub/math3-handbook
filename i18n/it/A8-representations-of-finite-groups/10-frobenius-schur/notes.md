---
title: Note
source: content/A8-representations-of-finite-groups/10-frobenius-schur/notes.md
source_hash: "14dc5852"
translator: agent
reviewed_by: ""
---

## Storia

Frobenius e Schur introdussero l'indicatore nel 1906 [@frobeniusschur1906]. Dimostrarono che la somma di $\chi(g^2)$ sul gruppo è $|G|$, $0$ oppure $-|G|$ per un carattere irriducibile, e che il segno stabilisce se la rappresentazione è equivalente a una reale. Nello stesso articolo contarono le radici quadrate di un elemento con i caratteri, come nel @thm:fsi-square-roots. Nello stesso volume, in un articolo precedente, Schur studiò i campi sui quali una rappresentazione può essere scritta [@schur1906]. Lì introdusse l'indice $m_F(\chi)$ e dimostrò che divide $\chi(1)$.

## Dove porta questo capitolo

Il Capitolo 9 costruisce le rappresentazioni irriducibili di $S_n$ su $\mathbb{Q}$ (@cor:ytab-rational), e il @cor:fsi-symmetric-involutions lo utilizza. Il Capitolo 11 lavora su campi di caratteristica positiva.

In Mathlib [@mathlib2026], `QuaternionGroup n` è il gruppo quaternionico generalizzato di ordine $4n$, con `QuaternionGroup.orderOf_xa` e `QuaternionGroup.xa_sq` per i suoi elementi di ordine $4$, come nell'@exr:fsi-lean-quaternion. Il teorema `Representation.char_dual` afferma che il duale ha il carattere $g \mapsto \chi(g^{-1})$, primo passo della @prop:fsi-self-dual. L'indicatore di Frobenius-Schur e l'indice di Schur non sono ancora in Mathlib.

## Altri libri

[@isaacs1976, Capitolo 4] dimostra il @thm:fsi-indicator e il @thm:fsi-square-roots. [@isaacs1976, Capitolo 10] sviluppa l'indice di Schur su un campo di caratteristica $0$ qualsiasi. [@serre1977, Sezione 13.2] tratta il campo $\mathbb{R}$ e i tre tipi. [@fultonharris1991, Lezione 3] descrive le rappresentazioni reali e quaternioniche con le forme invarianti.
