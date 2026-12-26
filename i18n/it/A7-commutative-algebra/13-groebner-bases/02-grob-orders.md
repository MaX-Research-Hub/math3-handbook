---
title: Ordini monomiali
source: content/A7-commutative-algebra/13-groebner-bases/02-grob-orders.md
source_hash: "cf6a1df3"
translator: agent
reviewed_by: ""
---

Per dividere bisogna sapere quale termine viene prima. In più variabili c'è una scelta.

::: definition def:grob-monomial-order (Ordine monomiale)
Un **ordine monomiale** su $P$ è un ordine totale sui monomi di $P$ con due proprietà.

1. Se $x^\alpha > x^\beta$, allora $x^\alpha x^\gamma > x^\beta x^\gamma$ per ogni monomio $x^\gamma$.
2. $x^\alpha \ge 1$ per ogni monomio $x^\alpha$.
:::

::: lean def:grob-monomial-order
:::

Se $x^\beta$ divide $x^\alpha$, allora $x^\alpha \ge x^\beta$: basta moltiplicare $x^{\alpha - \beta} \ge 1$ per $x^\beta$. Per $n = 1$ esiste un solo ordine monomiale, $1 < x < x^2 < \cdots$. Per $n \ge 2$ ne usiamo tre. Sia $\alpha \ne \beta$ e sia $|\alpha| = \alpha_1 + \dots + \alpha_n$ il grado di $x^\alpha$.

- *Ordine lessicografico* (lex): $x^\alpha > x^\beta$ quando la prima componente non nulla di $\alpha - \beta$ è positiva. Questo è l'ordine di A4, Capitolo 11.
- *Ordine lessicografico graduato* (grlex): $x^\alpha > x^\beta$ quando $|\alpha| > |\beta|$, oppure $|\alpha| = |\beta|$ e $x^\alpha > x^\beta$ in lex.
- *Ordine lessicografico inverso graduato* (grevlex): $x^\alpha > x^\beta$ quando $|\alpha| > |\beta|$, oppure $|\alpha| = |\beta|$ e l'ultima componente non nulla di $\alpha - \beta$ è negativa.

Ogni regola guarda solo $\alpha - \beta$ e il segno di un numero, che cambia con il segno di $\alpha - \beta$. La relazione è transitiva, perché l'insieme dei $\alpha - \beta$ con $x^\alpha > x^\beta$ è chiuso rispetto all'addizione. Per vedere questo in lex, siano $u$ e $v$ elementi dell'insieme. La prima componente non nulla di $u + v$ si trova nella posizione minore tra le due in cui $u$ e $v$ hanno la loro, ed è positiva. Per grlex e grevlex i gradi si sommano. Se entrambi i gradi sono $0$, grlex coincide con lex. In grevlex l'ultima componente non nulla di $u + v$ si trova allora nella posizione maggiore tra le due, ed è negativa. La proprietà 1 vale perché $\gamma$ si semplifica, e la proprietà 2 perché $\alpha - 0$ non ha componenti negative. In tutti e tre gli ordini, $x_1 > x_2 > \dots > x_n$.

In lex, $x > y^{100}$. Un ordine graduato confronta prima i gradi, quindi lì $y^{100} > x$. In due variabili grlex e grevlex coincidono: a parità di grado le componenti di $\alpha - \beta$ sono $a, -a$, ed entrambe le regole chiedono se $a > 0$. Da tre variabili in poi sono diversi. In grlex $xz > y^2$, poiché $xz$ ha la potenza maggiore di $x$. In grevlex $y^2 > xz$, poiché $y^2$ ha la potenza minore di $z$. Lo si vede nella @fig:grob-orders.

::: figure fig:grob-orders {fig=a7-grob-orders width=0.95}
Il monomio $x^ay^b$ è rappresentato in $(a, b)$ in (a) e (b), e i numeri partono dal monomio più piccolo. (a) Lex sui dieci monomi di grado al più $3$ in $x$ e $y$. (b) Grlex sugli stessi monomi, che lì coincide con grevlex. (c) e (d) I sei monomi di grado $2$ in $x, y, z$, in grlex e in grevlex. In evidenza $xz$ e $y^2$, che si scambiano di posto.
:::

::: proposition prop:grob-well-ordered (Un ordine monomiale è un buon ordine)
Fissiamo un ordine monomiale su $P$. Ogni insieme non vuoto di monomi ha un elemento minimo. Quindi non esiste una successione infinita $x^{\alpha(1)} > x^{\alpha(2)} > \cdots$.
:::

::: proof
Sia $M$ un insieme non vuoto di monomi. Per il lemma di Dickson (@thm:noeth-dickson), un numero finito di elementi $m_1, \dots, m_s$ di $M$ genera l'ideale $(M)$. Ogni $m \in M$ è multiplo di un certo $m_i$ (@lem:noeth-monomial-membership), quindi $m \ge m_i$. Il minore tra $m_1, \dots, m_s$ è dunque l'elemento minimo di $M$. I termini di una successione infinita decrescente formerebbero un insieme senza elemento minimo.
:::

::: lean prop:grob-well-ordered
:::

In lex su $k[x, y]$ ci sono infiniti monomi minori di $x$, cioè tutte le potenze di $y$. La proposizione dice comunque che ogni successione decrescente termina, ma non dà una limitazione per il numero di passi. La proprietà 2 è necessaria: se $1 > x$, allora $1 > x > x^2 > \cdots$ non finisce mai.

## Termini direttori

::: definition def:grob-leading-term (Termine direttore)
Fissiamo un ordine monomiale e sia $f \in P$ non nullo. Il **termine direttore di un polinomio** $f$ è il suo termine con il monomio più grande. Lo scriviamo $\mathrm{LT}(f) = \mathrm{LC}(f)\,\mathrm{LM}(f)$, dove il *monomio direttore* $\mathrm{LM}(f)$ ha coefficiente $1$ e il *coefficiente direttore* $\mathrm{LC}(f) \in k$ non è nullo.
:::

::: lean def:grob-leading-term
:::

Quindi $\mathrm{LT}(f)$ comprende il coefficiente. Il polinomio nullo non ha termine direttore. Per $f = 2xz - 3y^2$ il termine direttore è $2xz$ in lex e grlex, e $-3y^2$ in grevlex.

Per $f, g$ non nulli la proprietà 1 dà $\mathrm{LT}(fg) = \mathrm{LT}(f)\,\mathrm{LT}(g)$: il prodotto dei monomi più grandi è maggiore di ogni altro prodotto. Se $f + g \ne 0$, allora $\mathrm{LM}(f + g)$ è al più il maggiore tra $\mathrm{LM}(f)$ e $\mathrm{LM}(g)$. È minore esattamente quando i termini direttori si annullano.

::: definition def:grob-initial-ideal (Ideale iniziale)
Fissiamo un ordine monomiale e sia $I$ un ideale di $P$. L'**ideale iniziale** $\operatorname{in}(I)$ è l'ideale monomiale generato dai monomi $\mathrm{LM}(f)$ con $f \in I$ non nullo.
:::

::: lean def:grob-initial-ideal
:::

In A4 l'ideale iniziale in lex si indica con $\mathrm{LM}(I)$. L'ideale iniziale dipende dall'ordine. Abbiamo $\operatorname{in}((0)) = (0)$, e $\operatorname{in}(I) = P$ esattamente quando $I = P$. Ogni monomio $m \in \operatorname{in}(I)$ è il monomio direttore di un elemento di $I$. Infatti un certo $\mathrm{LM}(f)$ divide $m$, e $m = \mathrm{LM}((m/\mathrm{LM}(f))\, f)$.

I monomi direttori dei generatori possono non generare $\operatorname{in}(I)$. Per $I = (xy - 1, y^2 - 1)$ il monomio $x$ appartiene a $\operatorname{in}(I)$ per l'@eq:grob-hidden, ma non a $(xy, y^2)$.

::: check chk:grob-orders
1. Scrivi $x^3$, $xyz$, $y^4$, $xz^2$, $y^2z$ dal più grande al più piccolo in lex, grlex e grevlex.
2. Trova $\mathrm{LT}(f)$ per $f = 3x^2z^2 - 5xy^3 + 7x^3$ nei tre ordini.
3. Sui monomi di $k[x, y]$, chiama $x^\alpha$ maggiore di $x^\beta$ quando il suo grado è minore, con lex per decidere tra gradi uguali. Quale proprietà della @def:grob-monomial-order non vale?
:::
