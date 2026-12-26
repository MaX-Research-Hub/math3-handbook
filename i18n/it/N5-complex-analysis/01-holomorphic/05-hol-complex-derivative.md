---
title: Derivate complesse
source: content/N5-complex-analysis/01-holomorphic/05-hol-complex-derivative.md
source_hash: "84ca8531"
translator: agent
reviewed_by: ""
---

N1 definisce la [[derivative|derivata]] di una funzione reale come il limite dei rapporti incrementali (@def:derivative). La stessa definizione ha senso per una funzione complessa, poiché si può dividere per un incremento complesso. La definizione sembra identica, ma il limite è ora calcolato con $h \to 0$ nel piano, da tutte le direzioni. Ciò rende la derivata complessa una condizione molto più forte di quella reale.

## La definizione

::: definition def:hol-complex-differentiable (Derivata complessa)
Sia $U \subseteq \mathbb{C}$ un insieme aperto, $f \colon U \to \mathbb{C}$ e $a \in U$. La funzione $f$ è **derivabile in senso complesso** in $a$ se il limite
$$ f'(a) = \lim_{h \to 0} \frac{f(a + h) - f(a)}{h} $$ {#eq:hol-difference-quotient}
esiste, dove $h$ varia tra i numeri complessi $h \neq 0$ con $a + h \in U$. Il numero $f'(a)$ è la **derivata complessa** di $f$ in $a$.
:::

::: lean def:hol-complex-differentiable
:::

Come in N1, la definizione può essere espressa in una forma senza divisione.

::: proposition prop:hol-linear-approximation (Derivabilità tramite approssimazione lineare)
La funzione $f$ è derivabile in senso complesso in $a$ con $f'(a) = c$ esattamente quando
$$ f(a + h) = f(a) + c h + r(h) h, \qquad \text{dove } r(h) \to 0 \text{ per } h \to 0 , $$ {#eq:hol-linear-approximation}
con $r(0) = 0$. In questo caso $f$ è continua in $a$.
:::

::: proof
Dato il limite, poni $r(h) = (f(a + h) - f(a))/h - c$ per $h \neq 0$. Viceversa, l'@eq:hol-linear-approximation dà $(f(a + h) - f(a))/h = c + r(h) \to c$. Allora $f(a + h) - f(a) = (c + r(h)) h \to 0$.
:::

::: lean prop:hol-linear-approximation
:::

Quindi in un intorno di $a$ la funzione $f$ è vicina all'applicazione $z \mapsto f(a) + c(z - a)$. Per la @sec:hol-polar questa applicazione ruota di un angolo pari all'argomento di $c$ e scala di $|c|$, quando $c \neq 0$. La derivata complessa richiede che $f$ si comporti come una rotazione e una dilatazione in un intorno di $a$, ed è proprio questa la fonte della sua forza.

## Le regole

::: proposition prop:hol-rules (Regole della derivazione complessa)
Siano $f$ e $g$ derivabili in senso complesso in $a$. Allora $f + g$, $fg$ e, quando $g(a) \neq 0$, $f/g$ sono derivabili in senso complesso in $a$, con
$$ (f + g)' = f' + g', \qquad (fg)' = f'g + fg', \qquad \Big(\frac fg\Big)' = \frac{f'g - fg'}{g^2} . $$
Se $f$ è derivabile in senso complesso in $a$ e $g$ è derivabile in senso complesso in $f(a)$, allora $g \circ f$ è derivabile in senso complesso in $a$ con $(g \circ f)'(a) = g'(f(a)) f'(a)$.
:::

::: proof
Le dimostrazioni di N1 per la somma, il prodotto e il quoziente (@thm:derivative-rules) e la regola della catena (@thm:chain-rule) usano solo le operazioni di campo, la continuità di $f$ e $g$ in $a$, e le regole sui limiti. Tutte queste valgono per i numeri complessi, quindi le dimostrazioni valgono alla lettera. Per la regola della catena, la forma @eq:hol-linear-approximation evita la divisione per $f(a + h) - f(a)$, che può essere $0$.
:::

::: lean prop:hol-rules
:::

Le funzioni costanti hanno derivata $0$, e $z' = 1$. Quindi la regola del prodotto e l'induzione danno $(z^n)' = n z^{n - 1}$ per $n \ge 1$, e ogni polinomio $p(z) = \sum_{k=0}^{n} c_k z^k$ a coefficienti complessi è derivabile in senso complesso in ogni punto, con $p'(z) = \sum_{k=1}^{n} k c_k z^{k - 1}$. Una funzione razionale $p/q$ è derivabile in senso complesso in ogni punto dove $q \neq 0$. Per esempio $(1/z)' = -1/z^2$ per $z \neq 0$.

## Una funzione senza derivata complessa

La funzione $z \mapsto \bar z$ è liscia quanto può esserlo una funzione di due variabili reali: è l'applicazione lineare $(x, y) \mapsto (x, -y)$. Tuttavia non ha derivata complessa.

::: proposition prop:hol-conjugate-nowhere (La coniugazione non ha derivata complessa)
La funzione $f(z) = \bar z$ non è derivabile in senso complesso in nessun punto.
:::

::: proof
Il rapporto incrementale è $(\overline{a + h} - \bar a)/h = \bar h / h$. Per $h$ reale vale $1$, e per $h$ immaginario puro vale $-1$. Quindi non ha limite per $h \to 0$.
:::

::: lean prop:hol-conjugate-nowhere
:::

Lo stesso test mostra che $\operatorname{Re} z$, $\operatorname{Im} z$ e $|z|$ non hanno derivata complessa in nessun punto: lungo la direzione reale e lungo la direzione immaginaria i rapporti incrementali hanno limiti diversi. Il motivo è geometrico. La @fig:hol-conjugate mostra un quadratino e la sua immagine tramite $z \mapsto \bar z$. L'immagine è un quadrato riflesso, e i suoi vertici percorrono il bordo in senso opposto. Un'applicazione $z \mapsto cz$ ruota e scala, e non riflette mai.

::: figure fig:hol-conjugate {fig=n5-hol-conjugate width=0.35}
Un quadrato sopra l'asse reale con vertici da $1$ a $4$ in ordine antiorario, e la sua immagine tramite $z \mapsto \bar z$. I vertici dell'immagine sono percorsi in senso orario. Le aree orientate dei due quadrati sono $0.36$ e $-0.36$.
:::

::: pitfall (Attenzione)
Il limite @eq:hol-difference-quotient deve esistere lungo tutti i modi di avvicinamento, non solo lungo le rette. La funzione $f(z) = z^5 / |z|^4$ per $z \neq 0$ e $f(0) = 0$ soddisfa $f(tv)/(tv) = v^4/|v|^4$ per $t \neq 0$ reale e $|v| = 1$. Il limite lungo la retta per $v$ esiste, ma dipende da $v$: vale $1$ per $v = 1$ e $-1$ per $v = (1 + i)/\sqrt2$, poiché in tal caso $v^2 = i$. Quindi $f$ non è derivabile in senso complesso in $0$.
:::

::: check chk:hol-complex-derivative
1. Calcola la derivata complessa di $(z^2 + 1)^3$ e di $z/(z - i)$.
2. Dimostra dalla definizione che $f(z) = z \bar z$ è derivabile in senso complesso in $0$.
3. In quali punti $\operatorname{Re} z$ è derivabile in senso complesso?
:::
