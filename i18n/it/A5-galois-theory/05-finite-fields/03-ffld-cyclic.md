---
title: Il gruppo moltiplicativo
source: content/A5-galois-theory/05-finite-fields/03-ffld-cyclic.md
source_hash: "34c026f7"
translator: agent
reviewed_by: ""
---

In ogni esempio della @sec:ffld-order le potenze di un elemento erano tutti gli elementi non nulli. A3 ne ha dimostrato la ragione: un sottogruppo finito del gruppo moltiplicativo di un campo è ciclico (@prop:fab-field-cyclic). Questa sezione trasforma tale fatto in un metodo di calcolo.

## Il gruppo è ciclico

::: definition def:ffld-generator (Generatore e logaritmo discreto)
Sia $\mathbb{F}_q$ un campo finito. Un **generatore del gruppo moltiplicativo** è un elemento $g$ le cui potenze $g^0, g^1, \dots, g^{q-2}$ sono tutti gli elementi di $\mathbb{F}_q^\times$. Per tale $g$ e $a \in \mathbb{F}_q^\times$, il **logaritmo discreto in un campo finito** di $a$ in base $g$ è l'unico $k$ con $0 \leq k < q - 1$ tale che $g^k = a$. Lo scriviamo $\operatorname{ind}_g(a)$, come fa A1 modulo un primo.
:::

::: lean def:ffld-generator
:::

::: proposition prop:ffld-generators (Generatori del gruppo moltiplicativo)
Sia $q$ una potenza di un primo.

1. Il gruppo $\mathbb{F}_q^\times$ è ciclico di ordine $q - 1$.
2. Se $g$ è un generatore, allora $g^k$ è un generatore esattamente quando $\gcd(k, q - 1) = 1$. Dunque ci sono $\varphi(q - 1)$ generatori, dove $\varphi$ è la funzione di Eulero.
3. Un elemento $a \neq 0$ è un generatore esattamente quando $a^{(q-1)/\ell} \neq 1$ per ogni primo $\ell$ che divide $q - 1$.
:::

::: proof
1. $\mathbb{F}_q^\times$ è un sottogruppo finito di sé stesso, quindi è ciclico per la @prop:fab-field-cyclic. Ha $q - 1$ elementi.
2. In un gruppo ciclico di ordine $m$ con generatore $g$, l'elemento $g^k$ ha ordine $m/\gcd(k, m)$. Dunque $g^k$ ha ordine $m$ esattamente quando $\gcd(k, m) = 1$, e i numeri $k$ di questo tipo con $0 \leq k < m$ sono $\varphi(m)$.
3. Sia $m = q - 1$ e sia $d$ l'ordine di $a$, che divide $m$. Se $d < m$, allora $m/d > 1$ ha un fattore primo $\ell$, e $d$ divide $m/\ell$. Allora $a^{m/\ell} = 1$. Viceversa, se $a^{m/\ell} = 1$ per un certo $\ell$, allora $d \leq m/\ell < m$.
:::

::: lean prop:ffld-generators
:::

Il criterio del punto 3 richiede solo i primi che dividono $q - 1$, e una sola potenza per ciascuno. Un elemento preso a caso è un generatore con probabilità $\varphi(q - 1)/(q - 1)$, che è almeno $1/3$ per ogni campo di questo capitolo. Dunque una ricerca tra gli elementi termina dopo pochi tentativi.

::: algorithm alg:ffld-generator (Un generatore del gruppo moltiplicativo)
1. scomponi $m = q - 1$ in fattori primi ed elenca i suoi primi distinti $\ell_1, \dots, \ell_r$
2. per ogni elemento non nullo $a$, uno dopo l'altro:
3. | se $a^{m/\ell_i} \neq 1$ per $i = 1, \dots, r$: restituisci $a$
:::

```go file=examples/A5/gf/gf.go region=generator
for _, l := range PrimeFactors(m) {
    if q.Pow(a, m/l).Equal(one) {
        return false // the order of a divides m/l
    }
}
return true
```

Per $\mathbb{F}_{11}$, $m = 10 = 2 \cdot 5$. Per l'elemento 2 si ha $2^5 = 32 = -1$ e $2^2 = 4$, e nessuno dei due è 1, quindi 2 è un generatore. Per $\mathbb{F}_{16}$, $m = 15 = 3 \cdot 5$, e l'esempio successivo verifica $\alpha$.

## Il campo con sedici elementi

::: example ex:ffld-f16 (Potenze di un generatore del campo con sedici elementi)
Il polinomio di quarto grado $x^4 + x + 1$ è irriducibile su $\mathbb{F}_2$: non ha radici e non è $(x^2 + x + 1)^2 = x^4 + x^2 + 1$, il quadrato dell'unico polinomio di secondo grado irriducibile. In $\mathbb{F}_{16} = \mathbb{F}_2[x]/(x^4 + x + 1)$ la classe $\alpha$ di $x$ soddisfa $\alpha^4 = \alpha + 1$. Allora $\alpha^3 \neq 1$ e $\alpha^5 = \alpha^2 + \alpha \neq 1$, quindi $\alpha$ è un generatore per la @prop:ffld-generators. Le sue potenze sono
$$ \begin{array}{c|l|c|l|c|l} k & \alpha^k & k & \alpha^k & k & \alpha^k \\ \hline 0 & 1 & 5 & \alpha^2 + \alpha & 10 & \alpha^2 + \alpha + 1 \\ 1 & \alpha & 6 & \alpha^3 + \alpha^2 & 11 & \alpha^3 + \alpha^2 + \alpha \\ 2 & \alpha^2 & 7 & \alpha^3 + \alpha + 1 & 12 & \alpha^3 + \alpha^2 + \alpha + 1 \\ 3 & \alpha^3 & 8 & \alpha^2 + 1 & 13 & \alpha^3 + \alpha^2 + 1 \\ 4 & \alpha + 1 & 9 & \alpha^3 + \alpha & 14 & \alpha^3 + 1 \end{array} $$
Ogni riga si ottiene dalla precedente moltiplicando per $\alpha$ e sostituendo $\alpha^4$ con $\alpha + 1$. I generatori sono $\alpha^k$ con $\gcd(k, 15) = 1$, cioè $k = 1, 2, 4, 7, 8, 11, 13, 14$, e sono $\varphi(15) = 8$.
:::

La tabella è una tabella di logaritmi discreti. Per moltiplicare $\alpha^2 + 1$ per $\alpha^3 + \alpha$, leggi i loro logaritmi 8 e 9, sommali per ottenere $17 \equiv 2 \pmod{15}$ e leggi la risposta $\alpha^2$. Moltiplicando direttamente si conferma: $(\alpha^2 + 1)(\alpha^3 + \alpha) = \alpha^5 + \alpha = \alpha^2$. La @fig:ffld-cyclic disegna le quindici potenze attorno a una circonferenza.

::: figure fig:ffld-cyclic {fig=a5-ffld-cyclic width=0.75}
I quindici elementi $\alpha^k$ di $\mathbb{F}_{16}^\times$ attorno a una circonferenza, con i coefficienti di ciascuno scritti come vettore di 4 bit, con il termine noto per primo, numerati in senso orario a partire dal vertice superiore. Moltiplicare per $\alpha$ ruota la circonferenza di un passo. Il triangolo unisce $1$, $\alpha^5$ e $\alpha^{10}$, il sottogruppo di ordine 3, che insieme a 0 costituisce il sottocampo $\mathbb{F}_4$.
:::

Trovare $\operatorname{ind}_g(a)$ per un dato $a$ è il problema del logaritmo discreto. Per $\mathbb{F}_{16}$ la tabella risponde subito. Per un campo primo con $p$ di circa 600 cifre nessuna tabella sta in un computer e non si conosce alcun metodo veloce. I campi $\mathbb{F}_{2^n}$ di caratteristica piccola sono molto più deboli, ed è per questo che lo scambio di Diffie-Hellman di A1 usa campi primi grandi.

::: pitfall pit:ffld-generator-words (Un generatore del campo non è sempre un generatore del gruppo)
La classe $\beta$ di $x$ in $\mathbb{F}_2[x]/(x^4 + x^3 + x^2 + x + 1)$ genera $\mathbb{F}_{16}$ come campo su $\mathbb{F}_2$, poiché il polinomio è irriducibile di grado 4. Ma $\beta^5 = 1$, perché $x^5 - 1 = (x - 1)(x^4 + x^3 + x^2 + x + 1)$. Quindi $\beta$ ha ordine 5 e non genera $\mathbb{F}_{16}^\times$. I testi sui codici chiamano un generatore di $\mathbb{F}_q^\times$ un elemento primitivo. Un tale elemento è anche un elemento primitivo nel senso del Capitolo 4, ma il viceversa non vale, come mostra $\beta$.
:::

::: check chk:ffld-cyclic
1. Quanti generatori ha $\mathbb{F}_{9}^\times$? Elencali, usando l'@ex:ffld-f9.
2. In $\mathbb{F}_{16}$ dell'@ex:ffld-f16, trova $\operatorname{ind}_\alpha(\alpha^3 + \alpha^2 + 1)$ e calcola $(\alpha^3 + 1)^{-1}$.
3. $\alpha^6$ è un generatore di $\mathbb{F}_{16}^\times$? Qual è il suo ordine?
:::
