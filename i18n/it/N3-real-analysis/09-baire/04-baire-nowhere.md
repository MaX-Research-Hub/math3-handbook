---
title: Funzioni non derivabili in nessun punto
source: content/N3-real-analysis/09-baire/04-baire-nowhere.md
source_hash: "5697de3b"
translator: agent
reviewed_by: ""
---

N1 ha costruito la funzione di Takagi $T$ con onde a dente di sega e ha dimostrato che non ha derivata in nessun punto (@def:fs-takagi, @thm:fs-takagi-nowhere). Questa sezione riprende la funzione di Weierstrass, che N1 ha disegnato ma non ha trattato (@fig:fs-weierstrass-function). Poi mostra con il teorema di Baire che funzioni di questo tipo non sono un'eccezione. Nello spazio completo $C[0, 1]$, le funzioni senza derivata in alcun punto formano un insieme residuale.

## Di nuovo la funzione di Takagi

Richiamiamo la dimostrazione per $T$. Sia $s(x)$ la distanza di $x$ dall'intero più vicino. Per un punto $x_0$ e $n \ge 1$, sia $u_n = j/2^n \le x_0 < (j + 1)/2^n = v_n$. La pendenza $D_n$ della corda di $T$ su $[u_n, v_n]$ è una somma di $n$ termini $\pm 1$. Infatti il termine di indice $k$ è $+1$ quando la cifra binaria di $x_0$ di posto $k+1$ è $0$, e $-1$ quando è $1$. Quindi $D_n$ è il numero di cifre $0$ meno il numero di cifre $1$ tra le prime $n$ cifre binarie di $x_0$. Questo numero varia di $\pm 1$ a ogni passo, quindi non ha limite, e per il @lem:fs-straddle $T$ non ha derivata in $x_0$.

La @fig:baire-takagi-slopes lo mostra in $x_0 = \tfrac{3}{10} = 0.0100110011\ldots_2$. Le pendenze seguono $1, 0, 1, 2, 1, 0, 1, 2, \ldots$ e si ripetono con il periodo $4$ delle cifre. Restano limitate, ma non si stabilizzano.

::: figure fig:baire-takagi-slopes {fig=n3-baire-takagi-slopes width=1}
Corde della funzione di Takagi che attraversano $x_0 = \tfrac{3}{10}$. (a) Il grafico di $T$ vicino a $x_0$, con le corde su $[u_n, v_n]$ per $n = 2, 3, 4, 5$, di pendenze $0, 1, 2, 1$. (b) Le pendenze $D_n$ per $n = 1, \dots, 24$. Seguono le cifre binarie di $x_0$ e si ripetono $1, 2, 1, 0$.
:::

## La funzione di Weierstrass

::: definition def:baire-weierstrass-function (Funzione di Weierstrass)
Sia $0 < a < 1$ e $b > 1$. La **funzione di Weierstrass** con le costanti $a$ e $b$ è
$$ W(x) = \sum_{k=0}^\infty a^k \cos(b^k \pi x) , \qquad x \in \mathbb{R} . $$ {#eq:baire-weierstrass}
:::

::: lean def:baire-weierstrass-function
:::

I termini sono continui, e $|a^k \cos(b^k \pi x)| \le a^k$ con $\sum a^k < \infty$. Quindi la serie converge uniformemente per il criterio M di Weierstrass (@thm:weierstrass-m-test), e $W$ è continua. Quando $ab < 1$, la serie delle derivate, con termini $-\pi (ab)^k \sin(b^k \pi x)$, converge anch'essa uniformemente, e $W$ è differenziabile in ogni punto. Il caso interessante è $ab \ge 1$. Weierstrass dimostrò nel 1872 che $W$ non ha derivata in nessun punto quando $b$ è un intero dispari e $ab > 1 + \tfrac{3\pi}{2}$ [@duboisreymond1875]. Diamo la sua dimostrazione.

::: proposition prop:baire-weierstrass-function (La funzione di Weierstrass non ha derivata)
Sia $0 < a < 1$, sia $b$ un intero dispari e sia $ab > 1 + \tfrac{3\pi}{2}$. Allora la funzione $W$ dell'@eq:baire-weierstrass è continua su $\mathbb{R}$ e non ha derivata finita in nessun punto.
:::

::: proof
Fissiamo $x$ e $m \ge 1$. Sia $\alpha_m$ l'intero tale che $b^m x = \alpha_m + \xi_m$ e $-\tfrac12 \le \xi_m < \tfrac12$. Poniamo
$$ y_m = \frac{\alpha_m - 1}{b^m} , \qquad z_m = \frac{\alpha_m + 1}{b^m} . $$
Allora $x - y_m = (1 + \xi_m)/b^m$ e $z_m - x = (1 - \xi_m)/b^m$, ed entrambi sono compresi tra $1/(2b^m)$ e $3/(2b^m)$. Quindi $y_m < x < z_m$, e $y_m \to x$ e $z_m \to x$.

Spezziamo il rapporto in $y_m$ nei termini con $k < m$ e nei termini con $k \ge m$:
$$ \frac{W(y_m) - W(x)}{y_m - x} = \sum_{k < m} a^k \frac{\cos(b^k \pi y_m) - \cos(b^k \pi x)}{y_m - x} + \sum_{k \ge m} a^k \frac{\cos(b^k \pi y_m) - \cos(b^k \pi x)}{y_m - x} = S_1 + S_2 . $$
Per il teorema di Lagrange (@thm:mean-value), $|\cos(b^k \pi y) - \cos(b^k \pi x)| \le b^k \pi |y - x|$. Quindi
$$ |S_1| \le \pi \sum_{k < m} (ab)^k = \pi \frac{(ab)^m - 1}{ab - 1} < \frac{\pi (ab)^m}{ab - 1} . $$
Per $k \ge m$ il numero $b^{k-m}$ è dispari. Il numero $b^k y_m = b^{k-m}(\alpha_m - 1)$ è un intero con la parità di $\alpha_m - 1$, quindi $\cos(b^k \pi y_m) = -(-1)^{\alpha_m}$. Inoltre $b^k x = b^{k-m} \alpha_m + b^{k-m} \xi_m$, e la formula di addizione dà $\cos(b^k \pi x) = (-1)^{\alpha_m} \cos(b^{k-m} \pi \xi_m)$. Perciò
$$ S_2 = (-1)^{\alpha_m} \sum_{k \ge m} a^k \, \frac{1 + \cos(b^{k-m} \pi \xi_m)}{x - y_m} . $$
Ogni termine della somma è almeno $0$. Il termine con $k = m$ è almeno $a^m b^m \cdot \tfrac23$, poiché $\cos(\pi \xi_m) \ge 0$ per $|\xi_m| \le \tfrac12$ e $x - y_m \le 3/(2b^m)$. Quindi $S_2$ ha il segno $(-1)^{\alpha_m}$, e $|S_2| \ge \tfrac23 (ab)^m$.

Gli stessi passaggi in $z_m$ danno un rapporto $S_1' + S_2'$ con $|S_1'| < \pi (ab)^m/(ab - 1)$, dove $S_2'$ ha il segno $-(-1)^{\alpha_m}$ e $|S_2'| \ge \tfrac23 (ab)^m$. Sia $c = \tfrac23 - \pi/(ab - 1)$. L'ipotesi $ab > 1 + \tfrac{3\pi}{2}$ implica $c > 0$. Quindi
$$ (-1)^{\alpha_m} \frac{W(y_m) - W(x)}{y_m - x} > c \, (ab)^m , \qquad (-1)^{\alpha_m} \frac{W(z_m) - W(x)}{z_m - x} < -c \, (ab)^m . $$ {#eq:baire-weierstrass-quotients}
Se $W$ avesse una derivata finita $L$ in $x$, entrambi i rapporti tenderebbero a $L$, e la loro differenza tenderebbe a $0$. Per l'@eq:baire-weierstrass-quotients la loro differenza ha valore assoluto superiore a $2c (ab)^m \to \infty$. Quindi $W$ non ha derivata finita in $x$.
:::

Per $a = \tfrac12$ la condizione richiede $b \ge 13$. Nel 1916 Hardy dimostrò che $W$ non ha derivata finita in nessun punto ogni volta che $0 < a < 1$, $b > 1$ e $ab \ge 1$ [@hardy1916]. Il suo teorema copre la funzione $\sum 2^{-k} \cos(3^k \pi x)$ della figura iniziale del capitolo, per cui $ab = \tfrac32$.

## La maggior parte delle funzioni continue non ha derivata

Takagi e Weierstrass diedero singoli esempi. Banach e Mazurkiewicz mostrarono nel 1931 che questi esempi sono tipici [@banach1931; @mazurkiewicz1931]: nello spazio completo $C[0, 1]$ con la distanza uniforme, le funzioni derivabili in un punto formano un insieme magro. La dimostrazione usa una maggiorazione dei rapporti incrementali in un punto. Per $n \ge 1$ sia
$$ E_n = \big\{ f \in C[0, 1] : \text{esiste } x \in [0, 1] \text{ con }  |f(t) - f(x)| \le n |t - x| \text{ per ogni } t \in [0, 1] \big\} . $$ {#eq:baire-e-n}

::: theorem thm:baire-nowhere-differentiable (La maggior parte delle funzioni continue non è derivabile in nessun punto)
Ogni insieme $E_n$ è chiuso con interno vuoto in $C[0, 1]$. Ogni funzione $f \in C[0, 1]$ che ha una derivata finita in qualche punto di $[0, 1]$, unilaterale agli estremi, appartiene a qualche $E_n$. Quindi le funzioni senza derivata finita in nessun punto formano un insieme residuale di $C[0, 1]$. In particolare sono dense in $C[0, 1]$.
:::

::: proof
L'insieme $E_n$ è chiuso. Sia $f_k \in E_n$ con $\lVert f_k - f \rVert_\infty \to 0$ e sia $x_k$ un punto per $f_k$ come nell'@eq:baire-e-n. L'intervallo $[0, 1]$ è compatto, quindi una sottosuccessione $(x_{k_j})$ converge a un $x \in [0, 1]$ (@thm:cpt-sequential-equivalence). Per ogni $t$,
$$ |f(t) - f(x)| \le 2 \lVert f - f_k \rVert_\infty + |f_k(t) - f_k(x_k)| + |f_k(x_k) - f_k(x)| \le 2 \lVert f - f_k \rVert_\infty + n |t - x_k| + n |x_k - x| . $$
Lungo la sottosuccessione il secondo membro tende a $n |t - x|$. Dunque $f \in E_n$, con il punto $x$.

L'insieme $E_n$ ha interno vuoto. Sia $f \in C[0, 1]$ e $\varepsilon > 0$. Troviamo una $g \notin E_n$ con $\lVert g - f \rVert_\infty < \varepsilon$. Per il teorema di approssimazione di Weierstrass (@thm:weierstrass-approximation) esiste un polinomio $p$ con $\lVert f - p \rVert_\infty < \varepsilon/2$. Sia $M = \max_{[0, 1]} |p'|$, e scegliamo un intero $m$ con $\varepsilon m > n + M$. Poniamo
$$ \varphi(t) = \varepsilon \, s(mt) , \qquad g = p + \varphi . $$
La funzione a dente di sega $\varphi$ ha valori in $[0, \varepsilon/2]$, quindi $\lVert g - f \rVert_\infty < \varepsilon$. Su ogni intervallo $I = [\tfrac{i}{2m}, \tfrac{i+1}{2m}]$ è lineare con pendenza $\pm \varepsilon m$. Sia $x \in [0, 1]$, prendiamo un intervallo di questo tipo $I$ che contiene $x$, e sia $t$ l'estremo di $I$ più lontano da $x$, in modo che $|t - x| \ge \tfrac{1}{4m} > 0$. Per il teorema di Lagrange $|p(t) - p(x)| \le M |t - x|$, quindi
$$ |g(t) - g(x)| \ge \varepsilon m |t - x| - M |t - x| > n |t - x| . $$
Quindi nessun punto $x$ soddisfa la condizione dell'@eq:baire-e-n per $g$, e $g \notin E_n$. La @fig:baire-sawtooth mostra una $g$ di questo tipo.

Una funzione con derivata appartiene a qualche $E_n$. Sia $f$ con derivata finita $f'(x)$ in $x$. Esiste un $\delta > 0$ tale che $|f(t) - f(x)| \le (|f'(x)| + 1) |t - x|$ per $|t - x| < \delta$. Per $|t - x| \ge \delta$, $|f(t) - f(x)| \le 2 \lVert f \rVert_\infty \le (2 \lVert f \rVert_\infty / \delta) |t - x|$. Quindi $f \in E_n$ per ogni intero $n \ge \max(|f'(x)| + 1, 2 \lVert f \rVert_\infty / \delta)$.

Ogni $E_n$ è chiuso con interno vuoto, quindi è raro, e $\bigcup_n E_n$ è magro. Le funzioni con derivata in qualche punto formano un sottoinsieme di questa unione, quindi formano un insieme magro. Il suo complementare è residuale. Lo spazio $C[0, 1]$ è completo (@cor:cmpl-continuous-functions), quindi l'insieme residuale è denso per il @cor:baire-category.
:::

::: figure fig:baire-sawtooth {fig=n3-baire-sawtooth width=0.7}
Il passaggio della dimostrazione del @thm:baire-nowhere-differentiable con $p(t) = 0.2 + 1.2 t - t^2$ (tratteggiata), $\varepsilon = 0.2$ e $m = 12$. La funzione $g = p + \varepsilon s(12 t)$ resta nella banda di altezza $0.1$ sopra $p$. Le sue pendenze sono $\pm 2.4$ più una pendenza di $p$ di modulo al massimo $1.2$, quindi ogni tratto ha pendenza di modulo almeno $1.2$.
:::

Il teorema dimostra che esistono funzioni non derivabili in nessun punto, senza dare una formula. Il grafico di una funzione continua tipica assomiglia al grafico di $W$, non al grafico di un polinomio.

## Rapporti incrementali al computer

Un programma può mostrare come crescono i rapporti incrementali. Sia $Q_k(f, x)$ il massimo di $|f(x + h) - f(x)|/|h|$ sui passi $h = \pm i/2^{k+4}$ con $i = 8, \dots, 16$, in modo che $2^{-k-1} \le |h| \le 2^{-k}$. Se esiste $f'(x)$, allora $Q_k(f, x) \to |f'(x)|$. Per una funzione che non appartiene a nessun $E_n$, i rapporti $|f(t) - f(x)|/|t - x|$ sono non limitati in ogni $x$, e $Q_k$ li campiona alla scala $2^{-k}$.

::: algorithm alg:baire-difference-quotients (Rapporti incrementali massimi)
1. data una funzione $f$ che un programma calcola in punti diadici con una stima dell'errore, un punto diadico $x$, e scale $k_0 \le k_1$
2. calcola $f(x)$ con una stima dell'errore $e_0$
3. per $k = k_0, \dots, k_1$
4. | poni $Q_k = 0$ e $E_k = 0$
5. | per $i = 8, \dots, 16$ e $h = \pm i/2^{k+4}$
6. | | calcola $f(x + h)$ con una stima dell'errore $e_h$
7. | | poni $Q_k = \max(Q_k, |f(x + h) - f(x)|/|h|)$ e $E_k = \max(E_k, (e_0 + e_h)/|h|)$
8. restituisci i valori $Q_k$ con le stime dell'errore $E_k$, e la pendenza della retta dei minimi quadrati per i punti $(k, \log_2 Q_k)$
:::

Il programma calcola $W$ in un punto diadico $x = J/2^M$ mediante le somme parziali dell'@eq:baire-weierstrass. Si ferma quando la stima della coda $a^n/(1 - a)$ scende sotto una tolleranza. L'argomento di $\cos(b^k \pi x)$ è grande per $k$ grande, e un prodotto in virgola mobile $b^k x$ perderebbe tutte le sue cifre. Quindi il programma riduce $b^k x$ modulo $2$ esattamente, come l'intero $r$ con $0 \le r < 2^{M+1}$ per cui $b^k x - r/2^M$ è un intero pari, e moltiplica $r$ per $b$ modulo $2^{M+1}$ a ogni passo.

```go file=examples/N3/weierstrass/weierstrass.go region=terms
n := int64(1) << (x.M + 1) // b^k x = r / 2^M modulo 2
r := mod(x.J, n)
ak := 1.0
tail = 1 / (1 - a)
for tail > tol {
    sum += ak * math.Cos(math.Pi*math.Ldexp(float64(r), -int(x.M)))
    ak *= a
    tail = ak / (1 - a)
    r = mod(r*b, n)
}
```

La funzione di Takagi in un punto diadico è una somma finita, e il programma la calcola esattamente. Il ciclo sui passi $h$ porta con sé la stima dell'errore insieme al rapporto massimo.

```go file=examples/N3/weierstrass/weierstrass.go region=quotients
for i := int64(8); i <= 16; i++ {
    h := Dyadic{i, k + 4}
    for _, y := range []Dyadic{x.Add(h), x.Add(h.Neg())} {
        fy, ey, err := f(y)
        if err != nil {
            return 0, 0, err
        }
        hf := h.Float()
        if d := math.Abs(fy-fx) / hf; d > q {
            q = d
        }
        e = max(e, (ex+ey)/hf)
    }
}
```

La @fig:baire-difference-quotients mostra i risultati per $k = 0, \dots, 40$ nel punto diadico $x$ con $46$ cifre binarie più vicino a $\tfrac13$. Per $W$ con $a = \tfrac12$ e $b = 3$ i rapporti crescono da $Q_4 \approx 18.9$ a $Q_{40} \approx 141631$, e la pendenza di $\log_2 Q_k$ è circa $0.364$. Il valore $1 - \log 2/\log 3 \approx 0.369$ lo predice: $W$ soddisfa $|W(x + h) - W(x)| \le C |h|^{\alpha}$ con $\alpha = \log 2/\log 3$ (@exr:baire-holder), quindi $Q_k \le C' \, 2^{k(1 - \alpha)}$. Per la funzione di Takagi in $0$ i rapporti soddisfano $k + 1 \le Q_k \le k + 3$. Vicino a $\tfrac13$ restano sotto $1.8$, benché $T$ non abbia derivata in $\tfrac13$. Lì $T$ ha il suo valore massimo $\tfrac23$, quindi le corde a sinistra salgono e le corde a destra scendono.

::: figure fig:baire-difference-quotients {fig=n3-baire-difference-quotients width=0.75}
Il rapporto incrementale massimo $Q_k$ alla scala $2^{-k}$, come $\log_2 Q_k$ in funzione di $k$. In alto: la funzione di Weierstrass $\sum 2^{-j} \cos(3^j \pi x)$ vicino a $\tfrac13$, con la retta tratteggiata di pendenza $1 - \log 2/\log 3$. Al centro: la funzione di Takagi in $0$, dove $Q_k$ cresce come $k$. In basso: la funzione di Takagi vicino a $\tfrac13$, dove $Q_k$ resta limitata.
:::

::: check chk:baire-nowhere
1. Trova le prime quattro cifre binarie di $\tfrac{5}{8}$ e le pendenze $D_1, \dots, D_4$ della funzione di Takagi in $\tfrac58$.
2. Per $a = \tfrac14$, quali interi dispari $b$ soddisfano la condizione della @prop:baire-weierstrass-function?
3. La funzione $|x - \tfrac12|$ appartiene a $E_1$? A quali insiemi $E_n$ appartiene $\sqrt{x}$?
:::
