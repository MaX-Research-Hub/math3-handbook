---
title: Gli insiemi autosimili
source: content/N6-measure/13-hausdorff/05-haus-self-similar.md
source_hash: "661d5e6e"
translator: agent
reviewed_by: ""
---

Richiamiamo da N3 un sistema di funzioni iterate: contrazioni $f_1, \dots, f_q$ di uno spazio metrico completo (@def:cmap-ifs). Per il @thm:cmap-hutchinson esiste un unico insieme compatto non vuoto $F$ tale che $F = f_1(F) \cup \dots \cup f_q(F)$, l'attrattore (@def:cmap-attractor). In questa sezione ogni $f_i$ è una similitudine di $\mathbb{R}^n$ con rapporto $r_i \in (0, 1)$. Allora $F$ è unione di $q$ copie di se stesso, rimpicciolite dei fattori $r_1, \dots, r_q$, e lo chiamiamo autosimile. L'insieme di Cantor viene da $x/3$ e $x/3 + \frac23$. La @fig:haus-sierpinski mostra il triangolo di Sierpiński, che viene da tre applicazioni di rapporto $\frac12$.

::: figure fig:haus-sierpinski {fig=n6-haus-sierpinski width=0.8}
A sinistra: il triangolo $T$ con vertici $(0, 0)$, $(1, 0)$ e $(\frac12, \frac{\sqrt3}{2})$, e le sue immagini mediante $f_1(x) = x/2$, $f_2(x) = x/2 + (\frac12, 0)$ e $f_3(x) = x/2 + (\frac14, \frac{\sqrt3}{4})$. Si incontrano solo nei vertici. A destra: lo stadio $5$, le $3^5 = 243$ immagini di $T$ mediante tutte le composizioni di cinque applicazioni.
:::

Supponiamo che le copie $f_i(F)$ si sovrappongano in insiemi di misura $\mathcal{H}^s$ nulla e che $0 < \mathcal{H}^s(F) < \infty$. Allora la @prop:haus-scaling dà $\mathcal{H}^s(F) = \sum_i r_i^s \mathcal{H}^s(F)$, quindi $\sum_i r_i^s = 1$. Questo suggerisce la definizione seguente (@exr:haus-heuristic).

::: definition def:haus-similarity-dimension (Dimensione di similitudine)
Siano $r_1, \dots, r_q \in (0, 1)$ e $\varphi(s) = r_1^s + \dots + r_q^s$. La funzione $\varphi$ è continua e strettamente decrescente, con $\varphi(0) = q \ge 1$ e $\varphi(s) \to 0$ per $s \to \infty$. L'unico numero $s \ge 0$ tale che $\varphi(s) = 1$ è la **dimensione di similitudine** dei rapporti.
:::

Per $q$ rapporti uguali $r$, l'equazione $q r^s = 1$ dà $s = \log q/\log(1/r)$: $\log 2/\log 3 \approx 0.6309$ per l'insieme di Cantor e $\log 3/\log 2 \approx 1.5850$ per il triangolo di Sierpiński. Per i rapporti $\frac12$ e $\frac14$, poni $u = 2^{-s}$. Allora $u + u^2 = 1$, quindi $u = (\sqrt5 - 1)/2$ e $s = \log\frac{1 + \sqrt5}{2} / \log 2 \approx 0.6942$. La @fig:haus-similarity mostra $\varphi$ per questi tre casi.

::: figure fig:haus-similarity {fig=n6-haus-similarity width=0.8}
La funzione $\varphi(s) = \sum_i r_i^s$ per i rapporti $(\frac13, \frac13)$, $(\frac12, \frac14)$ e $(\frac12, \frac12, \frac12)$. I punti segnano le radici di $\varphi(s) = 1$, trovate per bisezione: $0.6309$, $0.6942$ e $1.5850$.
:::

In generale la radice non si scrive con una formula, ma la bisezione la trova, poiché $\varphi$ decresce.

::: algorithm alg:haus-similarity (Dimensione di similitudine per bisezione)
1. dati i rapporti $r_1, \dots, r_q \in (0, 1)$ e una tolleranza $\varepsilon > 0$
2. poni $lo = 0$ e $hi = 1$
3. finché $\varphi(hi) > 1$
4. | poni $hi = 2 \, hi$
5. finché $hi - lo > \varepsilon$
6. | poni $mid = (lo + hi)/2$
7. | se $\varphi(mid) > 1$ poni $lo = mid$, altrimenti poni $hi = mid$
8. restituisci $(lo + hi)/2$
:::

```go file=examples/N6/hausdorff/hausdorff.go region=bisect
lo, hi := 0.0, 1.0
for phi(hi) > 1 {
    hi *= 2
}
for hi-lo > tol {
    mid := (lo + hi) / 2
    if phi(mid) > 1 {
        lo = mid
    } else {
        hi = mid
    }
}
return (lo + hi) / 2
```

Qui `phi` è $\varphi$. I test Go verificano le radici per gli insiemi di questo capitolo confrontandole con le formule esatte, con precisione $10^{-12}$.

## Il principio della distribuzione di massa

Le maggiorazioni per $\mathcal{H}^s$ vengono da un buon ricoprimento. Una minorazione deve valere per ogni ricoprimento, e una misura la dà con il **principio della distribuzione di massa**.

::: theorem thm:haus-mass-distribution (Principio della distribuzione di massa)
Sia $E$ un insieme di Borel in uno spazio metrico $X$, e sia $\mu$ una misura sugli insiemi di Borel di $X$ con $\mu(E) > 0$. Siano $s \ge 0$, $b > 0$ e $\varepsilon > 0$, e supponiamo che $\mu(U) \le b \, (\operatorname{diam} U)^s$ per ogni insieme chiuso $U$ con $\operatorname{diam} U \le \varepsilon$. Allora $\mathcal{H}^s(E) \ge \mu(E)/b$, quindi $\dim_H E \ge s$.
:::

::: proof
Sia $\delta \le \varepsilon$ e sia $\{U_j\}$ un δ-ricoprimento di $E$ con insiemi chiusi. Allora $\mu(E) \le \sum_j \mu(U_j) \le b \sum_j (\operatorname{diam} U_j)^s$. Per il @thm:haus-properties (3), $\mathcal{H}^s_\delta(E) \ge \mu(E)/b$. Facciamo tendere $\delta$ a $0$.
:::

Per l'insieme di Cantor, la misura è la misura di Cantor $\mu_c$ del Capitolo 3, con $\mu_c(C) = 1$ (@prop:omeas-cantor-measure). La funzione di Cantor cresce di $2^{-k}$ su ogni intervallo di $C_k$, quindi ciascuno ha massa $2^{-k}$. La @fig:haus-mass mostra che un intervallo breve non contiene mai molta di questa massa.

::: figure fig:haus-mass {fig=n6-haus-mass width=0.95}
A sinistra: la funzione di Cantor $c$, un intervallo $U = [0.6, 0.8]$ e la sua massa $\mu_c(U) = c(0.8) - c(0.6) = \frac34 - \frac12 = \frac14$. A destra: la massa massima $\mu_c([x, x + h])$ di un intervallo di lunghezza $h$, su assi logaritmici. I punti stanno sotto la retta $h^{\,s}$, e i punti più grandi, in $h = 3^{-k}$, stanno proprio sulla retta. La dimostrazione della @prop:haus-cantor usa la stima più debole $2 h^{\,s}$ (tratteggiato).
:::

::: proposition prop:haus-cantor
Sia $s = \log 2/\log 3$. Allora $\frac12 \le \mathcal{H}^s(C) \le 1$, quindi $\dim_H C = \log 2/\log 3$.
:::

::: proof
Il ricoprimento con $C_k$ dà $\mathcal{H}^s_{3^{-k}}(C) \le 2^k 3^{-ks} = 1$, quindi $\mathcal{H}^s(C) \le 1$. Per la minorazione, sia $U$ un insieme chiuso con $0 < \operatorname{diam} U < 1$. Scegliamo $k \ge 0$ tale che $3^{-k-1} \le \operatorname{diam} U < 3^{-k}$. Le lacune tra gli intervalli di $C_k$ hanno lunghezza almeno $3^{-k}$, quindi $U$ incontra al più un intervallo di $C_k$, come nella @fig:haus-cantor-covers. Poiché $\mu_c$ assegna a $\mathbb{R} \setminus C_k$ misura $0$,
$$ \mu_c(U) \le 2^{-k} = 3^{-ks} = 2 \, (3^{-k-1})^s \le 2 \, (\operatorname{diam} U)^s . $$
Un punto ha misura $\mu_c$ pari a $0$. Quindi il @thm:haus-mass-distribution con $b = 2$ e $\varepsilon = \frac12$ dà $\mathcal{H}^s(C) \ge \frac12$.
:::

::: figure fig:haus-cantor-covers {fig=n6-haus-cantor-covers width=0.95}
Gli stadi $C_0, \dots, C_4$: $C_k$ ha $2^k$ intervalli di lunghezza $3^{-k}$, e $2^k (3^{-k})^s = 1$. La striscia $U = [0.62, 0.69]$ soddisfa $3^{-3} \le \operatorname{diam} U < 3^{-2}$, quindi incontra solo un intervallo di $C_2$, qui $[\frac69, \frac79]$.
:::

In realtà $\mathcal{H}^s(C) = 1$, come dimostra l'@exr:haus-hausdorff.

## La condizione dell'insieme aperto

Il ragionamento intuitivo di prima richiede copie che non si sovrappongano molto. Le similitudini $f_1, \dots, f_q$ soddisfano la **condizione dell'insieme aperto** se esiste un insieme aperto non vuoto e limitato $V$ tale che $f_i(V) \subseteq V$ per ogni $i$ e $f_i(V) \cap f_j(V) = \varnothing$ per $i \ne j$. Per l'insieme di Cantor prendi $V = (0, 1)$, e per il triangolo di Sierpiński il triangolo aperto interno a $T$. La @fig:haus-koch mostra la curva di Koch, che viene da quattro applicazioni di rapporto $\frac13$, con un triangolo $V$.

::: figure fig:haus-koch {fig=n6-haus-koch width=0.95}
Gli stadi $0$, $1$, $2$ e $4$ della curva di Koch, attrattore di $f_1(z) = z/3$, $f_2(z) = e^{i\pi/3} z/3 + \frac13$, $f_3(z) = e^{-i\pi/3} z/3 + \frac12 + \frac{\sqrt3}{6} i$ e $f_4(z) = z/3 + \frac23$ in notazione complessa. Lo stadio $k$ ha $4^k$ segmenti e lunghezza $(4/3)^k$. Il triangolo aperto $V$ con vertici $0$, $1$ e $\frac12 + \frac{\sqrt3}{6} i$ è in ombra, e nello stadio $1$ lo sono anche le sue quattro immagini. Sono contenute in $V$ e non si sovrappongono.
:::

::: theorem thm:haus-self-similar (Dimensione degli insiemi autosimili)
Siano $f_1, \dots, f_q$ similitudini di $\mathbb{R}^n$ con rapporti $r_i \in (0, 1)$, sia $F$ il loro attrattore e sia $s$ la dimensione di similitudine dei rapporti.

1. $\mathcal{H}^s(F) \le (\operatorname{diam} F)^s < \infty$, quindi $\dim_H F \le s$.
2. Se vale la condizione dell'insieme aperto, allora $\mathcal{H}^s(F) > 0$, quindi $\dim_H F = s$.
:::

::: proof
(1) Per una parola $w = i_1 \dots i_k$ poni $f_w = f_{i_1} \circ \dots \circ f_{i_k}$, una similitudine di rapporto $r_w = r_{i_1} \cdots r_{i_k}$. Usando $k$ volte $F = \bigcup_i f_i(F)$, troviamo che $F$ è l'unione degli insiemi $f_w(F)$ al variare delle $q^k$ parole di lunghezza $k$. Ognuno ha diametro $r_w \operatorname{diam} F \le \delta_k = (\max_i r_i)^k \operatorname{diam} F$, e $\sum_w r_w^s = (\sum_i r_i^s)^k = 1$. Quindi $\mathcal{H}^s_{\delta_k}(F) \le \sum_w (r_w \operatorname{diam} F)^s = (\operatorname{diam} F)^s$. Facciamo tendere $k$ a $\infty$.

(2) Enunciamo questa parte senza dimostrazione. Moran l'ha dimostrata per insiemi costruiti da pezzi simili [@moran1946], e Hutchinson per attrattori con la condizione dell'insieme aperto [@hutchinson1981]. La dimostrazione applica il @thm:haus-mass-distribution alla misura naturale su $F$, che assegna a ogni $f_w(F)$ la massa $r_w^s$ [@falconer2014, Capitolo 9].
:::

Quindi il triangolo di Sierpiński ha dimensione $\log 3/\log 2 \approx 1.5850$ e la curva di Koch $\log 4/\log 3 \approx 1.2619$. Senza la condizione dell'insieme aperto, la parte (2) può non valere (@exr:haus-hutchinson).

::: check chk:haus-self-similar
1. Trova la dimensione di similitudine di cinque applicazioni di rapporto $\frac13$.
2. Nella dimostrazione della @prop:haus-cantor, quale $k$ corrisponde a $U = [0.62, 0.69]$, e quale stima dà per $\mu_c(U)$?
3. Perché vale la condizione dell'insieme aperto per $x/2$ e $x/2 + \frac12$ su $\mathbb{R}$, e qual è l'attrattore?
:::
