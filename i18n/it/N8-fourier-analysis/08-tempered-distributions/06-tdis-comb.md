---
title: Distribuzioni periodiche e pettine di Dirac
source: content/N8-fourier-analysis/08-tempered-distributions/06-tdis-comb.md
source_hash: "a6b71fc5"
translator: agent
reviewed_by: ""
---

Metti una massa unitaria in ogni intero. Il risultato è una misura su $\mathbb{R}$ con massa totale infinita, e la sua trasformata è la stessa misura. Questa è la formula di somma di Poisson del Capitolo 7, letta come una sola affermazione in $\mathcal{S}'(\mathbb{R})$.

## Il pettine

::: definition def:tdis-comb (Pettine di Dirac)
Sia $L$ un reticolo in $\mathbb{R}^n$. Il **pettine di Dirac** di $L$ è la distribuzione temperata
$$ \delta_L = \sum_{v \in L} \delta_v , \qquad \delta_L(\varphi) = \sum_{v \in L} \varphi(v) . $$ {#eq:tdis-comb}
Per $L = \mathbb{Z}$ è il pettine degli interi.
:::

::: lean def:tdis-comb
:::

Il pettine è temperato. Per l'@eq:tdis-weight, $|\varphi(v)| \le C_n (1 + |v|^2)^{-n} q_{2n}(\varphi)$. La somma di $(1 + |v|^2)^{-n}$ su $L$ è finita, perché $L = B\mathbb{Z}^n$ con $B$ invertibile, e $|Bk| \ge c|k|$ per un $c > 0$. Le somme parziali sui $v$ con $|v| \le R$ tendono a $\delta_L$ in $\mathcal{S}'(\mathbb{R}^n)$.

::: theorem thm:tdis-comb (La trasformata del pettine)
Sia $L$ un reticolo in $\mathbb{R}^n$ con reticolo duale $L^*$ (@def:psum-lattice-dual). Allora
$$ \hat \delta_L = \frac{1}{\operatorname{vol}(L)} \, \delta_{L^*} . $$ {#eq:tdis-comb-transform}
In particolare, il pettine di $\mathbb{Z}$ è la propria trasformata, e in $\mathcal{S}'(\mathbb{R})$
$$ \sum_{k \in \mathbb{Z}} e^{2\pi i k x} = \sum_{k \in \mathbb{Z}} \delta_k . $$ {#eq:tdis-comb-series}
:::

::: proof
Sia $\varphi \in \mathcal{S}(\mathbb{R}^n)$. Applica il @thm:psum-lattice in $x = 0$ a $f = \hat \varphi$, che appartiene a $\mathcal{S}(\mathbb{R}^n)$ e ha $\hat f(w) = \varphi(-w)$. Ottieni
$$ \hat \delta_L(\varphi) = \sum_{v \in L} \hat \varphi(v) = \frac{1}{\operatorname{vol}(L)} \sum_{w \in L^*} \varphi(-w) = \frac{1}{\operatorname{vol}(L)} \, \delta_{L^*}(\varphi) , $$
poiché $-L^* = L^*$. Il reticolo $\mathbb{Z}$ ha volume $1$ ed è il proprio duale. Per la parte 1 della @prop:tdis-delta-transform, la trasformata di $\sum_{|k| \le N} \delta_k$ è $\sum_{|k| \le N} e^{2\pi i k \xi}$. Per la parte 2 del @thm:tdis-isomorphism queste trasformate tendono a $\hat \delta_{\mathbb{Z}} = \delta_{\mathbb{Z}}$.
:::

::: lean thm:tdis-comb
:::

La @fig:tdis-comb mostra un caso con $\operatorname{vol}(L) = 2$.

::: figure fig:tdis-comb {fig=n8-tdis-comb width=0.95}
A sinistra: il pettine del reticolo $2\mathbb{Z}$, con una massa unitaria in ogni intero pari. A destra: la sua trasformata, il pettine di $\frac12 \mathbb{Z}$ con la massa $\frac12$ in ogni punto.
:::

N7 enuncia la serie dell'@eq:tdis-comb-series senza dimostrazione, per il periodo $2\pi$. La sostituzione $x \mapsto \frac{x}{2\pi}$, parte 4 della @prop:tdis-operations, trasforma $\delta_k$ in $2\pi \delta_{2\pi k}$. Così l'@eq:tdis-comb-series diventa
$$ \frac{1}{2\pi} \sum_{k \in \mathbb{Z}} e^{ikx} = \sum_{k \in \mathbb{Z}} \delta_{2\pi k} , $$ {#eq:tdis-comb-angle}
che è proprio quell'enunciato (@eq:lcvx-comb), con convergenza addirittura in $\mathcal{S}'(\mathbb{R})$. La serie non converge in nessun punto $x$, poiché i suoi termini hanno valore assoluto $1$. La @fig:tdis-delta mostra due somme parziali.

::: figure fig:tdis-delta {fig=n8-tdis-delta width=0.95}
Le somme parziali $\sum_{|k| \le N} e^{2\pi i k x}$ del pettine per $N = 2$ (linea tratteggiata) e $N = 8$ (linea continua) su $[-1.5, 1.5]$. I picchi negli interi hanno altezza $2N + 1 = 5$ e $17$. Tra loro le somme oscillano e non tendono a $0$, ma le oscillazioni si cancellano negli integrali contro una funzione test.
:::

Per $L = a\mathbb{Z}$, l'@eq:tdis-comb-transform dice che $\sum_k \hat \varphi(ak) = \frac1a \sum_k \varphi(\frac ka)$.

::: algorithm alg:tdis-comb (Entrambi i membri della formula del pettine)
1. in ingresso $\varphi$ e $\hat \varphi$, un passo $a > 0$ e un numero $n$
2. poni $\ell = 0$ e $r = 0$
3. per $k = -n, \dots, n$, aggiungi $\hat \varphi(ak)$ a $\ell$ e $\frac1a \varphi(\frac ka)$ a $r$
4. restituisci $\ell$ e $r$
:::

```go file=examples/N8/tempered/tempered.go region=comb
for k := -n; k <= n; k++ {
    left += phihat(a * float64(k))
    right += phi(float64(k)/a) / a
}
return left, right
```

Per $\varphi(x) = e^{-\pi x^2}$ e $a = 1$ entrambi i membri valgono $\vartheta(1) = 1.0864348$, il valore della funzione theta nella Sezione 7.4. Per $a = \frac12$ entrambi valgono $2.0000139$.

## Distribuzioni periodiche

::: definition def:tdis-periodic (Distribuzione periodica) {lean="none: Mathlib has no translations of tempered distributions"}
Una **distribuzione periodica** su $\mathbb{R}$ è una distribuzione $T \in \mathcal{D}'(\mathbb{R})$ tale che $T(\varphi(\cdot + 1)) = T(\varphi)$ per ogni $\varphi \in C_c^\infty(\mathbb{R})$.
:::

Ogni funzione di periodo $1$ integrabile su $[0, 1]$ è un esempio, così come $\delta_{\mathbb{Z}}$. I coefficienti di Fourier di una funzione sono integrali su $[0, 1]$. L'indicatrice di $[0, 1]$ non è una funzione test, quindi serve un taglio liscio. Prendi $\psi \in C_c^\infty(\mathbb{R})$ con $\psi \ge 0$, e $\psi > 0$ su $[0, 1]$. Allora $\Psi(x) = \sum_k \psi(x + k)$ è liscia, positiva e ha periodo $1$. Quindi
$$ \eta = \psi / \Psi \in C_c^\infty(\mathbb{R}) , \qquad \sum_{k \in \mathbb{Z}} \eta(x + k) = 1 \quad \text{per ogni } x . $$ {#eq:tdis-eta}
Definiamo i coefficienti di $T$ con
$$ c_n(T) = T\big( \eta(x) \, e^{-2\pi i n x} \big) , \qquad n \in \mathbb{Z} . $$ {#eq:tdis-coefficients}
Per una funzione $F$ questo è $\int_{\mathbb{R}} F \eta e^{-2\pi i n x} \, dx = \int_0^1 F(x) \, e^{-2\pi i n x} \sum_k \eta(x + k) \, dx$, il coefficiente abituale.

::: proposition prop:tdis-periodic (Serie di Fourier delle distribuzioni periodiche) {lean="none: Mathlib has no periodic distributions and no Fourier series of distributions"}
1. Sia $T$ una distribuzione periodica. Allora $T$ è temperata, i numeri $c_n(T)$ non dipendono dalla scelta di $\eta$, ed esistono $C$ e $m$ tali che $|c_n(T)| \le C (1 + |n|)^m$ per ogni $n$. In $\mathcal{S}'(\mathbb{R})$,
$$ T = \sum_{n \in \mathbb{Z}} c_n(T) \, e^{2\pi i n x} , \qquad \hat T = \sum_{n \in \mathbb{Z}} c_n(T) \, \delta_n . $$ {#eq:tdis-periodic-series}
2. Siano $(c_n)$ numeri con $|c_n| \le C (1 + |n|)^m$ per un $C$ e $m$. Allora $\sum_n c_n e^{2\pi i n x}$ converge in $\mathcal{S}'(\mathbb{R})$ a una distribuzione periodica con coefficienti $c_n$.
:::

::: proof
Parte 1. Per $\varphi \in \mathcal{S}(\mathbb{R})$ poni $P\varphi(x) = \sum_k \varphi(x + k)$. Per l'@eq:tdis-weight, la serie e tutte le sue derivate convergono uniformemente sugli insiemi limitati, e $\sup |(P\varphi)^{(j)}| \le C_j \, q_{M}(\varphi)$ con $M = \max(2, j)$. Per $\varphi \in C_c^\infty(\mathbb{R})$, l'@eq:tdis-eta e la periodicità danno
$$ T(\varphi) = \sum_k T\big( \eta(\cdot + k) \, \varphi \big) = \sum_k T\big( \eta \, \varphi(\cdot - k) \big) = T(\eta \, P\varphi) , $$ {#eq:tdis-unfold}
dove solo un numero finito di termini non è $0$. Sia $K$ il supporto di $\eta$. Poiché $T$ è una distribuzione, $|T(\eta P \varphi)| \le C p_m(\eta P \varphi) \le C' q_{m + 2}(\varphi)$ con $C$ e $m$ dati dal compatto $K$. Quindi $\varphi \mapsto T(\eta P\varphi)$ è una distribuzione temperata che coincide con $T$ su $C_c^\infty(\mathbb{R})$. Chiamiamo $T$ anche questa.

Se $\eta_1$ ha le stesse proprietà di $\eta$, poni $\varphi = \eta_1 e^{-2\pi i n x}$ nell'@eq:tdis-unfold. Allora $P\varphi = e^{-2\pi i n x}$, quindi $T(\eta_1 e^{-2\pi i n x}) = T(\eta e^{-2\pi i n x})$. Le derivate di $\eta e^{-2\pi i n x}$ fino all'ordine $m$ sono al più $C''(1 + |n|)^m$, e questo dà la maggiorazione per $c_n(T)$. Per la formula di somma di Poisson (@thm:psum-poisson), $P\varphi(x) = \sum_n \hat \varphi(n) e^{2\pi i n x}$. Poiché $\hat \varphi \in \mathcal{S}(\mathbb{R})$, questa serie converge uniformemente insieme a tutte le sue derivate. Quindi
$$ T(\varphi) = T(\eta P\varphi) = \sum_n \hat \varphi(n) \, c_{-n}(T) = \sum_n c_n(T) \, \hat \varphi(-n) = \sum_n c_n(T) \int e^{2\pi i n x} \varphi(x) \, dx . $$
Questa è la prima serie nell'@eq:tdis-periodic-series. La seconda è la sua trasformata, per il @thm:tdis-isomorphism e la @prop:tdis-delta-transform.

Parte 2. Per il decadimento di $\varphi$, $U(\varphi) = \sum_n c_n \varphi(n)$ è una distribuzione temperata, limite delle sue somme parziali. Per il @thm:tdis-isomorphism le somme parziali di $\sum_n c_n e^{2\pi i n x}$ convergono a $T = \check U$, e ciascuna è periodica. Quindi $T$ è periodica. L'accoppiamento con $\eta e^{-2\pi i n x}$ dà $c_n(T) = \sum_k c_k \int_0^1 e^{2\pi i (k - n) x} \, dx = c_n$.
:::

Nei Capitoli 2 e 3 i coefficienti dovevano essere piccoli. Qui una qualsiasi successione a crescita polinomiale ha una somma, e la derivazione termine a termine è sempre permessa, con $c_n(T') = 2\pi i n \, c_n(T)$.

::: example ex:tdis-sawtooth (La derivata di un dente di sega)
Sia $F$ di periodo $1$ con $F(x) = \frac12 - x$ per $0 < x < 1$. Salta di $1$ in ogni intero, quindi $F' = \delta_{\mathbb{Z}} - 1$. Per l'@eq:tdis-comb-series i coefficienti di $F'$ sono $c_n = 1$ per $n \ne 0$ e $c_0 = 0$. Quindi $c_n(F) = \frac{1}{2\pi i n}$ per $n \ne 0$. L'integrale di $F$ su $[0, 1]$ è $0$, quindi $c_0(F) = 0$, e ottieni la serie di Fourier di $F$ senza integrazione per parti.
:::

::: check chk:tdis-comb
1. Qual è la trasformata del pettine di $\mathbb{Z}$ traslato di $\frac12$?
2. Calcola $c_n(T)$ per $T = \delta_{\mathbb{Z}}'$.
3. La serie $\sum_{n \ge 0} 2^n \, e^{2\pi i n x}$ è la serie di Fourier di una distribuzione periodica?
:::
