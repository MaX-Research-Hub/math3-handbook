---
title: Soluzioni
source: content/S21-counting-and-probability/10-bayes-rule/solutions.md
source_hash: "2142ee95"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bay-test
1. Il tasso di falsi positivi è $1 - 0.9 = 0.1$, cioè il 10%.
2. Su 10 000 persone, 500 sono malate: 400 hanno un risultato positivo e 100 uno negativo. Le altre 9500 sono sane: 950 hanno un risultato positivo e 8550 uno negativo. In totale, 1350 risultati sono positivi e 8650 sono negativi.
3. $P(I \mid T) = \frac{400}{1350} = \frac{8}{27} \approx 0.30$ e $P(I \mid T^{c}) = \frac{100}{8650} = \frac{2}{173} \approx 0.012$.
:::

::: answer chk:bay-rule
1. $P(B) = 0.7 \cdot 0.2 + 0.1 \cdot 0.8 = 0.22$, e $P(A \mid B) = \frac{0.14}{0.22} = \frac{7}{11}$.
2. $\frac{0.99 \cdot 0.01}{0.99 \cdot 0.01 + 0.01 \cdot 0.99} = \frac{1}{2}$. Anche con questo buon test, un risultato positivo dà solo una probabilità su due.
3. Il termine $0.05 \cdot 0.99 = 0.0495$ al denominatore, il cammino che passa per «sano» e arriva a «positivo».
:::

::: answer chk:bay-causes
1. $P(\text{non difettoso}) = 1 - 0.021 = 0.979$, e il cammino che passa per la fabbrica 3 ha probabilità $0.2 \cdot 0.95 = 0.19$. Quindi la risposta è $\frac{0.19}{0.979} = \frac{190}{979} \approx 0.19$.
2. Ogni scatola ha probabilità $\frac{1}{3}$, e $P(\text{oro} \mid \text{scatola } 1) = 1$, $P(\text{oro} \mid \text{scatola } 2) = \frac{1}{2}$, $P(\text{oro} \mid \text{scatola } 3) = 0$. L'altra moneta è d'oro esattamente quando la scatola è la numero 1, e $P(\text{scatola } 1 \mid \text{oro}) = \frac{\frac{1}{3}}{\frac{1}{3} + \frac{1}{6}} = \frac{2}{3}$.
3. $P(H \mid C_1) = \frac{1}{3}$, $P(H \mid C_2) = P(H \mid C_3) = \frac{1}{2}$ e $P(H \mid C_4) = 0$. Il denominatore è $\frac{1}{4} \left( \frac{1}{3} + \frac{1}{2} + \frac{1}{2} \right) = \frac{1}{3}$. Quindi $P(C_1 \mid H) = \frac{1}{4}$ e $P(C_2 \mid H) = \frac{3}{8}$.
:::

::: answer chk:bay-update
1. Le quote sono 1 a 4 e 9 a 1. La quota 3 a 7 dà la probabilità $\frac{3}{10}$.
2. Per un risultato positivo, $\frac{0.8}{0.1} = 8$. Per un risultato negativo, $\frac{0.2}{0.9} = \frac{2}{9}$.
3. La quota iniziale è 5 a 95, cioè $\frac{1}{19}$. Dopo due risultati positivi è $\frac{1}{19} \cdot 8 \cdot 8 = \frac{64}{19}$, quindi la probabilità è $\frac{64}{83} \approx 0.77$.
:::

## Esercizi

::: solution exr:bay-table
Su 10 000 persone, 200 sono malate: 190 positive e 10 negative. Delle 9800 persone sane, 980 sono positive e 8820 negative. Quindi $P(I \mid T) = \frac{190}{190 + 980} = \frac{19}{117} \approx 0.16$ e $P(I \mid T^{c}) = \frac{10}{10 + 8820} = \frac{1}{883} \approx 0.0011$.
:::

::: solution exr:bay-formula
$P(B) = 0.6 \cdot 0.3 + 0.2 \cdot 0.7 = 0.32$. $P(A \mid B) = \frac{0.18}{0.32} = \frac{9}{16}$. Inoltre $P(B^{c}) = 0.68$ e $P(B^{c} \mid A) \cdot P(A) = 0.4 \cdot 0.3 = 0.12$, quindi $P(A \mid B^{c}) = \frac{0.12}{0.68} = \frac{3}{17}$.
:::

::: solution exr:bay-words
La sensibilità è 85%, la specificità è 92% e la prevalenza è 0.3%. Allora
$$ P(I \mid T) = \frac{0.85 \cdot 0.003}{0.85 \cdot 0.003 + 0.08 \cdot 0.997} = \frac{0.00255}{0.08231} \approx 0.031. $$
Circa 3 risultati positivi su 100 vengono da persone con un tumore.
:::

::: solution exr:bay-odds-convert
$\frac{1}{2}$ dà 1 a 1, $\frac{3}{4}$ dà 3 a 1 e $0.01$ dà 1 a 99. La quota 1 a 4 dà $\frac{1}{5}$, e 5 a 2 dà $\frac{5}{7}$.
:::

::: solution exr:bay-bags
$P(\text{rosso} \mid A) = \frac{3}{5}$ e $P(\text{rosso} \mid B) = \frac{1}{5}$, e ogni sacchetto ha probabilità $\frac{1}{2}$. Quindi $P(A \mid \text{rosso}) = \frac{\frac{3}{10}}{\frac{3}{10} + \frac{1}{10}} = \frac{3}{4}$.
:::

::: solution exr:bay-forecast
$\frac{0.9 \cdot 0.2}{0.9 \cdot 0.2 + 0.1 \cdot 0.8} = \frac{0.18}{0.26} = \frac{9}{13} \approx 0.69$.
:::

::: solution exr:bay-machines
I cammini verso «difettoso» sono $0.25 \cdot 0.05 = 0.0125$, $0.35 \cdot 0.04 = 0.014$ e $0.40 \cdot 0.02 = 0.008$, con somma $0.0345$. Quindi le probabilità sono $\frac{125}{345} = \frac{25}{69} \approx 0.36$, $\frac{140}{345} = \frac{28}{69} \approx 0.41$ e $\frac{80}{345} = \frac{16}{69} \approx 0.23$.
:::

::: solution exr:bay-clinic
(a) 10 persone, dalla tabella dell'@ex:bay-table. (b) Su 10 000 pazienti, 3000 sono malati: 2700 positivi e 300 negativi. Dei 7000 pazienti sani, 350 sono positivi e 6650 negativi. Quindi $P(I \mid T) = \frac{2700}{3050} = \frac{54}{61} \approx 0.89$ e $P(I \mid T^{c}) = \frac{300}{6950} = \frac{6}{139} \approx 0.043$. Nella clinica un risultato positivo significa molto di più, e uno negativo significa meno.
:::

::: solution exr:bay-rare
$$ P(I \mid T) = \frac{0.99 \cdot 0.0001}{0.99 \cdot 0.0001 + 0.01 \cdot 0.9999} = \frac{99}{99 + 9999} = \frac{99}{10\,098} = \frac{1}{102}. $$
Moltiplica numeratore e denominatore per $10^6$ per ottenere numeri interi.
:::

::: solution exr:bay-taxi
Sia $B$ «il taxi era blu» e $S$ «il testimone dice blu». Allora $P(S \mid B) = 0.8$ e $P(S \mid B^{c}) = 0.2$. Quindi $P(B \mid S) = \frac{0.8 \cdot 0.15}{0.8 \cdot 0.15 + 0.2 \cdot 0.85} = \frac{0.12}{0.29} = \frac{12}{29} \approx 0.41$. Il taxi era più probabilmente verde, anche se il testimone ha ragione l'80% delle volte.
:::

::: solution exr:bay-what-specificity
(a) $P(I \mid T) \ge \frac{1}{2}$ significa che il cammino per «malato» vale almeno quanto il cammino per «sano»: $s \cdot 0.01 \ge 0.05 \cdot 0.99 = 0.0495$. Questo richiede $s \ge 4.95$, ma $s \le 1$. (b) Sia $f$ il tasso di falsi positivi. Serve $0.9 \cdot 0.01 \ge f \cdot 0.99$, quindi $f \le \frac{0.009}{0.99} = \frac{1}{110}$. La specificità deve essere almeno $\frac{109}{110} \approx 99.1\%$.
:::

::: solution exr:bay-plus-minus
La quota iniziale è $\frac{1}{19}$. I rapporti di verosimiglianza sono 8 per un risultato positivo e $\frac{2}{9}$ per uno negativo. Quindi la quota finale è $\frac{1}{19} \cdot 8 \cdot \frac{2}{9} = \frac{16}{171}$, e la probabilità è $\frac{16}{187} \approx 0.086$.
:::

::: solution exr:bay-four-doors
Cambiando perdi solo quando l'auto è dietro la porta 1, che ha probabilità $\frac{1}{4}$. In ogni altro caso, il conduttore deve lasciare l'auto dietro l'ultima porta chiusa. Quindi cambiare vince con probabilità $\frac{3}{4}$. Con il teorema di Bayes: supponi che il conduttore lasci la porta 4 chiusa. Allora $P(H \mid C_1) = \frac{1}{3}$, $P(H \mid C_4) = 1$ e $P(H \mid C_2) = P(H \mid C_3) = 0$, quindi $P(C_4 \mid H) = \frac{\frac{1}{4}}{\frac{1}{12} + \frac{1}{4}} = \frac{3}{4}$.
:::

::: hint exr:bay-raise
Per (a), la somma dei numeratori è il denominatore. Per (b), dividi l'equazione del @thm:cnd-swap per $P(A_j) \cdot P(B)$.
:::

::: solution exr:bay-raise
(a) Le $k$ risposte hanno lo stesso denominatore, e i loro numeratori hanno somma $P(B \mid A_1) P(A_1) + \dots + P(B \mid A_k) P(A_k)$, che è il denominatore. Quindi la somma è 1. (b) Per il @thm:cnd-swap, $\frac{P(A_j \mid B)}{P(A_j)} = \frac{P(B \mid A_j)}{P(B)}$. Il primo membro è maggiore di 1 esattamente quando il secondo membro è maggiore di 1. Quindi la notizia $B$ rende una causa più probabile esattamente quando quella causa rende $B$ più probabile della sua media.
:::

::: hint exr:bay-order
Usa il @thm:bay-odds due volte, e nota che $L_1 L_2 = L_2 L_1$. Per la coppia, usa l'indipendenza per scrivere $P(T_1 \cap T_2 \mid I) = P(T_1 \mid I) \cdot P(T_2 \mid I)$.
:::

::: solution exr:bay-order
Sia $o$ la quota iniziale. Nell'ordine test 1 poi test 2, il @thm:bay-odds dà $L_1 o$ dopo il primo risultato e $L_2 L_1 o$ dopo il secondo. Nell'altro ordine dà $L_1 L_2 o$. I due numeri sono uguali, quindi le probabilità sono uguali. Per la coppia di risultati, l'indipendenza per i malati e per i sani dà
$$ \frac{P(T_1 \cap T_2 \mid I)}{P(T_1 \cap T_2 \mid I^{c})} = \frac{P(T_1 \mid I) \, P(T_2 \mid I)}{P(T_1 \mid I^{c}) \, P(T_2 \mid I^{c})} = L_1 L_2. $$
:::

::: hint exr:bay-random-host
Se l'auto è dietro la porta 3 e lui apre la porta 3, non c'è una capra dietro.
:::

::: solution exr:bay-random-host
Se l'auto è dietro la porta 1, lui apre la porta 3 con probabilità $\frac{1}{2}$, e c'è sempre una capra dietro: $P(G \mid C_1) = \frac{1}{2}$. Se l'auto è dietro la porta 2, lui apre la porta 3 con probabilità $\frac{1}{2}$, e c'è una capra dietro: $P(G \mid C_2) = \frac{1}{2}$. Se l'auto è dietro la porta 3, l'evento $G$ non può verificarsi: $P(G \mid C_3) = 0$. Il denominatore è $\frac{1}{3} \left( \frac{1}{2} + \frac{1}{2} + 0 \right) = \frac{1}{3}$, quindi $P(C_1 \mid G) = P(C_2 \mid G) = \frac{\frac{1}{6}}{\frac{1}{3}} = \frac{1}{2}$. Cambiare non aiuta né danneggia.
:::

::: hint exr:bay-blood
Conta le persone con il gruppo sanguigno in città.
:::

::: solution exr:bay-blood
La persona che ha lasciato il sangue ha quel gruppo. Delle altre 199 999 persone, circa $\frac{199\,999}{1000} \approx 200$ hanno lo stesso gruppo. L'uomo è stato scelto solo perché ha quel gruppo, quindi è come una persona scelta a caso tra le circa 201 persone con quel gruppo. La probabilità che lui abbia lasciato il sangue è circa $\frac{1}{201}$, non $1 - \frac{1}{1000}$.
:::

::: hint exr:bay-many-tests
Ogni risultato positivo moltiplica la quota per 18. Per il punto (b), la quota $L^n o$ cresce senza limite e la probabilità è $\frac{\text{quota}}{1 + \text{quota}}$.
:::

::: solution exr:bay-many-tests
(a) La quota iniziale è $\frac{1}{99}$, e la probabilità è almeno 0.999 quando la quota è almeno 999. Dopo $n$ risultati positivi la quota è $\frac{18^n}{99}$. Per $n = 3$ si ha $\frac{5832}{99} \approx 59$, troppo piccolo. Per $n = 4$ si ha $\frac{104\,976}{99} \approx 1060$, che è sufficiente. Quindi servono 4 risultati positivi, e la probabilità è allora di circa 0.9991.

(b) Sia $o > 0$ la quota iniziale. Dopo $n$ risultati positivi la quota è $L^n o$, e la probabilità è $p_n = \frac{L^n o}{1 + L^n o} = 1 - \frac{1}{1 + L^n o}$. Poiché $L > 1$, $L^n$ cresce senza limite, quindi $\frac{1}{1 + L^n o}$ tende a 0 e $p_n$ tende a 1.

(c) Siano $L_{+}$ e $L_{-}$ i rapporti di verosimiglianza di un risultato positivo e di uno negativo, e $o$ la quota iniziale. Per il @thm:bay-odds, applicato a un risultato dopo l'altro, la quota finale è $o \cdot L_{+}^{k} \cdot L_{-}^{m}$. L'ordine dei risultati non conta.
:::
