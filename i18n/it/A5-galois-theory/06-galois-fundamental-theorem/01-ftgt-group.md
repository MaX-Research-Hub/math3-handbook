---
title: Il gruppo di Galois
source: content/A5-galois-theory/06-galois-fundamental-theorem/01-ftgt-group.md
source_hash: "eb1e2026"
translator: agent
reviewed_by: ""
---

Il Capitolo 2 associa a ogni estensione $L/K$ il suo gruppo $\operatorname{Aut}(L/K)$ di automorfismi che fissano $K$. Quando $L$ è un campo di spezzamento, il gruppo permuta le radici, e una permutazione delle radici determina l'automorfismo (@prop:splf-roots-permuted). Questo capitolo studia il gruppo per le estensioni in cui è il più grande possibile. Cominciamo con un nome e quattro esempi a cui il capitolo tornerà.

## Il gruppo di un'estensione

::: definition def:ftgt-galois-group (Gruppo di Galois)
Sia $L/K$ un'estensione finita. Il **gruppo di Galois** di $L/K$ è il gruppo
$$ \operatorname{Gal}(L/K) = \operatorname{Aut}(L/K) $$
degli automorfismi di campo di $L$ che fissano ogni elemento di $K$, rispetto alla composizione.
:::

::: lean def:ftgt-galois-group
:::

Il nome è usato soprattutto quando $L/K$ è un'estensione di Galois, definita nella @sec:ftgt-galois, e alcuni testi lo usano solo in quel caso. Per altre estensioni il gruppo è troppo piccolo per dire molto. Per $L = \mathbb{Q}(\sqrt[3]{2})$ il gruppo è banale (@ex:splf-cbrt2-trivial), benché $[L : \mathbb{Q}] = 3$. Per la @prop:sepn-aut-equality, $\lvert\operatorname{Gal}(L/K)\rvert \le [L : K]$ sempre, con uguaglianza esattamente quando $L/K$ è normale e separabile.

Un elemento di $\operatorname{Gal}(L/K)$ è un'applicazione lineare di $L$ come spazio vettoriale su $K$, poiché fissa gli scalari. Rispetta anche i prodotti. Quindi è insieme un automorfismo di anelli e un'applicazione $K$-lineare, ed entrambi i punti di vista sono utili. Quello lineare fornisce una seconda dimostrazione della limitazione $\lvert\operatorname{Gal}(L/K)\rvert \le [L : K]$, mediante il teorema di indipendenza di Dedekind (@exr:ftgt-dedekind-embeddings).

## Il gruppo di un polinomio

La maggior parte dei gruppi di Galois in pratica nasce da un polinomio. Il campo di spezzamento è unico a meno di isomorfismo, e lo è anche il gruppo.

::: definition def:ftgt-poly-group (Gruppo di Galois di un polinomio)
Sia $f \in K[x]$ un polinomio separabile e $L$ un campo di spezzamento di $f$ su $K$. Il **gruppo di Galois del polinomio** $f$ su $K$ è $\operatorname{Gal}(f) = \operatorname{Gal}(L/K)$. Quando il campo conta, scriviamo $\operatorname{Gal}_K(f)$.
:::

::: lean def:ftgt-poly-group
:::

Un altro campo di spezzamento $L'$ dà un gruppo isomorfo: esiste un isomorfismo $\varphi \colon L \to L'$ su $K$ per il @thm:splf-uniqueness, e $\sigma \mapsto \varphi\sigma\varphi^{-1}$ è un isomorfismo di $\operatorname{Gal}(L/K)$ su $\operatorname{Gal}(L'/K)$.

Numeriamo le radici di $f$ in $L$ come $\alpha_1, \dots, \alpha_n$. Ogni $\sigma \in \operatorname{Gal}(f)$ manda una radice in una radice, quindi esiste una permutazione $\pi_\sigma$ di $\{1, \dots, n\}$ tale che
$$ \sigma(\alpha_i) = \alpha_{\pi_\sigma(i)}, \qquad i = 1, \dots, n . $$
Per il punto 3 della @prop:splf-roots-permuted, $\sigma \mapsto \pi_\sigma$ è un omomorfismo iniettivo $\operatorname{Gal}(f) \to S_n$. Quindi $\operatorname{Gal}(f)$ è un gruppo di permutazioni delle radici, e il suo ordine divide $n!$. Un'altra numerazione delle radici cambia l'immagine per un coniugio in $S_n$, quindi l'immagine è definita a meno di coniugio.

Il gruppo agisce sull'insieme delle radici, e l'azione ha orbite (@def:act-orbit). Le orbite sono le radici dei fattori irriducibili.

::: proposition prop:ftgt-transitive (Irriducibile significa transitivo)
Sia $f \in K[x]$ separabile di grado $n$, con radici $\alpha_1, \dots, \alpha_n$ in un campo di spezzamento $L$, e $G = \operatorname{Gal}(f)$.

1. Se $g$ è un fattore irriducibile di $f$ in $K[x]$, allora le radici di $g$ formano un'orbita di $G$.
2. $f$ è irriducibile su $K$ esattamente quando $G$ agisce transitivamente sulle radici di $f$.
3. Se $f$ è irriducibile, allora $n$ divide $\lvert G\rvert$.
:::

::: proof
1. Siano $\alpha, \beta$ radici di $g$. Per il @thm:splf-extension esiste un isomorfismo $K(\alpha) \to K(\beta)$ su $K$ con $\alpha \mapsto \beta$. Il campo $L$ è un campo di spezzamento di $f$ sia su $K(\alpha)$ sia su $K(\beta)$, quindi per il @thm:splf-uniqueness l'isomorfismo si estende a un automorfismo $\sigma$ di $L$. Esso fissa $K$, quindi $\sigma \in G$, e $\sigma(\alpha) = \beta$. Quindi le radici di $g$ stanno in un'orbita. Viceversa, ogni $\sigma \in G$ manda una radice di $g$ in una radice di $g$ (@prop:splf-roots-permuted). Quindi l'orbita è esattamente l'insieme delle radici di $g$.
2. Se $f$ è irriducibile, il punto 1 con $g = f$ dice che l'azione è transitiva. Supponiamo $f = gh$ con $g, h$ di grado positivo, e sia $g_1$ un fattore irriducibile di $g$. Per il punto 1 le radici di $g_1$ formano un'orbita. Poiché $f$ è separabile, le radici di $h$ non sono radici di $g_1$. Quindi l'orbita non è l'insieme completo delle radici, e l'azione non è transitiva.
3. Per il teorema orbita-stabilizzatore (@thm:act-orbit-stabilizer), $\lvert G\rvert$ è $n$ volte l'ordine dello stabilizzatore di $\alpha_1$.
:::

::: lean prop:ftgt-transitive
:::

Quindi un gruppo di permutazioni [[transitive-action|transitivo]] è il segno di un polinomio irriducibile. Per $f = x^4 - x - 1$ dell'@ex:rcc-quartic, il gruppo è un sottogruppo transitivo di $S_4$, e il suo ordine è un multiplo di 4. Il Capitolo 10 trova che è tutto $S_4$.

::: pitfall pit:ftgt-transitive-not-all (Transitivo non vuol dire tutte le permutazioni)
Un gruppo di permutazioni transitivo delle radici può essere molto più piccolo di $S_n$. Per $x^4 + 1$ su $\mathbb{Q}$, un polinomio irriducibile di quarto grado, il gruppo ha ordine 4, non 24 (@ex:splf-x4-plus-1). I suoi elementi mandano $\zeta_8$ in $\zeta_8^k$ per $k = 1, 3, 5, 7$, e $k^2 \equiv 1 \pmod 8$, quindi ciascuno ha ordine al più 2 e il gruppo è $V_4$. Ogni elemento diverso dall'identità sposta tutte e quattro le radici.
:::

## Quattro esempi

I quattro gruppi seguenti ritornano in ogni sezione del capitolo.

::: example ex:ftgt-four-groups (Quattro gruppi di Galois)
1. $L = \mathbb{Q}(\sqrt 2, \sqrt 3)$, il campo di spezzamento di $(x^2 - 2)(x^2 - 3)$. Il suo gruppo è il gruppo di Klein $V_4$ (@ex:splf-v4). Scriviamo $\sigma$ per l'automorfismo con $\sqrt 2 \mapsto -\sqrt 2$, $\sqrt 3 \mapsto \sqrt 3$, e $\tau$ per quello con $\sqrt 2 \mapsto \sqrt 2$, $\sqrt 3 \mapsto -\sqrt 3$. Allora $V_4 = \{1, \sigma, \tau, \sigma\tau\}$. Il polinomio è riducibile, e il gruppo ha due orbite $\{\pm\sqrt 2\}$ e $\{\pm\sqrt 3\}$ sulle quattro radici.
2. $L = \mathbb{Q}(\theta, \omega)$ con $\theta = \sqrt[3]{2}$ e $\omega = e^{2\pi i/3}$, il campo di spezzamento di $x^3 - 2$. Il suo gruppo è tutto $S_3$, generato da $\rho \colon \theta \mapsto \omega\theta$, $\omega \mapsto \omega$ e dal coniugio complesso $\kappa$ (@prop:splf-cbrt2-s3). Agisce sulle radici $\theta, \omega\theta, \omega^2\theta$ come le simmetrie di un triangolo (@fig:splf-s3-triangle).
3. $L = \mathbb{F}_{p^n}$, il campo finito con $p^n$ elementi, su $\mathbb{F}_p$. Il Capitolo 5 mostra che $L$ è il campo di spezzamento di $x^{p^n} - x$, le cui radici sono distinte, e che il suo gruppo è ciclico di ordine $n$. È generato dall'applicazione di Frobenius $a \mapsto a^p$.
4. $L = \mathbb{Q}(\zeta)$ con $\zeta = e^{2\pi i/7}$, il campo di spezzamento di $x^7 - 1$. Il suo gruppo è il gruppo degli elementi invertibili $(\mathbb{Z}/7)^\times$, ciclico di ordine 6. La dimostrazione segue.
:::

::: example ex:ftgt-zeta7 (Il gruppo delle radici settime dell'unità)
Sia $\zeta = e^{2\pi i/7}$ e $L = \mathbb{Q}(\zeta)$. Le radici di $x^7 - 1$ sono le potenze $\zeta^k$, quindi $L$ è il suo campo di spezzamento. Allora $\zeta$ è una radice di $1 + x + \dots + x^6$, che ha grado 6 su $\mathbb{Q}$ per il @lem:rcc-prime-power, quindi questo è il suo polinomio minimo, e $[L : \mathbb{Q}] = 6$. Un automorfismo $\sigma$ manda $\zeta$ in una radice di questo polinomio, quindi $\sigma(\zeta) = \zeta^a$ per un certo $a \in \{1, \dots, 6\}$, e $a$ determina $\sigma$. Lo indichiamo con $\sigma_a$.

Poiché le radici di $x^7 - 1$ sono distinte, il @thm:splf-aut-bound dà $\lvert\operatorname{Gal}(L/\mathbb{Q})\rvert = 6$. Quindi tutti e sei i $\sigma_a$ esistono. Si compongono così: $\sigma_a\sigma_b(\zeta) = \sigma_a(\zeta^b) = \zeta^{ab}$, e dunque $\sigma_a \mapsto a \bmod 7$ è un isomorfismo su $(\mathbb{Z}/7)^\times$. Le potenze di 3 modulo 7 sono $3, 2, 6, 4, 5, 1$, quindi il gruppo è ciclico, generato da $\sigma_3$.
:::

I quattro gruppi hanno ordini 4, 6, $n$ e 6, e in ogni caso l'ordine è uguale al grado $[L : K]$. Questa uguaglianza è ciò che rende queste estensioni di Galois, e la @sec:ftgt-galois la prende come una delle quattro definizioni equivalenti. Nei primi due esempi il gruppo è generato dagli automorfismi che spostano un generatore di $L$ alla volta. Negli ultimi due è generato da un elemento, quindi ogni sottogruppo è ciclico e c'è un sottogruppo per ogni divisore dell'ordine.

::: pitfall pit:ftgt-depends-on-base (Il gruppo dipende dal campo base)
$\operatorname{Gal}(f)$ dipende dal campo $K$ su cui $f$ è considerato. Su $\mathbb{Q}$, $x^2 - 3$ ha gruppo $\mathbb{Z}/2$. Su $\mathbb{Q}(\sqrt 3)$ lo stesso polinomio si spezza, e il suo gruppo è banale. Su $\mathbb{Q}(\omega)$ il gruppo di $x^3 - 2$ è $\langle\rho\rangle \cong \mathbb{Z}/3$, non $S_3$, poiché $\kappa$ sposta $\omega$.
:::

::: check chk:ftgt-group
1. Qual è il gruppo $\operatorname{Gal}_{\mathbb{Q}}(x^2 + 1)$, e come agisce sulle radici? Qual è $\operatorname{Gal}_{\mathbb{R}}(x^2 + 1)$?
2. In $\operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q})$ con $\zeta = e^{2\pi i/7}$, quale $\sigma_a$ è il coniugio complesso? Qual è il suo ordine?
3. Il polinomio $(x^2 - 2)(x^2 - 3)$ è riducibile. Come si vede dalla @prop:ftgt-transitive?
:::
