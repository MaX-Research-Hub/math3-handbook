---
title: La derivata totale
source: content/N2-multivariable-calculus/04-total-derivative/03-tot-derivative.md
source_hash: "bef4e80d"
translator: agent
reviewed_by: ""
---

In N1 la derivata di $f$ in $a$ è il numero $f'(a)$ con
$$ f(a + h) = f(a) + f'(a) h + h \, \varepsilon(h) , \qquad \varepsilon(h) \to 0 \quad (h \to 0) , $$
per la @prop:linear-approximation. L'applicazione $h \mapsto f'(a)h$ è lineare e l'errore $h \, \varepsilon(h)$ è piccolo rispetto a $h$. In $\mathbb{R}^n$ manteniamo questa forma. L'incremento $\mathbf{h}$ diventa un vettore, il numero $f'(a)$ diventa un'applicazione lineare e il valore assoluto diventa la norma.

## La definizione

::: definition def:total-derivative (Derivata totale)
Sia $\mathbf{f} \colon U \to \mathbb{R}^m$ e $\mathbf{a} \in U$. L'applicazione $\mathbf{f}$ è differenziabile in $\mathbf{a}$ se esiste un'applicazione lineare $T \colon \mathbb{R}^n \to \mathbb{R}^m$ tale che
$$ \lim_{\mathbf{h} \to \mathbf{0}} \frac{\lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - T\mathbf{h} \rVert}{\lVert \mathbf{h} \rVert} = 0 . $$ {#eq:tot-derivative}
Allora $T$ è la **derivata totale** di $\mathbf{f}$ in $\mathbf{a}$ e scriviamo $D\mathbf{f}(\mathbf{a}) = T$. L'applicazione $\mathbf{f}$ è differenziabile su $U$ se è differenziabile in ogni punto di $U$.
:::

::: lean def:total-derivative
:::

Il limite è un limite di una funzione di $\mathbf{h}$ nel senso della @def:top-function-limit. È preso sugli $\mathbf{h} \ne \mathbf{0}$ tali che $\mathbf{a} + \mathbf{h} \in U$, e questi $\mathbf{h}$ riempiono una palla piccola attorno a $\mathbf{0}$ privata del centro. Come in N1, l'@eq:tot-derivative dice che
$$ \mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{f}(\mathbf{a}) + D\mathbf{f}(\mathbf{a})\mathbf{h} + \lVert \mathbf{h} \rVert \, \boldsymbol{\varepsilon}(\mathbf{h}) , \qquad \boldsymbol{\varepsilon}(\mathbf{h}) \to \mathbf{0} \quad (\mathbf{h} \to \mathbf{0}) , $$ {#eq:tot-remainder}
dove $\boldsymbol{\varepsilon}(\mathbf{h})$ è il quoziente dell'errore diviso per $\lVert \mathbf{h} \rVert$ quando $\mathbf{h} \ne \mathbf{0}$ e $\boldsymbol{\varepsilon}(\mathbf{0}) = \mathbf{0}$. La richiesta riguarda tutti gli $\mathbf{h}$ piccoli contemporaneamente. Per ogni $\varepsilon > 0$ deve esistere un $\delta > 0$ che funzioni per tutte le direzioni, come mostra la @fig:tot-linear-approximation-rn. Questo è ciò che le derivate direzionali della @sec:tot-not-enough non forniscono.

::: figure fig:tot-linear-approximation-rn {fig=n2-linear-approximation-rn width=0.8}
L'errore relativo $|f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) - Df(\mathbf{a})\mathbf{h}| / \lVert \mathbf{h} \rVert$ di $f(x, y) = e^x \cos y$ in $\mathbf{a} = (0, 0)$, dove $Df(\mathbf{a})\mathbf{h} = h_1$. Le linee sottili lo mostrano lungo 12 direzioni $\mathbf{h} = r(\cos\theta, \sin\theta)$ in funzione di $r$, e la linea spessa è il valore massimo su tutte le direzioni. Tutte tendono a 0 al tendere di $r$ a 0, con ordine $r$.
:::

::: example ex:tot-derivative-examples (Derivate dalla definizione)
1. Un'applicazione lineare $L \colon \mathbb{R}^n \to \mathbb{R}^m$ soddisfa $L(\mathbf{a} + \mathbf{h}) - L\mathbf{a} - L\mathbf{h} = \mathbf{0}$. Quindi $L$ è differenziabile in ogni punto, con $DL(\mathbf{a}) = L$. L'applicazione $\mathbf{f}(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$ ha $D\mathbf{f}(\mathbf{a}) = A$ per ogni $\mathbf{a}$, e un'applicazione costante ha derivata 0.
2. Sia $f(x, y) = xy$ e $\mathbf{a} = (a, b)$. Allora $f(a + h, b + k) - ab = bh + ak + hk$. Poniamo $T(h, k) = bh + ak$. Poiché $|hk| \le (h^2 + k^2)/2$, l'errore soddisfa
$$ \frac{|hk|}{\lVert (h, k) \rVert} \le \frac{\lVert (h, k) \rVert}{2} \to 0 . $$
Quindi $f$ è differenziabile in $(a, b)$, con $Df(a, b)(h, k) = bh + ak$.
3. Sia $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2 = \mathbf{x} \cdot \mathbf{x}$ su $\mathbb{R}^n$. Allora $f(\mathbf{a} + \mathbf{h}) = \lVert \mathbf{a} \rVert^2 + 2\,\mathbf{a} \cdot \mathbf{h} + \lVert \mathbf{h} \rVert^2$, e l'errore $\lVert \mathbf{h} \rVert^2$ diviso per $\lVert \mathbf{h} \rVert$ tende a 0. Quindi $Df(\mathbf{a})\mathbf{h} = 2\,\mathbf{a} \cdot \mathbf{h}$.
:::

## Unicità e prime conseguenze

::: theorem thm:total-derivative-unique (La derivata totale è unica)
Sia $\mathbf{f} \colon U \to \mathbb{R}^m$ e $\mathbf{a} \in U$. Se le applicazioni lineari $T$ e $S$ soddisfano entrambe l'@eq:tot-derivative, allora $T = S$.
:::

::: proof
Sia $\mathbf{u}$ un vettore unitario. Per $t > 0$ piccolo il punto $\mathbf{a} + t\mathbf{u}$ appartiene a $U$, e $\lVert t\mathbf{u} \rVert = t$. Poniamo $\mathbf{h} = t\mathbf{u}$. Per la disuguaglianza triangolare,
$$ \lVert (T - S)(t\mathbf{u}) \rVert \le \lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - S\mathbf{h} \rVert + \lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - T\mathbf{h} \rVert . $$
Il primo membro è $t \, \lVert (T - S)\mathbf{u} \rVert$, poiché $T - S$ è lineare. Dividiamo per $t = \lVert \mathbf{h} \rVert$ e facciamo $t \to 0$. Entrambi i termini del secondo membro tendono a 0 per l'@eq:tot-derivative, quindi $(T - S)\mathbf{u} = \mathbf{0}$. Ogni vettore non nullo è un multiplo di un vettore unitario, quindi $T - S$ è l'applicazione nulla.
:::

::: lean thm:total-derivative-unique
:::

La dimostrazione usa il fatto che $U$ è aperto: da $\mathbf{a}$ ci si può muovere un po' in ogni direzione $\mathbf{u}$. Il risultato successivo collega la derivata totale alle derivate direzionali.

::: proposition prop:tot-directional-linear (La derivata fornisce le derivate direzionali)
Sia $\mathbf{f}$ differenziabile in $\mathbf{a}$. Allora per ogni $\mathbf{u} \in \mathbb{R}^n$ esiste la derivata direzionale $D_{\mathbf{u}} \mathbf{f}(\mathbf{a})$ e
$$ D_{\mathbf{u}} \mathbf{f}(\mathbf{a}) = D\mathbf{f}(\mathbf{a})\mathbf{u} . $$ {#eq:tot-directional-linear}
In particolare $\partial_i \mathbf{f}(\mathbf{a}) = D\mathbf{f}(\mathbf{a})\mathbf{e}_i$, e l'applicazione $\mathbf{u} \mapsto D_{\mathbf{u}} \mathbf{f}(\mathbf{a})$ è lineare.
:::

::: proof
Per $\mathbf{u} = \mathbf{0}$ entrambi i membri sono $\mathbf{0}$. Sia $\mathbf{u} \ne \mathbf{0}$ e poniamo $\mathbf{h} = t\mathbf{u}$ con $t \ne 0$ piccolo. Per linearità $D\mathbf{f}(\mathbf{a})(t\mathbf{u}) = t \, D\mathbf{f}(\mathbf{a})\mathbf{u}$, quindi
$$ \Big\lVert \frac{\mathbf{f}(\mathbf{a} + t\mathbf{u}) - \mathbf{f}(\mathbf{a})}{t} - D\mathbf{f}(\mathbf{a})\mathbf{u} \Big\rVert = \lVert \mathbf{u} \rVert \, \frac{\lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - D\mathbf{f}(\mathbf{a})\mathbf{h} \rVert}{\lVert \mathbf{h} \rVert} . $$
Quando $t \to 0$ si ha $\mathbf{h} \to \mathbf{0}$, e il secondo membro tende a 0 per l'@eq:tot-derivative.
:::

::: lean prop:tot-directional-linear
:::

Ora gli esempi della @sec:tot-not-enough sono chiari. La funzione $f$ dell'@ex:tot-bad-function non è differenziabile nell'origine, poiché la maggior parte delle sue derivate direzionali non esiste lì. La funzione $g$ dell'@ex:tot-all-directions non è differenziabile nell'origine neppure lei, poiché l'applicazione $\mathbf{u} \mapsto D_{\mathbf{u}} g(0, 0)$ non è lineare. Il risultato successivo fornisce una terza ragione per entrambe.

::: proposition prop:differentiable-continuous-rn (Le applicazioni differenziabili sono continue)
Se $\mathbf{f}$ è differenziabile in $\mathbf{a}$, allora $\mathbf{f}$ è continua in $\mathbf{a}$.
:::

::: proof
Per l'@eq:tot-remainder e la norma operatore della @def:operator-norm,
$$ \lVert \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) \rVert \le \lVert D\mathbf{f}(\mathbf{a})\mathbf{h} \rVert + \lVert \mathbf{h} \rVert \, \lVert \boldsymbol{\varepsilon}(\mathbf{h}) \rVert \le \big( \lVert D\mathbf{f}(\mathbf{a}) \rVert + \lVert \boldsymbol{\varepsilon}(\mathbf{h}) \rVert \big) \lVert \mathbf{h} \rVert , $$
e il secondo membro tende a 0 quando $\mathbf{h} \to \mathbf{0}$.
:::

::: lean prop:differentiable-continuous-rn
:::

## Regole

La derivata di una somma è la somma delle derivate. Se $\mathbf{f}$ e $\mathbf{g}$ sono differenziabili in $\mathbf{a}$ e $c$ è un numero, allora $\mathbf{f} + \mathbf{g}$ e $c\mathbf{f}$ sono differenziabili in $\mathbf{a}$, con
$$ D(\mathbf{f} + \mathbf{g})(\mathbf{a}) = D\mathbf{f}(\mathbf{a}) + D\mathbf{g}(\mathbf{a}) , \qquad D(c\mathbf{f})(\mathbf{a}) = c \, D\mathbf{f}(\mathbf{a}) . $$
Per vedere la prima regola, si sommano i due errori dell'@eq:tot-remainder e si usa la disuguaglianza triangolare. La regola del prodotto è l'@exr:tot-product-rule, e la regola della catena è l'oggetto del Capitolo 5. Il risultato successivo ci permette di lavorare con una coordinata alla volta.

::: proposition prop:tot-coordinates (Differenziabilità per coordinate)
L'applicazione $\mathbf{f} = (f_1, \dots, f_m)$ è differenziabile in $\mathbf{a}$ se e solo se ogni $f_i$ è differenziabile in $\mathbf{a}$. Allora $D\mathbf{f}(\mathbf{a})\mathbf{h} = \big(Df_1(\mathbf{a})\mathbf{h}, \dots, Df_m(\mathbf{a})\mathbf{h}\big)$.
:::

::: proof
Un'applicazione lineare $T \colon \mathbb{R}^n \to \mathbb{R}^m$ ha coordinate lineari $T_1, \dots, T_m$, e ogni elenco di applicazioni lineari $T_i \colon \mathbb{R}^n \to \mathbb{R}$ determina una tale $T$. Per un vettore $\mathbf{y} \in \mathbb{R}^m$ vale $|y_i| \le \lVert \mathbf{y} \rVert \le |y_1| + \dots + |y_m|$. Applichiamo questa disuguaglianza a $\mathbf{y} = \mathbf{f}(\mathbf{a} + \mathbf{h}) - \mathbf{f}(\mathbf{a}) - T\mathbf{h}$, con coordinate $y_i = f_i(\mathbf{a} + \mathbf{h}) - f_i(\mathbf{a}) - T_i\mathbf{h}$. Quindi il quoziente nell'@eq:tot-derivative tende a 0 se e solo se lo stesso quoziente per ogni coordinata tende a 0.
:::

::: lean prop:tot-coordinates
:::

::: remark rem:tot-names (Altri nomi)
La derivata totale è anche la derivata di Fréchet o il differenziale di $\mathbf{f}$ in $\mathbf{a}$. Alcuni testi scrivono $d\mathbf{f}_{\mathbf{a}}$ o $\mathbf{f}'(\mathbf{a})$ per indicarla. In Mathlib l'enunciato dell'@eq:tot-derivative è `HasFDerivAt f T a`, e $D\mathbf{f}(\mathbf{a})$ è `fderiv ℝ f a`.
:::

::: check chk:tot-derivative
Dalla @def:total-derivative mostra che $f(x, y) = x^2 + y^2$ è differenziabile in $(1, 2)$ e trova $Df(1, 2)(h, k)$. Poi usa la @prop:differentiable-continuous-rn per mostrare di nuovo che la funzione $g$ dell'@ex:tot-all-directions non è differenziabile nell'origine.
:::
