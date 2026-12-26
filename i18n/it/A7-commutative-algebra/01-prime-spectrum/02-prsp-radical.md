---
title: Il nilradicale e il radicale
source: content/A7-commutative-algebra/01-prime-spectrum/02-prsp-radical.md
source_hash: "0653b151"
translator: agent
reviewed_by: ""
---

Prendi $A = \mathbb{Z}/12$. Per il teorema di corrispondenza (@thm:rquo-correspondence), gli ideali primi di $A$ sono le immagini dei primi di $\mathbb{Z}$ che contengono $12$, cioè $(2)$ e $(3)$. Quindi $\operatorname{Spec}\mathbb{Z}/12$ ha due punti. Il valore di $a \in A$ in $(2)$ è $a \bmod 2$, e il suo valore in $(3)$ è $a \bmod 3$. Gli elementi con entrambi i valori uguali a $0$ sono i multipli di $6$, cioè $0$ e $6$. Questi sono anche gli elementi nilpotenti di $A$ (@def:rng-nilpotent): $6^2 = 36 = 0$ in $A$, e se $a^n = 0$ allora $12$ divide $a^n$, quindi $2$ e $3$ dividono $a$. La @fig:prsp-z12 mostra i dodici elementi secondo questi due valori.

::: figure fig:prsp-z12 {fig=a7-prsp-z12 width=0.85}
I dodici elementi di $\mathbb{Z}/12$, collocati secondo i loro valori nei due punti di $\operatorname{Spec}\mathbb{Z}/12$: il valore $a \bmod 2$ in orizzontale e $a \bmod 3$ in verticale. Ogni punto contiene due elementi, che differiscono di $6$. Il punto di valore $(0, 0)$ contiene $0$ e il nilpotente $6$.
:::

Quindi i valori non determinano l'elemento: $a$ e $a + 6$ hanno gli stessi valori in entrambi i punti.

::: definition def:prsp-nilradical (Nilradicale)
Il **nilradicale** di un anello $A$ è l'insieme $\operatorname{nil}(A)$ degli elementi nilpotenti di $A$.
:::

::: lean def:prsp-nilradical
:::

Il nilradicale è un ideale. Se $f^m = 0$ e $g^n = 0$, allora ogni termine $\binom{m + n - 1}{i} f^i g^{m + n - 1 - i}$ di $(f + g)^{m + n - 1}$ ha $i \ge m$ oppure $m + n - 1 - i \ge n$, quindi è $0$. Inoltre $(af)^m = a^m f^m = 0$ per ogni $a \in A$. Il quoziente $A/\operatorname{nil}(A)$ non ha nilpotenti non nulli: se $f^n \in \operatorname{nil}(A)$, allora $f^{nm} = 0$ per un certo $m$, quindi $f \in \operatorname{nil}(A)$.

::: theorem thm:prsp-nilradical (Il nilradicale è l'intersezione dei primi)
Per ogni anello $A$,
$$ \operatorname{nil}(A) = \bigcap_{\mathfrak{p} \in \operatorname{Spec} A} \mathfrak{p} . $$ {#eq:prsp-nilradical}
Quindi $f \in A$ si annulla in ogni punto di $\operatorname{Spec} A$ esattamente quando $f$ è nilpotente.
:::

::: proof
Sia $f$ nilpotente, con $f^n = 0$, e sia $\mathfrak{p}$ un primo. Allora $f^n \in \mathfrak{p}$, e poiché $\mathfrak{p}$ è primo, un'induzione su $n$ dà $f \in \mathfrak{p}$.

Ora sia $f$ un elemento non nilpotente. Troviamo un primo che non contiene $f$. Sia $S = \{1, f, f^2, \dots\}$, che non contiene $0$. Sia $\Sigma$ l'insieme degli ideali $I$ di $A$ con $I \cap S = \emptyset$, ordinato per inclusione. Contiene $(0)$. L'unione di una catena non vuota in $\Sigma$ è un ideale, e non interseca $S$, quindi è un maggiorante in $\Sigma$. Per il lemma di Zorn (@thm:fld-zorn), $\Sigma$ ha un elemento massimale $\mathfrak{p}$.

Dimostriamo che $\mathfrak{p}$ è primo. Non è $A$, poiché $1 \in S$. Siano $a, b \notin \mathfrak{p}$. Gli ideali $\mathfrak{p} + (a)$ e $\mathfrak{p} + (b)$ sono più grandi di $\mathfrak{p}$, quindi non appartengono a $\Sigma$ e intersecano $S$. Dunque $f^m = x + ra$ e $f^n = y + sb$ per certi $x, y \in \mathfrak{p}$ e $r, s \in A$. Allora
$$ f^{m + n} = xy + xsb + ray + rs\,ab \in \mathfrak{p} + (ab) . $$
Se $ab \in \mathfrak{p}$, allora $f^{m + n}$ appartiene a $\mathfrak{p}$, in contraddizione con $\mathfrak{p} \cap S = \emptyset$. Dunque $ab \notin \mathfrak{p}$ e $\mathfrak{p}$ è primo. Non contiene $f$.
:::

::: lean thm:prsp-nilradical
:::

Per l'anello nullo i due membri dell'@eq:prsp-nilradical sono tutto l'anello, poiché un'intersezione vuota di ideali di $A$ è $A$. La dimostrazione segue la dimostrazione dell'esistenza degli ideali massimali (@prop:rquo-maximal-exists), con l'insieme $S$ al posto dell'elemento $1$.

::: definition def:prsp-radical (Radicale di un ideale)
Sia $I$ un ideale di $A$. Il **radicale di un ideale** $I$ è
$$ \operatorname{rad}(I) = \{ f \in A : f^n \in I \text{ per un certo } n \ge 1 \} . $$
:::

::: lean def:prsp-radical
:::

Quindi $\operatorname{nil}(A) = \operatorname{rad}(0)$. Sia $\pi : A \to A/I$ l'applicazione quoziente. Allora $f \in \operatorname{rad}(I)$ esattamente quando $\pi(f)$ è nilpotente, quindi $\operatorname{rad}(I) = \pi^{-1}(\operatorname{nil}(A/I))$. Questo mostra che $\operatorname{rad}(I)$ è un ideale che contiene $I$. A4 scrive $\sqrt{I}$ per lo stesso ideale.

::: corollary cor:prsp-radical-primes (Il radicale è l'intersezione dei primi che lo contengono)
Sia $I$ un ideale di $A$. Allora $\operatorname{rad}(I)$ è l'intersezione degli ideali primi di $A$ che contengono $I$.
:::

::: proof
Per il teorema di corrispondenza, $\mathfrak{p} \mapsto \pi(\mathfrak{p})$ è una biiezione dagli ideali che contengono $I$ agli ideali di $A/I$. Poiché $(A/I)/\pi(\mathfrak{p}) \cong A/\mathfrak{p}$, essa mette in corrispondenza i primi che contengono $I$ con i primi di $A/I$ (@thm:rquo-prime-maximal). Ora $f \in \operatorname{rad}(I)$ esattamente quando $\pi(f)$ è nilpotente. Per il @thm:prsp-nilradical ciò vale esattamente quando $\pi(f) \in \pi(\mathfrak{p})$ per ogni primo $\mathfrak{p} \supseteq I$. Poiché $\mathfrak{p} \supseteq I = \ker\pi$, questo significa $f \in \mathfrak{p}$.
:::

::: lean cor:prsp-radical-primes
:::

::: definition def:prsp-reduced (Anello ridotto e ideale radicale)
Un anello $A$ è un **anello ridotto** se $\operatorname{nil}(A) = 0$. Un ideale $I$ di $A$ è un **ideale radicale** se $\operatorname{rad}(I) = I$.
:::

::: lean def:prsp-reduced
:::

Un ideale $I$ è radicale esattamente quando $A/I$ è ridotto. Ogni ideale primo è radicale, e ogni intersezione di ideali radicali lo è, poiché $f^n \in \bigcap I_j$ implica $f \in I_j$ per ogni $j$. Per il @cor:prsp-radical-primes, gli ideali radicali sono esattamente le intersezioni di ideali primi. Un dominio d'integrità è ridotto, e lo è anche un prodotto di domini d'integrità. Per ogni anello $A$, il quoziente $A/\operatorname{nil}(A)$ è ridotto.

::: example ex:prsp-radical-zn (Radicale in $\mathbb{Z}$ e $k[x]$)
Sia $n = p_1^{e_1} \cdots p_r^{e_r}$ con primi distinti $p_i$ e tutti $e_i \ge 1$. I primi di $\mathbb{Z}$ che contengono $(n)$ sono $(p_1), \dots, (p_r)$, quindi $\operatorname{rad}(n) = (p_1) \cap \dots \cap (p_r) = (p_1 \cdots p_r)$. Quindi il nilradicale di $\mathbb{Z}/n$ è l'ideale generato da $p_1 \cdots p_r$, e $\mathbb{Z}/n$ è ridotto esattamente quando $n$ è privo di quadrati. Per $n = 12$ si ottiene $(6)$, e per $n = 72 = 2^3 \cdot 3^2$ si ottiene di nuovo $(6)$. In $k[x]$ il radicale di $(f)$ è generato dal prodotto dei fattori irriducibili monici distinti di $f$. Quindi $\operatorname{rad}(x^3 - x^2) = (x^2 - x)$.
:::

::: example ex:prsp-embedded (Una retta con un punto immerso)
Sia $I = (x^2, xy)$ in $k[x, y]$, uno degli anelli della @sec:a7-rings. Un primo che contiene $x^2$ contiene $x$. Quindi i primi che contengono $I$ sono i primi che contengono $x$, e $\operatorname{rad}(I) = (x)$, poiché $(x)$ è primo. In $A = k[x, y]/I$ il nilradicale è l'ideale della classe $\bar{x}$. Non è $0$, poiché $x \notin I$, ma $\bar{x}^2 = 0$. Il Capitolo 4 spiega che cosa $I$ registra nell'origine oltre alla retta $(x)$: un primo immerso.
:::

## Calcolo dello spettro di $\mathbb{Z}/n$

L'@ex:prsp-radical-zn si trasforma in un programma. La scomposizione di $n$ dà tutto.

::: algorithm alg:prsp-primes-zn (I primi e il nilradicale di $\mathbb{Z}/n$)
Ingressi: un intero $n \ge 2$. Uscita: gli ideali primi di $\mathbb{Z}/n$, un generatore di $\operatorname{nil}(\mathbb{Z}/n)$, e se $\mathbb{Z}/n$ è ridotto.

1. Trova i fattori primi distinti $p_1, \dots, p_r$ di $n$ con divisioni di prova fino a $\sqrt{n}$.
2. Restituisci gli ideali $(p_1), \dots, (p_r)$ di $\mathbb{Z}/n$.
3. Restituisci $p_1 \cdots p_r \bmod n$ come generatore del nilradicale.
4. Restituisci che $\mathbb{Z}/n$ è ridotto esattamente quando $p_1 \cdots p_r = n$.
:::

Per $n = 360 = 2^3 \cdot 3^2 \cdot 5$ il programma restituisce i primi $(2), (3), (5)$ e il generatore $30$. Per $n = 30$ restituisce $0$, poiché $30$ è privo di quadrati. Le divisioni di prova richiedono circa $\sqrt{n}$ passi.

```go file=examples/A7/spec/spec.go region=primes-zn
ps := rings.PrimeFactors(n) // the primes (p) of Z that contain n
r := 1
for _, p := range ps {
    r *= p // r is the product of the distinct primes, so (r) is the intersection of the (p)
}
return ZnSpectrum{Primes: ps, Nil: r % n, Reduced: r == n}
```

::: pitfall (Attenzione)
La somma di due ideali radicali non è sempre radicale. In $k[x, y]$ gli ideali $(y)$ e $(y - x^2)$ sono primi, la retta e la parabola. La loro somma è $(y, x^2)$, che contiene $x^2$ ma non $x$, come si vede ponendo $y = 0$. La somma ricorda che la parabola tocca la retta nell'origine. Il suo radicale è $(x, y)$.
:::

::: check chk:prsp-radical
1. Trova il nilradicale di $\mathbb{Z}/100$, e un nilpotente non nullo in esso.
2. $(x^2 + 1)$ è un ideale radicale di $\mathbb{R}[x]$? E $(x^2 - 2x + 1)$?
3. Perché un elemento nilpotente si annulla in ogni punto di $\operatorname{Spec} A$? Rispondi in una riga.
:::
