---
title: La divisione in più variabili
source: content/A7-commutative-algebra/13-groebner-bases/03-grob-division.md
source_hash: "4f2f0f56"
translator: agent
reviewed_by: ""
---

Fissiamo un ordine monomiale su $P$. L'esempio introduttivo diventa un teorema e un algoritmo.

::: theorem thm:grob-division (Divisione in più variabili)
Sia $f \in P$ e siano $f_1, \dots, f_s$ polinomi non nulli in $P$, con $s \ge 0$. Allora esistono $q_1, \dots, q_s, r \in P$ tali che
$$ f = q_1 f_1 + \dots + q_s f_s + r $$ {#eq:grob-division}
con le proprietà seguenti.

1. nessun termine di $r$ è divisibile per alcuno dei $\mathrm{LM}(f_1), \dots, \mathrm{LM}(f_s)$;
2. $\mathrm{LM}(q_i f_i) \le \mathrm{LM}(f)$ per ogni $i$ con $q_i \ne 0$, e $\mathrm{LM}(r) \le \mathrm{LM}(f)$ se $r \ne 0$.
:::

::: proof
Costruiamo passo per passo dei polinomi $p, q_1, \dots, q_s, r$ con
$$ f = p + q_1 f_1 + \dots + q_s f_s + r . $$ {#eq:grob-invariant}
All'inizio $p = f$ e gli altri sono $0$. Finché $p \ne 0$, eseguiamo un passo.

- Se un certo $\mathrm{LM}(f_i)$ divide $\mathrm{LM}(p)$, prendiamo il primo $i$ di questo tipo e poniamo $t = \mathrm{LT}(p)/\mathrm{LT}(f_i)$. Sostituiamo $p$ con $p - t f_i$ e $q_i$ con $q_i + t$.
- Altrimenti sostituiamo $p$ con $p - \mathrm{LT}(p)$ e $r$ con $r + \mathrm{LT}(p)$.

Entrambi i passi conservano l'@eq:grob-invariant. Nel primo caso, $\mathrm{LT}(t f_i) = \mathrm{LT}(p)$, quindi i termini direttori si annullano. In entrambi i casi il nuovo $p$ è $0$ oppure ha un monomio direttore più piccolo. Per la @prop:grob-well-ordered il procedimento termina, e termina solo con $p = 0$. Questo dà l'@eq:grob-division.

La proprietà 1 vale perché ogni termine che entra in $r$ ha superato il controllo. Per la proprietà 2, si ha sempre $\mathrm{LM}(p) \le \mathrm{LM}(f)$. Quindi ogni termine di $r$ ha un monomio al più $\mathrm{LM}(f)$. Inoltre $q_i f_i$ è una somma di polinomi $t f_i$ con $\mathrm{LM}(t f_i) = \mathrm{LM}(p) \le \mathrm{LM}(f)$ per il $p$ di quel passo.
:::

::: lean thm:grob-division
:::

La procedura nella dimostrazione è l'**algoritmo di divisione in più variabili**. Chiamiamo $q_1, \dots, q_s$ i suoi quozienti e $r$ il suo *resto* nella divisione per l'elenco $f_1, \dots, f_s$. Se $f = 0$, non c'è alcun passo e tutti i quozienti e il resto sono $0$. Per $n = 1$ e $s = 1$ si tratta della divisione usuale.

Come esempio, dividiamo $f = x^3 + 2xy + y$ per $f_1 = x^2 - y$ e $f_2 = xy - 1$ in ordine lessicografico. La @fig:grob-division mostra i quattro passi. Il risultato è
$$ x^3 + 2xy + y = x(x^2 - y) + 3(xy - 1) + (y + 3) . $$ {#eq:grob-division-run}

::: figure fig:grob-division {fig=a7-grob-division width=0.9}
La divisione di $x^3 + 2xy + y$ per $x^2 - y$ e $xy - 1$ in ordine lessicografico. Ogni riga mostra ciò che resta, e la freccia indica dove va il suo termine direttore: nel primo quoziente, nel secondo quoziente o nel resto.
:::

::: algorithm alg:grob-divide (Divisione in più variabili)
Ingressi: un polinomio `f` e un elenco `fs` di polinomi non nulli a coefficienti razionali, ciascuno ordinato con il monomio maggiore per primo secondo l'ordine `o`. Uscita: i quozienti e il resto del @thm:grob-division.

```go file=examples/A7/groebner/groebner.go region=divide
// Divide returns the quotients and the remainder of f on division by fs.
// It tries the divisors in the order of the list, and none of them is 0.
func (o Order) Divide(f Poly, fs []Poly) (q []Poly, r Poly) {
    q = make([]Poly, len(fs))
    for len(f) > 0 {
        lead, i := f[0], 0
        for i < len(fs) && !divides(fs[i][0].E, lead.E) {
            i++
        }
        if i == len(fs) {
            r, f = append(r, lead), f[1:]
            continue
        }
        t := quo(lead, fs[i][0])
        q[i] = append(q[i], t)
        f = o.sub(f, t, fs[i])
    }
    return q, r
}
```
:::

Il resto dipende dall'ordine dei divisori, come mostrano l'@eq:grob-first e l'@eq:grob-second. Non basta nemmeno per decidere l'appartenenza: $x - y$ appartiene a $(xy - 1, y^2 - 1)$ ed è il proprio resto. Vale solo un'implicazione. Se il resto è $0$, allora per l'@eq:grob-division $f$ appartiene a $(f_1, \dots, f_s)$. Anzi, si ha di più: una limitazione sui prodotti.

Una *rappresentazione standard* di $f \ne 0$ mediante elementi non nulli $g_1, \dots, g_s$ è un'equazione $f = h_1 g_1 + \dots + h_s g_s$ con $\mathrm{LM}(h_i g_i) \le \mathrm{LM}(f)$ ogni volta che $h_i \ne 0$. Per $f = 0$ si prendono tutti gli $h_i = 0$. Quindi un resto $0$ dà una rappresentazione standard. Nell'@eq:grob-hidden i prodotti hanno monomio direttore $xy^2 > x$, quindi quella equazione non è una rappresentazione standard di $x - y$.

::: check chk:grob-division
1. Dividi $x^3 + 2xy + y$ per $xy - 1$ e $x^2 - y$, in questo ordine, in ordine lessicografico.
2. Dividi $x^2$ per $x - y$ e $x - z$ in ordine lessicografico, in entrambi gli ordini dell'elenco.
3. Che cosa dice il @thm:grob-division per $s = 0$? E quando un $f_i$ è una costante?
:::
