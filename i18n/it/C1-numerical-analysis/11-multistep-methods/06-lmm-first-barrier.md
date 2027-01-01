---
title: La prima barriera di Dahlquist
source: content/C1-numerical-analysis/11-multistep-methods/06-lmm-first-barrier.md
source_hash: "bb2423e4"
translator: agent
reviewed_by: ""
---

Un metodo a $k$ passi ha $2k + 1$ coefficienti liberi, e l'ordine $p$ richiede $p + 1$ condizioni lineari (@thm:lmm-order-conditions). Esistono quindi metodi impliciti di ordine $2k$ e metodi espliciti di ordine $2k - 1$. Per $k = 2$ quello esplicito è il metodo della @prop:lmm-unstable-example, che è inutile. Non è un caso.

## La barriera

::: theorem thm:lmm-first-barrier (Prima barriera di Dahlquist) {lean="none: the proof needs a power series at the point 1 and the root condition, and it is long"}
Un metodo lineare a $k$ passi zero-stabile ha ordine
$$ p \le k + 2 \ \text{ se } k \text{ è pari} , \qquad p \le k + 1 \ \text{ se } k \text{ è dispari} , \qquad p \le k \ \text{ se il metodo è esplicito} . $$
:::

Questo limite è la **prima barriera di Dahlquist** [@dahlquist1956]. Riduce a metà l'ordine che il conteggio dei coefficienti consente. La @fig:lmm-barrier confronta i due limiti e mostra dove stanno i metodi di questo capitolo. I metodi di Adams-Bashforth raggiungono il limite esplicito $p = k$. I metodi di Adams-Moulton a $k$ passi hanno ordine $k + 1$, il limite per $k$ dispari, e il metodo di Milne-Simpson ha $k = 2$ e $p = 4$, il limite per $k$ pari.

::: figure fig:lmm-barrier {fig=c1-lmm-barrier width=0.8}
L'ordine massimo $p$ di un metodo a $k$ passi in funzione di $k$. Senza stabilità il limite è $2k$ (linea grigia tratteggiata). La prima barriera di Dahlquist per i metodi zero-stabili (linea nera a gradini) è $k + 1$ per $k$ dispari e $k + 2$ per $k$ pari, e $k$ per i metodi espliciti (retta inferiore). Punti: Adams-Bashforth e BDF su $p = k$ (BDF fino a $k = 6$), Adams-Moulton su $p = k + 1$, Milne-Simpson in $(2, 4)$, e il metodo esplicito instabile di ordine 3 (anello vuoto) sopra il limite esplicito.
:::

## Dimostrazione per uno e due passi

*Un passo.* La consistenza dà $\rho(\zeta) = \zeta - 1$, quindi $\alpha = (-1, 1)$. Per l'@eq:lmm-constants, $C_1 = 1 - \beta_0 - \beta_1$, $C_2 = \frac{1}{2} - \beta_1$ e $C_3 = \frac{1}{6} - \frac{1}{2} \beta_1$. L'ordine 2 richiede $\beta_1 = \frac{1}{2}$, e allora $C_3 = -\frac{1}{12} \ne 0$. Quindi $p \le 2 = k + 1$, e il metodo dei trapezi lo raggiunge. Un metodo esplicito ha $\beta_1 = 0$, quindi $C_2 = \frac{1}{2}$ e $p \le 1$.

*Due passi.* La consistenza dà $\rho(1) = 0$, quindi $\rho(\zeta) = (\zeta - 1)(\zeta - a)$ per un numero reale $a$, e $\alpha = (a, -1 - a, 1)$. La condizione sulle radici vale se e solo se $-1 \le a < 1$. Le tre condizioni $C_1 = C_2 = C_3 = 0$ sono lineari in $\beta_0, \beta_1, \beta_2$, e la loro soluzione è
$$ \beta_2 = \frac{5 + a}{12} , \qquad \beta_1 = \frac{2 (1 - a)}{3} , \qquad \beta_0 = -\frac{1 + 5a}{12} , $$
come si verifica sostituendo nell'@eq:lmm-constants. Quindi per ogni $a$ esiste esattamente un metodo di ordine almeno 3. Per esso
$$ C_4 = \frac{-(1 + a) + 16}{24} - \frac{\beta_1 + 8 \beta_2}{6} = \frac{15 - a}{24} - \frac{16}{24} = -\frac{1 + a}{24} . $$
Quindi l'ordine è 4 se e solo se $a = -1$. Questo è il metodo di Milne-Simpson, e il suo $C_5 = -\frac{1}{90} \ne 0$. Ogni metodo a 2 passi zero-stabile ha ordine al più 4 $= k + 2$. Per un metodo esplicito, $\beta_2 = 0$ impone $a = -5$, e questo metodo non è zero-stabile (@exr:lmm-explicit-two). $\square$

## L'idea della dimostrazione generale

La dimostrazione generale trasforma il disco unitario in un semipiano. Poni $\zeta = (1 + z)/(1 - z)$, che trasforma $\lvert \zeta \rvert < 1$ in $\operatorname{Re} z < 0$ e $\zeta = 1$ in $z = 0$, e sia
$$ r(z) = \Big( \frac{1 - z}{2} \Big)^{k} \rho \Big( \frac{1 + z}{1 - z} \Big) , \qquad s(z) = \Big( \frac{1 - z}{2} \Big)^{k} \sigma \Big( \frac{1 + z}{1 - z} \Big) . $$
Entrambi sono polinomi di grado al più $k$. Il metodo ha ordine $p$ se e solo se $\rho(e^{h}) - h \sigma(e^{h}) = O(h^{p + 1})$, per l'@eq:lmm-expansion con $y = e^{t}$, e nella nuova variabile ciò diventa
$$ \frac{r(z)}{\log \frac{1 + z}{1 - z}} - s(z) = O(z^{p}) . $$
Lzero-stabile colloca le radici di $r$ nel semipiano sinistro chiuso, quindi tutti i coefficienti di $r$ hanno lo stesso segno, e $\rho(1) = 0$ dà $r(0) = 0$. La serie di potenze di $z / \log \frac{1 + z}{1 - z}$ è $\frac{1}{2} - \mu_2 z^{2} - \mu_4 z^{4} - \dots$ con tutti $\mu_{2j} > 0$. Il coefficiente di $z^{p}$ nel primo membro è allora una somma di termini dello stesso segno, e non può annullarsi per $p$ oltre la barriera [@hairer1993, Sezione III.3]. La stessa dimostrazione mostra che un metodo di ordine $k + 2$ ha tutte le radici di $\rho$ sulla circonferenza goniometrica.

## Metodi sulla barriera

Un metodo di ordine massimo $k + 2$ ha un prezzo: le radici sulla circonferenza. Il metodo di Milne-Simpson ha la radice parassita $-1$. Su $y' = \lambda y$ il metodo diventa $\rho(\zeta) - h \lambda \sigma(\zeta)$ al posto di $\rho$, e questa radice si sposta in circa $-1 + h \lambda / 3$. Per $\lambda < 0$ ha modulo superiore a 1, e la soluzione parassita cresce come $e^{\lvert \lambda \rvert t/3}$ mentre la soluzione esatta $e^{\lambda t}$ decade. Il metodo è convergente, quindi su un intervallo fisso l'effetto si annulla per $h \to 0$, ma su intervalli lunghi prevale. Questo è chiamato [instabilità debole]{.idx}. La regola del punto medio esplicita mostra lo stesso fenomeno (@exr:lmm-leapfrog). I codici non usano questi metodi per problemi a soluzione decrescente.

## Le formule di differenziazione all'indietro

BDF$k$ ha ordine $k$, sotto la barriera, ma la sua forza è altrove (Capitolo 12). È però zero-stabile solo per $k$ piccolo.

::: proposition prop:lmm-bdf-zero-stable (Zero-stabilità di BDF) {lean="none: the proof needs the roots of six polynomials for k at most 6 and a different argument for k at least 7, and it is long"}
BDF$k$ è zero-stabile per $k \le 6$ e non è zero-stabile per $k \ge 7$.
:::

::: proof
Per $k \le 6$ calcoliamo le radici di $\rho$ dai coefficienti esatti. La radice 1 è semplice, e il modulo massimo delle altre radici è $\frac{1}{3}$, $0.426$, $0.561$, $0.709$ e $0.863$ per $k = 2, \dots, 6$, con un ampio margine rispetto a 1 in ogni caso. Per $k = 7$ e $8$ lo stesso calcolo trova radici di modulo $1.022$ e $1.184$. Per ogni $k \ge 7$ l'affermazione è un teorema di Cryer [@cryer1972].
:::

La @fig:lmm-bdf-roots mostra la radice parassita di modulo massimo in funzione di $k$. Per BDF3, per esempio, $\rho(\zeta) = (\zeta - 1)(\zeta^{2} - \frac{7}{11} \zeta + \frac{2}{11})$, e le due radici complesse hanno modulo $\sqrt{2/11} \approx 0.426$. Ecco perché i codici per equazioni rigide si fermano all'ordine 5 o 6.

::: figure fig:lmm-bdf-roots {fig=c1-lmm-bdf-roots width=0.75}
Il modulo massimo delle radici di $\rho$ diverse da 1, da BDF1 a BDF8 in funzione del numero di passi $k$. I valori crescono da 0 per BDF1 a $0.863$ per BDF6, e superano la circonferenza goniometrica (linea tratteggiata) per $k = 7$ con $1.022$; i punti per $k = 7$ e $8$ sono in colore.
:::

::: check chk:lmm-first-barrier
1. Qual è l'ordine massimo di un metodo esplicito a 3 passi zero-stabile, e di uno implicito?
2. Quale valore di $a$ nella famiglia a due passi qui sopra dà il metodo di Adams-Moulton a 2 passi?
3. Un metodo a 3 passi zero-stabile può avere ordine 5?
:::
