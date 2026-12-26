---
title: Riepilogo
source: content/A5-galois-theory/10-computing-galois-groups/summary.md
source_hash: "f1a3d0cb"
translator: agent
reviewed_by: ""
---

- Il discriminante di $f = a\prod(x - \alpha_i)$ è $\Delta = a^{2n-2}\delta^2$ con $\delta = \prod_{i<j}(\alpha_i - \alpha_j)$ (@def:cgal-discriminant). Appartiene a $K$ e si calcola dal risultante di $f$ e $f'$, senza le radici (@prop:cgal-cubic-formula, @alg:cgal-discriminant). Per $x^3 + px + q$ è $-4p^3 - 27q^2$.
- Una permutazione $\sigma$ delle radici manda $\delta$ in $\operatorname{sgn}(\sigma)\delta$. Quindi il gruppo di $f$ è contenuto in $A_n$ esattamente quando $\Delta$ è un quadrato in $K$ (@thm:cgal-discriminant-square).
- Un polinomio irriducibile di terzo grado ha gruppo $A_3$ quando $\Delta$ è un quadrato e $S_3$ altrimenti (@thm:cgal-cubic). Il polinomio di terzo grado deve essere irriducibile (@pit:cgal-cubic-reducible).
- I sottogruppi transitivi di $S_4$ sono $S_4$, $A_4$, $D_4$, $C_4$ e $V_4$ (@prop:cgal-transitive-s4). La risolvente cubica ha per radici $\alpha_1\alpha_2 + \alpha_3\alpha_4$ e le sue due coniugate (@def:cgal-resolvent-cubic). Le sue radici razionali e $\Delta$ distinguono i cinque gruppi (@thm:cgal-quartic, @prop:cgal-c4-d4, @alg:cgal-quartic, @ex:cgal-quartic-groups).
- Teorema di Dedekind: se $p \nmid \Delta(f)$, i gradi dei fattori di $f$ modulo $p$ sono le lunghezze dei cicli di un elemento del gruppo (@thm:cgal-dedekind). Gli schemi danno informazioni sul gruppo dal basso, e due schemi spesso impongono $S_n$ (@ex:cgal-quintic-s5). Il polinomio di quarto grado $x^4 + 1$ è riducibile modulo ogni primo (@prop:cgal-x4-plus-1).
- Teorema di Chebotarev: i primi la cui classe di Frobenius è $C$ hanno densità $\lvert C\rvert/\lvert G\rvert$ (@thm:cgal-chebotarev). Quindi ogni tipo di ciclo compare come schema con la densità della sua quota in $G$ (@cor:cgal-frobenius-density). Contare gli schemi modulo molti primi permette di individuare il gruppo.
- La risolvente di $f$ per un polinomio $F$ in $n$ variabili ha come radici i valori di $F$ nelle radici permutate, una per classe laterale dello stabilizzatore $H$ (@def:cgal-resolvent). Una radice razionale semplice colloca il gruppo in un coniugato di $H$ (@prop:cgal-resolvent-root). La risolvente di sesto grado decide se un polinomio irriducibile di quinto grado è risolubile, cioè se il suo gruppo è contenuto in un coniugato di $F_{20}$, quando la sua radice razionale è semplice (@prop:cgal-quintic-f20, @prop:cgal-sextic-resolvent, @ex:cgal-sextic-four).
- Ogni gruppo abeliano finito è il gruppo di Galois di un sottocampo di un campo ciclotomico (@thm:cgal-abelian-inverse). Il teorema di irriducibilità di Hilbert dà $S_n$ per ogni $n$ (@prop:cgal-hilbert-irreducibility). Se ogni gruppo finito si realizzi su $\mathbb{Q}$ è il problema inverso di Galois, ancora aperto.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Delta(f)$, $\Delta$ | il discriminante di $f$ | @sec:cgal-discriminant |
| $\delta$ | il prodotto delle differenze $\alpha_i - \alpha_j$ con $i < j$ | @sec:cgal-discriminant |
| $\theta_1, \theta_2, \theta_3$ | le radici $\alpha_1\alpha_2 + \alpha_3\alpha_4$, $\alpha_1\alpha_3 + \alpha_2\alpha_4$, $\alpha_1\alpha_4 + \alpha_2\alpha_3$ della risolvente cubica | @sec:cgal-quartics |
| $R$ | la risolvente cubica di un polinomio di quarto grado | @sec:cgal-quartics |
| $\tau F$ | il polinomio $F$ con le sue variabili permutate da $\tau$ | @sec:cgal-resolvents |
| $R_F$ | la risolvente di $f$ per $F$ | @sec:cgal-resolvents |
| $F_{20}$ | il gruppo delle applicazioni $k \mapsto ak + b$ di $\mathbb{Z}/5$ | @sec:cgal-resolvents |
