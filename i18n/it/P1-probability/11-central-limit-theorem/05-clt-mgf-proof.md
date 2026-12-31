---
title: Una dimostrazione con le funzioni generatrici dei momenti
source: content/P1-probability/11-central-limit-theorem/05-clt-mgf-proof.md
source_hash: "98348b7a"
translator: agent
reviewed_by: ""
---

Ora possiamo dimostrare il teorema del limite centrale per ogni legge che ha una funzione generatrice dei momenti. La dimostrazione è breve, perché il lavoro sta nel teorema di continuità e nel teorema di Taylor. L'idea è la seguente. Intorno a 0, ogni funzione generatrice dei momenti di una variabile con media 0 e varianza 1 assomiglia a $1 + \frac{t^2}{2}$. La $n$-esima potenza di $1 + \frac{t^2}{2n}$ tende a $e^{t^2/2}$, che è la funzione generatrice dei momenti della legge normale standard. Tutte le altre caratteristiche della legge scompaiono nel limite.

::: theorem thm:clt-mgf (Teorema del limite centrale, forma con funzione generatrice dei momenti)
Siano $X_1, X_2, \ldots$ i.i.d. con media $\mu$ e varianza $\sigma^2 > 0$, e supponi che $M_{X_1}(t)$ sia finita per $|t| < t_0$, per qualche $t_0 > 0$. Sia $Z_n = \frac{S_n - n\mu}{\sigma\sqrt n}$. Allora $Z_n \xrightarrow{d} Z$ con $Z$ normale standard, e
$$ \sup_{x \in \mathbb{R}} \big| \mathbb{P}(Z_n \le x) - \Phi(x) \big| \to 0 . $$
:::

::: proof
Sia $Y_i = \frac{X_i - \mu}{\sigma}$. Le $Y_i$ sono i.i.d. con $\mathbb{E}[Y_i] = 0$ e $\mathbb{E}[Y_i^2] = 1$, e $Z_n = \frac{1}{\sqrt n}(Y_1 + \cdots + Y_n)$. La loro funzione generatrice dei momenti $M_Y(s) = e^{-s\mu/\sigma} M_{X_1}(\frac{s}{\sigma})$ è finita per $|s| < s_0 = \sigma t_0$.

Passo 1: la funzione generatrice dei momenti intorno a 0. Per il @thm:mgf-moments, $M_Y$ ha derivate di ogni ordine su $(-s_0, s_0)$, con $M_Y(0) = 1$, $M_Y'(0) = \mathbb{E}[Y] = 0$ e $M_Y''(0) = \mathbb{E}[Y^2] = 1$. Il teorema di Taylor con resto di Peano (@thm:taylor-peano), di ordine 2, dà
$$ M_Y(s) = 1 + \frac{s^2}{2} + \rho(s) s^2 , \qquad \rho(s) \to 0 \text{ per } s \to 0 . $$ {#eq:clt-mgf-taylor}

Passo 2: la funzione generatrice dei momenti di $Z_n$. Le $Y_i$ sono indipendenti, quindi per il @thm:mgf-sum-independent,
$$ M_{Z_n}(t) = \mathbb{E}\big[e^{(t/\sqrt n)(Y_1 + \cdots + Y_n)}\big] = M_Y\Big(\frac{t}{\sqrt n}\Big)^n \quad \text{per } |t| < s_0 . $$

Passo 3: il limite. Fissa $t$ con $|t| < s_0$. Per l'@eq:clt-mgf-taylor con $s = \frac{t}{\sqrt n}$,
$$ M_Y\Big(\frac{t}{\sqrt n}\Big) = 1 + \frac{c_n}{n} , \qquad c_n = \frac{t^2}{2} + t^2 \rho\Big(\frac{t}{\sqrt n}\Big) . $$
Poiché $\frac{t}{\sqrt n} \to 0$, si ha $c_n \to \frac{t^2}{2}$. Per il @lem:clt-exp-limit, $M_{Z_n}(t) \to e^{t^2/2}$.

Passo 4: la conclusione. Per la @prop:mgf-normal, $e^{t^2/2}$ è la funzione generatrice dei momenti della legge normale standard. Il teorema di continuità (@thm:mgf-continuity) dà $Z_n \xrightarrow{d} Z$. Il limite $\Phi$ è continuo, quindi la convergenza vale in ogni $x$, e il teorema di Pólya (@prop:clt-polya) la rende uniforme.
:::

::: lean thm:clt-mgf
:::

La dimostrazione usa solo $M_Y'(0) = 0$ e $M_Y''(0) = 1$, e quindi usa solo la media e la varianza. Per questo il limite è lo stesso per tutte le leggi. L'esistenza della funzione generatrice dei momenti è una condizione tecnica, che la @sec:clt-general elimina.

## Osservare il limite

La @fig:clt-mgf-taylor mostra il passo 3 per due leggi. Per un segno equilibrato $Y = \pm 1$, la funzione generatrice dei momenti è $M_Y(s) = \cosh s$, e $\ln M_{Z_n}(t) = n \ln\cosh\frac{t}{\sqrt n}$. Per una variabile esponenziale con media 1, $Y = X - 1$ ha funzione generatrice dei momenti $\frac{e^{-s}}{1 - s}$ per $s < 1$, e $\ln M_{Z_n}(t) = -t\sqrt n - n\ln\big(1 - \frac{t}{\sqrt n}\big)$ per $t < \sqrt n$.

::: figure fig:clt-mgf-taylor {fig=p1-mgf-taylor width=1}
Il logaritmo della funzione generatrice dei momenti di $Z_n$, con il limite $\frac{t^2}{2}$ (linea tratteggiata). (a) Segni equilibrati, $n = 1, 4, 16$; per $t = 2$ i valori sono $1.325$, $1.735$ e $1.922$, rispetto al limite 2. (b) Variabili esponenziali con media 1, $n = 4, 16, 64$; per $t = 1.5$ i valori sono $2.545$, $1.520$ e $1.289$, rispetto a $1.125$. Le curve di (b) terminano in $t = \sqrt n$, dove la funzione generatrice dei momenti diventa infinita.
:::

Le curve di (a) stanno sotto il limite, e quelle di (b) stanno sopra. I termini successivi dello sviluppo spiegano tutti e due i casi. Sviluppa il logaritmo di $M_Y$ di un ordine in più. Con $\mathbb{E}[Y^3] = \gamma$,
$$ \ln M_Y(s) = \frac{s^2}{2} + \frac{\gamma s^3}{6} + O(s^4) , \qquad \ln M_{Z_n}(t) = n \ln M_Y\Big(\frac{t}{\sqrt n}\Big) = \frac{t^2}{2} + \frac{\gamma t^3}{6\sqrt n} + O\Big(\frac{t^4}{n}\Big) . $$
Per il segno, $\gamma = 0$, e la prima correzione è $-\frac{t^4}{12n}$, dell'ordine di $\frac1n$. Per la legge esponenziale, $\gamma = 2$, e la correzione $\frac{t^3}{3\sqrt n}$ è dell'ordine di $\frac{1}{\sqrt n}$. Per $t = 1.5$ e $n = 64$ vale $0.14$, e la differenza in figura è $0.16$. L'asimmetria $\frac{\gamma}{\sqrt n}$ della @sec:clt-statement riappare, come secondo termine di uno sviluppo.

::: example ex:clt-mgf-uniform (Somme di variabili uniformi)
Sia $U$ uniforme su $[-1, 1]$, con media 0 e varianza $\frac13$. Allora $Y = \sqrt3 \, U$ ha varianza 1 e funzione generatrice dei momenti
$$ M_Y(s) = \frac{\sinh(\sqrt3 s)}{\sqrt3 s} = 1 + \frac{s^2}{2} + \frac{3s^4}{40} + \cdots . $$
Quindi $\ln M_{Z_n}(t) = n\ln M_Y(\frac{t}{\sqrt n}) = \frac{t^2}{2} - \frac{t^4}{20 n} + \cdots$, perché $\ln(1 + y) = y - \frac{y^2}{2} + \cdots$ e $\frac{3}{40} - \frac{1}{8} = -\frac{1}{20}$. La legge è simmetrica, quindi l'errore è dell'ordine di $\frac1n$. Una somma di 12 variabili uniformi su $[0, 1]$, meno 6, ha media 0 e varianza 1. I vecchi programmi per computer la usavano per generare variabili normali, e il Capitolo 13 presenta metodi migliori.
:::

::: check chk:clt-mgf-proof
1. Dove la dimostrazione usa che le $X_i$ sono indipendenti? Dove usa che hanno la stessa legge?
2. Sia $Y = \pm 1$ con probabilità $\frac12$. Dimostra che $\cosh(\frac{t}{\sqrt n})^n \to e^{t^2/2}$ direttamente dalla serie di $\cosh$.
3. Nel passo 3, perché è necessario che $\rho(s) \to 0$, e non basta che $\rho$ sia limitata?
:::
