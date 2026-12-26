---
title: L'esponenziale complesso
source: content/N5-complex-analysis/02-complex-power-series/04-cps-exponential.md
source_hash: "d2e6907b"
translator: agent
reviewed_by: ""
---

N1 ha definito la [[exponential-function|funzione esponenziale]] sulla retta reale tramite la sua serie (@def:exp). La serie ha raggio infinito, quindi converge anche per ogni numero complesso.

::: definition def:cps-exp (L'esponenziale complesso)
La **funzione esponenziale complessa** è la funzione $\exp \colon \mathbb{C} \to \mathbb{C}$ data da
$$ \exp z = e^z = \sum_{n=0}^{\infty} \frac{z^n}{n!} = 1 + z + \frac{z^2}{2} + \frac{z^3}{6} + \cdots . $$ {#eq:cps-exp-series}
:::

::: lean def:cps-exp
:::

Sulla retta reale l'esponenziale complesso coincide con quello reale. Per il @thm:cps-holomorphic è olomorfo su $\mathbb{C}$, e la sua serie derivata è la serie stessa:
$$ \frac{d}{dz} e^z = \sum_{n=1}^{\infty} \frac{n z^{n-1}}{n!} = \sum_{m=0}^{\infty} \frac{z^m}{m!} = e^z . $$
I coefficienti sono reali, quindi il coniugato di una somma parziale in $z$ è la somma parziale in $\bar z$, e $\overline{e^z} = e^{\bar z}$.

## Regola di addizione

::: theorem thm:cps-exp-add (Regola di addizione)
Per ogni $z$ e $w$ complessi, $e^{z + w} = e^z e^w$. In particolare $e^z \ne 0$, e $e^{-z} = 1/e^z$.
:::

::: proof
Entrambe le serie convergono assolutamente, quindi il loro prodotto di Cauchy converge a $e^z e^w$ (@thm:cauchy-product). Il suo termine di grado $n$ è, per la formula binomiale,
$$ \sum_{k=0}^{n} \frac{z^k}{k!} \cdot \frac{w^{n-k}}{(n - k)!} = \frac{1}{n!} \sum_{k=0}^{n} \binom{n}{k} z^k w^{n-k} = \frac{(z + w)^n}{n!} . $$
Quindi il prodotto di Cauchy è la serie di $e^{z+w}$. Con $w = -z$ si ottiene $e^z e^{-z} = e^0 = 1$, dunque $e^z \ne 0$ e $e^{-z} = 1/e^z$.
:::

::: lean thm:cps-exp-add
:::

L'@exr:cps-exp-unique fornisce una seconda dimostrazione con le derivate.

## Formula di Eulero

L'esponenziale di un numero immaginario mette in relazione le serie del [[sine|seno]] e del [[cosine|coseno]] (@def:sin, @def:cos).

::: proposition prop:cps-euler-formula (Formula di Eulero)
Per $y$ reale, $e^{iy} = \cos y + i \sin y$. Per $z = x + iy$ con $x$ e $y$ reali,
$$ e^{x + iy} = e^x (\cos y + i \sin y) . $$ {#eq:cps-euler}
Dunque $|e^z| = e^{\operatorname{Re} z}$, e $\operatorname{Im} z$ è un argomento di $e^z$.
:::

::: proof
Le potenze di $i$ sono $i^{2k} = (-1)^k$ e $i^{2k+1} = (-1)^k i$. La serie di $e^{iy}$ converge assolutamente, quindi si può separare nei termini di grado pari e dispari (@prop:ser-rearrange-absolute):
$$ e^{iy} = \sum_{k=0}^{\infty} \frac{(-1)^k y^{2k}}{(2k)!} + i \sum_{k=0}^{\infty} \frac{(-1)^k y^{2k+1}}{(2k + 1)!} = \cos y + i \sin y . $$
Allora l'@eq:cps-euler segue dal @thm:cps-exp-add. Poiché $\cos^2 y + \sin^2 y = 1$ (@prop:sin-sq-add-cos-sq), si ottiene $|e^{iy}| = 1$ e $|e^{x+iy}| = e^x$.
:::

::: lean prop:cps-euler-formula
:::

Quindi ogni $w \ne 0$ si scrive come $w = |w| e^{i\theta}$ per un argomento $\theta$ di $w$, e $e^{i\pi} = -1$.

La @fig:cps-exp-grid mostra che cosa fa $e^z$ alle rette. Una retta orizzontale $y = b$ va nella semiretta da $0$ con angolo $b$. Una retta verticale $x = a$ va nella circonferenza di raggio $e^a$.

::: figure fig:cps-exp-grid {fig=n5-cps-exp-grid width=0.75}
(a) Una griglia del piano: le rette $y = k\pi/4$ per $k = -3, \dots, 4$ e le rette $x = -1, -1/2, 0, 1/2, 1$. (b) Le loro immagini tramite $e^z$. Le rette orizzontali vanno nelle semirette con angoli $k\pi/4$, e le rette verticali nelle circonferenze di raggi $e^{-1} = 0.368$, $0.607$, $1$, $1.649$ e $e = 2.718$. Le rette e le loro immagini si incontrano ad angolo retto.
:::

## Il periodo $2\pi i$

::: theorem thm:cps-exp-periodic (I periodi dell'esponenziale)
Per ogni $z$, $e^{z + 2\pi i} = e^z$. Inoltre $e^z = 1$ esattamente quando $z = 2\pi i k$ per un intero $k$. Dunque $e^z = e^w$ esattamente quando $z - w \in 2\pi i \mathbb{Z}$.
:::

::: proof
Per l'@eq:cps-euler, $e^{2\pi i} = \cos 2\pi + i \sin 2\pi = 1$, e la regola di addizione dà $e^{z + 2\pi i} = e^z$. Sia $e^{x + iy} = 1$. Allora $e^x = 1$, quindi $x = 0$, e $\cos y = 1$, $\sin y = 0$. Gli zeri del seno sono i numeri $k\pi$ (@prop:elem-periodic), e $\cos k\pi = (-1)^k$, quindi $y = k\pi$ con $k$ pari. L'ultima affermazione segue, poiché $e^z = e^w$ significa $e^{z - w} = 1$.
:::

::: lean thm:cps-exp-periodic
:::

::: proposition prop:cps-exp-strip (La striscia fondamentale)
Sia $S = \{ z : -\pi < \operatorname{Im} z \le \pi \}$. L'esponenziale manda $S$ in modo biunivoco su $\mathbb{C} \setminus \{0\}$. Manda la striscia aperta $-\pi < \operatorname{Im} z < \pi$ sul piano privato della semiretta $(-\infty, 0]$.
:::

::: proof
Il valore $0$ non è mai assunto, per il @thm:cps-exp-add. Sia $w \ne 0$, e sia $\theta \in (-\pi, \pi]$ l'[[principal-value-argument|argomento principale]] di $w$ (@def:hol-argument). Allora $z = \ln |w| + i\theta$ appartiene a $S$, e $e^z = |w| e^{i\theta} = w$. Se $z, z' \in S$ hanno $e^z = e^{z'}$, allora $z - z' = 2\pi i k$ per il @thm:cps-exp-periodic. Le parti immaginarie di $z$ e $z'$ differiscono di meno di $2\pi$, quindi $k = 0$. L'immagine della retta $\operatorname{Im} z = \pi$ è la semiretta aperta $(-\infty, 0)$, il che dimostra la seconda affermazione.
:::

::: lean prop:cps-exp-strip
:::

La @fig:cps-exp-strip mostra la striscia e la sua immagine. Un rettangolo $a < \operatorname{Re} z < b$ nella striscia va nella corona circolare $e^a < |w| < e^b$.

::: figure fig:cps-exp-strip {fig=n5-cps-exp-strip width=0.75}
(a) La striscia $-\pi < \operatorname{Im} z \le \pi$, con il rettangolo $-1 < \operatorname{Re} z < 1$ al suo interno. (b) L'esponenziale manda la striscia in modo biunivoco sul piano privato di $0$, e il rettangolo sulla corona circolare $0.368 < |w| < 2.718$. L'asse reale va nell'asse reale positivo, e il bordo superiore $\operatorname{Im} z = \pi$ va nell'asse reale negativo.
:::

## Calcolo dell'esponenziale

La serie @eq:cps-exp-series converge per ogni $z$, ma è un metodo scadente per calcolare $e^z$ quando $|z|$ è grande. Per $z = 100i$ i termini più grandi hanno modulo circa $10^{42}$, mentre la somma ha modulo $1$. La regola di addizione fornisce un metodo migliore: $e^z = (e^{z/2^k})^{2^k}$.

::: algorithm alg:cps-exp (L'esponenziale per dimezzamento ed elevamento al quadrato)
1. dato $z$
2. poni $u = z$ e $k = 0$; finché $|u| > 1/2$, poni $u = u/2$ e $k = k + 1$
3. somma la serie di $e^u$ finché la stima $2|u|^{n+1}/(n + 1)!$ sulla coda è minore dell'unità di arrotondamento
4. poni $w$ uguale a questa somma, ed eleva $w$ al quadrato $k$ volte
5. restituisci $w$, e la stima $(1 + \delta)^{2^k} - 1$ del suo errore relativo, dove $\delta$ limita l'errore relativo della somma
:::

Per $|u| \le 1/2$ la coda scende sotto l'unità di arrotondamento $2^{-53}$ dopo al più $17$ termini. Ogni elevamento al quadrato raddoppia l'errore relativo, quindi l'errore cresce di circa $2^k < 4|z|$. L'@exr:cps-exp-compute mostra che nessun metodo fa molto meglio.

Per $z = 100i$ il programma dimezza $8$ volte e somma $14$ termini, con un errore relativo di $1.1 \times 10^{-14}$. La serie semplice dà $1.2 \times 10^{26}$ per lo stesso numero.

::: check chk:cps-exponential
1. Scrivi $e^{2 + i\pi/3}$ nella forma $a + bi$.
2. Trova tutti gli $z$ tali che $e^z = -2$.
3. Dimostra che $|e^{iz}| = e^{-\operatorname{Im} z}$, e deduci che $e^{iz}$ è limitata sul semipiano superiore.
:::
