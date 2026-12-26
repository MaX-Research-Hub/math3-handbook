---
title: Sollevare le radici
source: content/A7-commutative-algebra/08-completion-artin-rees/08-acmp-hensel.md
source_hash: "cbb6a8e5"
translator: agent
reviewed_by: ""
---

La prima sezione risolveva $x^2 = -1$ in $\mathbb{Z}_5$ cifra per cifra. In un anello locale completo questo funziona per ogni radice semplice. Il metodo di Newton $a \mapsto a - f(a)/f'(a)$ raddoppia perfino il numero di cifre corrette a ogni passo.

Sia $f = \sum c_jx^j$ un polinomio a coefficienti in un anello $A$, e sia $f' = \sum jc_jx^{j-1}$ la sua derivata. Il teorema binomiale dà
$$ f(a + h) = f(a) + f'(a)h + g\,h^2 \qquad \text{per } a, h \in A , $$ {#eq:acmp-taylor}
con un elemento $g \in A$ che dipende da $a$ e da $h$. Non serve nessuna divisione per $2$.

::: proposition prop:acmp-hensel (Lemma di Hensel per anelli locali completi)
Sia $A$ un anello locale completo con ideale massimale $\mathfrak{m}$, sia $f \in A[x]$ e sia $a \in A$ tale che
$$ f(a) \in \mathfrak{m} \qquad \text{e} \qquad f'(a) \notin \mathfrak{m} . $$
Allora esiste un unico $b \in A$ con $f(b) = 0$ e $b \equiv a \pmod{\mathfrak{m}}$.
:::

::: proof
Poniamo $a_0 = a$ e $a_{n+1} = a_n - f(a_n)/f'(a_n)$. Dimostriamo per induzione che $a_n \equiv a \pmod{\mathfrak{m}}$ e $f(a_n) \in \mathfrak{m}^{2^n}$. La tesi vale per $n = 0$. Supponiamola vera per un certo $n$. Allora $f'(a_n) \equiv f'(a) \not\equiv 0 \pmod{\mathfrak{m}}$, quindi $f'(a_n)$ è invertibile e $a_{n+1}$ è definito. Il passo $h = -f(a_n)/f'(a_n)$ appartiene a $\mathfrak{m}^{2^n}$. Dunque $a_{n+1} \equiv a \pmod{\mathfrak{m}}$ e per l'@eq:acmp-taylor
$$ f(a_{n+1}) = f(a_n) + f'(a_n)h + gh^2 = gh^2 \in \mathfrak{m}^{2^{n+1}} . $$
Poiché $a_{n+1} - a_n \in \mathfrak{m}^{2^n}$ e $A$ è completo, esiste un $b \in A$ tale che $b \equiv a_n \pmod{\mathfrak{m}^{2^n}}$ per ogni $n$. Allora $f(b) \equiv f(a_n) \equiv 0 \pmod{\mathfrak{m}^{2^n}}$ per ogni $n$, quindi $f(b) \in \bigcap \mathfrak{m}^n = 0$.

Per l'unicità, siano $f(b) = f(b') = 0$ con $b \equiv b' \equiv a \pmod{\mathfrak{m}}$ e poniamo $h = b' - b \in \mathfrak{m}$. Per l'@eq:acmp-taylor, $0 = h(f'(b) + gh)$. Il secondo fattore non sta in $\mathfrak{m}$, quindi è invertibile, e $h = 0$.
:::

::: lean prop:acmp-hensel
:::

Qui $a$ modulo $\mathfrak{m}$ è una radice semplice di $f$ sul campo residuo. Molti testi enunciano il lemma per $f$ monico, ma la dimostrazione non lo usa. Per $\mathbb{Z}_p$ è il classico lemma di Hensel. La condizione $f'(a) \notin \mathfrak{m}$ è essenziale: $x^2 - 5$ ha la radice $0$ modulo $5$, ma nessuna radice in $\mathbb{Z}_5$. Il lemma mostra anche una differenza tra un anello e il suo completamento. In $\mathbb{Z}_{(5)}$ il polinomio $x^2 + 1$ ha la radice semplice $2$ modulo $5$ e nessuna radice.

::: algorithm alg:acmp-newton (Il metodo di Newton modulo $p^n$)
Ingressi: un polinomio $f$ a coefficienti in $\mathbb{Z}$, un primo $p$, un intero $a$ con $f(a) \equiv 0$ e $f'(a) \not\equiv 0 \pmod p$, e $n \ge 1$. Uscita: la radice $b$ di $f$ modulo $p^n$ con $b \equiv a \pmod p$.

1. Poni $e = 1$, il numero di cifre corrette.
2. Finché $e < n$, sostituisci $e$ con $\min(2e, n)$ e $a$ con $a - f(a)f'(a)^{-1} \bmod p^e$.
3. Restituisci $a \bmod p^n$.
:::

```go file=examples/A7/completion/completion.go region=newton
for e := 1; e < n; { // a is a root modulo p^e
    e = min(2*e, n)
    q := new(big.Int).Exp(p, big.NewInt(int64(e)), nil)
    y, d := Eval(f, a, q)
    d.ModInverse(d, q)              // f'(a) is a unit modulo p, so modulo q as well
    a.Sub(a, y.Mul(y, d)).Mod(a, q) // the Newton step a - f(a)/f'(a)
}
```

::: example ex:acmp-newton (Due radici quadrate)
Per $f = x^2 + 1$ e $p = 5$, partiamo da $a = 2$. Il primo passo lavora modulo $25$: $f(2) = 5$ e $f'(2) = 4$ con $4 \cdot 19 = 76 \equiv 1$, quindi $a = 2 - 5 \cdot 19 = -93 \equiv 7$. Il secondo passo lavora modulo $625$: $f(7) = 50$ e $14^{-1} \equiv 134$, quindi $a = 7 - 50 \cdot 134 = -6693 \equiv 182$. Due passi danno quattro cifre, e il terzo ne dà otto (@fig:acmp-newton). Per $f = x^2 - 2$ e $p = 7$ la radice $3$ si solleva in $10$ modulo $7^2$ e in $108$ modulo $7^3$, poiché $108^2 - 2 = 34 \cdot 7^3$.
:::

::: figure fig:acmp-newton {fig=a7-acmp-newton width=0.85}
Il metodo di Newton per $x^2 + 1$ a partire dalla radice $2$ modulo $5$. Ogni riga mostra le cifre in base 5 di $a_n$, con la cifra meno significativa a destra. Le cifre corrette sono evidenziate. Il loro numero raddoppia a ogni passo: $1$, $2$, $4$, $8$.
:::

Il lemma produce nuovi elementi negli anelli completi. In $k[[x]]$ con $2 \neq 0$ in $k$, il polinomio $T^2 - (1 + x)$ ha la radice semplice $1$ modulo $(x)$. Quindi $1 + x$ ha una radice quadrata in $k[[x]]$, come richiede l'@ex:acmp-quotient. In $\mathbb{Z}_p$ il polinomio $x^{p-1} - 1$ ha $p - 1$ radici semplici modulo $p$. Quindi $\mathbb{Z}_p$ contiene $p - 1$ radici diverse di $x^{p-1} - 1$, una per ogni residuo non nullo.

## Il teorema di struttura di Cohen

Quanti anelli locali completi esistono? Cohen dimostrò che gli anelli di serie formali danno tutti quelli noetheriani come quozienti [@cohen1946]. Sia $A$ un anello locale noetheriano completo con ideale massimale $\mathfrak{m}$ e campo residuo $k$, e supponiamo che $\mathfrak{m}$ sia generato da $n$ elementi.

1. Se $A$ contiene un campo, allora $A$ contiene un campo che si manda in modo isomorfo su $k$, e $A \cong k[[x_1, \dots, x_n]]/J$ per un ideale $J$.
2. Se $A$ non contiene un campo, allora $k$ ha caratteristica $p > 0$. Esiste un anello di valutazione discreta completo $W$ con ideale massimale $(p)$ e campo residuo $k$, e $A \cong W[[x_1, \dots, x_n]]/J$ per un ideale $J$.

Un anello di valutazione discreta completo è un dominio locale completo, non un campo, con ideale massimale principale. Per $k = \mathbb{F}_p$ si ha $W = \mathbb{Z}_p$. Il Capitolo 10 studia gli anelli di valutazione discreta, e il Capitolo 11 gli anelli locali regolari. Se $A$ è regolare di dimensione $n$ e contiene un campo, e i generatori scelti sono $n$, allora $J = 0$ e $A \cong k[[x_1, \dots, x_n]]$. L'@exr:acmp-cohen dimostra il punto 1 quando $k$ ha caratteristica $0$. Lì il lemma di Hensel trova il campo dentro $A$. Il caso generale richiede molto di più, e in questo volume non lo dimostriamo.

::: check chk:acmp-hensel
1. Quali tra $2$, $6$ e $11$ sono quadrati in $\mathbb{Z}_5$?
2. Solleva la radice $1$ di $x^3 - 6$ modulo $5$ a una radice modulo $25$.
3. Quante radici ha $x^4 - 1$ in $\mathbb{Z}_5$, e quali sono modulo $5$?
:::
