---
title: "Funzioni λ-definibili"
source: content/F5-computability/05-lambda-calculus/06-lcalc-equivalence.md
source_hash: "b8b40d42"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra che le funzioni calcolate dai λ-termini sui numerali sono le funzioni ricorsive parziali. Per una tupla $n = (n_1, \dots, n_k)$ scriviamo $F c_n$ per $F c_{n_1} \cdots c_{n_k}$.

::: definition def:lcalc-definable (Funzione λ-definibile)
Una funzione parziale $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ è **λ-definibile** quando esiste un termine chiuso $F$ tale che per ogni $n \in \mathbb{N}^k$:

1. se $f(n) = m$, allora $F c_n =_\beta c_m$;
2. se $f(n)$ non è definita, allora $F c_n$ non ha forma normale β.
:::

::: lean def:lcalc-definable
:::

Il *redex in testa* di $\lambda x_1 \cdots x_j.\, (\lambda u.\, M) N R_1 \cdots R_l$ è $(\lambda u.\, M) N$. È il redex più a sinistra e più esterno, e un passo su un altro redex lo lascia un redex in testa.

::: lemma lem:lcalc-head (Passi in testa) {lean="none: the proof is long and is left to a later pass"}
Se $P \twoheadrightarrow_\beta \lambda x y.\, y$, allora l'ordine normale porta $P A B$ a $B$.
:::

::: proof
Prendiamo una riduzione standard da $P$ a $\lambda x y.\, y$. Ogni passo contrae il redex in testa finché ce n'è uno: altrimenti quel redex sopravvivrebbe fino alla fine, e $\lambda x y.\, y$ non ha redex. Un termine $\lambda x_1 \cdots x_j.\, z R_1 \cdots R_l$ si riduce solo a termini della stessa forma. Quindi i passi in testa portano $P$ a $\lambda x y.\, y$.

Mostriamo che se i passi in testa portano $P$ a $\lambda x_1 \cdots x_j.\, x_j$, allora i passi in testa portano $P A_1 \cdots A_j$ ad $A_j$, per induzione sul numero di passi e su $j$. Senza passi, $j$ passi in testa danno $A_j$. Se $P$ non è un'astrazione, il suo redex in testa è quello di $P A_1 \cdots A_j$. Se $P = \lambda x_1.\, P_1$, allora $P A_1 \cdots A_j$ va in un passo a $P_1[A_1/x_1]\, A_2 \cdots A_j$. Ogni passo in testa di $P_1$ dà un passo in testa di $P_1[A_1/x_1]$ per la @prop:lcalc-substitution, quindi l'induzione si applica. L'ordine normale esegue passi in testa, il che dimostra il lemma.
:::

::: proposition prop:lcalc-recursive-definable (Le funzioni ricorsive sono λ-definibili) {lean="none: the proof needs the arithmetic on numerals and the predecessor, which this library has not stated yet"}
Ogni funzione ricorsiva parziale è λ-definibile.
:::

::: proof
*Passo 1: le funzioni ricorsive primitive.* Dimostriamo, per induzione sulla @def:prec-primitive-recursive, che ogni funzione ricorsiva primitiva $f$ ha un termine chiuso $F$ con $F c_n =_\beta c_{f(n)}$ per ogni $n$. La funzione zero è $\lambda x.\, c_0$, il successore è $\mathsf{succ}$, e $\operatorname{proj}^k_i$ è $\lambda x_1 \cdots x_k.\, x_i$. Per una composizione $g \circ (f_1, \dots, f_l)$, prendiamo $\lambda x.\, G (F_1 x) \cdots (F_l x)$, con $x$ che sta per $x_1, \dots, x_k$. Per $h$ data da $h(x, 0) = f(x)$ e $h(x, y + 1) = g(x, y, h(x, y))$, iteriamo sulle coppie, come per il predecessore:
$$ H = \lambda x y.\, \mathsf{snd}\, \bigl( y\, (\lambda p.\, \mathsf{pair}\, (\mathsf{succ}\, (\mathsf{fst}\, p))\, (G x (\mathsf{fst}\, p) (\mathsf{snd}\, p)))\, (\mathsf{pair}\, c_0 (F x)) \bigr). $$
Per induzione su $y$, l'iterazione applicata $y$ volte è β-uguale a $\mathsf{pair}\, c_y\, c_{h(x, y)}$, quindi $H c_x c_y =_\beta c_{h(x, y)}$. Senza $x$ e con $h(0) = a$, poniamo $c_a$ al posto di $F x$.

*Passo 2: una ricerca.* Sia $f$ ricorsiva parziale. Per la @prop:murec-one-mu esistono funzioni ricorsive primitive $g$ e $u$ con $f(x) \simeq u(\mu s \, [\, g(x, s) = 0 \,])$. Siano $G$ e $U$ i termini per esse dal passo 1, e sia
$$ Q_x = \lambda h s.\, \mathsf{if}\, (\mathsf{iszero}\, (G x s))\, (U s)\, (h\, (\mathsf{succ}\, s)), \qquad F = \lambda x.\, \Theta\, Q_x\, c_0, $$ {#eq:lcalc-search}
con $\Theta$ della @prop:lcalc-y-combinator. Per la @prop:lcalc-y-combinator, $\Theta Q_x S =_\beta \mathsf{if}\, (\mathsf{iszero}\, (G x S))\, (U S)\, (\Theta Q_x (\mathsf{succ}\, S))$. Se $s_0$ è il più piccolo $s$ con $g(x, s) = 0$, allora per induzione su $s \le s_0$, $F c_x =_\beta \Theta Q_x c_s$, e quindi $F c_x =_\beta U c_{s_0} =_\beta c_{f(x)}$.

Se non esiste un tale $s$, segui l'ordine normale da $\Theta Q_x S$, con $S =_\beta c_s$. I suoi passi in testa sviluppano $\Theta$, $Q_x$, $\mathsf{if}$ e $\mathsf{iszero}$, e raggiungono $P\, (U S)\, (\Theta Q_x (\mathsf{succ}\, S))$ con $P = G x S\, (\lambda z.\, \mathsf{false})\, \mathsf{true}$. Poiché $g(x, s) \ne 0$, $P \twoheadrightarrow_\beta \mathsf{false}$ per la parte 3 del @thm:lcalc-unique-normal-form, quindi l'ordine normale prosegue verso $\Theta Q_x (\mathsf{succ}\, S)$ per il @lem:lcalc-head. Non termina mai, quindi $F c_x$ non ha forma normale per il @thm:lcalc-standardization.
:::

::: theorem thm:lcalc-equivalence (λ-definibile equivale a ricorsiva parziale) {lean="none: the proof needs that recursive functions are lambda definable and a coding of terms, which this library has not stated yet"}
Una funzione parziale $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ è λ-definibile se e solo se è ricorsiva parziale. Quindi le funzioni λ-definibili sono le funzioni calcolabili del Capitolo 1.
:::

::: proof
Una direzione è la @prop:lcalc-recursive-definable. Per l'altra, sia $F$ un termine che definisce $f$. Codifichiamo i termini con indici di de Bruijn con i codici delle sequenze della @prop:prec-coding: un indice $i$ come $\operatorname{code}(0, i)$, $\lambda M$ come $\operatorname{code}(1, \ulcorner M \urcorner)$ e $M N$ come $\operatorname{code}(2, \ulcorner M \urcorner, \ulcorner N \urcorner)$. Le parti hanno codici più piccoli, quindi il passo di ordine normale, il test per una forma normale e $n \mapsto \ulcorner c_n \urcorner$ sono ricorsivi primitivi per ricorsione sul decorso dei valori (@prop:prec-course-of-values). Sotto un legatore, la sostituzione aumenta la profondità $k$ dell'indice che sostituisce. Quindi calcoliamo la lista dei risultati per tutti i $k \le \ulcorner M \urcorner$ in una volta sola, con $N$ come parametro fisso. Omettiamo i dettagli.

Sia $r(n, s)$ il codice del termine raggiunto da $F c_n$ dopo $s$ passi di ordine normale, oppure quello della forma normale se questa arriva prima. È ricorsiva primitiva, per ricorsione primitiva su $s$. Sia $\operatorname{val}(z)$ il numero $m$ quando $z = \ulcorner c_m \urcorner$, trovato con una ricerca limitata, e $0$ altrimenti. Allora
$$ f(n) \simeq \operatorname{val}\bigl( r(n, \mu s \, [\, r(n, s) \text{ è in forma normale} \,]) \bigr). $$
Se $f(n) = m$, l'ordine normale raggiunge $c_m$, e la ricerca si ferma lì. Se $f(n)$ non è definita, $F c_n$ non ha forma normale, e la ricerca non si ferma mai. Per il @thm:murec-equivalence queste funzioni sono quelle calcolabili.
:::

Il teorema completa la @fig:lcalc-opening.

::: check chk:lcalc-equivalence
1. Dai un termine chiuso che λ-definisca la funzione vuota di un argomento.
2. Scrivi il termine $H$ del passo 1 per $h(x, 0) = x$ e $h(x, y + 1) = h(x, y) + 1$, e di' quale funzione definisce.
:::
