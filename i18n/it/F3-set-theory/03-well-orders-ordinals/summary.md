---
title: Riepilogo
source: content/F3-set-theory/03-well-orders-ordinals/summary.md
source_hash: "39ae7053"
translator: agent
reviewed_by: ""
---

- Un buon ordinamento è un ordine lineare stretto in cui ogni sottoinsieme non vuoto ha un elemento minimo (@def:wo-well-order). Gli ordini lineari finiti, $\mathbb{N}$, $\mathbb{N}$ con un punto dopo di esso e i prodotti lessicografici di buoni ordinamenti (@prop:wo-lex-product) sono buoni ordinamenti. $\mathbb{Z}$ e i razionali in $[0, 1]$ non lo sono (@ex:wo-not-well). Un buon ordinamento non ammette successioni decrescenti infinite (@prop:wo-basic-facts).
- @alg:wo-check stabilisce se una relazione finita è un buon ordinamento prendendo gli elementi minimi, un giro alla volta.
- Un isomorfismo di ordini è una biiezione crescente (@def:wo-isomorphism). Un segmento iniziale proprio di un buon ordinamento $W$ è un segmento $W_a$ al di sotto di un punto (@def:wo-initial-segment, @prop:wo-segments-are-wa).
- un'applicazione crescente di un buon ordinamento in sé stesso soddisfa $f(x) \ge x$ (@lem:wo-increasing). Quindi nessun buon ordinamento è isomorfo a un sottoinsieme di uno dei suoi segmenti (@prop:wo-no-segment-iso) e un isomorfismo tra buoni ordinamenti è unico (@prop:wo-iso-unique).
- Tra due buoni ordinamenti, uno è isomorfo all'altro o a un segmento dell'altro, e vale esattamente uno dei due casi (@thm:wo-comparison). La dimostrazione scrive la coppia come l'insieme delle coppie $(a, b)$ con $A_a \cong B_b$. L'@alg:wo-compare fa questo per ordini finiti.
- Un ordinale è un insieme transitivo ben ordinato da $\in$ (@def:wo-ordinal). Ogni elemento di un ordinale è un ordinale, il segmento che esso determina (@prop:wo-ordinal-elements). Gli ordinali sono ordinati linearmente da $\in$, che è l'inclusione propria (@prop:wo-ordinal-trichotomy). Ogni insieme non vuoto di ordinali ha un elemento minimo, e ogni insieme di ordinali ha un estremo superiore, la sua unione (@prop:wo-sup).
- Ogni buon ordinamento è isomorfo a esattamente un ordinale, il suo tipo d'ordine, per rimpiazzamento (@thm:wo-ordinal-type, @def:wo-order-type).
- Il successore di $\alpha$ è $\alpha \cup \{\alpha\}$ (@def:wo-successor). Ogni ordinale è $0$, un successore o un limite (@def:wo-limit, @prop:wo-three-kinds). Il minimo limite è $\omega$.
- Non esiste un insieme di tutti gli ordinali (@thm:wo-burali-forti), e una classe di ordinali è un insieme esattamente quando è limitata (@prop:wo-bounded).
- Ogni ordine lineare numerabile si immerge in $\mathbb{Q}$ (@thm:wo-countable-in-q). Gli ordinali $\omega^2$, $\omega^n$ e $\omega^\omega$ sono insiemi di razionali con una regola semplice. Gli ordinali numerabili formano l'ordinale $\omega_1$, il più piccolo ordinale non numerabile.
- In Mathlib, `IsWellOrder` è un buon ordinamento, `Ordinal.type` e `Ordinal.typein` danno i tipi d'ordine, `ZFSet.IsOrdinal` è la definizione di von Neumann e `not_small_ordinal` è il paradosso di Burali-Forti.
