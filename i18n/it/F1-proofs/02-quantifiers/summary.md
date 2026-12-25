---
title: Riepilogo
source: content/F1-proofs/02-quantifiers/summary.md
source_hash: "f5ce862b"
translator: agent
reviewed_by: ""
---

- Un predicato $P(x)$ su un dominio $D$ dà un enunciato $P(a)$ per ogni oggetto $a$ di $D$ (@def:predicate). Il suo insieme di verità è formato dagli oggetti $a$ per cui $P(a)$ è vero, e dipende dal dominio.
- L'enunciato $\forall x \, P(x)$ è vero quando $P(a)$ è vero per ogni $a$ del dominio, e $\exists x \, P(x)$ è vero quando $P(a)$ è vero per almeno un $a$ (@def:universal-quantifier, @def:existential-quantifier). Su un dominio finito sono una lunga «e» e una lunga «o».
- Un quantificatore lega la sua lettera, e una lettera legata può prendere un altro nome. Una condizione diventa l'ipotesi di un'implicazione dopo $\forall$ e una parte di una «e» dopo $\exists$.
- Per dimostrare $\exists x \, P(x)$, dai un testimone. Per dimostrare $\forall x \, P(x)$, prendi un oggetto arbitrario e dimostra $P$ per esso. Un solo controesempio smentisce $\forall x \, P(x)$.
- Regola di scambio: $\neg \forall x \, P(x)$ significa $\exists x \, \neg P(x)$, e $\neg \exists x \, P(x)$ significa $\forall x \, \neg P(x)$ (@prop:negate-forall, @prop:negate-exists). La condizione di un quantificatore resta tale e quale.
- Con quantificatori annidati l'ordine di un $\forall$ e di un $\exists$ conta. $\exists y \, \forall x \, P(x, y)$ implica $\forall x \, \exists y \, P(x, y)$, e il viceversa non vale (@prop:exists-forall-implies-forall-exists).
- Un enunciato annidato è un gioco: lo Scettico sceglie nei $\forall$ e il Sostenitore sceglie nei $\exists$, e l'enunciato è vero quando il Sostenitore ha una regola vincente. La definizione di limite è un gioco di questo tipo con tre mosse.
- $\exists! \, x \, P(x)$ dice che esattamente un oggetto soddisfa $P$ (@def:unique-existence). La sua dimostrazione ha due parti: esistenza e unicità.
- In Lean una dimostrazione di `∀` è una funzione, una dimostrazione di `∃` è una coppia formata da un testimone e una dimostrazione, e `push Not` applica la regola di scambio.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\forall x \, P(x)$ | per ogni $x$, $P(x)$ | @sec:for-all-there-exists |
| $\exists x \, P(x)$ | esiste un $x$ tale che $P(x)$ | @sec:for-all-there-exists |
| $\exists! \, x \, P(x)$ | esiste esattamente un $x$ tale che $P(x)$ | @sec:unique-existence |
| `∀ ∃ ∃!` | i quantificatori in Lean | @sec:quantifiers-in-lean |
