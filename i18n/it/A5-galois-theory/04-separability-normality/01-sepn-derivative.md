---
title: Radici multiple e derivata
source: content/A5-galois-theory/04-separability-normality/01-sepn-derivative.md
source_hash: "015786bd"
translator: agent
reviewed_by: ""
---

In N1 la derivata di $x^n$ è $nx^{n-1}$, ottenuta come limite del rapporto incrementale. Per un polinomio la risposta è una formula nei coefficienti, e la formula ha senso su qualsiasi campo. Noi la prendiamo come definizione.

## La derivata formale

::: definition def:sepn-formal-derivative (Derivata formale)
Sia $K$ un campo e $f = a_0 + a_1x + a_2x^2 + \dots + a_nx^n \in K[x]$. La **derivata formale** di $f$ è
$$ f' = a_1 + 2a_2x + 3a_3x^2 + \dots + na_nx^{n-1} \in K[x] . $$
Qui $ia_i$ significa $a_i + \dots + a_i$ con $i$ addendi, cioè il prodotto di $a_i$ per l'elemento $i \cdot 1$ di $K$.
:::

::: lean def:sepn-formal-derivative
:::

Su $\mathbb{R}$ questa è la derivata di N1, per la regola di derivazione delle potenze e la linearità. Il Capitolo 6 di A4 usava la stessa definizione e scriveva $Df$ (@lem:irrt-squarefree). La derivata formale non ha bisogno di limiti, quindi funziona anche su $\mathbb{F}_p$, dove i limiti non significano nulla.

::: proposition prop:sepn-derivative-rules (Regole della derivata formale)
Siano $f, g \in K[x]$, $c \in K$ e $n \geq 1$. Allora

1. $(f + g)' = f' + g'$ e $(cf)' = cf'$;
2. $(fg)' = f'g + fg'$;
3. $(f^n)' = nf^{n-1}f'$;
4. $f' = 0$ quando $f$ è costante.
:::

::: proof
I punti 1 e 4 discendono dalla definizione, coefficiente per coefficiente. Entrambi i membri del punto 2 sono lineari in $f$ a $g$ fissata, e lineari in $g$ a $f$ fissata. Quindi basta verificare il punto 2 per $f = x^i$ e $g = x^j$. Il membro di sinistra è $(i + j)x^{i+j-1}$. Quello di destra è $ix^{i-1}x^j + x^ijx^{j-1}$, la stessa cosa. Il punto 3 segue dal punto 2 per induzione su $n$: $(f^{n+1})' = (f^n)'f + f^nf' = nf^{n-1}f'f + f^nf' = (n + 1)f^nf'$.
:::

::: lean prop:sepn-derivative-rules
:::

Alcune regole dell'analisi sopravvivono e altre no. Il grado di $f'$ è $\deg f - 1$ in caratteristica 0, perché il coefficiente direttore $na_n$ non è 0. In caratteristica $p$ il fattore $n$ può annullarsi.

::: pitfall pit:sepn-derivative-zero (Un polinomio non costante di derivata nulla)
Su $\mathbb{F}_p$ la derivata di $x^p$ è $px^{p-1} = 0$. Quindi $f' = 0$ non impone che $f$ sia costante. Su $\mathbb{F}_5$, il polinomio $x^5 + x + 1$ ha derivata 1, cioè il grado cala di 4. Su $\mathbb{F}_3$, il polinomio $2x^6 + x^3 + 1$ ha derivata $12x^5 + 3x^2 = 0$. Un ragionamento di analisi che finisce con «$f' = 0$, quindi $f$ è costante» qui non funziona.
:::

## Radici multiple

Sia $f \in K[x]$ non nullo, sia $L$ un'estensione di $K$ e sia $\alpha \in L$ una radice di $f$. Per il teorema del fattore $x - \alpha$ divide $f$ in $L[x]$. Il più grande $m$ tale che $(x - \alpha)^m \mid f$ è la [[root-multiplicity|molteplicità]] di $\alpha$, come in S17. Una radice di molteplicità almeno 2 è una **radice multipla**, e una radice di molteplicità 1 è una radice semplice. Allora $f = (x - \alpha)^mg$ con $g \in L[x]$ e $g(\alpha) \neq 0$.

::: theorem thm:sepn-multiple-root (Radici multiple e derivata)
Sia $f \in K[x]$ non nullo.

1. Una radice $\alpha$ di $f$ in un'estensione $L$ è una radice multipla esattamente quando $f'(\alpha) = 0$.
2. Il massimo comune divisore monico $d = \gcd(f, f')$ è lo stesso sia che si calcoli in $K[x]$ sia in $L[x]$, per ogni estensione $L$ di $K$.
3. $f$ ha una radice multipla in qualche estensione di $K$ esattamente quando $d \neq 1$. Le radici multiple di $f$ sono allora le radici di $d$.
4. Se $K$ ha caratteristica 0, una radice di $f$ di molteplicità $m$ è una radice di $f'$ di molteplicità $m - 1$.
:::

::: proof
1. Scriviamo $f = (x - \alpha)^mg$ con $g(\alpha) \neq 0$. Per la @prop:sepn-derivative-rules,
$$ f' = m(x - \alpha)^{m-1}g + (x - \alpha)^mg' = (x - \alpha)^{m-1}\bigl(mg + (x - \alpha)g'\bigr) . $$
Se $m = 1$ allora $f'(\alpha) = g(\alpha) \neq 0$. Se $m \geq 2$ il fattore $(x - \alpha)^{m-1}$ dà $f'(\alpha) = 0$.

2. L'algoritmo di Euclide (@thm:pdiv-euclid) esegue la divisione con resto. La divisione di due polinomi in $K[x]$ dà lo stesso quoziente e lo stesso resto in $L[x]$, perché il resto è unico. Quindi l'algoritmo si svolge allo stesso modo in $K[x]$ e in $L[x]$ e termina con lo stesso massimo comune divisore monico.

3. Per il @thm:splf-existence esiste un'estensione $L$ sulla quale $f$ si spezza. Se $\alpha$ è una radice multipla in qualche estensione, allora $x - \alpha$ divide $f$ e $f'$ per il punto 1, quindi divide $d$, e $d \neq 1$. Se $d \neq 1$, allora $d$ divide $f$, quindi $d$ si spezza su $L$ (@prop:splf-split-factors). Ogni radice di $d$ è una radice di $f$ e di $f'$, quindi una radice multipla per il punto 1. Lo stesso ragionamento mostra che le radici multiple sono esattamente le radici di $d$.

4. Nella formula per $f'$, il secondo fattore vale $m\,g(\alpha)$ in $\alpha$. In caratteristica 0 questo non è 0. Quindi $(x - \alpha)^{m-1}$ divide $f'$ mentre $(x - \alpha)^m$ non lo divide.
:::

::: lean thm:sepn-multiple-root
:::

Il punto 2 è ciò che rende il teorema utile. Per scoprire se $f$ ha radici multiple non lasciamo mai $K[x]$: l'algoritmo di Euclide applicato a $f$ e $f'$ risponde alla domanda senza bisogno di conoscere alcuna radice.

::: example ex:sepn-gcd (Le radici multiple di un polinomio di grado cinque)
Sia $f = x^5 - x^4 - 2x^3 + 2x^2 + x - 1$, quindi $f' = 5x^4 - 4x^3 - 6x^2 + 4x + 1$. La divisione dà
$$ f = \Bigl(\tfrac15x - \tfrac{1}{25}\Bigr)f' - \tfrac{24}{25}(x^3 - x^2 - x + 1) , $$
e la divisione successiva ha resto 0, poiché $f' = (5x + 1)(x^3 - x^2 - x + 1)$. Dunque $\gcd(f, f') = x^3 - x^2 - x + 1 = (x - 1)^2(x + 1)$. Le radici multiple di $f$ sono 1 e $-1$. Per il punto 4 hanno molteplicità 3 e 2, e infatti $f = (x - 1)^3(x + 1)^2$. La @fig:sepn-gcd mostra i gradi lungo il procedimento.
:::

::: figure fig:sepn-gcd {fig=a5-sepn-gcd width=0.95}
L'algoritmo di Euclide applicato a $f$ e $f'$, disegnato come barre di altezza pari al grado. A sinistra: per $f = (x - 1)^3(x + 1)^2$ i gradi sono 5, 4, 3, e il resto ombreggiato $r_1$, di grado 3, è un multiplo del massimo comune divisore $(x - 1)^2(x + 1)$. A destra: per $f = x^3 - 2$ i gradi sono 3, 2, 0. L'ultimo resto non nullo è una costante, quindi il massimo comune divisore è 1 e le radici sono distinte.
:::

A destra della figura, $x^3 - 2$ e $3x^2$ hanno massimo comune divisore 1. Quindi le tre radici cubiche di 2 in $\mathbb{C}$ sono distinte, come sapevamo da $\sqrt[3]{2}$, $\omega\sqrt[3]{2}$ e $\omega^2\sqrt[3]{2}$. Su un campo di caratteristica 3 la risposta cambia: lì $f' = 3x^2 = 0$, e $\gcd(f, 0) = f$.

::: check chk:sepn-derivative
1. Calcola la derivata formale di $x^7 + 3x^3 + x$ su $\mathbb{F}_7$ e su $\mathbb{F}_3$.
2. Usa il massimo comune divisore con la derivata per stabilire se $x^3 - 3x - 2$ ha una radice multipla su $\mathbb{Q}$.
3. Su $\mathbb{F}_2$, il polinomio $x^2 + 1$ è $(x + 1)^2$. Qual è la sua derivata, e che cosa dice il punto 1 del @thm:sepn-multiple-root alla radice 1?
:::
