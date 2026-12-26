---
title: Riepilogo
source: content/A7-commutative-algebra/13-groebner-bases/summary.md
source_hash: "418b7251"
translator: agent
reviewed_by: ""
---

- Un ordine monomiale è un ordine totale sui monomi che si conserva con i prodotti e in cui $1$ è il minimo. È un buon ordine (@prop:grob-well-ordered). Lex, grlex e grevlex sono gli esempi principali, e grlex e grevlex coincidono in due variabili ma non in tre.
- La divisione per elementi non nulli $f_1, \dots, f_s$ dà $f = \sum_i q_i f_i + r$, con nessun termine di $r$ divisibile per un $\mathrm{LM}(f_i)$ e con $\mathrm{LM}(q_i f_i) \le \mathrm{LM}(f)$ (@thm:grob-division). In generale $r$ dipende dall'ordine dell'elenco.
- Una base di Gröbner di $I$ è un insieme finito di elementi non nulli di $I$ i cui monomi direttori generano $\operatorname{in}(I)$. Ogni ideale ne ha una, che genera $I$ (@prop:grob-exists).
- Modulo una base di Gröbner il resto è unico (@prop:grob-unique-remainder), e $f \in I$ esattamente quando è $0$ (@cor:grob-membership).
- Generatori non nulli formano una base di Gröbner esattamente quando tutti i loro S-polinomi hanno resto $0$ (@thm:grob-criterion). L'algoritmo di Buchberger aggiunge i resti che non sono $0$ e termina (@thm:grob-algorithm).
- Ogni ideale ha esattamente una base di Gröbner ridotta per ogni ordine (@thm:grob-reduced). Questo stabilisce se due ideali sono uguali.
- Per una base di Gröbner in lex, gli elementi privi di $x_1, \dots, x_l$ formano una base di Gröbner dell'ideale di eliminazione $I_l$ (@thm:grob-elimination). Per la curva dei punti $(t^2, t^3)$ questo dà $y^3 - z^2$.
- I monomi standard danno una base di $P/I$. Se $I$ è omogeneo, $I$ e $\operatorname{in}(I)$ hanno la stessa funzione di Hilbert, per qualsiasi ordine (@prop:grob-macaulay). Per la cubica gobba è $3d + 1$.
- $f$ appartiene a $\operatorname{rad}(I)$ esattamente quando $I$ e $1 - tf$ hanno la base ridotta $\{1\}$ (@prop:grob-radical-membership). L'eliminazione di $t$ da $tI$ e $(1 - t)J$ dà $I \cap J$ (@prop:grob-intersection).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathrm{LT}(f)$ | il termine direttore di un polinomio non nullo $f$, con il suo coefficiente | @sec:grob-orders |
| $\mathrm{LM}(f)$ | il monomio direttore di un polinomio non nullo $f$, con coefficiente 1 | @sec:grob-orders |
| $\mathrm{LC}(f)$ | il coefficiente direttore di un polinomio non nullo $f$ | @sec:grob-orders |
| $\operatorname{in}(I)$ | l'ideale iniziale di un ideale $I$, generato dai monomi direttori dei suoi elementi non nulli | @sec:grob-orders |
| $S(f, g)$ | l'S-polinomio di due polinomi non nulli $f$ e $g$ | @sec:grob-buchberger |
| $I_l$ | l'$l$-esimo ideale di eliminazione di $I$, formato dai suoi elementi privi di $x_1, \dots, x_l$ | @sec:grob-elimination |
