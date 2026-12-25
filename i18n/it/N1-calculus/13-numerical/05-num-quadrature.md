---
title: La regola dei trapezi e la regola di Simpson
source: content/N1-calculus/13-numerical/05-num-quadrature.md
source_hash: "1c9c65fe"
translator: agent
reviewed_by: ""
---

Per la maggior parte degli integrali non c'è una formula esplicita. Una somma di Riemann (@def:riemann-integral) dà un numero a partire da un numero finito di valori di $f$, ma converge lentamente. Per $\int_1^2 dx/x = \ln 2$ la somma di Riemann a sinistra con $n$ parti uguali ha errore $2.5 \cdot 10^{-3}$ per $n = 100$ e $2.5 \cdot 10^{-4}$ per $n = 1000$: una cifra decimale in più costa dieci volte più valori.

In questa sezione $[a, b]$ è diviso in $n$ pannelli di larghezza uguale $h = (b - a)/n$, con nodi $x_k = a + kh$ e valori $f_k = f(x_k)$ per $k = 0, \ldots, n$.

::: definition def:trapezoidal-rule (Regola dei trapezi)
La **regola dei trapezi** con $n$ pannelli è
$$ T_n(f) = h \Bigl( \frac{f_0}{2} + f_1 + f_2 + \cdots + f_{n-1} + \frac{f_n}{2} \Bigr) . $$ {#eq:num-trapezoid}
:::

Su ogni pannello la regola sostituisce $f$ con una corda, e l'area sotto la corda è il trapezio $h(f_{k-1} + f_k)/2$. Per $f(x) = 1/x$ su $[1, 2]$,
$$ T_2 = \frac12 \Bigl( \frac12 + \frac23 + \frac14 \Bigr) = \frac{17}{24} = 0.70833 , \qquad T_4 = \frac{1171}{1680} = 0.69702 , $$
e $\ln 2 = 0.69315$. Tutti e due sono troppo grandi, e la @fig:num-trapezoid mostra il motivo: il grafico di $1/x$ è convesso, quindi ogni corda sta sopra di esso.

::: figure fig:num-trapezoid {fig=n1-trapezoid width=0.9}
La regola dei trapezi per $\int_1^2 dx/x$. (a) $T_2 = 17/24$. (b) $T_4 = 1171/1680$. Le corde stanno sopra il grafico convesso, quindi entrambe le somme sono maggiori di $\ln 2$. (c) Il peso $w(t) = (t - c)(t - d)/2$ del @lem:num-trapezoid-panel su un singolo pannello $[c, d]$: vale 0 agli estremi ed è negativo tra i due.
:::

La **regola del punto medio** usa il valore di $f$ nel punto medio di ogni pannello invece dei valori ai due estremi,
$$ M_n(f) = h \sum_{k=1}^n f\bigl(a + (k - \tfrac12) h\bigr) , $$
e l'@exr:num-midpoint mostra che per una $f$ convessa questa regola sta sotto l'integrale, mentre $T_n$ sta sopra.

L'errore su un singolo pannello ha una formula esatta.

::: lemma lem:num-trapezoid-panel (L'errore su un singolo pannello)
Sia $f''$ continua su $[c, d]$, poni $h = d - c$ e $w(t) = (t - c)(t - d)/2$. Allora
$$ \int_c^d f(t)\,dt - \frac{h}{2} \bigl( f(c) + f(d) \bigr) = \int_c^d w(t) f''(t)\,dt , \qquad \int_c^d w(t)\,dt = -\frac{h^3}{12} . $$
:::

::: proof
Il peso soddisfa $w(c) = w(d) = 0$, $w'(t) = t - (c + d)/2$ e $w'' = 1$. Due integrazioni per parti (@thm:integration-by-parts) danno
$$ \int_c^d w f'' = \bigl[ w f' \bigr]_c^d - \int_c^d w' f' = -\bigl[ w' f \bigr]_c^d + \int_c^d f = -\frac{h}{2} \bigl( f(d) + f(c) \bigr) + \int_c^d f , $$
poiché $w'(d) = h/2$ e $w'(c) = -h/2$. Per la seconda formula, poniamo $t = c + sh$: $\int_c^d w = \tfrac{h^3}{2} \int_0^1 s(s - 1)\,ds = -\tfrac{h^3}{12}$.
:::

::: lean lem:num-trapezoid-panel
:::

::: theorem thm:trapezoidal-error (Errore della regola dei trapezi)
Sia $f''$ continua su $[a, b]$ con $\lvert f''(x) \rvert \le M_2$ per ogni $x$. Allora
$$ \Bigl\lvert T_n(f) - \int_a^b f \Bigr\rvert \le \frac{(b - a) h^2}{12} M_2 . $$ {#eq:num-trapezoid-error}
Se $f'' \ge 0$ su $[a, b]$, allora $T_n(f) \ge \int_a^b f$.
:::

::: proof
Applichiamo il @lem:num-trapezoid-panel a ogni pannello e sommiamo. Su ogni pannello $w \le 0$, quindi $\lvert \int w f'' \rvert \le M_2 \int \lvert w \rvert = M_2 h^3/12$ per il @thm:integral-properties. Gli $n$ pannelli danno $n M_2 h^3/12 = (b - a) h^2 M_2/12$. Se $f'' \ge 0$, ogni $\int w f''$ è al massimo 0, quindi l'integrale è al massimo $T_n(f)$.
:::

L'errore è dell'ordine di $h^2$. Per $1/x$ su $[1, 2]$ si ha $f''(x) = 2/x^3 \le 2$, quindi la stima è $h^2/6$, e $n \ge 409$ pannelli la rendono minore di $10^{-6}$.

::: algorithm alg:trapezoid (Regola dei trapezi)
1. dati $f$, un intervallo $[a, b]$ e un numero $n \ge 1$ di pannelli
2. poni $h = (b - a)/n$ e $s = (f(a) + f(b))/2$
3. per $k = 1, \ldots, n - 1$
4. | aggiungi $f(a + kh)$ a $s$
5. restituisci $h s$
:::

Una parabola passante per tre punti fa meglio di una corda. Sul pannello doppio $[c - h, c + h]$, sia $q$ il polinomio di grado al massimo 2 che coincide con $f$ in $c - h$, $c$ e $c + h$. Un calcolo breve (@exr:num-exactness) dà
$$ \int_{c-h}^{c+h} q(t)\,dt = \frac{h}{3} \bigl( f(c - h) + 4 f(c) + f(c + h) \bigr) . $$ {#eq:num-simpson-panel}
Il membro di destra è esatto anche per $f(t) = (t - c)^3$: entrambi i membri valgono 0, poiché la funzione è dispari rispetto a $c$. Quindi la formula è esatta per tutti i polinomi di grado al massimo 3. Sommando sui pannelli doppi si ottiene la regola successiva.

::: definition def:simpson-rule (Regola di Simpson)
Per un numero pari $n$ di pannelli, la **regola di Simpson** è
$$ S_n(f) = \frac{h}{3} \bigl( f_0 + 4 f_1 + 2 f_2 + 4 f_3 + \cdots + 2 f_{n-2} + 4 f_{n-1} + f_n \bigr) , $$ {#eq:num-simpson}
con peso 4 nei nodi dispari e peso 2 nei nodi pari interni a $(a, b)$.
:::

Per $1/x$ su $[1, 2]$ con $n = 2$ e $h = \tfrac12$, $S_2 = \tfrac16 (1 + \tfrac83 + \tfrac12) = \tfrac{25}{36} = 0.69444$, con errore $1.3 \cdot 10^{-3}$ a partire da tre valori di $f$. La @fig:num-simpson disegna le parabole su un intervallo più lungo.

::: figure fig:num-simpson {fig=n1-simpson-parabolas width=0.85}
La regola di Simpson per $\int_{1/2}^{5/2} dx/x = \ln 5 = 1.6094$. (a) Una parabola per tre punti del grafico; si discosta dal grafico fino a $0.24$, e $S_2 = 76/45 = 1.6889$. (b) Due parabole; si discostano dal grafico meno di $0.1$, e $S_4 = 1.6222$.
:::

::: theorem thm:simpson-error (Errore della regola di Simpson)
Sia $f$ quattro volte derivabile su $[a, b]$, con $\lvert f^{(4)}(x) \rvert \le M_4$ per ogni $x$, e sia $n$ pari. Allora
$$ \Bigl\lvert S_n(f) - \int_a^b f \Bigr\rvert \le \frac{(b - a) h^4}{180} M_4 . $$ {#eq:num-simpson-error}
:::

::: proof
Prendiamo un solo pannello doppio $[c - h, c + h]$ e per $0 \le t \le h$ poniamo
$$ G(t) = \int_{c-t}^{c+t} f - \frac{t}{3} \bigl( f(c - t) + 4 f(c) + f(c + t) \bigr) . $$
Allora $G(h)$ è l'errore dell'@eq:num-simpson-panel. Derivando tre volte, con il @thm:ftc-first per l'integrale, danno $G(0) = G'(0) = G''(0) = 0$ e
$$ G'''(t) = -\frac{t}{3} \bigl( f'''(c + t) - f'''(c - t) \bigr) . $$
Per il @thm:mean-value, $\lvert f'''(c + t) - f'''(c - t) \rvert \le 2t M_4$, quindi $\lvert G'''(t) \rvert \le \tfrac23 t^2 M_4$. Poiché $f'''$ è derivabile, $G'''$ è continua, e il @thm:ftc-second dà $G''(t) = \int_0^t G'''$, quindi $\lvert G''(t) \rvert \le \tfrac29 t^3 M_4$. Altre due integrazioni danno $\lvert G'(t) \rvert \le \tfrac1{18} t^4 M_4$ e $\lvert G(t) \rvert \le \tfrac1{90} t^5 M_4$. Gli $n/2$ pannelli doppi danno al massimo $\tfrac{n}{2} \cdot \tfrac{h^5}{90} M_4 = \tfrac{(b - a) h^4}{180} M_4$.
:::

Per $1/x$ su $[1, 2]$, $f^{(4)}(x) = 24/x^5 \le 24$, e la stima è $2h^4/15$. Già $n = 20$ la rende minore di $10^{-6}$, contro 409 pannelli per la regola dei trapezi. L'@exr:num-simpson-sharp mostra che la costante $\tfrac1{180}$ non può essere ridotta.

::: algorithm alg:simpson (Regola di Simpson)
1. dati $f$, un intervallo $[a, b]$ e un numero pari $n \ge 2$ di pannelli
2. poni $h = (b - a)/n$ e $s = f(a) + f(b)$
3. per $k = 1, \ldots, n - 1$
4. | aggiungi $4 f(a + kh)$ a $s$ se $k$ è dispari, e $2 f(a + kh)$ se $k$ è pari
5. restituisci $h s/3$
:::

La funzione Go per la regola dei trapezi segue l'algoritmo.

```go file=examples/N1/quadrature/quadrature.go region=trapezoid
h := (b - a) / float64(n)
s := (f(a) + f(b)) / 2
for k := 1; k < n; k++ {
    s += f(a + float64(k)*h)
}
return h * s
```

Per $\int_1^2 dx/x$ il test stampa $n$, poi $T_n$ e il suo errore, poi $S_n$ e il suo errore:

```text
n=2  0.7083333333  1.5e-02  0.6944444444  1.3e-03
n=4  0.6970238095  3.9e-03  0.6932539683  1.1e-04
n=8  0.6941218504  9.7e-04  0.6931545307  7.4e-06
n=16  0.6933912022  2.4e-04  0.6931476528  4.7e-07
n=32  0.6932082083  6.1e-05  0.6931472103  3.0e-08
```

Gli errori diminuiscono per fattori di circa 4 e 16 a ogni riga, come mostra la @fig:num-quadrature-errors.

::: figure fig:num-quadrature-errors {fig=n1-quadrature-errors width=0.7}
Gli errori di $T_n$ e $S_n$ per $\int_1^2 dx/x$, su scala logaritmica, per $n$ da 1 a 128. Le linee tratteggiate sono le stime $h^2/6$ del @thm:trapezoidal-error e $2h^4/15$ del @thm:simpson-error. Ogni raddoppio di $n$ divide l'errore dei trapezi per circa 4 e l'errore di Simpson per circa 16.
:::

::: pitfall pit:num-smoothness (Le stime dell'errore hanno bisogno delle derivate)
Gli ordini $h^2$ e $h^4$ vengono dalle stime su $f''$ e $f^{(4)}$. Per $\int_0^1 \sqrt x\,dx = \tfrac23$ le derivate non sono limitate vicino a 0. Gli errori di $T_n$ per $n = 4, 16, 64$ sono $-2.3 \cdot 10^{-2}$, $-3.1 \cdot 10^{-3}$, $-4.0 \cdot 10^{-4}$, e quelli di $S_n$ diminuiscono nello stesso modo: l'ordine è $h^{1.5}$ per entrambe le regole. Una sostituzione come $x = s^2$ spesso elimina il problema.
:::

::: check chk:num-quadrature
1. Calcola $T_2$ e $S_2$ per $\int_0^2 x^3\,dx = 4$. Quale dei due è esatto, e perché?
2. Quanti pannelli richiede l'@eq:num-trapezoid-error per calcolare $\int_0^1 e^{-x^2}\,dx$ con un errore minore di $10^{-4}$? Usa $\lvert f'' \rvert \le 2$ su $[0, 1]$.
3. È vero che $T_n(f) \ge \int_a^b f$ per $f(x) = \sin x$ su $[0, \pi]$?
:::
