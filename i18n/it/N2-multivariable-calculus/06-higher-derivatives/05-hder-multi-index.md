---
title: La formula di Taylor di ordine superiore
source: content/N2-multivariable-calculus/06-higher-derivatives/05-hder-multi-index.md
source_hash: "316067ba"
translator: agent
reviewed_by: ""
---

Per ordini superiori a due le somme sugli indici $i_1, \dots, i_m$ diventano lunghe. Per la @prop:hder-order-free l'ordine degli indici non conta per una funzione di classe $C^m$; conta solo il numero di volte che ciascun indice compare. I multi-indici registrano questi numeri.

::: definition def:multi-index (Multi-indici)
Un **multi-indice** di lunghezza $n$ è un elenco $\alpha = (\alpha_1, \dots, \alpha_n)$ di interi $\alpha_i \ge 0$. Il suo ordine è $|\alpha| = \alpha_1 + \dots + \alpha_n$ e il suo fattoriale è $\alpha! = \alpha_1! \cdots \alpha_n!$. Per $\mathbf{h} \in \mathbb{R}^n$ scriviamo $\mathbf{h}^\alpha = h_1^{\alpha_1} \cdots h_n^{\alpha_n}$. Per una funzione $f$ di classe $C^{|\alpha|}$ scriviamo
$$ \partial^\alpha f = \partial_1^{\alpha_1} \cdots \partial_n^{\alpha_n} f , $$
la derivata parziale con $\alpha_i$ derivate rispetto a $x_i$ per ogni $i$, in qualsiasi ordine.
:::

::: lean def:multi-index
:::

Per esempio, in due variabili il multi-indice $\alpha = (1, 2)$ ha ordine $3$ e fattoriale $1! \, 2! = 2$, e $\mathbf{h}^\alpha = h k^2$ e $\partial^\alpha f = f_{xyy}$ per $\mathbf{h} = (h, k)$. Il multi-indice $(0, 0)$ dà $\partial^{(0,0)} f = f$. La @fig:hder-multi-index-grid mostra i multi-indici di ordine al più 3 in due variabili.

::: figure fig:hder-multi-index-grid {fig=n2-multi-index-grid width=0.55}
I multi-indici $\alpha = (\alpha_1, \alpha_2)$ di ordine al più 3 in due variabili, come punti di una griglia. Ogni punto porta il suo monomio $x^{\alpha_1} y^{\alpha_2}$. I punti di ordine $m$ stanno sulla retta $\alpha_1 + \alpha_2 = m$, e sono $m + 1$.
:::

Il numero di multi-indici di ordine $m$ in $n$ variabili è il numero di modi di scrivere $m$ come somma ordinata di $n$ interi $\ge 0$, che è $\binom{m + n - 1}{n - 1}$. In due variabili è $m + 1$, come nella figura. Il teorema multinomiale in questa notazione si scrive
$$ (h_1 + \dots + h_n)^m = \sum_{|\alpha| = m} \frac{m!}{\alpha!} \, \mathbf{h}^\alpha . $$ {#eq:hder-multinomial}
Il coefficiente $m!/\alpha!$ conta gli elenchi $(i_1, \dots, i_m)$ di indici in cui ogni $i$ compare $\alpha_i$ volte. Ci sono $m!$ ordinamenti di $m$ posti, e gli $\alpha_i!$ ordinamenti dei posti occupati da $i$ danno lo stesso elenco.

::: lemma lem:hder-derivatives-along-segment (Derivate lungo un segmento) {lean="none: the statement uses multi-indices and the partial derivatives for them, which this library has not defined yet"}
Sia $f$ di classe $C^m$ su un insieme aperto $U \subseteq \mathbb{R}^n$, e sia $\varphi(t) = f(\mathbf{a} + t\mathbf{h})$ su un intervallo aperto di valori di $t$ con $\mathbf{a} + t\mathbf{h} \in U$. Allora
$$ \frac{\varphi^{(m)}(t)}{m!} = \sum_{|\alpha| = m} \frac{\partial^\alpha f(\mathbf{a} + t\mathbf{h})}{\alpha!} \, \mathbf{h}^\alpha . $$ {#eq:hder-phi-m}
:::

::: proof
Dimostriamo per induzione su $j \le m$ che
$$ \varphi^{(j)}(t) = \sum_{i_1, \dots, i_j = 1}^{n} h_{i_1} \cdots h_{i_j} \, \partial_{i_j} \cdots \partial_{i_1} f(\mathbf{a} + t\mathbf{h}) . $$
Per $j = 0$ è la definizione di $\varphi$. Se vale per $j < m$, ogni termine è una costante per una funzione $g(\mathbf{a} + t\mathbf{h})$ con $g$ di classe $C^1$. Per l'@eq:chain-along-curve la sua derivata è $\sum_{i} h_{i} \, \partial_{i} g(\mathbf{a} + t\mathbf{h})$, il che dà la formula per $j + 1$. Per $j = m$, raggruppiamo gli elenchi $(i_1, \dots, i_m)$ secondo il multi-indice $\alpha$ che conta i loro indici. Per la @prop:hder-order-free tutti gli elenchi di un gruppo danno la stessa derivata $\partial^\alpha f$ e lo stesso prodotto $\mathbf{h}^\alpha$, e dal conteggio sopra un gruppo ha $m!/\alpha!$ elenchi. Dividiamo per $m!$.
:::

Con il lemma il teorema di N1 si estende a tutti gli ordini, nello stesso modo della @sec:hder-taylor.

::: theorem thm:taylor-higher-order-rn (Formula di Taylor di ordine $k$) {lean="none: the statement uses multi-indices and the partial derivatives for them, which this library has not defined yet"}
Sia $U \subseteq \mathbb{R}^n$ aperto, sia $k \ge 1$, e sia $[\mathbf{a}, \mathbf{a} + \mathbf{h}] \subseteq U$.

1. Se $f$ è di classe $C^{k+1}$ su $U$, esiste un punto $\mathbf{c}$ sul segmento $[\mathbf{a}, \mathbf{a} + \mathbf{h}]$ tale che
$$ f(\mathbf{a} + \mathbf{h}) = \sum_{|\alpha| \le k} \frac{\partial^\alpha f(\mathbf{a})}{\alpha!} \, \mathbf{h}^\alpha + \sum_{|\alpha| = k + 1} \frac{\partial^\alpha f(\mathbf{c})}{\alpha!} \, \mathbf{h}^\alpha . $$ {#eq:hder-taylor-k-lagrange}
2. Se $f$ è di classe $C^k$ su $U$, allora quando $\mathbf{h} \to \mathbf{0}$
$$ f(\mathbf{a} + \mathbf{h}) = \sum_{|\alpha| \le k} \frac{\partial^\alpha f(\mathbf{a})}{\alpha!} \, \mathbf{h}^\alpha + o(\lVert \mathbf{h} \rVert^k) . $$ {#eq:hder-taylor-k-peano}
:::

::: proof
1. La funzione $\varphi(t) = f(\mathbf{a} + t\mathbf{h})$ è $(k + 1)$ volte derivabile su un intervallo aperto che contiene $[0, 1]$. Per il @thm:taylor-lagrange esiste un $\tau \in (0, 1)$ tale che
$$ \varphi(1) = \sum_{m=0}^{k} \frac{\varphi^{(m)}(0)}{m!} + \frac{\varphi^{(k+1)}(\tau)}{(k+1)!} . $$
Sostituiamo ogni termine con l'@eq:hder-phi-m, e poniamo $\mathbf{c} = \mathbf{a} + \tau\mathbf{h}$.
2. Prendiamo una palla $B(\mathbf{a}, r) \subseteq U$ e $\lVert \mathbf{h} \rVert < r$. Il punto 1 con $k - 1$ al posto di $k$ (per $k = 1$ è il teorema di Lagrange, @prop:chain-mvt-scalar) dà un punto $\mathbf{c}$ sul segmento tale che
$$ f(\mathbf{a} + \mathbf{h}) = \sum_{|\alpha| \le k} \frac{\partial^\alpha f(\mathbf{a})}{\alpha!} \, \mathbf{h}^\alpha + \sum_{|\alpha| = k} \frac{\partial^\alpha f(\mathbf{c}) - \partial^\alpha f(\mathbf{a})}{\alpha!} \, \mathbf{h}^\alpha . $$
Ogni coordinata soddisfa $|h_i| \le \lVert \mathbf{h} \rVert$, quindi $|\mathbf{h}^\alpha| \le \lVert \mathbf{h} \rVert^k$ per $|\alpha| = k$. Poiché $\alpha! \ge 1$, l'ultima somma è al più $\lVert \mathbf{h} \rVert^k$ per $\sum_{|\alpha| = k} |\partial^\alpha f(\mathbf{c}) - \partial^\alpha f(\mathbf{a})|$, e questa somma di un numero finito di termini tende a 0 quando $\mathbf{h} \to \mathbf{0}$, per la continuità delle derivate di ordine $k$ in $\mathbf{a}$.
:::

Per $k = 2$ la somma su $|\alpha| = 2$ è $\tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h}$, e il teorema ritrova il @thm:taylor-second-order-rn chiedendo però un ordine di regolarità in più nel punto 1. In due variabili i termini di ordine $m$ sono
$$ \sum_{j=0}^{m} \frac{1}{j! \, (m - j)!} \, \frac{\partial^m f}{\partial x^j \, \partial y^{m-j}}(\mathbf{a}) \, h^j k^{m-j} = \frac{1}{m!} \sum_{j=0}^{m} \binom{m}{j} \frac{\partial^m f}{\partial x^j \, \partial y^{m-j}}(\mathbf{a}) \, h^j k^{m-j} , $$
con i coefficienti binomiali di N1.

::: example ex:hder-taylor-three (Un polinomio di Taylor di ordine tre)
Sia $f(x, y) = e^x \cos y$ nell'origine. Le derivate di ordine 3 sono $f_{xxx} = e^x \cos y$, $f_{xxy} = -e^x \sin y$, $f_{xyy} = -e^x \cos y$ e $f_{yyy} = e^x \sin y$, con valori $1, 0, -1, 0$ nell'origine. I multi-indici $(3, 0)$ e $(1, 2)$ hanno fattoriali $6$ e $2$. Quindi i termini di ordine 3 sono $x^3/6 - xy^2/2$, e
$$ T_3(x, y) = 1 + x + \tfrac12 (x^2 - y^2) + \tfrac16 (x^3 - 3xy^2) . $$
In $(0.1, 0.2)$ questo dà $1.0831667$, contro il valore $1.0831411$ di $f$. L'errore è passato da $0.0019$ per $T_2$ a $0.000026$.
:::

::: check chk:hder-multi-index
1. Elenca i multi-indici di ordine 2 in tre variabili, con i loro fattoriali. Quante sono?
2. Nel polinomio di Taylor di ordine 4 di una funzione di due variabili, qual è il coefficiente di $h^2 k^2$?
:::
