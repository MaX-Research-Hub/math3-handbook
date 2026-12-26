---
title: Il teorema di cambio di variabili
source: content/N6-measure/11-change-of-variables-rn/03-cvar-theorem.md
source_hash: "df8d60df"
translator: agent
reviewed_by: ""
---

Un diffeomorfismo $\varphi : U \to V$ tra aperti di $\mathbb{R}^n$ è una biiezione tale che $\varphi$ e $\varphi^{-1}$ sono di classe $C^1$ (@def:diffeomorphism). L'applicazione della @fig:cvar-opening è un esempio, con $U = \{ x > 0 \}$ e $V$ il piano privato della semiretta $\{ (u, 0) : u \le 0 \}$.

::: theorem thm:cvar-change-of-variables (Cambio di variabili)
Siano $U, V \subseteq \mathbb{R}^n$ aperti e sia $\varphi : U \to V$ un diffeomorfismo di classe $C^1$.

1. Per ogni insieme misurabile $E \subseteq U$, $m(\varphi(E)) = \int_E |\det D\varphi| \, dm$.
2. Per ogni funzione misurabile $f : V \to [0, \infty]$,
$$ \int_V f \, dm = \int_U (f \circ \varphi) \, |\det D\varphi| \, dm . $$ {#eq:cvar-cov}
3. Una funzione misurabile $f : V \to \mathbb{R}$ è integrabile su $V$ esattamente quando $(f \circ \varphi) |\det D\varphi|$ è integrabile su $U$, e in tal caso vale l'@eq:cvar-cov.
:::

::: proof
La dimostrazione ha quattro passi. La misura $E \mapsto m(\varphi(E))$ ha una densità $g$. Piccoli cubi e la @prop:cvar-cube-image danno $g \le |\det D\varphi|$. La convergenza monotona porta la disuguaglianza alle funzioni. La stessa disuguaglianza per $\varphi^{-1}$ dà l'uguaglianza.

*Una misura.* Per $E \subseteq U$ misurabile poni $\nu(E) = m(\varphi(E))$, che è ben definita per il @cor:cvar-c1-measurable. Poiché $\varphi$ è iniettiva, $\nu$ è una misura. Se $m(E) = 0$, allora $\nu(E) = 0$, quindi $\nu \ll m$. Un compatto $K \subseteq U$ ha immagine compatta $\varphi(K)$, quindi $\nu(K) < \infty$, e $U$ è unione numerabile di compatti. Dunque $\nu$ è σ-finita e per il @thm:radn-radon-nikodym esiste una funzione misurabile $g : U \to [0, \infty)$ tale che $\nu(E) = \int_E g \, dm$ per ogni $E \subseteq U$ misurabile.

*La densità è al più $|\det D\varphi|$.* Sia $K \subseteq U$ compatto. Allora $g \mathbf{1}_K$ è integrabile su $\mathbb{R}^n$, poiché $\nu(K) < \infty$, e per il @thm:ldiff-lebesgue-differentiation quasi ogni punto è un punto di Lebesgue di questa funzione. Gli interni di una quantità numerabile di compatti $K$ di questo tipo ricoprono $U$, e per $x$ interno a $K$ i piccoli cubi attorno a $x$ stanno in $K$. I cubi $Q(x, s)$ contengono le palle $B(x, \sqrt{n} s)$ e ne riempiono una frazione fissa, quindi si restringono bene a $x$ per $s \to 0$ (@def:ldiff-shrink-nicely). Dunque per la @prop:ldiff-nicely e la @prop:cvar-cube-image, per quasi ogni $x \in U$ e ogni $\varepsilon > 0$,
$$ g(x) = \lim_{s \to 0} \frac{1}{s^n} \int_{Q(x, s)} g \, dm = \lim_{s \to 0} \frac{m(\varphi(Q(x, s)))}{s^n} \le |\det D\varphi(x)| + \varepsilon . $$
Quindi $g \le |\det D\varphi|$ quasi ovunque, e
$$ m(\varphi(E)) \le \int_E |\det D\varphi| \, dm \qquad \text{per ogni insieme misurabile } E \subseteq U . $$ {#eq:cvar-half}

*Funzioni.* Sia $f \ge 0$ misurabile su $V$. L'insieme $\{ f \circ \varphi > t \}$ è $\varphi^{-1}(\{ f > t \})$, che è misurabile per il @cor:cvar-c1-measurable applicato a $\varphi^{-1}$. Per $f = \mathbf{1}_{\varphi(E)}$ si ha $f \circ \varphi = \mathbf{1}_E$, quindi l'@eq:cvar-half dà $\int_V f \le \int_U (f \circ \varphi) |\det D\varphi|$. Questo vale per le funzioni semplici per linearità, e per ogni $f \ge 0$ misurabile per il teorema della convergenza monotona (@thm:mct-monotone).

*Uguaglianza.* L'inversa $\psi = \varphi^{-1} : V \to U$ è anch'essa un diffeomorfismo di classe $C^1$. Per la regola della catena $D\varphi(\psi(y)) \, D\psi(y) = I$, quindi $|\det D\varphi(\psi(y))| \, |\det D\psi(y)| = 1$. Applica la disuguaglianza a $\psi$ e alla funzione $h = (f \circ \varphi) |\det D\varphi|$ su $U$:
$$ \int_U (f \circ \varphi) |\det D\varphi| \, dm \le \int_V (h \circ \psi) |\det D\psi| \, dm = \int_V f \, dm . $$
Quindi l'@eq:cvar-cov vale per $f \ge 0$, e il punto 1 è il caso $f = \mathbf{1}_{\varphi(E)}$. Per il punto 3, applica il punto 2 a $|f|$, $f^+$ e $f^-$.
:::

Per $f$ continua su un compatto misurabile secondo Jordan $D$, entrambi i membri sono integrali di Riemann. L'integrale di Riemann su $D$ è l'integrale di $f \mathbf{1}_D$ su una scatola. La dimostrazione del @thm:lint-riemann vale anche per le scatole in $\mathbb{R}^n$ e, con la @prop:omeas-jordan, mostra che questi integrali di Riemann coincidono con gli integrali di Lebesgue. Dunque il @thm:cvar-change-of-variables contiene il @thm:change-of-variables di N2. La densità $g$ nella dimostrazione è la derivata di Radon-Nikodym $\frac{d\nu}{dm}$, e la dimostrazione mostra che $\frac{d\nu}{dm} = |\det D\varphi|$.

::: example ex:cvar-square-map
Per l'applicazione $\varphi(x, y) = (x^2 - y^2, 2xy)$ si ha $\det D\varphi(x, y) = 4(x^2 + y^2)$. È iniettiva su $\{ x > 0 \}$. Dunque per $Q = [0.5, 1.5] \times [0, 1]$,
$$ m(\varphi(Q)) = \int_{0.5}^{1.5} \int_0^1 4(x^2 + y^2) \, dy \, dx = 4 \Big( \frac{1.5^3 - 0.5^3}{3} + \frac13 \Big) = \frac{17}{3} . $$
:::

L'@alg:cvar-image-area verifica questo numero contando i punti di una griglia fitta che appartengono a $\varphi(Q)$.

::: algorithm alg:cvar-image-area (Area di un'immagine tramite conteggio)
1. dati $\varphi$, il quadrato $Q$, una scatola $W$ di lato $a$ che contiene $\varphi(Q)$, e $k \ge 1$
2. dividi $W$ in $k^2$ quadrati di lato $h = a / k$ e sia $c$ il numero dei loro centri che appartengono a $\varphi(Q)$
3. restituisci $c h^2$ e confrontalo con la somma dei punti medi di $|\det D\varphi|$ su $Q$
:::

Un centro $(u, v)$ appartiene a $\varphi(Q)$ quando la sua radice quadrata con $x > 0$ appartiene a $Q$.

```go file=examples/N6/jacobian/jacobian.go region=area
for i := range n {
    for j := range n {
        u := u0 + (float64(i)+0.5)*h
        v := v0 + (float64(j)+0.5)*h
        if InImage(u, v) {
            count++
        }
    }
}
```

::: check chk:cvar-theorem
1. Sia $\varphi(x) = 2x$ su $\mathbb{R}^n$. Trova $\int f(2x) \, dx$ in funzione di $\int f$.
2. Nella dimostrazione, perché $\nu \ll m$?
3. $\varphi(x) = x^3$ è un diffeomorfismo di classe $C^1$ di $\mathbb{R}$?
:::
