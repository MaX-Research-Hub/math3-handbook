---
title: Il gruppo di Galois
source: content/A5-galois-theory/07-cyclotomic/04-cycl-galois.md
source_hash: "3574069a"
translator: agent
reviewed_by: ""
---

Un automorfismo di $\mathbb{Q}(\zeta_n)$ è determinato dal suo valore in $\zeta_n$, e tale valore deve essere una radice primitiva $n$-esima. L'irriducibilità dice che si ottengono tutte le radici primitive. Quindi il gruppo si legge dagli esponenti. L'@ex:ftgt-zeta7 ha fatto questo per $n = 7$, e questa sezione lo fa per ogni $n$.

## Il gruppo degli elementi invertibili

::: theorem thm:cycl-galois-group (Il gruppo di Galois di un campo ciclotomico)
Sia $n \geq 1$ e $\zeta = \zeta_n$. Per ogni $a$ con $\gcd(a, n) = 1$ esiste esattamente un $\sigma_a \in \operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q})$ tale che $\sigma_a(\zeta) = \zeta^a$. L'applicazione $a \bmod n \mapsto \sigma_a$ è un isomorfismo
$$ (\mathbb{Z}/n\mathbb{Z})^\times \to \operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) . $$
In particolare il gruppo è abeliano di ordine $\varphi(n)$.
:::

::: proof
Sia $G = \operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q})$. L'estensione è di Galois, quindi $\lvert G\rvert = [\mathbb{Q}(\zeta) : \mathbb{Q}] = \varphi(n)$ per il @thm:ftgt-galois-equiv e il @thm:cycl-irreducible.

Sia $\sigma \in G$. Allora $\sigma(\zeta)$ è una radice di $\Phi_n$, il polinomio minimo di $\zeta$, quindi $\sigma(\zeta) = \zeta^a$ con $\gcd(a, n) = 1$. Poiché $\zeta$ ha ordine $n$, la classe $a \bmod n$ è determinata da $\sigma$. Chiamiamola $\omega(\sigma)$. Ciò definisce un'applicazione $\omega : G \to (\mathbb{Z}/n\mathbb{Z})^\times$.

È un omomorfismo. Se $\sigma(\zeta) = \zeta^a$ e $\tau(\zeta) = \zeta^b$, allora $\sigma\tau(\zeta) = \sigma(\zeta^b) = \sigma(\zeta)^b = \zeta^{ab}$. È iniettiva, poiché $\sigma$ è determinata da $\sigma(\zeta)$. Entrambi i gruppi hanno $\varphi(n)$ elementi, quindi $\omega$ è un isomorfismo. La sua inversa manda $a$ in $\sigma_a$.
:::

::: lean thm:cycl-galois-group
:::

Il gruppo $(\mathbb{Z}/n\mathbb{Z})^\times$ è il gruppo $U(n)$ di A3. La sua struttura è nota da A3 (@prop:fab-units-structure, @cor:fab-units-cyclic). È ciclico quando $n$ è $1, 2, 4, p^k$ oppure $2p^k$ con $p$ primo dispari, e per gli altri $n$ è un prodotto di gruppi ciclici. Il coniugio complesso è l'automorfismo $\sigma_{-1}$, poiché $\bar\zeta = \zeta^{-1}$.

Ogni sottogruppo di un gruppo abeliano è normale. Quindi per il @thm:ftgt-fundamental ogni sottocampo di $\mathbb{Q}(\zeta_n)$ è di Galois su $\mathbb{Q}$, con un gruppo abeliano che è un quoziente di $(\mathbb{Z}/n\mathbb{Z})^\times$.

## Le radici settime dell'unità

Sia $\zeta = \zeta_7$. Il gruppo $(\mathbb{Z}/7\mathbb{Z})^\times$ è ciclico di ordine 6, generato da 3. Ha un sottogruppo per ogni divisore di 6: il gruppo banale, $\{1, 6\}$ di ordine 2, $\{1, 2, 4\}$ di ordine 3, e l'intero gruppo.

Il sottogruppo $\{1, 6\}$ è $\{1, \sigma_{-1}\}$, il coniugio complesso. Il suo campo fisso contiene $\zeta + \zeta^{-1} = 2\cos(2\pi/7)$, che ha grado 3 per la @prop:rcc-heptagon. Anche l'indice di $\{1, 6\}$ è 3, quindi il campo fisso è $\mathbb{Q}(\cos(2\pi/7))$.

Il sottogruppo $\{1, 2, 4\}$ fissa $\eta = \zeta + \zeta^2 + \zeta^4$, e manda $\eta' = \zeta^3 + \zeta^5 + \zeta^6$ in sé stesso. Come nell'@ex:ftgt-period, $\eta + \eta' = -1$ e $\eta\eta' = 2$. Quindi $\eta$ è una radice di $x^2 + x + 2$, le cui radici sono $(-1 \pm \sqrt{-7})/2$. Il campo fisso è $\mathbb{Q}(\sqrt{-7})$. La @fig:cycl-zeta7-lattices disegna entrambi i reticoli.

::: figure fig:cycl-zeta7-lattices {fig=a5-cycl-zeta7-lattices width=0.95}
Il teorema fondamentale per $\mathbb{Q}(\zeta_7)$. A sinistra: i sottogruppi di $(\mathbb{Z}/7\mathbb{Z})^\times$, un gruppo ciclico di ordine 6, con gli indici sui segmenti. A destra: i sottocampi, con i gradi sui segmenti. Ogni sottogruppo si trova nella stessa posizione del suo campo fisso, e l'ordine è capovolto.
:::

## Le radici ottave dell'unità

Per $n = 8$ il gruppo $(\mathbb{Z}/8\mathbb{Z})^\times = \{1, 3, 5, 7\}$ non è ciclico: ogni elemento diverso da 1 ha ordine 2. È il gruppo di Klein $V_4$. Con $\zeta = \zeta_8 = (1 + i)/\sqrt 2$, ogni sottogruppo di ordine 2 fissa una somma:

- $\sigma_7$ fissa $\zeta + \zeta^7 = \sqrt 2$;
- $\sigma_5$ fissa $\zeta^2 = i$, poiché $\zeta^{10} = \zeta^2$;
- $\sigma_3$ fissa $\zeta + \zeta^3 = i\sqrt 2 = \sqrt{-2}$.

Quindi $\mathbb{Q}(\zeta_8)$ ha i tre sottocampi quadratici $\mathbb{Q}(\sqrt 2)$, $\mathbb{Q}(i)$ e $\mathbb{Q}(\sqrt{-2})$ (@fig:cycl-zeta8-lattices). Lo schema è quello di $\mathbb{Q}(\sqrt 2, \sqrt 3)$ nella @prop:ftgt-v4, con altre radici quadrate.

::: figure fig:cycl-zeta8-lattices {fig=a5-cycl-zeta8-lattices width=0.95}
Il teorema fondamentale per $\mathbb{Q}(\zeta_8) = \mathbb{Q}(i, \sqrt 2)$. A sinistra: i sottogruppi di $(\mathbb{Z}/8\mathbb{Z})^\times = \{1, 3, 5, 7\}$, un gruppo di Klein. A destra: i campi fissi. Ogni segmento ha indice 2 a sinistra e grado 2 a destra.
:::

## Campi composti e intersezioni

I campi ciclotomici di livelli diversi si combinano tramite il massimo comune divisore e il minimo comune multiplo.

::: proposition prop:cycl-compositum (Campi composti e intersezioni di campi ciclotomici) {lean="none: the proof is long and is left to a later pass"}
Siano $m, n \geq 1$, $d = \gcd(m, n)$ e $l = \operatorname{lcm}(m, n)$. Allora $\mathbb{Q}(\zeta_m)\mathbb{Q}(\zeta_n) = \mathbb{Q}(\zeta_l)$ e $\mathbb{Q}(\zeta_m) \cap \mathbb{Q}(\zeta_n) = \mathbb{Q}(\zeta_d)$.
:::

::: proof
Poiché $\zeta_m = \zeta_l^{l/m}$ e $\zeta_n = \zeta_l^{l/n}$, il composto è contenuto in $\mathbb{Q}(\zeta_l)$. I numeri $l/m$ e $l/n$ sono coprimi, quindi $u(l/m) + v(l/n) = 1$ per opportuni interi $u, v$. Allora $\zeta_l = \zeta_m^u\zeta_n^v$ appartiene al composto.

Per l'intersezione, poniamo $L = \mathbb{Q}(\zeta_m)$ e $F = \mathbb{Q}(\zeta_n)$. Per la @prop:ftgt-compositum, $[LF : F] = [L : L \cap F]$. Quindi
$$ [L \cap F : \mathbb{Q}] = \frac{[L : \mathbb{Q}][F : \mathbb{Q}]}{[LF : \mathbb{Q}]} = \frac{\varphi(m)\varphi(n)}{\varphi(l)} = \varphi(d) . $$
L'ultimo passaggio usa $\varphi(k) = k\prod_{p \mid k}(1 - 1/p)$ e $mn = ld$. Un primo divide $m$ oppure $n$ esattamente quando divide $l$, e divide entrambi esattamente quando divide $d$. Ora $\mathbb{Q}(\zeta_d)$ è contenuto in $L \cap F$ e ha grado $\varphi(d)$, quindi è l'intersezione.
:::

Per $m = 3$ e $n = 5$ la proposizione dà $\mathbb{Q}(\zeta_3) \cap \mathbb{Q}(\zeta_5) = \mathbb{Q}$, come nell'@ex:cycl-phi15. Per $m$ e $n$ coprimi, il punto 2 della @prop:ftgt-compositum dà allora $(\mathbb{Z}/mn\mathbb{Z})^\times \cong (\mathbb{Z}/m\mathbb{Z})^\times \times (\mathbb{Z}/n\mathbb{Z})^\times$, l'isomorfismo di A3 (@cor:sdp-units-crt).

::: check chk:cycl-galois
1. Quale elemento di $(\mathbb{Z}/12\mathbb{Z})^\times$ è il coniugio complesso su $\mathbb{Q}(\zeta_{12})$? Il gruppo è ciclico?
2. Trova il campo fisso di $\{1, 11\}$ in $\mathbb{Q}(\zeta_{12})$.
3. Quanto vale $\mathbb{Q}(\zeta_{12}) \cap \mathbb{Q}(\zeta_{18})$?
:::
