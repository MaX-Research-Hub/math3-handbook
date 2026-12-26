---
title: Soluzioni
source: content/A5-galois-theory/07-cyclotomic/solutions.md
source_hash: "3213b43e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cycl-roots
1. Le radici primitive ottave in $\mathbb{C}$ sono $e^{2\pi ik/8}$ per $k = 1, 3, 5, 7$, cioè $(\pm 1 \pm i)/\sqrt 2$. In $\mathbb{F}_{13}$, $5^2 = 25 = -1$, quindi 5 ha ordine 4. Le radici primitive quarte sono 5 e $5^3 = 8$.
2. Il gruppo $\mathbb{F}_{17}^\times$ è ciclico di ordine 16, quindi ha $\gcd(n, 16)$ elementi con $a^n = 1$. Questo dà 8 radici per $n = 8$ e 4 per $n = 12$. Per $n = 17$, $x^{17} - 1 = (x - 1)^{17}$, quindi 1 è l'unica radice.
3. $\zeta_{10}^2$ è una radice primitiva quinta, quindi $\mathbb{Q}(\zeta_5) \subseteq \mathbb{Q}(\zeta_{10})$. Viceversa $-\zeta_5$ ha ordine $\operatorname{lcm}(2, 5) = 10$, quindi è una radice primitiva decima in $\mathbb{Q}(\zeta_5)$. Ogni radice primitiva decima è una sua potenza.
:::

::: answer chk:cycl-polynomials
1. I divisori di 15 sono 1, 3, 5, 15, quindi
$$ \Phi_{15} = \frac{(x^{15} - 1)(x - 1)}{(x^3 - 1)(x^5 - 1)} = x^8 - x^7 + x^5 - x^4 + x^3 - x + 1 . $$
2. $\Phi_2(1) = 2$, $\Phi_3(1) = 3$, $\Phi_4(1) = 1^2 + 1 = 2$ e $\Phi_6(1) = 1 - 1 + 1 = 1$.
3. La divisione con resto per $g$ in $\mathbb{Z}[x]$ richiede di dividere per il coefficiente direttore di $g$ a ogni passo. Per un $g$ monico si divide per 1, il che non esce mai da $\mathbb{Z}$. Per $g = 2x - 1$ il quoziente di $x$ per $g$ è $1/2$.
:::

::: answer chk:cycl-irreducible
1. Per il @thm:cycl-irreducible i gradi sono $\varphi(12) = 4$ e $\varphi(20) = 8$.
2. $f$ è monico e irriducibile, e ha $\zeta^p$ come radice. Il polinomio minimo di $\zeta^p$ divide $f$, quindi coincide con $f$.
3. Due volte. La prima: $\zeta^p$ è una radice primitiva $n$-esima solo quando $p \nmid n$. La seconda: la derivata $nx^{n-1}$ è non nulla in $\mathbb{F}_p[x]$ solo quando $p \nmid n$.
:::

::: answer chk:cycl-galois
1. Il coniugio complesso manda $\zeta$ in $\zeta^{-1} = \zeta^{11}$, quindi è $\sigma_{11}$. Il gruppo $\{1, 5, 7, 11\}$ non è ciclico: $5^2 = 25$, $7^2 = 49$ e $11^2 = 121$ sono tutti congrui a $1$ modulo 12, quindi è $V_4$.
2. Il gruppo $\{1, 11\}$ è generato dal coniugio complesso, quindi il campo fisso è $\mathbb{Q}(\zeta_{12}) \cap \mathbb{R}$, di grado 2. Contiene $\zeta + \zeta^{-1} = 2\cos(\pi/6) = \sqrt 3$, quindi è $\mathbb{Q}(\sqrt 3)$.
3. Per la @prop:cycl-compositum è $\mathbb{Q}(\zeta_6) = \mathbb{Q}(\sqrt{-3})$, poiché $\gcd(12, 18) = 6$.
:::

::: answer chk:cycl-periods
1. Il sottogruppo di ordine 3 in $(\mathbb{Z}/13\mathbb{Z})^\times$ è $H = \{1, 3, 9\}$, poiché $3^3 = 27 \equiv 1$. Le sue classi laterali sono $\{1, 3, 9\}$, $\{2, 5, 6\}$, $\{4, 10, 12\}$ e $\{7, 8, 11\}$. I quattro periodi sono $\zeta + \zeta^3 + \zeta^9$, $\zeta^2 + \zeta^5 + \zeta^6$, $\zeta^4 + \zeta^{10} + \zeta^{12}$ e $\zeta^7 + \zeta^8 + \zeta^{11}$. Ciascuno ha grado $e = 4$ per la @prop:cycl-periods-fixed.
2. $\varphi(51) = 2 \cdot 16 = 32$, quindi il poligono di 51 lati è costruibile. $\varphi(63) = 6 \cdot 6 = 36$, quindi il poligono di 63 lati non lo è. $\varphi(1020) = \varphi(4)\varphi(3)\varphi(5)\varphi(17) = 2 \cdot 2 \cdot 4 \cdot 16 = 256$, quindi il poligono di 1020 lati è costruibile.
3. Per il punto 2, $\xi_0\xi_2 = -1$ e $\xi_1\xi_3 = -1$, come termini noti delle due equazioni. Quindi il prodotto di tutti e quattro è $1$.
:::

::: answer chk:cycl-quadratic
1. $p^* = -3, 5, -11, 13$. Il sottocampo quadratico di $\mathbb{Q}(\zeta_{11})$ è $\mathbb{Q}(\sqrt{-11})$.
2. Poiché $\sqrt{-5} = i\sqrt 5$ con $i \in \mathbb{Q}(\zeta_4)$ e $\sqrt 5 \in \mathbb{Q}(\zeta_5)$, si ha $\sqrt{-5} \in \mathbb{Q}(\zeta_{20})$. Supponiamo $\sqrt{-5} \in \mathbb{Q}(\zeta_n)$. Per la @prop:cycl-compositum questo numero appartiene a $\mathbb{Q}(\zeta_n) \cap \mathbb{Q}(\zeta_{20}) = \mathbb{Q}(\zeta_d)$ con $d = \gcd(n, 20)$. Per $d \neq 20$, $d$ divide 4 oppure 10, e $\mathbb{Q}(\zeta_d)$ è $\mathbb{Q}$, $\mathbb{Q}(i)$ oppure $\mathbb{Q}(\zeta_5)$. I primi due non contengono $\sqrt{-5}$. L'unico sottocampo quadratico di $\mathbb{Q}(\zeta_5)$ è $\mathbb{Q}(\sqrt 5)$. Quindi $d = 20$, $20 \mid n$, e il minimo valore di $n$ è 20.
3. Sì. È il campo di spezzamento di $(x^2 - 2)(x^2 - 3)$ e il suo gruppo è $V_4$, che è abeliano. Poiché $\sqrt 2 \in \mathbb{Q}(\zeta_8)$ e $\sqrt 3 = -i\sqrt{-3} \in \mathbb{Q}(\zeta_{12})$, il campo è contenuto in $\mathbb{Q}(\zeta_{24})$.
:::

::: answer chk:cycl-mod-q
1. Modulo 12, $5^2 = 25 \equiv 1$, quindi $e = 2$ e $\Phi_{12}$ è un prodotto di $4/2 = 2$ polinomi irriducibili di secondo grado modulo 5. Poiché $13 \equiv 1 \pmod{12}$, si spezza in quattro fattori lineari modulo 13.
2. Per il @thm:cycl-mod-q, $\Phi_5$ è irriducibile modulo $q \neq 5$ esattamente quando $q$ genera $(\mathbb{Z}/5\mathbb{Z})^\times$, cioè quando $q \equiv 2$ oppure $3 \pmod 5$. Modulo 5, $\Phi_5 \equiv (x - 1)^4$.
3. 31 è primo e $31 = 6 \cdot 5 + 1$. Inoltre $\Phi_5(3) = 81 + 27 + 9 + 3 + 1 = 121 = 11^2$, e $11 = 2 \cdot 5 + 1$.
:::

## Esercizi

::: solution exr:cycl-small-phi
$\Phi_6 = (x^6 - 1)/(\Phi_1\Phi_2\Phi_3) = (x^6 - 1)/((x^3 - 1)(x + 1)) = (x^3 + 1)/(x + 1) = x^2 - x + 1$. Poi $\Phi_8 = (x^8 - 1)/(x^4 - 1) = x^4 + 1$, poiché i divisori di 4 sono i divisori di 8 escluso 8. Infine, i divisori di 12 che non dividono 6 sono 4 e 12, quindi
$$ \Phi_{12} = \frac{x^{12} - 1}{(x^6 - 1)(x^2 + 1)} = \frac{x^6 + 1}{x^2 + 1} = x^4 - x^2 + 1 . $$

Per $p^k$, i divisori di $p^k$ diversi da $p^k$ sono i divisori di $p^{k-1}$. Quindi, posto $y = x^{p^{k-1}}$,
$$ \Phi_{p^k}(x) = \frac{x^{p^k} - 1}{x^{p^{k-1}} - 1} = \frac{y^p - 1}{y - 1} = \Phi_p(y) . $$
Per $m$ dispari, $\zeta$ ha ordine $m$ esattamente quando $-\zeta$ ha ordine $2m$, e $\varphi(2m) = \varphi(m)$. Poiché $m > 1$ è dispari, $\varphi(m)$ è pari, e
$$ \Phi_m(-x) = \prod (-x - \zeta) = \prod (x + \zeta) = \prod (x - (-\zeta)) = \Phi_{2m}(x) , $$
dove i prodotti sono estesi alle radici primitive $m$-esime $\zeta$.
:::

::: solution exr:cycl-degree-15
Il grado è $\varphi(15) = 8$. Per il @cor:sdp-units-crt, $(\mathbb{Z}/15\mathbb{Z})^\times \cong (\mathbb{Z}/3\mathbb{Z})^\times \times (\mathbb{Z}/5\mathbb{Z})^\times \cong \mathbb{Z}/2 \times \mathbb{Z}/4$. I sottocampi quadratici corrispondono ai sottogruppi di indice 2. Un sottogruppo di indice 2 contiene tutti i quadrati, e i quadrati formano $\{0\} \times 2\mathbb{Z}/4$. Il quoziente rispetto ai quadrati è $\mathbb{Z}/2 \times \mathbb{Z}/2$, che ha tre sottogruppi di ordine 2. Quindi ci sono tre sottocampi quadratici. Sono $\mathbb{Q}(\sqrt{-3}) = \mathbb{Q}(\zeta_3)$, $\mathbb{Q}(\sqrt 5) \subset \mathbb{Q}(\zeta_5)$ (@exr:cycl-sqrt5) e $\mathbb{Q}(\sqrt{-15})$, generato dal prodotto $\sqrt{-3}\sqrt 5$.
:::

::: solution exr:cycl-sqrt5
Sviluppiamo, con $\zeta^5 = 1$:
$$ (1 + 2\zeta + 2\zeta^4)^2 = 1 + 4\zeta + 4\zeta^4 + 4\zeta^2 + 8\zeta^5 + 4\zeta^8 = 9 + 4(\zeta + \zeta^2 + \zeta^3 + \zeta^4) = 9 - 4 = 5 . $$
Quindi $\sqrt 5 = \pm(1 + 2\zeta + 2\zeta^4)$ appartiene a $\mathbb{Q}(\zeta_5)$. Il gruppo $(\mathbb{Z}/5\mathbb{Z})^\times$ è ciclico di ordine 4, quindi ha un unico sottogruppo di indice 2, e $\mathbb{Q}(\zeta_5)$ ha un unico sottocampo quadratico. Quello è $\mathbb{Q}(\sqrt 5)$. L'applicazione $\sigma_4$ scambia $\zeta$ e $\zeta^4$, quindi fissa $\sqrt 5$. L'applicazione $\sigma_2$ manda $1 + 2\zeta + 2\zeta^4$ in $1 + 2\zeta^2 + 2\zeta^3 = -(1 + 2\zeta + 2\zeta^4)$. Quindi il sottogruppo è $\{1, 4\}$.
:::

::: solution exr:cycl-roots-fq
Le radici $n$-esime dell'unità in $\mathbb{F}_q$ sono gli $a \in \mathbb{F}_q^\times$ con $a^n = 1$. Il gruppo $\mathbb{F}_q^\times$ è ciclico di ordine $q - 1$ (per la @prop:fab-field-cyclic). In un gruppo ciclico di ordine $m$, l'equazione $a^n = 1$ ha esattamente $\gcd(n, m)$ soluzioni. Quindi $\mathbb{F}_7$ ha $\gcd(6, 6) = 6$ radici seste dell'unità, $\mathbb{F}_{11}$ ne ha $\gcd(6, 10) = 2$ e $\mathbb{F}_{25}$ ne ha $\gcd(6, 24) = 6$.
:::

::: solution exr:cycl-value-at-one
Dividiamo $x^n - 1 = \prod_{d \mid n}\Phi_d$ per $\Phi_1 = x - 1$ e poniamo $x = 1$:
$$ n = \prod_{d \mid n, \ d > 1} \Phi_d(1) . $$
Per $n = p^k$, l'@exr:cycl-small-phi dà $\Phi_{p^k}(1) = \Phi_p(1) = p$. Per gli altri $n$ si usa l'induzione forte. Si raggruppano i divisori $d > 1$ di $n$. Per ogni primo $p$ con $p^a$ la massima potenza di $p$ che divide $n$, i divisori $p, \dots, p^a$ danno un contributo $p^a$. Al variare di $p$ questi contributi hanno prodotto $n$. Ogni altro divisore $d > 1$ ha almeno due fattori primi distinti, e per $d < n$ l'induzione dà $\Phi_d(1) = 1$. Ciò che resta è $\Phi_n(1) = 1$.
:::

::: solution exr:cycl-subfields-13
Il gruppo è $(\mathbb{Z}/13\mathbb{Z})^\times$, ciclico di ordine 12 con generatore 2, poiché $2^4 = 16 \equiv 3 \neq 1$ e $2^6 = 64 \equiv -1$. Esiste un sottogruppo di ogni ordine $f \mid 12$, quindi $\mathbb{Q}(\zeta_{13})$ ha un sottocampo di ogni grado $12/f$. Il sottocampo di grado $a$ contiene quello di grado $b$ esattamente quando $a \mid b$. Perciò il reticolo dei sottocampi è il reticolo dei divisori di 12.

Per la @prop:cycl-periods-fixed il sottocampo di grado $e$ è generato da un periodo di lunghezza $f = 12/e$:

- grado 6: $\zeta + \zeta^{12}$, rispetto a $H = \{1, 12\}$;
- grado 4: $\zeta + \zeta^3 + \zeta^9$, rispetto a $\{1, 3, 9\}$;
- grado 3: $\zeta + \zeta^5 + \zeta^8 + \zeta^{12}$, rispetto a $\{1, 5, 8, 12\}$;
- grado 2: la somma di $\zeta^a$ sui quadrati $a = 1, 3, 4, 9, 10, 12$.

Poiché $13 \equiv 1 \pmod 4$, $p^* = 13$ e il sottocampo quadratico è $\mathbb{Q}(\sqrt{13})$ per la @prop:cycl-quadratic-subfield.
:::

::: solution exr:cycl-roots-in-field
Sia $K = \mathbb{Q}(\zeta_n)$. Se $n$ è dispari, $-\zeta_n$ è una radice primitiva $2n$-esima in $K$. Quindi $K$ contiene le radici $2n$-esime se $n$ è dispari e le radici $n$-esime se $n$ è pari.

Viceversa, sia $\zeta_m \in K$ e $L = \operatorname{lcm}(m, n)$. Per la @prop:cycl-compositum, $\mathbb{Q}(\zeta_L) = \mathbb{Q}(\zeta_m)\mathbb{Q}(\zeta_n) = K$, quindi $\varphi(L) = \varphi(n)$. Confrontiamo i fattori primi. Un primo $p$ che divide $n$ e compare con una potenza maggiore in $L$ moltiplica $\varphi$ per almeno $p$. Un primo nuovo $p$ moltiplica $\varphi$ per $(p - 1)p^{j-1}$, che vale 1 solo per $p = 2$ e $j = 1$. Quindi $L = n$, oppure $n$ è dispari e $L = 2n$. In entrambi i casi $\zeta_m$ è tra le radici elencate sopra.
:::

::: solution exr:cycl-cubic-7
Il gruppo $(\mathbb{Z}/7\mathbb{Z})^\times$ è ciclico di ordine 6, quindi ha un unico sottogruppo di ordine 2, cioè $\{1, 6\}$. I sottocampi cubici corrispondono ai sottogruppi di indice 3, quindi ce n'è esattamente uno. Il sottogruppo $\{1, 6\}$ è generato dal coniugio complesso e il suo campo fisso contiene $\lambda = \zeta + \zeta^6 = 2\cos(2\pi/7)$. Per la @prop:cycl-periods-fixed è $\mathbb{Q}(\lambda)$. Il gruppo è abeliano, quindi il sottogruppo è normale, e $\mathbb{Q}(\lambda)$ è di Galois con gruppo $(\mathbb{Z}/7\mathbb{Z})^\times/\{\pm 1\}$, ciclico di ordine 3.

Le altre radici sono $\sigma_2(\lambda) = \zeta^2 + \zeta^5 = \lambda^2 - 2$ e $\sigma_3(\lambda) = \zeta^3 + \zeta^4$. La somma delle tre radici è $\zeta + \dots + \zeta^6 = -1$, quindi $\zeta^3 + \zeta^4 = -1 - \lambda - (\lambda^2 - 2) = 1 - \lambda - \lambda^2$.
:::

::: solution exr:cycl-phi8-mod-q
Qui $\varphi(8) = 4$, e $(\mathbb{Z}/8\mathbb{Z})^\times = \{1, 3, 5, 7\}$ ha tutti i quadrati uguali a 1. Quindi un primo dispari $q$ ha ordine $e = 1$ modulo 8 quando $q \equiv 1 \pmod 8$, e $e = 2$ altrimenti. Per il @thm:cycl-mod-q, $x^4 + 1$ è un prodotto di quattro fattori lineari nel primo caso, e di due fattori irriducibili di secondo grado nel secondo. Per $q = 2$, $x^4 + 1 = (x + 1)^4$. In nessun caso $x^4 + 1$ è irriducibile, come già visto nell'@exr:ffld-x4-plus-1.
:::

::: solution exr:cycl-periods-17-compute
`PeriodPolynomial(17, 8)` restituisce $-4, 1, 1$, cioè $x^2 + x - 4$, e `Periods(17, 8)` dà $1.5616$ e $-2.5616$. I quattro periodi di lunghezza 4 sono circa $2.0495$, $0.3442$, $-0.4879$ e $-2.9057$. Soddisfano $x^4 + x^3 - 6x^2 - x + 1$. Si verifica che $\xi_0 + \xi_2 = 1.5616 = \eta_0$ e $\xi_0\xi_2 = -1$, e analogamente per $\xi_1$ e $\xi_3$. Il primo periodo di lunghezza 2 è $\lambda_0 = 1.8649$, quindi $8\lambda_0 = 14.9196 = 16\cos(2\pi/17)$. Il radicale doppio dell'@ex:cycl-gauss-formula dà lo stesso valore.

Per $p = 257$ i due periodi di lunghezza 128 sono $7.5156$ e $-8.5156$, le radici di $x^2 + x - 64$. I quattro periodi di lunghezza 64 sono circa $9.2461$, $1.5842$, $-1.7305$ e $-10.0998$, le radici di $x^4 + x^3 - 96x^2 - 16x + 256$. Il primo e il terzo danno $7.5156$, mentre il secondo e il quarto danno $-8.5156$. Ogni coppia ha prodotto $-16$.
:::

::: solution exr:cycl-lean-phi12
Il lemma riscrive il grado come `Nat.totient 12` e il kernel lo calcola.

```lean
example : (Polynomial.cyclotomic 12 ℚ).natDegree = 4 := by
  rw [Polynomial.natDegree_cyclotomic]
  decide
```

Anche la tattica `rfl` al posto di `decide` chiude l'obiettivo.
:::

::: solution exr:cycl-integer-galois
Il campo $K = \mathbb{Q}(\zeta_n)$ è il campo di spezzamento di $x^n - 1$, quindi è di Galois su $\mathbb{Q}$ (per il @thm:ftgt-galois-equiv). Un automorfismo $\sigma$ manda il gruppo delle radici $n$-esime dell'unità in $K$ in sé stesso ed è iniettivo. Perciò $\sigma(\zeta)$ ha lo stesso ordine di $\zeta$ e $\sigma$ permuta le radici primitive $n$-esime. Di conseguenza permuta i fattori di $\Phi_n = \prod (x - \zeta)$ e fissa ogni coefficiente. Per il @thm:ftgt-fundamental il campo fisso dell'intero gruppo è $\mathbb{Q}$, quindi $\Phi_n \in \mathbb{Q}[x]$.

Ora $x^n - 1 = \Phi_n g$ con $g = \prod_{d \mid n, d < n} \Phi_d$ monico in $\mathbb{Q}[x]$, e $x^n - 1$ è primitivo in $\mathbb{Z}[x]$. Per la @prop:pring-irreducible-over-fraction-field, $a\Phi_n \in \mathbb{Z}[x]$ e $a^{-1}g \in \mathbb{Z}[x]$ per un certo $a \in \mathbb{Q}$. I loro coefficienti direttori $a$ e $a^{-1}$ sono interi, quindi $a = \pm 1$ e $\Phi_n \in \mathbb{Z}[x]$.
:::

::: solution exr:cycl-phi12-direct
Una radice razionale del polinomio monico $x^4 - x^2 + 1$ sarebbe un intero che divide 1, e $\pm 1$ danno il valore 1. Per la @prop:pring-irreducible-over-fraction-field basta escludere la scomposizione $(x^2 + ax + b)(x^2 + cx + d)$ in $\mathbb{Z}[x]$. Confrontando i coefficienti si ottiene $c = -a$, $a(d - b) = 0$, $b + d - a^2 = -1$ e $bd = 1$. Quindi $b = d = \pm 1$, e $a^2 = 1 + b + d$ vale 3 oppure $-1$. Nessun intero $a$ funziona, dunque $\Phi_{12}$ è irriducibile.

Con $n = 12$ e $p = 2$, il passo 2 fallisce due volte. Innanzitutto $\zeta^2$ ha ordine 6, quindi non è radice di $\Phi_{12} = fg$, e non segue che $g(\zeta^2) = 0$. In secondo luogo, la derivata $12x^{11}$ è 0 in $\mathbb{F}_2[x]$, quindi il @lem:irrt-squarefree non dà nulla. Infatti $\Phi_{12} \equiv x^4 + x^2 + 1 = (x^2 + x + 1)^2$ modulo 2 ha un fattore ripetuto.
:::

::: solution exr:cycl-wantzel-tower
Sia $G = (\mathbb{Z}/n\mathbb{Z})^\times$, di ordine $\varphi(n) = 2^k$, che è il gruppo di Galois per il @thm:cycl-galois-group. Per la @prop:jh-p-group-series esistono sottogruppi $G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_k = \{1\}$ con $|G_i| = 2^{k-i}$. Sia $K_i$ il campo fisso di $G_i$. Per il @thm:ftgt-fundamental,
$$ \mathbb{Q} = K_0 \subseteq K_1 \subseteq \dots \subseteq K_k = \mathbb{Q}(\zeta_n) , $$
e $[K_{i+1} : K_i] = [G_i : G_{i+1}] = 2$. Quindi ogni passo è quadratico. Per il @thm:rcc-tower, $\zeta_n$ è costruibile, e così anche il poligono regolare di $n$ lati.
:::

::: solution exr:cycl-fermat-factors
Per l'@exr:cycl-small-phi, $\Phi_{2^{m+1}}(x) = \Phi_2(x^{2^m}) = x^{2^m} + 1$, quindi $F_m = \Phi_{2^{m+1}}(2)$. Un fattore primo $q$ di $F_m$ è dispari, quindi $q \nmid 2^{m+1}$, e per la @prop:cycl-primes-1-mod-n si ha $q \equiv 1 \pmod{2^{m+1}}$. Per $m = 5$, $641 = 5 \cdot 128 + 1 \equiv 1 \pmod{64}$, come previsto.

I numeri $F_m$ sono coprimi a due a due. Infatti per induzione si ha $F_0F_1 \cdots F_{m-1} = F_m - 2$, quindi un fattore comune di $F_j$ e $F_m$ divide 2, e tutti gli $F_m$ sono dispari. Dunque gli $F_m$ con $m \geq k - 1$ hanno fattori primi distinti, e ciascuno di questi è $\equiv 1 \pmod{2^k}$.
:::

::: solution exr:cycl-real-subfield
Il coniugio complesso si restringe a $\sigma_{-1}$ su $K = \mathbb{Q}(\zeta_n)$. Per $n \geq 3$, $\zeta_n$ non è reale, quindi $\sigma_{-1}$ ha ordine 2. Il suo campo fisso è $K \cap \mathbb{R}$, di grado $\varphi(n)/2$ per il @thm:ftgt-fundamental. Contiene $\cos(2\pi/n) = (\zeta_n + \zeta_n^{-1})/2$. Inoltre $\zeta_n$ è radice di $x^2 - 2\cos(2\pi/n)x + 1$, quindi $[K : \mathbb{Q}(\cos(2\pi/n))] \leq 2$. Perciò $\mathbb{Q}(\cos(2\pi/n)) = K \cap \mathbb{R}$. Il sottogruppo $\{\pm 1\}$ è normale, quindi il gruppo di Galois di $K \cap \mathbb{R}$ è $(\mathbb{Z}/n\mathbb{Z})^\times/\{\pm 1\}$.

Il grado è 3 quando $\varphi(n) = 6$, cioè per $n = 7, 9, 14, 18$.
:::

::: solution exr:cycl-gauss-17
Il periodo di Gauss $(f, \lambda)$ è il periodo di lunghezza $f$ che contiene $\zeta^\lambda$. Per $p = 17$, $(8, 1) = \eta_0$, $(8, 3) = \eta_1$, $(4, 1) = \xi_0$, $(4, 3) = \xi_1$ e $(2, 1) = \lambda_0$. I suoi passaggi corrispondono ai quattro punti della @prop:cycl-periods-17, risolte nell'ordine dell'@ex:cycl-gauss-formula.

Per $p = 257$, $(\mathbb{Z}/257\mathbb{Z})^\times$ è ciclico di ordine $256 = 2^8$, quindi otto passi quadratici portano a $\zeta$. I due periodi di lunghezza 128 hanno somma $-1$. Il quadrato della loro differenza è $p^* = 257$ per la @prop:cycl-quadratic-subfield, quindi il loro prodotto è $(1 - 257)/4 = -64$. Così sono le radici di $x^2 + x - 64$, vale a dire $(-1 \pm \sqrt{257})/2$. I quattro periodi di lunghezza 64 sono le radici di $x^4 + x^3 - 96x^2 - 16x + 256$. Per il prodotto, siano $\xi_0$ e $\xi_2$ i due periodi di lunghezza 64 dentro $\eta_0$. Il loro prodotto è una somma di $64^2 = 4096$ potenze di $\zeta$. Nessun esponente è 0, poiché $-1$ è una quarta potenza modulo 257. Contando, come nel punto 2 della @prop:cycl-periods-17, ciascuno dei 256 esponenti non nulli compare 16 volte. Quindi $\xi_0\xi_2 = 16 \cdot (-1) = -16$, e analogamente dentro $\eta_1$. Si accoppiano come radici di $x^2 - \eta_0x - 16$ e $x^2 - \eta_1x - 16$, dove $\eta_0 = (-1 + \sqrt{257})/2$. I valori sono nell'@exr:cycl-periods-17-compute.
:::

::: solution exr:cycl-kummer
Ponendo $x = 1$ in $\Phi_p(x) = \prod_{a=1}^{p-1}(x - \zeta^a) = 1 + x + \dots + x^{p-1}$ si ottiene $\prod_a (1 - \zeta^a) = p$. Per $p \nmid a$,
$$ \frac{1 - \zeta^a}{1 - \zeta} = 1 + \zeta + \dots + \zeta^{a-1} \in \mathbb{Z}[\zeta] . $$
Scegliamo $b$ tale che $ab \equiv 1 \pmod p$. Allora $\zeta = (\zeta^a)^b$, e l'inverso $(1 - \zeta)/(1 - \zeta^a) = 1 + \zeta^a + \dots + \zeta^{a(b-1)}$ appartiene anch'esso a $\mathbb{Z}[\zeta]$. Quindi il quoziente è un elemento invertibile $u_a$, e $p = \prod_a (1 - \zeta)u_a = u(1 - \zeta)^{p-1}$ con $u = \prod_a u_a$.

Per $p = 23$, prendiamo il primo $47 \equiv 1 \pmod{23}$. Per il @thm:cycl-mod-q, $\Phi_{23}$ si spezza in 22 fattori lineari modulo 47. La teoria di Kummer assegna a 47 un fattore per ciascuno di essi. Ma nessun elemento di $\mathbb{Z}[\zeta_{23}]$ ha norma 47, quindi nessuno di questi fattori è un elemento effettivo. Sono numeri ideali, e i loro cubi sono elementi effettivi. La scomposizione in elementi irriducibili di $\mathbb{Z}[\zeta_{23}]$ non è unica, mentre quella in fattori primi ideali lo è.
:::
