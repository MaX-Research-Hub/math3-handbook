---
title: La formula della varianza condizionata
source: content/P1-probability/08-conditional-expectation/04-ce-variance.md
source_hash: "136262f5"
translator: agent
reviewed_by: ""
---

Dodici piante crescono in tre tipi di terreno, quattro piante per ogni terreno. Dopo un mese le loro altezze in centimetri sono 2, 3, 3, 4 nel terreno A, poi 4, 5, 7, 8 nel terreno B, e 6, 8, 10, 12 nel terreno C. La media di tutte e dodici le altezze è 6, e la media degli scarti quadratici da 6 è $\frac{104}{12} = \frac{26}{3}$. Da dove viene questa dispersione?

Una parte viene dai terreni: le medie dei gruppi 3, 6 e 9 sono diverse. Il resto viene dalle piante, che sono diverse tra loro anche nello stesso terreno. La dispersione delle medie dei gruppi attorno a 6 è $\frac13 (9 + 0 + 9) = 6$. Le dispersioni interne ai gruppi sono $\frac12$, $\frac52$ e $5$, con media $\frac83$. E $6 + \frac83 = \frac{26}{3}$, la dispersione totale. La @fig:ce-total-variance mostra le due parti.

::: figure fig:ce-total-variance {fig=p1-total-variance width=1}
La dispersione interna ai gruppi e tra i gruppi. (a) Le altezze di dodici piante in tre terreni, con la media di ogni terreno (linee corte) e la media di tutte le piante (tratteggiata). (b) La varianza $\frac{26}{3}$ di tutte le altezze è la media $\frac83$ delle varianze interne ai terreni più la varianza $6$ delle medie dei terreni.
:::

Questa somma non è un caso. Scegli una delle dodici piante a caso, sia $X$ il suo terreno e $Y$ la sua altezza. Allora la media del gruppo del terreno $x$ è $\mathbb{E}[Y \mid X = x]$, e la dispersione interna al terreno $x$ è una varianza della legge condizionata. Le due parti sono una media di varianze condizionate e una varianza di medie condizionate. Questa sezione dimostra che la somma vale per ogni coppia $(X, Y)$ dei nostri due tipi.

## La definizione

::: definition def:conditional-variance (Varianza condizionata)
Sia $\mathbb{E}[Y^2] < \infty$, sia $X$ discreta o sia $(X, Y)$ con densità congiunta, e sia $g(x) = \mathbb{E}[Y \mid X = x]$. La **varianza condizionata** di $Y$ dato $X = x$ è la varianza di $Y$ rispetto alla legge condizionata,
$$ \operatorname{Var}(Y \mid X = x) = \mathbb{E}\big[(Y - g(x))^2 \mid X = x\big] = \mathbb{E}[Y^2 \mid X = x] - g(x)^2 . $$
La varianza condizionata di $Y$ dato $X$ è la variabile aleatoria $\operatorname{Var}(Y \mid X) = v(X)$, dove $v(x) = \operatorname{Var}(Y \mid X = x)$.
:::

::: lean def:conditional-variance
:::

La seconda forma di $\operatorname{Var}(Y \mid X = x)$ è la @prop:variance-formula per la probabilità $\mathbb{P}(\cdot \mid X = x)$. Con la @prop:ce-take-out, la variabile aleatoria si scrive $\operatorname{Var}(Y \mid X) = \mathbb{E}\big[(Y - \mathbb{E}[Y \mid X])^2 \mid X\big] = \mathbb{E}[Y^2 \mid X] - \mathbb{E}[Y \mid X]^2$.

::: example ex:ce-variance-examples (Varianze condizionate)
1. Quattro lanci (Sezione 1): dato $X = x$, la variabile $Y$ è $x$ più il numero di teste di due lanci equilibrati, quindi $\operatorname{Var}(Y \mid X) = 2 \cdot \frac14 = \frac12$, una costante.
2. Due autobus (Sezione 2): dato $X = x$, la variabile $Y$ è $x$ più un tempo esponenziale di parametro 1, quindi $\operatorname{Var}(Y \mid X) = 1$.
3. Dado e monete: dato $N = n$, il numero $H$ è binomiale con $n$ prove e probabilità $\frac12$, quindi $\operatorname{Var}(H \mid N) = \frac{N}{4}$ (Capitolo 5).
4. Se $Y = h(X)$ è una funzione di $X$, allora $\operatorname{Var}(Y \mid X) = 0$: una volta noto $X$, in $Y$ non c'è più niente di casuale.
:::

## La formula

::: theorem thm:total-variance (Formula della varianza condizionata)
Sia $\mathbb{E}[Y^2] < \infty$ e sia $X$ discreta o sia $(X, Y)$ con densità congiunta. Allora
$$ \operatorname{Var}(Y) = \mathbb{E}\big[\operatorname{Var}(Y \mid X)\big] + \operatorname{Var}\big(\mathbb{E}[Y \mid X]\big) . $$
:::

::: proof
Sia $g(x) = \mathbb{E}[Y \mid X = x]$ e $v(x) = \operatorname{Var}(Y \mid X = x)$. Prima di tutto, tutte le medie nella formula esistono. La variabile $Y^2$ ha un valore atteso, quindi per il @thm:tower-rule la variabile $\mathbb{E}[Y^2 \mid X]$ ne ha uno, e la sua media è $\mathbb{E}[Y^2]$. Una varianza è non negativa, quindi $0 \le v(x) = \mathbb{E}[Y^2 \mid X = x] - g(x)^2$, e sia $v(x)$ sia $g(x)^2$ sono compresi tra 0 e $\mathbb{E}[Y^2 \mid X = x]$. Quindi $v(X)$ e $g(X)^2$ hanno valore atteso.

Ora prendi la media di $\mathbb{E}[Y^2 \mid X] = v(X) + g(X)^2$. La regola della torre dà
$$ \mathbb{E}[Y^2] = \mathbb{E}[v(X)] + \mathbb{E}[g(X)^2] . $$
La regola della torre dà anche $\mathbb{E}[g(X)] = \mathbb{E}[Y]$. Sottrai $\mathbb{E}[Y]^2 = \mathbb{E}[g(X)]^2$ da tutti e due i membri e usa la @prop:variance-formula due volte:
$$ \operatorname{Var}(Y) = \mathbb{E}[v(X)] + \mathbb{E}[g(X)^2] - \mathbb{E}[g(X)]^2 = \mathbb{E}[v(X)] + \operatorname{Var}(g(X)) . $$
:::

::: lean thm:total-variance
:::

I due termini hanno nomi in statistica. $\mathbb{E}[\operatorname{Var}(Y \mid X)]$ è la varianza entro i gruppi, e $\operatorname{Var}(\mathbb{E}[Y \mid X])$ è la varianza tra i gruppi.

Tutti e due i termini sono non negativi, quindi il teorema dà due disuguaglianze. Prima, $\operatorname{Var}(\mathbb{E}[Y \mid X]) \le \operatorname{Var}(Y)$: le medie condizionate sono meno disperse di $Y$. L'uguaglianza vale esattamente quando $\mathbb{E}[\operatorname{Var}(Y \mid X)] = 0$, cioè quando $Y$ è una funzione di $X$ con probabilità 1 (@exr:ce-variance-zero). Seconda, $\mathbb{E}[\operatorname{Var}(Y \mid X)] \le \operatorname{Var}(Y)$: in media, la conoscenza di $X$ rende $Y$ meno incerto.

## Un esempio svolto: dado e monete

Sia $N$ un dado equilibrato e $H$ il numero di teste in $N$ lanci di una moneta equilibrata. Troviamo $\operatorname{Var}(H)$. Per la parte 3 dell'@ex:ce-variance-examples, $\operatorname{Var}(H \mid N) = \frac{N}{4}$, e $\mathbb{E}[H \mid N] = \frac{N}{2}$. Un dado equilibrato ha $\mathbb{E}[N] = \frac72$ e $\operatorname{Var}(N) = \frac{35}{12}$ (Capitolo 4). Quindi
$$ \operatorname{Var}(H) = \mathbb{E}\Big[\frac{N}{4}\Big] + \operatorname{Var}\Big(\frac{N}{2}\Big) = \frac{7}{8} + \frac14 \cdot \frac{35}{12} = \frac{42}{48} + \frac{35}{48} = \frac{77}{48} \approx 1.60 . $$
La parte entro i gruppi $\frac78$ è il rumore delle monete, e la parte tra i gruppi $\frac{35}{48}$ viene dal dado.

::: pitfall pit:ce-variance-each-value (Meno dispersione in media, non per ogni valore)
Il teorema afferma che $\operatorname{Var}(Y \mid X = x)$ è al più $\operatorname{Var}(Y)$ in media rispetto a $x$, non per ogni $x$. Sia $X = 1$ con probabilità 0.9, e allora $Y = 0$; sia $X = 0$ con probabilità 0.1, e allora $Y = \pm 10$ con probabilità $\frac12$ ognuna. Allora $\operatorname{Var}(Y) = 10$, ma $\operatorname{Var}(Y \mid X = 0) = 100$. La notizia di un evento raro può renderti meno sicuro. Inoltre, nella formula compare $\operatorname{Var}(\mathbb{E}[Y \mid X])$, la varianza della media condizionata, non $\mathbb{E}[\operatorname{Var}(Y \mid X)]$ due volte.
:::

::: check chk:ce-variance
1. Per le dodici piante, calcola $\operatorname{Var}(Y \mid X = x)$ per ogni terreno e verifica i tre numeri dell'introduzione.
2. Sia $X$ uniforme su $(0, 1)$ e dato $X = x$ sia $Y$ uniforme su $(0, x)$. Trova $\operatorname{Var}(Y)$ con il @thm:total-variance.
3. Può valere $\operatorname{Var}(\mathbb{E}[Y \mid X]) = \operatorname{Var}(Y)$ quando $X$ e $Y$ sono indipendenti? Quando?
:::
