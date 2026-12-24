---
title: Soluzioni
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/solutions.md
source_hash: "cb36c3c1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:logl-product
1. $16 \cdot 32 = 512 = 2^9$, e $\log_2 16 + \log_2 32 = 4 + 5 = 9$.
2. $\log 12 = 2 \log 2 + \log 3 \approx 1.0791$ e $\log 0.5 = -\log 2 \approx -0.3010$.
3. $\log_5 (4 \cdot 6.25) = \log_5 25 = 2$.
4. A $10 \log 4 \approx 6.02$ cm. Poiché $4 = 2 \cdot 2$, $\log 4 = 2 \log 2$.
:::

::: answer chk:logl-quotient-power
1. $\log_6 36 = 2$.
2. $\sqrt[3]{16} = 2^{4/3}$, quindi $\frac43$. Poi, $\log 10^{-4.5} = -4.5$.
3. $2 \ln x + \ln y - 3$.
4. $\log_2 \frac{216}{27} = \log_2 8 = 3$.
5. $50 \cdot 0.4771 \approx 23.86$, quindi 24 cifre.
:::

::: answer chk:logl-change-base
1. $\log_7 100 = \frac{2}{\log 7} \approx 2.367$, e $7^{2.367} \approx 100.0$.
2. $\log_{27} 3 = \frac13$, poiché $27^{1/3} = 3$. Poi, $\log_9 27 = \frac{\log_3 27}{\log_3 9} = \frac32$.
3. $\log_{25} x = \frac{\log_5 x}{\log_5 25} = \frac12 \log_5 x$.
4. $\frac{\ln 5}{\ln 2} \cdot \frac{\ln 8}{\ln 5} = \frac{\ln 8}{\ln 2} = \log_2 8 = 3$.
:::

::: answer chk:logl-pitfalls
1. No. $\log 2 + \log 3 = \log 6 \approx 0.778$, e $\log 5 \approx 0.699$.
2. $(\log 0.01)^2 = (-2)^2 = 4$ e $\log(0.01^2) = \log 10^{-4} = -4$.
3. $\frac{\log 81}{\log 3} = 4 = \log_3 81$ per il cambiamento di base, e $\log 27 \approx 1.431$.
4. Per ogni $x > 0$. Per $x < 0$ il membro di destra non ha valore.
:::

::: answer chk:logl-tables
1. $\log 2.93 \approx 0.4669$ e $\log 0.0293 \approx -2 + 0.4669 = -1.5331$.
2. $0.3424 + 0.3979 = 0.7403$. Questo è $\log 5.5$, perché $2.2 \cdot 2.5 = 5.5$. L'ultima cifra decimale differisce da $0.7404$ di 1, perché ogni valore della tabella è arrotondato.
3. $3 \cdot 2.5 = 7.5$.
4. Il segno $x$ si trova alla distanza $k \log x$. Da 1 a 2 la distanza è $0.301\,k$, e da 9 a 10 è $0.046\,k$. Lunghezze uguali sulla scala corrispondono a rapporti uguali, non a differenze uguali.
:::

## Esercizi

::: solution exr:logl-evaluate
$\log_2 8 = 3$, $\log_6 36 = 2$, $\log 100 = 2$, $\log_3 27 = 3$ e $\log_5 125^{1/4} = \frac34$.
:::

::: solution exr:logl-from-two
$\log 6 \approx 0.7781$, $\log 1.5 \approx 0.1761$, $\log 0.25 \approx -0.6020$, $\log 72 = 3\log 2 + 2\log 3 \approx 1.8572$, $\log 5 = 1 - \log 2 \approx 0.6990$ e $\log \sqrt{12} \approx 0.5396$.
:::

::: solution exr:logl-expand
1. $2 + 3 \log x$
2. $\log_2 x - 2 - \log_2 y$
3. $2 + \frac12 \ln x$
4. $2 \log_3 x + \frac13 \log_3 y - 2 - 4 \log_3 z$
:::

::: solution exr:logl-combine
1. $\log \frac{x y^2}{z^3}$
2. $\log_3 \frac{\sqrt{x}}{9}$
3. $\ln \frac{ae}{b}$
4. $\log \frac{8 \cdot 5}{10} = \log 4$
:::

::: solution exr:logl-calculator
$\log_5 17 \approx 1.760$, $\log_{0.5} 10 \approx -3.322$ e $\log_{12} 1000 \approx 2.780$.
:::

::: solution exr:logl-swap
$1$, $\frac12$, $-4$ e $\frac{\log_2 8}{\log_2 \sqrt{2}} = \frac{3}{1/2} = 6$.
:::

::: solution exr:logl-true-false
1. Falso: per $x = 10$, $\log 20 \approx 1.301$ e $2 \log 10 = 2$.
2. Vero, per la proprietà del quoziente e $\log 10 = 1$.
3. Falso: per $x = 10$, $\log 20 \ne 2$.
4. Vero, per la proprietà della potenza con $r = \frac12$.
5. Falso: per $x = 100$, $\log 10^6 = 6$ e $2^3 = 8$.
:::

::: solution exr:logl-count-digits
$40 \cdot 0.84510 \approx 33.80$, quindi $7^{40}$ ha 34 cifre. $1000 \cdot 0.30103 \approx 301.03$, quindi $2^{1000}$ ha 302 cifre.
:::

::: solution exr:logl-paper-rule
I risultati sono 6, 7.5 e 3.2. Per dividere 8 per 2.5, poni il 2.5 della scala C sopra l'8 della scala D e leggi sulla scala D sotto l'1 della scala C.
:::

::: solution exr:logl-chain
Riporta tutti e tre i logaritmi alla base $e$: $\frac{\ln b}{\ln a} \cdot \frac{\ln c}{\ln b} \cdot \frac{\ln a}{\ln c} = 1$.
:::

::: solution exr:logl-power-base
Passando alla base $b$, $\log_{b^m} x = \frac{\log_b x}{\log_b b^m} = \frac{1}{m} \log_b x$. Quindi $\log_8 32 = \frac13 \log_2 32 = \frac53$ e $\log_{\sqrt{3}} 27 = 2 \log_3 27 = 6$.
:::

::: solution exr:logl-swap-powers
Il logaritmo in base $b$ del membro di sinistra è $\log_b c \cdot \log_b a$, per la proprietà della potenza. Il logaritmo del membro di destra è $\log_b a \cdot \log_b c$. Logaritmi uguali vengono da numeri uguali. Verifica: $4^{\log_2 8} = 4^3 = 64$ e $8^{\log_2 4} = 8^2 = 64$.
:::

::: solution exr:logl-quotient-again
$\log_b \frac{x}{y} = \log_b \left(x \cdot \frac1y\right) = \log_b x + \log_b \frac1y = \log_b x - \log_b y$.
:::

::: solution exr:logl-sum-true
L'equazione vale quando $a + b = ab$, cioè quando $b(a - 1) = a$. Per $a \le 1$ non esiste un $b$ positivo. Per $a > 1$, $b = \frac{a}{a - 1} > 1$. Due coppie: $a = b = 2$, e $a = 3$, $b = 1.5$.
:::

::: solution exr:logl-bounds
$2^{10} > 10^3$ dà $10 \log 2 > 3$, e $2^{13} < 10^4$ dà $13 \log 2 < 4$. Poiché $\log_2 10 = \frac{1}{\log 2}$, si ottiene $3.25 < \log_2 10 < \frac{10}{3}$.
:::

::: hint exr:logl-not-fraction
Poiché $\log_2 3 > 0$, supponiamo che $\log_2 3 = \frac{p}{q}$ con $p, q \ge 1$. Allora $3^q = 2^p$, e un membro è dispari mentre l'altro è pari. Per $\log 2 = \frac{p}{q}$si ottiene $2^q = 10^p = 2^p 5^p$. Dividi per $2^p$.
:::

::: hint exr:logl-squares-scale
Il segno $x^2$ della scala A si trova alla distanza $\frac{k}{2} \log x^2 = k \log x$. Per $\sqrt{20}$, trova 20 sulla metà destra della scala A e leggi circa 4.47 sulla scala D.
:::

::: hint exr:logl-product-base
Per la @prop:logl-swap, $\frac{1}{\log_{ab} x} = \log_x (ab)$. Usa la proprietà del prodotto. L'esempio dà $\frac16 + \frac13 = \frac12$, quindi $\log_8 x = 2$ e $x = 64$.
:::
