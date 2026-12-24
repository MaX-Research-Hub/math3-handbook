---
title: "Le proprietà restano vere"
source: content/S18-exponentials-and-logarithms/03-real-exponents/03-rexp-laws.md
source_hash: "3c4db1c9"
translator: agent
reviewed_by: ""
---

Abbiamo costruito $b^x$ per $x$ reale in modo che la regola d'ordine restasse vera. Le proprietà delle potenze restano vere anche per gli esponenti reali? $2^{\sqrt{2}} \cdot 2^{\sqrt{2}}$ è uguale a $2^{2\sqrt{2}}$? In questa sezione dimostriamo che tutte le leggi di S15 valgono per gli esponenti reali, con la stessa morsa della @sec:rexp-squeeze.

## La regola d'ordine per gli esponenti reali

Serve un fatto sulla retta dei numeri reali: tra due numeri reali diversi c'è sempre un numero razionale. Per $x < y$, tronca lo sviluppo decimale di $y$ dopo un numero sufficiente di cifre. Il numero ottenuto è una frazione, è al massimo $y$ ed è maggiore di $x$ se il troncamento è abbastanza lontano.

::: proposition prop:rexp-order-real (La regola d'ordine per gli esponenti reali)
Sia $b > 1$ e siano $x < y$ numeri reali. Allora $b^x < b^y$.
:::

::: proof
Scegliamo i numeri razionali $r$ e $s$ con $x < r < s < y$. Per la @def:rexp-real-power, $b^x \le b^r$, perché $x \le r$. Allo stesso modo $b^s \le b^y$. Per la @prop:rexp-order, $b^r < b^s$. Insieme, $b^x \le b^r < b^s \le b^y$.
:::

Quindi la funzione $x \mapsto b^x$ su tutti i numeri reali è crescente per $b > 1$. Inoltre $b^x > 0$ per ogni $x$: per un numero razionale $r \le x$ si ha $b^x \ge b^r > 0$.

## La proprietà del prodotto

::: theorem thm:rexp-laws (Le proprietà delle potenze per gli esponenti reali)
Siano $a > 0$ e $b > 0$ e siano $x$ e $y$ numeri reali. Allora
$$b^x \cdot b^y = b^{x + y}, \qquad \frac{b^x}{b^y} = b^{x - y}, \qquad \left(b^x\right)^y = b^{xy}, \qquad (ab)^x = a^x b^x.$$
:::

Dimostriamo per esteso la prima proprietà per $b > 1$, e poi la seconda e la terza. La quarta proprietà ha una dimostrazione dello stesso tipo, nell'@exr:rexp-product-bases. Il caso $0 < b < 1$ segue dal caso $\frac{1}{b} > 1$, come nella @sec:rexp-bases.

::: proof
Sia $\varepsilon$ un numero positivo piccolo. Scegliamo numeri razionali $r \le x \le s$ e $r' \le y \le s'$ con $s - r \le \frac{1}{n}$ e $s' - r' \le \frac{1}{n}$, per un numero intero $n$ che fissiamo più avanti. Per definizione,
$$b^r \le b^x \le b^s \quad \text{e} \quad b^{r'} \le b^y \le b^{s'}.$$
Tutti questi numeri sono positivi, quindi possiamo moltiplicare le due righe: $b^{r + r'} \le b^x b^y \le b^{s + s'}$, per la proprietà delle potenze con esponente razionale. Inoltre $r + r' \le x + y \le s + s'$, quindi $b^{r + r'} \le b^{x + y} \le b^{s + s'}$ per la regola d'ordine. Quindi entrambi i numeri $b^x b^y$ e $b^{x + y}$ appartengono all'intervallo da $b^{r + r'}$ a $b^{s + s'}$. La suaampiezza è
$$b^{s + s'} - b^{r + r'} = b^{r + r'}\left(b^{(s - r) + (s' - r')} - 1\right) \le b^{s + s'}\left(b^{2/n} - 1\right) \le b^{s + s'} \cdot \frac{b^2 - 1}{n},$$
per la regola d'ordine e la @prop:rexp-root-bound per la base $b^2$. Qui $s + s' \le x + y + 2$, quindi il fattore $b^{s + s'}$ resta minore di un numero fisso, per esempio $b^t$ per un numero intero $t \ge x + y + 2$. Perciò per $n$ grande l'ampiezza è minore di $\varepsilon$. Due numeri che stanno in intervalli di ampiezza arbitrariamente piccola sono uguali, come nella @sec:rexp-squeeze. Quindi $b^x b^y = b^{x + y}$.
:::

La @fig:rexp-product-squeeze mostra l'idea della dimostrazione: due numeri catturati nello stesso piccolo intervallo.

::: figure fig:rexp-product-squeeze {fig=s18-rexp-product-squeeze width=0.9}
La dimostrazione della proprietà del prodotto per $b = 2$ e $x = y = \sqrt{2}$, con una cifra decimale. Sia $2^{\sqrt{2}} \cdot 2^{\sqrt{2}}$ sia $2^{2\sqrt{2}}$ stanno tra $2^{2.8}$ e $2^{3.0}$. Con più decimali l'intervallo si restringe e contiene sempre entrambi i numeri.
:::

La proprietà del quoziente segue dalla proprietà del prodotto: $b^{x - y} \cdot b^y = b^x$, quindi $b^{x - y} = \frac{b^x}{b^y}$. Con $x = 0$ si ottiene $b^{-y} = \frac{1}{b^y}$.

Per la proprietà della potenza di potenza, siano $b > 1$ e $x, y > 0$. Il passo principale riguarda l'ordine delle basi: per $0 < u < v$ e un razionale $q > 0$ si ha $u^q < v^q$, come dimostrerai nell'@exr:rexp-base-order. Con i numeri razionali $0 < r \le x \le s$ e $0 < r' \le y \le s'$, questo passo e la regola d'ordine danno
$$b^{rr'} = \left(b^r\right)^{r'} \le \left(b^x\right)^{r'} \le \left(b^x\right)^y \le \left(b^x\right)^{s'} \le \left(b^s\right)^{s'} = b^{ss'}.$$
Inoltre $b^{rr'} \le b^{xy} \le b^{ss'}$, poiché $rr' \le xy \le ss'$. L'intervallo si restringe come prima, quindi $\left(b^x\right)^y = b^{xy}$. Gli altri segni di $x$ e $y$ seguono con $b^{-x} = \frac{1}{b^x}$.

## Usare le leggi

::: example ex:rexp-root-two-twice
$\left(2^{\sqrt{2}}\right)^{\sqrt{2}} = 2^{\sqrt{2} \cdot \sqrt{2}} = 2^2 = 4$. Qui un esponente irrazionale applicato due volte dà un numero intero. La @fig:rexp-two-steps mostra i due passi.
:::

::: figure fig:rexp-two-steps {fig=s18-rexp-two-steps width=0.85}
I due passi della potenza $\sqrt{2}$. Il primo passo porta 2 a $2^{\sqrt{2}} \approx 2.665$. Il secondo porta $2^{\sqrt{2}}$ a $\left(2^{\sqrt{2}}\right)^{\sqrt{2}} = 2^2 = 4$.
:::

::: example ex:rexp-simplify
Semplifica per $a > 0$:

(a) $3^{1 + \sqrt{5}} \cdot 3^{1 - \sqrt{5}} = 3^{(1 + \sqrt{5}) + (1 - \sqrt{5})} = 3^2 = 9$.

(b) $\dfrac{a^{\pi + 2}}{a^{\pi}} = a^{(\pi + 2) - \pi} = a^2$.

(c) $\left(a^{\sqrt{3}}\right)^{\sqrt{12}} = a^{\sqrt{36}} = a^6$.

(d) $2^{\sqrt{2}} \cdot 5^{\sqrt{2}} = 10^{\sqrt{2}}$, per la proprietà del prodotto con basi diverse.
:::

::: pitfall pit:rexp-multiply-exponents (Moltiplicare quando si dovrebbe sommare)
Ben scrive $2^{\sqrt{2}} \cdot 2^{\sqrt{2}} = 2^{\sqrt{2} \cdot \sqrt{2}} = 2^2 = 4$. Ma un prodotto di potenze con la stessa base somma gli esponenti: $2^{\sqrt{2}} \cdot 2^{\sqrt{2}} = 2^{2\sqrt{2}} \approx 7.10$. Gli esponenti si moltiplicano solo per una potenza di potenza, come nell'@ex:rexp-root-two-twice. Un controllo con numeri interi smaschera l'errore: $2^3 \cdot 2^3 = 64$, non $2^9$.
:::

::: check chk:rexp-laws
1. Semplifica $5^{\sqrt{3}} \cdot 5^{2 - \sqrt{3}}$ e $\left(7^{\sqrt{2}}\right)^{\sqrt{8}}$.
2. Scrivi $\dfrac{4^{\pi}}{2^{\pi}}$ come un'unica potenza.
3. $\left(3^{\sqrt{2}}\right)^2$ è uguale a $3^{\sqrt{2} + 2}$ oppure a $3^{2\sqrt{2}}$?
4. Trova due numeri razionali tra $\sqrt{2}$ e $1.415$.
:::
