---
title: Regressione robusta
source: content/C5-data-analysis/02-linear-models/06-linm-robust.md
source_hash: "68ea7a2d"
translator: agent
reviewed_by: ""
---

I minimi quadrati fanno tirare ogni osservazione in modo proporzionale al proprio residuo, quindi un errore di battitura che trasforma 18 miglia al gallone in 180 sposta la retta di molto.

## Punto di rottura

::: definition def:linm-breakdown-point (Punto di rottura)
Sia $T$ un'applicazione che associa a un insieme di dati $Z$ di $n$ punti un vettore $T(Z)$ in $\mathbb{R}^p$. Per $1 \le m \le n$, sia $Z_m$ un insieme di dati ottenuto da $Z$ sostituendo $m$ dei suoi punti con punti arbitrari. Il **punto di rottura** di $T$ in $Z$ è
$$ \varepsilon^*(T, Z) = \min \Bigl\{ \frac{m}{n} : \sup_{Z_m} \lVert T(Z_m) - T(Z) \rVert = \infty \Bigr\} . $$
Se $T(Z_m)$ non è definito per un certo $Z_m$, l'estremo superiore si prende come $\infty$.
:::

::: lean def:linm-breakdown-point
:::

In una regressione un punto è una coppia $(x_i, y_i)$.

::: theorem thm:linm-breakdown (La rottura dei minimi quadrati e della mediana)
1. Sia $X$ di rango $p$ e con una colonna di uni. Lo stimatore ai minimi quadrati ha $\varepsilon^* = 1/n$ per ogni insieme di dati. Se si sostituisce $y_i$ con $y_i + t$, allora $\hat\beta$ cambia di $t\,(X^{\mathsf T} X)^{-1} x_i$.
2. La mediana campionaria di $n$ numeri ha $\varepsilon^* = \lceil n/2 \rceil / n$ per ogni insieme di dati.
:::

::: proof
1. Lo stimatore $\hat\beta = (X^{\mathsf T} X)^{-1} X^{\mathsf T} y$ è lineare in $y$, e $y + t e_i$ aggiunge $t x_i$ a $X^{\mathsf T} y$. La riga $x_i$ contiene l'elemento 1 dell'intercetta, quindi la variazione $t (X^{\mathsf T} X)^{-1} x_i$ è $t$ volte un vettore fisso non nullo. Basta sostituire un punto.
2. L'@exr:linm-breakdown-median chiede la dimostrazione, con un conteggio dei punti su ciascun lato della mediana.
:::

::: lean thm:linm-breakdown
:::

Per le automobili, un errore di battitura di 162 nella percorrenza della prima automobile, una Chevrolet Chevelle Malibu, sposta la pendenza dell'@eq:linm-line di 0.30. Cerchiamo un adattamento più vicino alla mediana che conservi gran parte dell'efficienza della media.

## La perdita di Huber

Nel 1964 P. J. Huber propose una perdita quadratica per residui piccoli e lineare per quelli grandi [@huber1964].

::: definition def:linm-huber (Perdita di Huber)
Sia $c > 0$. La **perdita di Huber** con soglia $c$ è
$$ \rho_c(r) = \begin{cases} \frac12 r^2 , & \lvert r \rvert \le c , \\ c \lvert r \rvert - \frac12 c^2 , & \lvert r \rvert > c . \end{cases} $$ {#eq:linm-huber}
La sua derivata è $\psi_c(r) = \max(-c, \min(c, r))$.
:::

::: lean def:linm-huber
:::

La @fig:linm-huber la confronta con la perdita quadratica e con quella in valore assoluto.

::: figure fig:linm-huber {fig=c5-linm-huber width=0.85}
Tre perdite di un residuo $r$: la perdita quadratica $r^2/2$, la perdita in valore assoluto $\lvert r \rvert$ (linea tratteggiata) e la perdita di Huber $\rho_1$ con $c = 1$. La perdita di Huber segue la parabola tra le linee tratteggiate in $\pm 1$ e all'esterno è una retta parallela alla perdita in valore assoluto, mezza unità sotto di essa.
:::

::: proposition prop:linm-huber-convex (La perdita di Huber è convessa)
La funzione $\rho_c$ è [[convex-function|convessa]] e derivabile con derivata continua, con derivata $\psi_c$, che è non decrescente e limitata da $c$. Per ogni $X$ e $y$, la funzione $F(\beta) = \sum_i \rho_c(y_i - x_i^{\mathsf T} \beta)$ è convessa, e $\beta$ minimizza $F$ se e solo se
$$ \sum_{i=1}^{n} \psi_c(y_i - x_i^{\mathsf T} \beta)\, x_i = 0 . $$ {#eq:linm-huber-equations}
:::

::: lean prop:linm-huber-convex
:::

L'@exr:linm-huber-convex chiede la dimostrazione.

::: definition def:linm-m-estimator (M-stimatore)
Sia $\rho : \mathbb{R} \to [0, \infty)$ pari, con $\rho(0) = 0$, e non decrescente su $[0, \infty)$, e sia $s > 0$ una scala. Un **M-stimatore** di $\beta$ è un punto di minimo di $\sum_i \rho\bigl( (y_i - x_i^{\mathsf T} \beta)/s \bigr)$.
:::

::: lean def:linm-m-estimator
:::

La perdita $r^2/2$ dà i minimi quadrati, $\lvert r \rvert$ dà i minimi valori assoluti e $\rho_k$ dà lo stimatore di Huber. La M sta per tipo di massima verosimiglianza, poiché $\rho = -\log f$ dà lo stimatore di massima verosimiglianza per una densità di errore $f$.

La scala $s$ non deve essere a sua volta trascinata dai valori anomali, quindi prendiamo $s = 1.4826 \cdot \operatorname{MAD}$ dei residui ai minimi quadrati (@def:desc-mad). Poiché $\rho_k(r/s) = \rho_{ks}(r)/s^2$, lavoriamo con $\rho_c$ e $c = ks$, con il solito $k = 1.345$. Per errori normali e un parametro di posizione, l'[[asymptotic-relative-efficiency|efficienza asintotica relativa]] dello stimatore di Huber rispetto alla media è
$$ \frac{(2\Phi(k) - 1)^2}{2\Phi(k) - 1 - 2k\varphi(k) + 2k^2 (1 - \Phi(k))} , $$
che è $(E\, \psi_k'(Z))^2 / E\, \psi_k(Z)^2$ per una normale standard $Z$. Per $k = 1.345$ vale 0.950.

## Minimimi quadrati a pesi ricalcolati in modo iterativo

Scrivi $w(r) = \psi_c(r)/r = \min(1, c/\lvert r \rvert)$, con $w(0) = 1$. Allora l'@eq:linm-huber-equations diventa $\sum_i w(r_i)\, r_i\, x_i = 0$, le equazioni normali dei [[weighted-least-squares|minimi quadrati pesati]] con pesi che dipendono da $\beta$.

::: definition def:linm-irls (Minimi quadrati a pesi ricalcolati in modo iterativo)
Sia $\rho$ una perdita con derivata $\psi$, e sia $w(r) = \psi(r)/r$, estesa a $r = 0$ per continuità, positiva. Parti da $\beta^0$, per esempio l'adattamento ai minimi quadrati. Il metodo dei **minimi quadrati a pesi ricalcolati in modo iterativo**, o IRLS, ripete per $t = 0, 1, \ldots$: calcola i residui $r_i^t = y_i - x_i^{\mathsf T} \beta^t$ e i pesi $w_i = w(r_i^t)$, e lascia che $\beta^{t+1}$ minimizzi $\sum_i w_i (y_i - x_i^{\mathsf T} \beta)^2$.
:::

::: lean def:linm-irls
:::

Un punto fisso soddisfa $\sum_i \psi(r_i)\, x_i = 0$, quindi per la perdita di Huber minimizza $F$ per la @prop:linm-huber-convex.

::: theorem thm:linm-irls-descent (L'IRLS abbassa la funzione obiettivo di Huber)
Sia $X$ di rango $p$, sia $F(\beta) = \sum_i \rho_c(y_i - x_i^{\mathsf T} \beta)$ e sia $\beta^{t+1}$ un passo di IRLS da $\beta^t$ con $w(r) = \min(1, c/\lvert r \rvert)$. Allora $F(\beta^{t+1}) \le F(\beta^t)$, con uguaglianza solo se $\beta^{t+1} = \beta^t$.
:::

::: proof
Sia $g(u) = \rho_c(\sqrt{u})$ per $u \ge 0$. La sua derivata vale $1/2$ su $[0, c^2]$ e $c/(2\sqrt{u})$ su $(c^2, \infty)$, quindi è continua e non crescente, per cui $g$ è concava e sta sotto le proprie rette tangenti: $g(u) \le g(u_0) + g'(u_0)(u - u_0)$. Ponendo $u = r^2$, $u_0 = r_0^2$ e $g'(r_0^2) = \frac12 w(r_0)$, ottieni
$$ \rho_c(r) \le \rho_c(r_0) + \tfrac12 w(r_0) (r^2 - r_0^2) \qquad \text{per ogni } r , $$ {#eq:linm-majorizer}
con uguaglianza per $r = r_0$.

Poni $r_0 = r_i^t$ e $r = y_i - x_i^{\mathsf T} \beta$, e somma su $i$. La somma dei secondi membri è una funzione $G(\beta)$ con $F \le G$ ovunque e $F(\beta^t) = G(\beta^t)$. A meno di una costante, $G(\beta)$ è $\frac12 \sum_i w_i (y_i - x_i^{\mathsf T} \beta)^2$, quindi $\beta^{t+1}$ minimizza $G$. Allora
$$ F(\beta^{t+1}) \le G(\beta^{t+1}) \le G(\beta^t) = F(\beta^t) . $$
Tutti i $w_i > 0$ e $X$ ha rango $p$, quindi $G$ è strettamente convessa e $\beta^{t+1}$ è il suo unico punto di minimo. Se $F(\beta^{t+1}) = F(\beta^t)$, allora $G(\beta^t) = G(\beta^{t+1})$, quindi anche $\beta^t$ minimizza $G$, e $\beta^t = \beta^{t+1}$.
:::

::: lean thm:linm-irls-descent
:::

La funzione $G$ è una maggiorante quadratica di $F$, e l'@exr:linm-irls-general estende la dimostrazione a ogni perdita con una $g$ concava.

::: algorithm alg:linm-irls (Regressione di Huber con l'IRLS)
**Input:** $X$ di rango $p$, $y$, la soglia $k$ (1.345 per impostazione predefinita), una tolleranza e un numero massimo di passi.

1. Adatta $\beta$ con i minimi quadrati (@alg:linm-qr-fit) e sia $s$ uguale a $1.4826$ volte la MAD dei relativi residui. Poni $c = ks$.
2. Calcola $r_i = y_i - x_i^{\mathsf T} \beta$ e $w_i = \min(1, c/\lvert r_i \rvert)$.
3. Moltiplica la riga $i$ di $X$ e $y_i$ per $\sqrt{w_i}$, e adatta $\beta$ con l'@alg:linm-qr-fit sui dati riscalati.
4. Se $F(\beta)$ è diminuita di meno della tolleranza moltiplicata per il proprio valore, fermati. Altrimenti passa al passo 2.

**Output:** $\beta$, i pesi e i valori di $F$. Ogni passo costa una fattorizzazione QR.
:::

```go file=examples/C5/linmodel/linmodel.go region=irls-step
f := X.MulVec(beta)
Xw, yw := mat.New(n, p), make([]float64, n)
for i := 0; i < n; i++ {
    w := 1.0
    if r := math.Abs(y[i] - f[i]); r > c {
        w = c / r // the weight psi(r)/r of the quadratic majorizer
    }
    sw := math.Sqrt(w)
    for j := 0; j < p; j++ {
        Xw.Set(i, j, sw*X.At(i, j))
    }
    yw[i] = sw * y[i]
}
beta = FitQR(Xw, yw).Beta
```

## Due esempi

I primi dati, nella @fig:linm-robust, sono simulati con un generatore congruenziale lineare con seme fissato 2026. Sono 35 punti vicini alla retta $y = 2 + 0.5x$, con $x$ uniforme su $[0, 10]$ ed errori normali di deviazione standard 0.5, e cinque valori anomali vicini a $y = 0$ in $x = 7.5, 8, 8.5, 9, 9.5$.

::: figure fig:linm-robust {fig=c5-linm-robust width=0.85}
Dati simulati: 35 punti vicini alla retta $y = 2 + 0.5x$ (grigi) e cinque valori anomali vicini a $y = 0$ (vuoti). La retta dei minimi quadrati $2.43 + 0.283\, x$ (linea tratteggiata) è trascinata verso il basso dai valori anomali e passa sotto la maggior parte dei punti grigi a destra. La retta di Huber $1.90 + 0.470\, x$ (in colore) segue i punti grigi.
:::

I residui ai minimi quadrati danno $s = 1.051$ e $c = 1.413$. L'IRLS raggiunge la retta di Huber in 7 passi, e la funzione obiettivo scende da 51.622 a 43.303, 42.985 e 42.983 nei primi tre. I cinque valori anomali finiscono con pesi compresi tra 0.21 e 0.25, e tutti i 35 punti buoni mantengono il peso 1.

Per la percorrenza in funzione del peso delle automobili, $c = 4.908$, e l'IRLS dà $45.016 - 7.354\, x$ in 9 passi, contro $46.217 - 7.647\, x$ dei minimi quadrati. La variazione è piccola, come prevedevano le distanze di Cook. Delle 88 automobili con peso IRLS $w_i$ inferiore a 1, 12 hanno un peso inferiore a 0.5, e i più bassi sono quelli della Mazda GLC, 0.287, e della VW Dasher diesel, 0.316.

## Minimi quadrati troncati

Lo stimatore di Huber non limita quanto tira una riga $x_i$ lontana dalle altre, quindi in regressione il suo punto di rottura resta $1/n$. I minimi quadrati troncati [@rousseeuw1984] minimizzano la somma dei $h$ residui al quadrato più piccoli, con $h$ vicino a $n/2$, e resistono anche se metà dei dati è sbagliata. La loro funzione obiettivo non è convessa.

::: check chk:linm-robust
1. Calcola $\rho_2(1)$, $\rho_2(5)$ e $\psi_2(5)$.
2. Perché la scala $s$ deve venire dalla MAD e non dalla deviazione standard dei residui ai minimi quadrati?
3. Nell'IRLS per la perdita di Huber, quali punti ricevono il peso 1?
:::
