---
title: I punti di un prodotto fibrato
source: content/G13-schemes/04-fibre-products/04-fpr-points.md
source_hash: "a2877408"
translator: agent
reviewed_by: ""
---

## Punti sopra una coppia di punti

Un punto $z$ di $X \times_S Y$ determina la coppia $(p(z), q(z))$. Entrambi i punti hanno la stessa immagine in $S$. Il punto $z$ è determinato dalla coppia? Per i punti con valori in un anello fisso la risposta è sì, per definizione. Per i punti dello spazio la risposta è no. La proposizione seguente dice quanti punti stanno sopra una coppia.

::: proposition prop:fpr-points (I punti sopra una coppia) {lean="none: the proof is long and is left to a later pass"}
Siano $f : X \to S$ e $g : Y \to S$ morfismi, e siano $x \in X$ e $y \in Y$ con $f(x) = g(y) = s$. I morfismi $i_x : \operatorname{Spec}\kappa(x) \to X$ e $i_y : \operatorname{Spec}\kappa(y) \to Y$ della @prop:schm-points danno un morfismo
$$ \operatorname{Spec}\big( \kappa(x) \otimes_{\kappa(s)} \kappa(y) \big) \to X \times_S Y . $$ {#eq:fpr-points}

1. È un omeomorfismo sull'insieme dei punti $z$ con $p(z) = x$ e $q(z) = y$, con la topologia di sottospazio. Un punto a sinistra e la sua immagine hanno lo stesso campo residuo.
2. L'anello $\kappa(x) \otimes_{\kappa(s)} \kappa(y)$ non è nullo. Quindi sopra ogni coppia $(x, y)$ con $f(x) = g(y)$ sta almeno un punto.
:::

::: proof
1. Per la parte 2 del @thm:fpr-existence tutti i punti sopra $(x, y)$ stanno in un aperto affine $\operatorname{Spec}(A \otimes_R B)$, dove $\operatorname{Spec} R$, $\operatorname{Spec} A$ e $\operatorname{Spec} B$ sono intorni di $s$, $x$ e $y$. Possiamo quindi supporre $S = \operatorname{Spec} R$, $X = \operatorname{Spec} A$ e $Y = \operatorname{Spec} B$.

   *I punti sopra $x$.* Usiamo la @prop:aff-fibre per $p : \operatorname{Spec}(A \otimes_R B) \to \operatorname{Spec} A$. Lo spettro di $(A \otimes_R B) \otimes_A \kappa(x) = \kappa(x) \otimes_R B$ è omeomorfo all'insieme $p^{-1}(x)$, e i campi residui sono gli stessi (@sec:aff-fibres).

   *I punti sopra $x$ e $y$.* Usiamo la stessa proposizione per $\operatorname{Spec}(\kappa(x) \otimes_R B) \to \operatorname{Spec} B$ e per il punto $y$. Lo spettro di $\kappa(x) \otimes_R \kappa(y)$ è omeomorfo all'insieme dei punti sopra $x$ e $y$, ancora con gli stessi campi residui, come nella @sec:aff-fibres.

   *Il campo base.* Un omomorfismo da $\kappa(s)$ a un anello è determinato dalla sua composizione con $R \to \kappa(s)$, poiché gli elementi di $\kappa(s)$ sono frazioni di immagini di elementi di $R$. Quindi due omomorfismi da $\kappa(x)$ e $\kappa(y)$ a un anello coincidono su $R$ esattamente quando coincidono su $\kappa(s)$. Per la parte 3 del @thm:tnsm-algebra gli anelli $\kappa(x) \otimes_R \kappa(y)$ e $\kappa(x) \otimes_{\kappa(s)} \kappa(y)$ hanno la stessa proprietà universale. Quindi sono uguali.
2. Entrambi i fattori sono spazi vettoriali non nulli su $\kappa(s)$. Per il @thm:tnsm-free i tensori degli elementi di due basi formano una base del prodotto tensoriale.
:::

Quindi i punti di $X \times_S Y$ sopra $(x, y)$ sono gli ideali primi di un prodotto tensoriale di due campi. Questo anello può avere un solo ideale primo, molti o infiniti. Può avere elementi nilpotenti, benché entrambi i fattori siano campi. Ma non è mai nullo.

::: example ex:fpr-fields (Prodotti di spettri di campi)
1. *Due punti.* Per la @prop:tnsm-cc, $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} = \mathbb{C} \times \mathbb{C}$. Quindi $\operatorname{Spec}\mathbb{C} \times_{\mathbb{R}} \operatorname{Spec}\mathbb{C}$ ha due punti, sopra un'unica coppia. L'insieme $\operatorname{Hom}_{\mathbb{R}}(\operatorname{Spec}\mathbb{C}, \operatorname{Spec}\mathbb{C})$ ha due elementi, l'identità e la coniugazione $c$. I due punti sono le immagini dei morfismi $(\mathrm{id}, \mathrm{id})$ e $(\mathrm{id}, c)$.
2. *Una funzione nilpotente.* Sia $k = \mathbb{F}_p(t)$ e $K = k(u)$ con $u^p = t$, quindi $K = \mathbb{F}_p(t^{1/p})$. Per l'@ex:tnsm-inseparable, $K \otimes_k K = K[\varepsilon]/(\varepsilon^p)$ con $\varepsilon = u \otimes 1 - 1 \otimes u$. Quindi $\operatorname{Spec} K \times_k \operatorname{Spec} K$ ha un solo punto, che non è ridotto.
3. *Infiniti punti.* Sia $n \ge 1$ e $K_n = \mathbb{Q}(\sqrt[n]{2}) = \mathbb{Q}[x]/(x^n - 2)$. Il polinomio $x^n - 2$ è irriducibile su $\mathbb{Q}$ e ha $n$ radici in $\mathbb{C}$. Quindi $K_n \otimes_{\mathbb{Q}} \mathbb{C} = \mathbb{C}^n$ per il @thm:tnsm-fields. Quindi $\mathbb{C} \otimes_{\mathbb{Q}} \mathbb{C} = \mathbb{C} \otimes_{K_n} (K_n \otimes_{\mathbb{Q}} \mathbb{C})$ è un prodotto di $n$ anelli $\mathbb{C} \otimes_{K_n} \mathbb{C}$, e nessuno di essi è $0$. Questo vale per ogni $n$, quindi $\operatorname{Spec}\mathbb{C} \times_{\mathbb{Q}} \operatorname{Spec}\mathbb{C}$ ha infiniti punti.
4. *Nessun punto.* Per numeri primi distinti $p$ e $q$ si ha $\mathbb{F}_p \otimes_{\mathbb{Z}} \mathbb{F}_q = 0$, poiché $p$ e $q$ vi sono $0$. Quindi $\operatorname{Spec}\mathbb{F}_p \times_{\mathbb{Z}} \operatorname{Spec}\mathbb{F}_q = \varnothing$. I due punti hanno immagini diverse in $\operatorname{Spec}\mathbb{Z}$, quindi non esiste alcuna coppia. Allo stesso modo $X \times_{\mathbb{Z}} Y = \varnothing$ per ogni schema $X$ su $\mathbb{F}_p$ e ogni schema $Y$ su $\mathbb{F}_q$.
:::

## Il prodotto di due rette

::: example ex:fpr-plane (Più punti che coppie)
Sia $k$ un campo algebricamente chiuso. Il piano è $\mathbb{A}^2_k = \mathbb{A}^1_k \times_k \mathbb{A}^1_k$, e le proiezioni sono le coordinate $x$ e $y$. Sia $\eta$ il punto generico della retta. Ordiniamo i punti del piano secondo le loro coppie.

1. *Sopra una coppia $(a, b)$ di punti chiusi.* Qui $k \otimes_k k = k$, quindi c'è un solo punto, $(x - a, y - b)$.
2. *Sopra $(a, \eta)$.* Qui $k \otimes_k k(y) = k(y)$. L'unico punto è il punto generico della retta verticale $x = a$. Sopra $(\eta, b)$ si trova il punto generico di una retta orizzontale.
3. *Sopra $(\eta, \eta)$.* L'anello $k(x) \otimes_k k(y)$ è la localizzazione di $k[x, y]$ rispetto ai prodotti $g(x)h(y)$ di polinomi non nulli. I suoi ideali primi sono i primi di $k[x, y]$ che non contengono un prodotto di questo tipo. Sono $(0)$ e gli ideali $(F)$ di tutte le curve irriducibili $F = 0$ che non sono rette verticali né orizzontali.

Quindi i punti generici della diagonale $x = y$, della parabola $y = x^2$ e dell'intero piano stanno tutti sopra la coppia $(\eta, \eta)$ (@fig:fpr-product-points). Nemmeno la topologia è quella prodotto. La diagonale è chiusa nel piano. Nel prodotto dei due spazi ogni intorno di una coppia $(a, b)$ con $a \neq b$ contiene coppie $(c, c)$, poiché due aperti non vuoti della retta si intersecano sempre. Quindi lì la diagonale non è chiusa.
:::

::: figure fig:fpr-product-points {fig=g13-fpr-product-points width=0.72}
I punti del piano sopra le coppie di punti di due rette, per un campo algebricamente chiuso $k$. I punti generici delle rette sono disegnati come punti vuoti alle estremità. Sopra $(\eta, \eta)$ stanno il punto generico del piano e i punti generici di tutte le curve che non sono rette verticali né orizzontali, come la diagonale. Il riquadro mostra tre dei punti sopra $(\eta, \eta)$.
:::

Un morfismo dallo spettro di un campo spiega il terzo caso. Per un campo $K$ su $k$, un $k$-morfismo da $\operatorname{Spec} K$ al piano è una coppia $(a, b) \in K^2$. Se $a$ e $b$ sono entrambi trascendenti su $k$, allora entrambi vanno in $\eta$. Il punto del piano ricorda comunque se $a$ e $b$ soddisfano un'equazione $F(a, b) = 0$.

## La fibra sopra un punto

::: definition def:fpr-fibre (Fibra di un morfismo)
Sia $f : X \to S$ un morfismo e $s \in S$. La **fibra di un morfismo** $f$ sopra $s$ è lo schema su $\kappa(s)$
$$ X_s = X \times_S \operatorname{Spec}\kappa(s) . $$ {#eq:fpr-fibre}
:::

::: lean def:fpr-fibre
:::

Per la @prop:fpr-points, applicata all'unico punto di $\operatorname{Spec}\kappa(s)$, i punti di $X_s$ sono i punti $x \in X$ con $f(x) = s$, uno per ogni $x$, con gli stessi campi residui. La proiezione $X_s \to X$ è un omeomorfismo su $f^{-1}(s)$. Per verificarlo per la topologia, prendi gli aperti affini $\operatorname{Spec} R \ni s$ e $\operatorname{Spec} B \subseteq f^{-1}(\operatorname{Spec} R)$. Il pezzo aperto di $X_s$ sopra $\operatorname{Spec} B$ è $\operatorname{Spec}(B \otimes_R \kappa(s))$, e la @prop:aff-fibre si applica ad esso. Quindi il nuova fibra è la fibra della @sec:aff-fibres sui pezzi affini. In particolare $X_s = \varnothing$ esattamente quando $s$ non appartiene all'immagine di $f$.

Un morfismo $f : X \to S$ è una famiglia di schemi $X_s$, uno per ogni punto $s$. Anche per un'applicazione tra due rette queste fibre possono essere diverse.

::: example ex:fpr-square-map (Le fibre dell'applicazione quadrato)
Sia $f : \mathbb{A}^1_{\mathbb{R}} \to \mathbb{A}^1_{\mathbb{R}}$ il morfismo $x \mapsto x^2$, cioè $\mathbb{R}[t] \to \mathbb{R}[x]$ con $t \mapsto x^2$. La fibra sopra il punto $t = a$ è $\operatorname{Spec}\mathbb{R}[x]/(x^2 - a)$ (@fig:fpr-square-map).

1. Per $a = 1$ l'anello è $\mathbb{R} \times \mathbb{R}$, due punti con campo residuo $\mathbb{R}$.
2. Per $a = 0$ è $\mathbb{R}[x]/(x^2)$. La fibra è un punto con molteplicità $2$.
3. Per $a = -1$ è $\mathbb{C}$. La fibra è un punto con campo residuo di grado $2$.
4. Sopra il punto generico l'anello è $\mathbb{R}(t)[x]/(x^2 - t) = \mathbb{R}(x)$, un campo di grado $2$ su $\mathbb{R}(t)$.

L'analisi reale vede due punti, un punto e nessun punto. Gli anelli delle fibre hanno dimensione $2$ sul campo residuo in tutti i casi, come afferma la @prop:aff-fibre-degree.
:::

::: figure fig:fpr-square-map {fig=g13-fpr-square-map width=0.95}
Le fibre di $x \mapsto x^2$ sopra $a = -1$, $0$ e $1$. Il grafico dell'applicazione è ruotato in modo che una fibra sia l'insieme dei punti sopra $a$. Sopra $-1$ sta un punto con campo residuo $\mathbb{C}$, sopra $0$ un punto doppio, e sopra $1$ due punti.
:::

::: example ex:fpr-hyperbolas (Una famiglia di iperboli)
Sia $k$ un campo e sia $f : \mathbb{A}^2_k \to \mathbb{A}^1_k$ il morfismo $(x, y) \mapsto xy$. La fibra sopra $t = c$ è la curva $xy = c$ (@fig:fpr-hyperbolas).

1. Per $c \in k^\times$ l'anello è $k[x, y]/(xy - c) = k[x, x^{-1}]$, poiché $y = cx^{-1}$. Quindi tutte queste fibre sono isomorfe alla retta privata di un punto.
2. Per $c = 0$ l'anello è $k[x, y]/(xy)$, e la fibra è l'unione dei due assi. È connesso e riducibile.
3. Sopra il punto generico l'anello è $k(t)[x, x^{-1}]$. Qui $k[x, y] \otimes_{k[t]} k(t)$ è la localizzazione di $k[x, y]$ rispetto ai polinomi non nulli in $xy$.

La fibra generica assomiglia alle fibre della parte 1. La fibra speciale sopra $0$ è diversa: un'iperbole diventa due rette che si intersecano.
:::

::: figure fig:fpr-hyperbolas {fig=g13-fpr-hyperbolas width=0.95}
I punti reali delle fibre di $(x, y) \mapsto xy$ sopra $t = -1$, $-1/4$, $0$, $1/4$ e $1$. Per $t \to 0$ le iperboli si avvicinano ai due assi.
:::

::: check chk:fpr-points
1. Quanti punti ha $\operatorname{Spec}\mathbb{Q}(\sqrt[3]{2}) \times_{\mathbb{Q}} \operatorname{Spec}\mathbb{Q}(\sqrt[3]{2})$? Quali gradi hanno i campi residui su $\mathbb{Q}$?
2. Sia $k$ algebricamente chiuso. Quali punti di $\mathbb{A}^2_k$ stanno sopra la stessa coppia del punto generico di $xy = 1$?
3. Trova le fibre di $\mathbb{A}^1_k \to \mathbb{A}^1_k$, $x \mapsto x^3 - x^2$, sopra $0$, dove $k$ è un campo.
4. Quali punti di $\mathbb{A}^1_{\mathbb{R}} \times_{\mathbb{R}} \mathbb{A}^1_{\mathbb{R}}$ stanno sopra la coppia dei punti $(x^2 + 1)$ e $(y^2 + 1)$?
:::
