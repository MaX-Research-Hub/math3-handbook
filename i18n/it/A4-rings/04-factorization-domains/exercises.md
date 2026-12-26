---
title: Esercizi
source: content/A4-rings/04-factorization-domains/exercises.md
source_hash: "1dfa8397"
translator: agent
reviewed_by: ""
---

::: exercise exr:ufd-associates-zi {level=1}
In $\mathbb{Z}[i]$:

1. elenca i quattro associati di $3 + 2i$ e di $4 - i$;
2. stabilisci quali tra $1 + 3i$, $-3 + i$, $3 - i$ e $-1 - 3i$ sono associati di $3 + i$;
3. trova l'associato di $-5 - 2i$ con parte reale positiva e parte immaginaria non negativa.
:::

::: exercise exr:ufd-3-prime-zi {level=1}
$3$ è un elemento primo di $\mathbb{Z}[i]$? E $5$? Usa le nove classi di $\mathbb{Z}[i]/(3)$ nell'@ex:rquo-gaussian-mod-3, e il fattore $2 + i$ di $5$.
:::

::: exercise exr:ufd-gcd-algorithm {level=1}
Applica l'@alg:ufd-gaussian-gcd a $a = 4 + 7i$ e $b = 2 - i$. Scrivi ogni passo della divisione, trova $\gcd(a, b)$ e trova $s$, $t$ in $\mathbb{Z}[i]$ con $sa + tb = \gcd(a, b)$.
:::

::: exercise exr:ufd-sqrt-minus-two {level=2}
Sia $R = \mathbb{Z}[\sqrt{-2}]$ con la norma $N(a + b\sqrt{-2}) = a^2 + 2b^2$.

1. Dimostra che per $a$, $b \in R$ con $b \neq 0$ esistono $q$, $r$ con $a = qb + r$ e $N(r) \leq \tfrac34 N(b)$. Quindi $R$ è euclideo.
2. Scomponi $3$, $6$ e $11$ in irriducibili in $R$.
3. Dimostra che $\pm 1$ sono gli unici elementi invertibili, e che $1 + \sqrt{-2}$ e $1 - \sqrt{-2}$ non sono associati.
:::

::: exercise exr:ufd-3-sqrt-minus-five {level=2}
In $\mathbb{Z}[\sqrt{-5}]$, siano $P$, $Q$ e $Q'$ gli ideali della @sec:ufd-failure.

1. Dimostra che $3$ è irriducibile ma non primo.
2. Dimostra che $P = \{a + b\sqrt{-5} : a \equiv b \pmod 2\}$ e $Q = \{a + b\sqrt{-5} : a \equiv b \pmod 3\}$, e trova $Q'$ nello stesso modo. Deduci che i quozienti hanno rispettivamente 2, 3 e 3 elementi.
3. Dimostra che $QQ' = (3)$, $PQ = (1 + \sqrt{-5})$ e $PQ' = (1 - \sqrt{-5})$.
:::

::: exercise exr:ufd-associate-of-prime {level=2}
Sia $R$ un dominio, sia $p \in R$ e sia $u$ un elemento invertibile.

1. Dimostra che $up$ è irriducibile se $p$ è irriducibile, e che $up$ è primo se $p$ è primo.
2. Dimostra di nuovo la @prop:ufd-prime-irreducible, usando gli ideali: se $(p)$ è un ideale primo non nullo e $(p) \subseteq (a)$, mostra che $(a) = (p)$ oppure $(a) = R$.
:::

::: exercise exr:ufd-pid-prime-maximal {level=2}
Sia $R$ un dominio a ideali principali. Dimostra che ogni ideale primo non nullo di $R$ è massimale, e che è della forma $(p)$ per un $p$ irriducibile. Trova un dominio che non sia un dominio a ideali principali e che abbia un ideale primo non nullo non massimale.
:::

::: exercise exr:ufd-lcm {level=2}
Sia $R$ un dominio a fattorizzazione unica, con $a = u \prod p_j^{e_j}$ e $b = v \prod p_j^{f_j}$ come nella @sec:ufd-ufd, ammettendo esponenti uguali a $0$.

1. Dimostra che $d = \prod p_j^{\min(e_j, f_j)}$ è un massimo comune divisore di $a$ e $b$.
2. Un minimo comune multiplo di $a$ e $b$ è un multiplo comune che divide ogni multiplo comune. Dimostra che $m = \prod p_j^{\max(e_j, f_j)}$ è un minimo comune multiplo.
3. Dimostra che $dm \sim ab$.
:::

::: exercise exr:ufd-norm-prime {level=2}
Sia $R = \mathbb{Z}[\sqrt{d}]$ per un intero privo di quadrati $d < 0$, con la norma $N(a + b\sqrt d) = a^2 - db^2$.

1. Dimostra che un elemento la cui norma è un primo di $\mathbb{Z}$ è irriducibile.
2. Mostra con un esempio in $\mathbb{Z}[i]$ che un elemento irriducibile può non avere norma prima.
3. Dimostra che un elemento di $\mathbb{Z}[\sqrt{-5}]$ di norma $4$, $6$ o $9$ è irriducibile.
:::

::: exercise exr:ufd-factor-length {level=3}
Sia $R = \mathbb{Z}[\sqrt{-5}]$.

1. Dimostra che un elemento irriducibile di $R$ ha norma almeno 4.
2. Dimostra per induzione sulla norma che ogni elemento non nullo non invertibile $a$ è un prodotto di irriducibili, e che ogni prodotto di questo tipo ha al più $\log_4 N(a)$ fattori.
3. Trova tutte le scomposizioni di $6$ e di $9$ in irriducibili, a meno di ordine ed elementi invertibili.
:::

::: exercise exr:ufd-gaussian-primes-quotient {level=3}
Sia $\pi$ un primo gaussiano.

1. Se $N(\pi) = p$ è primo, dimostra che l'applicazione $\mathbb{Z} \to \mathbb{Z}[i]/(\pi)$ è suriettiva con nucleo $p\mathbb{Z}$, quindi $\mathbb{Z}[i]/(\pi) \cong \mathbb{F}_p$.
2. Se $\pi = q$ con $q \equiv 3 \pmod 4$, dimostra che $\mathbb{Z}[i]/(q)$ è un campo con $q^2$ elementi.
3. Concludi che $\mathbb{Z}[i]/(\pi)$ è un campo con $N(\pi)$ elementi, per ogni primo gaussiano $\pi$.
:::

::: exercise exr:ufd-zx-not-pid {level=3}
L'anello $\mathbb{Z}[x]$ è un dominio a fattorizzazione unica (Capitolo 5).

1. Dimostra che $1$ è un massimo comune divisore di $2$ e $x$ in $\mathbb{Z}[x]$, e che non esistono $s$, $t$ tali che $2s + xt = 1$. Quindi la @prop:ufd-pid-bezout non vale in un dominio a fattorizzazione unica.
2. Dimostra che l'elemento irriducibile $x$ genera un ideale primo che non è massimale.
3. In $F[x, y]$ per un campo $F$, dimostra che $\gcd(x, y) = 1$ e che $(x, y)$ non è principale.
:::

::: exercise exr:ufd-semigroup-ring {level=3}
Sia $R = \mathbb{Z}[x^2, x^3]$, l'insieme dei polinomi a coefficienti in $\mathbb{Z}$ senza termine di primo grado in $x$.

1. Dimostra che gli elementi invertibili di $R$ sono $\pm 1$, e che $x^2$ e $x^3$ sono irriducibili in $R$.
2. Dimostra che $x^6 = x^2 \cdot x^2 \cdot x^2 = x^3 \cdot x^3$ sono due scomposizioni in irriducibili con un numero diverso di fattori.
3. Dimostra che $x^5$ e $x^6$ non hanno massimo comune divisore in $R$.
:::

::: exercise exr:ufd-eisenstein-integers {level=3}
Sia $\omega = (-1 + \sqrt{-3})/2$ e $R = \mathbb{Z}[\omega] = \{a + b\omega : a, b \in \mathbb{Z}\}$, con $N(a + b\omega) = a^2 - ab + b^2$.

1. Dimostra che $R$ è un anello, che $N(\alpha) = \alpha\bar\alpha$, e che gli elementi invertibili sono $\pm 1$, $\pm\omega$, $\pm\omega^2$.
2. Dimostra che ogni numero complesso è a distanza minore di 1 da un punto di $R$. Deduci che $R$ è euclideo rispetto a $N$.
3. Dimostra che $3 = -\omega^2 (1 - \omega)^2$, che $2$ è primo in $R$, e che $7 = (3 + \omega)(3 + \omega^2)$.
:::

::: exercise exr:ufd-sum-two-squares-n {level=3}
Sia $n \geq 1$ un intero.

1. Dimostra che $n$ è una somma di due quadrati se e solo se $n = N(\alpha)$ per un certo $\alpha \in \mathbb{Z}[i]$.
2. Usa il @thm:ufd-gaussian-primes per dimostrare che $n$ è una somma di due quadrati se e solo se ogni primo $q \equiv 3 \pmod 4$ divide $n$ a una potenza pari.
3. Scrivi $65$ come somma di due quadrati in due modi non collegati da ordine e segni, e spiega i due modi tramite i fattori di $65$ in $\mathbb{Z}[i]$.
:::

::: exercise exr:ufd-kummer {level=4 source=kummer1847}
Kummer descrisse un fattore primo «ideale» tramite un test: una congruenza che stabilisce se il primo «ideale» divide un dato numero. Segui la sua idea in $R = \mathbb{Z}[\sqrt{-5}]$, con $\alpha = a + b\sqrt{-5}$.

1. Diciamo che il primo «ideale» $\mathfrak p$ divide $\alpha$ quando $a \equiv b \pmod 2$, che $\mathfrak q$ divide $\alpha$ quando $a \equiv b \pmod 3$, e che $\mathfrak q'$ divide $\alpha$ quando $a \equiv -b \pmod 3$. Dimostra che ogni test è primo: se vale per $\alpha\beta$, vale per $\alpha$ oppure per $\beta$.
2. Dimostra che nessun elemento $\gamma$ di $R$ ha la proprietà «$\gamma \mid \alpha$ se e solo se $\mathfrak p$ divide $\alpha$». Quindi $\mathfrak p$ è solo «ideale»: non è un elemento di $R$.
3. Definisci l'esponente di $\mathfrak p$ in $\alpha$ come il più grande $k$ tale che $\alpha \in P^k$, e analogamente per $\mathfrak q$ e $\mathfrak q'$. Trova gli esponenti in $2$, $3$, $1 + \sqrt{-5}$ e $1 - \sqrt{-5}$, e dimostra che entrambe le scomposizioni di $6$ danno $\mathfrak p^2 \mathfrak q \mathfrak q'$.
4. Dimostra che $P^2$, $Q^2$ e $Q'^2$ sono ideali principali. Quindi il quadrato di ogni primo «ideale» è un elemento di $R$.
:::

::: exercise exr:ufd-motzkin {level=4 source=motzkin1949}
Sia $\theta = (1 + \sqrt{-19})/2$ e $R = \mathbb{Z}[\theta]$, con $N(a + b\theta) = a^2 + ab + 5b^2$. Segui l'argomento di Motzkin per dimostrare che $R$ non ha una funzione euclidea.

1. Dimostra che $N$ è moltiplicativa, che gli elementi invertibili di $R$ sono $\pm 1$, e che nessun elemento ha norma $2$ o $3$.
2. Supponiamo che $\delta$ sia una funzione euclidea su $R$. Sia $u$ un elemento non nullo non invertibile con il valore minimo di $\delta$. Dimostra che ogni elemento di $R$ è congruente modulo $u$ a $0$, $1$ oppure $-1$.
3. Deduci che $u$ divide $2$ oppure $3$, e quindi che $u$ è un associato di $2$ oppure di $3$.
4. Dimostra che $R/(2)$ ha 4 elementi e $R/(3)$ ne ha 9, e concludi.
:::

::: exercise exr:ufd-factor-compute {level=2 compute=true}
Usa il pacchetto `gaussint` dell'@alg:ufd-gaussian-factor.

1. Scomponi $2025 + 1000i$, $10^6 + i$ e $12345 + 6789i$, e verifica ogni risultato con `Product`.
2. Per $x = 10^3$, $10^4$, $10^5$ e $10^6$, conta i primi gaussiani in forma normale di norma al più $x$. Confronta i conteggi con $x / \ln x$.
3. Per ogni primo $p \equiv 1 \pmod 4$ inferiore a $10^6$, calcola $a$ e $b$ con `TwoSquares`, e verifica che $a^2 + b^2 = p$. Quanto tempo richiede la verifica?
:::

## Parliamone

- In $\mathbb{Z}$ le parole «primo» e «irriducibile» hanno lo stesso significato, e la maggior parte di noi impara la definizione di numero irriducibile come se fosse la definizione di primo. Discuti con un amico perché la definizione algebrica di primo è il lemma di Euclide.
- La dimostrazione che un dominio a ideali principali è un dominio a fattorizzazione unica non usa mai la divisione con resto. Spiega a un amico perché l'esistenza delle scomposizioni richiede un argomento per catene in un dominio a ideali principali, mentre in $\mathbb{Z}$ richiede solo l'induzione sulla grandezza del numero.
- L'errore di Lamé consistette nell'usare una proprietà di $\mathbb{Z}$ in un anello dove essa non vale. Rifletti su altri casi in cui una regola familiare degli interi fallisce in un anello più grande.
- Un piccolo progetto: disegna i primi gaussiani di norma al più 1000 e cerca schemi. Confronta i primi sugli assi con i primi sulle rette $b = \pm a$.
