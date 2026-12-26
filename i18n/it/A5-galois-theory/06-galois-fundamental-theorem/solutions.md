---
title: Soluzioni
source: content/A5-galois-theory/06-galois-fundamental-theorem/solutions.md
source_hash: "2f72e41b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ftgt-group
1. Il campo di spezzamento è $\mathbb{Q}(i)$, e $\operatorname{Gal}_{\mathbb{Q}}(x^2 + 1) = \{1, \kappa\} \cong \mathbb{Z}/2$, dove il coniugio complesso $\kappa$ scambia $i$ e $-i$. Su $\mathbb{R}$ il campo di spezzamento è $\mathbb{C}$, e il gruppo è di nuovo $\{1, \kappa\}$, di ordine 2.
2. Il coniugio complesso manda $\zeta$ in $\bar\zeta = \zeta^{-1} = \zeta^6$, quindi è $\sigma_6$. Il suo ordine è 2, poiché $6^2 = 36 \equiv 1 \pmod 7$.
3. Il gruppo $V_4$ ha le due orbite $\{\pm\sqrt 2\}$ e $\{\pm\sqrt 3\}$ sulle quattro radici. Non è transitivo, quindi per il punto 2 il polinomio è riducibile.
:::

::: answer chk:ftgt-fixed
1. Poiché $\sqrt 6 = \sqrt 2\sqrt 3$, si ha $\sigma\tau(a) = c_0 - c_1\sqrt 2 - c_2\sqrt 3 + c_3\sqrt 6$. Questo è uguale ad $a$ esattamente quando $c_1 = c_2 = 0$. Quindi il campo fisso è $\mathbb{Q}(\sqrt 6)$.
2. $\zeta + \sigma_6(\zeta) = \zeta + \zeta^{-1} = 2\cos(2\pi/7)$. Per il @thm:ftgt-artin, $[L : L^H] = 2$, quindi $[L^H : \mathbb{Q}] = 6/2 = 3$.
3. Per $k = 0$ e $k = 1$ la relazione dà $c_1 + c_2 = 0$ e $2c_1 + 3c_2 = 0$. Il determinante è $3 - 2 = 1 \neq 0$, quindi $c_1 = c_2 = 0$.
:::

::: answer chk:ftgt-galois
1. Sì. È il campo di spezzamento di $(x^2 - 2)(x^2 + 1)$, le cui quattro radici $\pm\sqrt 2$, $\pm i$ sono distinte.
2. Sia $a = \sqrt 2 + \sqrt 3 + \sqrt 6$. Allora $\sigma(a) = -\sqrt 2 + \sqrt 3 - \sqrt 6$, e $a - \sigma(a) = 2\sqrt 2 + 2\sqrt 6 \neq 0$. Un numero razionale è fissato da ogni automorfismo, quindi $a \notin \mathbb{Q} = L^G$.
3. L'orbita di $\omega\theta$ sotto $S_3$ è $\{\theta, \omega\theta, \omega^2\theta\}$, le tre radici di $x^3 - 2$. Quindi il suo polinomio minimo è $(x - \theta)(x - \omega\theta)(x - \omega^2\theta) = x^3 - 2$.
:::

::: answer chk:ftgt-fundamental
1. $S_3$ ha sei sottogruppi, quindi ci sono sei campi intermedi, contando $K$ e $L$. I sottogruppi normali sono $\{1\}$, $A_3$ e $S_3$, quindi tre dei campi sono di Galois su $K$: $L$, il campo quadratico fissato da $A_3$ e $K$.
2. $\lvert\operatorname{Gal}(L/E)\rvert = [L : E] = 12/3 = 4$.
3. $\mathbb{Q}(\sqrt 2) = L^{\langle\tau\rangle}$ e $\mathbb{Q}(\sqrt 6) = L^{\langle\sigma\tau\rangle}$. Il sottogruppo generato da $\tau$ e $\sigma\tau$ è tutto $V_4$, quindi $\mathbb{Q}(\sqrt 2) \cap \mathbb{Q}(\sqrt 6) = L^{V_4} = \mathbb{Q}$. L'intersezione $\langle\tau\rangle \cap \langle\sigma\tau\rangle$ è $\{1\}$, quindi il composto è $L$.
:::

::: answer chk:ftgt-worked
1. L'orbita è $\{\sqrt 2 + \sqrt 3, -\sqrt 2 + \sqrt 3\}$, con somma $2\sqrt 3$. Genera $\mathbb{Q}(\sqrt 3) = L^{\langle\sigma\rangle}$.
2. $\theta + \omega\theta = (1 + \omega)\theta = -\omega^2\theta$, e $(-\omega^2\theta)^3 = -\omega^6\theta^3 = -2$. Quindi è una radice di $x^3 + 2$.
3. $\sqrt{-7} = 2\eta + 1$ con $\eta = \zeta + \zeta^2 + \zeta^4$, quindi è fissato da $\{1, \sigma_2, \sigma_4\}$. Il numero $\cos(2\pi/7) = (\zeta + \zeta^6)/2$ è fissato da $\{1, \sigma_6\}$.
:::

::: answer chk:ftgt-x4-minus-2
1. $\sigma^3\tau$ manda $\delta \mapsto \sigma^3(\delta) = -i\delta$ e $i \mapsto -i$. Quindi $\sigma^3\tau((1 - i)\delta) = (1 + i)(-i\delta) = (1 - i)\delta$. Il suo polinomio minimo è $x^4 + 8$, poiché $((1 - i)\delta)^4 = (-2i)^2 \cdot 2 = -8$.
2. $\mathbb{Q}(\sqrt 2)$ corrisponde a $\langle\sigma^2, \tau\rangle$. I suoi sottogruppi di ordine 2 sono $\langle\sigma^2\rangle$, $\langle\tau\rangle$ e $\langle\sigma^2\tau\rangle$, con rispettivamente i campi $\mathbb{Q}(\sqrt 2, i)$, $\mathbb{Q}(\delta)$ e $\mathbb{Q}(i\delta)$.
3. Il suo sottogruppo $\langle\sigma^2\tau\rangle$ non è normale. Concretamente, $\sigma(i\delta) = i \cdot i\delta = -\delta$, quindi $\sigma$ manda $\mathbb{Q}(i\delta)$ sul campo reale $\mathbb{Q}(\delta)$, che non contiene $i\delta$.
:::

::: answer chk:ftgt-consequences
1. $[L^P : \mathbb{R}] = [G : P] = 2^km/2^k = m$, e $m$ è dispari.
2. No. $c = 2\cos(2\pi/7)$ ha polinomio minimo $x^3 + x^2 - 2x - 1$ (@exr:ftgt-zeta7-real). Il suo campo di spezzamento è $\mathbb{Q}(c)$, il campo fisso di un sottogruppo normale del gruppo abeliano $\operatorname{Gal}(\mathbb{Q}(\zeta_7)/\mathbb{Q})$. Il suo grado è 3, che non è una potenza di 2.
3. Prendiamo $L = \mathbb{Q}(\sqrt 2)$ e $F = \mathbb{Q}(i)$. Allora $L \cap F \subseteq \mathbb{R} \cap \mathbb{Q}(i) = \mathbb{Q}$, quindi $[\mathbb{Q}(\sqrt 2, i) : \mathbb{Q}(i)] = [L : \mathbb{Q}] = 2$.
:::

## Esercizi

::: solution exr:ftgt-x2-minus-3
Su $\mathbb{Q}$ il campo di spezzamento è $\mathbb{Q}(\sqrt 3)$ di grado 2, e il gruppo è $\mathbb{Z}/2$, generato da $\sqrt 3 \mapsto -\sqrt 3$, che scambia le due radici. Su $\mathbb{Q}(\sqrt 3)$ il polinomio si spezza, quindi il gruppo è banale e fissa entrambe le radici. Su $\mathbb{Q}(\sqrt 2)$ il polinomio è irriducibile, poiché $\sqrt 3 \notin \mathbb{Q}(\sqrt 2)$ per la @prop:ftgt-v4. Quindi il gruppo è $\mathbb{Z}/2$, che scambia le radici, come su $\mathbb{Q}$.
:::

::: solution exr:ftgt-galois-or-not
- $\mathbb{Q}(\sqrt 2 + \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$ per la @prop:ftgt-v4, il campo di spezzamento di $(x^2 - 2)(x^2 - 3)$. È di Galois.
- $\mathbb{Q}(\sqrt[3]{5})$ è reale, mentre le altre due radici di $x^3 - 5$ non lo sono. Non è normale, quindi non è di Galois.
- $E = \mathbb{Q}(i, \sqrt[3]{2})$ ha grado 6, poiché $\mathbb{Q}(\sqrt[3]{2})$ è reale di grado 3 e $i$ non è reale. Se $E$ contenesse $\omega\sqrt[3]{2}$, conterrebbe anche $\omega$ e $2\omega + 1 = i\sqrt 3$, quindi anche $\sqrt 3$. Allora $E \supseteq \mathbb{Q}(\sqrt[3]{2}, \omega, i)$, che ha grado 12, poiché $i \notin \mathbb{Q}(\sqrt[3]{2}, \omega)$ per l'elenco della @prop:ftgt-s3. Quindi $E$ non è normale e non è di Galois.
- $\mathbb{Q}(e^{2\pi i/5})$ è il campo di spezzamento di $x^5 - 1$, le cui radici sono distinte. È di Galois.
- $\mathbb{F}_9$ è il campo di spezzamento di $x^9 - x$ su $\mathbb{F}_3$, con radici distinte. È di Galois, con gruppo $\mathbb{Z}/2$ generato dall'applicazione di Frobenius.
:::

::: solution exr:ftgt-fourth-root-2
Un automorfismo manda $\delta$ in una radice di $x^4 - 2$ nel campo reale $\mathbb{Q}(\delta)$, cioè in $\pm\delta$. Entrambe le scelte danno automorfismi, quindi $\operatorname{Aut}(\mathbb{Q}(\delta)/\mathbb{Q}) = \{1, \varepsilon\}$ con $\varepsilon(\delta) = -\delta$. Il campo fisso contiene $\delta^2 = \sqrt 2$. Per il @thm:ftgt-artin $\mathbb{Q}(\delta)$ ha grado 2 sul campo fisso, che quindi ha grado 2 su $\mathbb{Q}$, ed è $\mathbb{Q}(\sqrt 2)$.

Nessuna delle quattro condizioni è soddisfatta. (a) e (b): l'estensione non è normale, poiché manca $i\delta$, quindi non è il campo di spezzamento di alcun polinomio. (c): il gruppo ha ordine $2 \neq 4$. (d): il campo fisso è $\mathbb{Q}(\sqrt 2) \neq \mathbb{Q}$.
:::

::: solution exr:ftgt-orbit-v4
I quattro automorfismi mandano $\sqrt 2 + \sqrt 6$ in $\sqrt 2 + \sqrt 6$, $-\sqrt 2 - \sqrt 6$, $\sqrt 2 - \sqrt 6$ e $-\sqrt 2 + \sqrt 6$, poiché sia $\sigma$ sia $\tau$ cambiano il segno di $\sqrt 6$. Questi sono quattro numeri distinti. Per la @prop:ftgt-orbit-minpoly il polinomio minimo è
$$ \bigl(x^2 - (\sqrt 2 + \sqrt 6)^2\bigr)\bigl(x^2 - (\sqrt 2 - \sqrt 6)^2\bigr) = (x^2 - 8 - 4\sqrt 3)(x^2 - 8 + 4\sqrt 3) = (x^2 - 8)^2 - 48 = x^4 - 16x^2 + 16 . $$
Ha grado 4, quindi $\sqrt 2 + \sqrt 6$ genera $L$. L'elemento $\sqrt 2\sqrt 3 = \sqrt 6$ è fissato da $1$ e $\sigma\tau$, e viene spostato da $\sigma$ e $\tau$.
:::

::: solution exr:ftgt-zeta7-real
Il coniugio complesso manda $\zeta$ in $\bar\zeta = \zeta^{-1} = \zeta^6$, quindi è $\sigma_6$, e fissa $c = \zeta + \zeta^6$. Con $\sigma_a$, $c \mapsto \zeta^a + \zeta^{-a} = 2\cos(2\pi a/7)$. Per $a = 1, \dots, 6$ si ottengono tre valori distinti $c_k = \zeta^k + \zeta^{-k}$, $k = 1, 2, 3$, l'orbita dell'enunciato. Per la @prop:ftgt-orbit-minpoly $c$ ha grado 3, che è l'indice di $\langle\sigma_6\rangle$. Quindi $\mathbb{Q}(c) = L^{\langle\sigma_6\rangle}$.

La somma orbitale è $\zeta + \dots + \zeta^6 = -1$. I tre prodotti a coppie sono
$$ c_1c_2 = \zeta + \zeta^3 + \zeta^4 + \zeta^6, \quad c_1c_3 = \zeta^2 + \zeta^3 + \zeta^4 + \zeta^5, \quad c_2c_3 = \zeta + \zeta^2 + \zeta^5 + \zeta^6 , $$
con somma $2(\zeta + \dots + \zeta^6) = -2$. Il prodotto è $c_1c_2c_3 = (\zeta + \zeta^3 + \zeta^4 + \zeta^6)(\zeta^3 + \zeta^4) = 2 + (\zeta + \dots + \zeta^6) = 1$. Quindi il polinomio minimo è
$$ x^3 + x^2 - 2x - 1 . $$
:::

::: solution exr:ftgt-three-quadratics
Per l'@ex:ftgt-compositum, $L = \mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5)$ ha grado 8, e $G = \operatorname{Gal}(L/\mathbb{Q})$ ha ordine 8. Un automorfismo manda ciascuno tra $\sqrt 2$, $\sqrt 3$, $\sqrt 5$ in sé o nel suo opposto, e questi tre segni lo determinano. Dunque $G$ è il gruppo degli 8 cambi di segno, e $G \cong (\mathbb{Z}/2)^3$.

Vediamo $G$ come lo spazio vettoriale $\mathbb{F}_2^3$. Un sottogruppo di indice 2 è il kernel di un omomorfismo suriettivo $G \to \mathbb{Z}/2$, e questi sono le 7 forme lineari non nulle su $\mathbb{F}_2^3$. Quindi ci sono 7 sottogruppi di indice 2, e $L$ ha 7 sottocampi quadratici. I numeri $\sqrt d$ per $d = 2, 3, 5, 6, 10, 15, 30$ sono prodotti di $\sqrt 2$, $\sqrt 3$, $\sqrt 5$, quindi appartengono a $L$. Nessun rapporto tra due di questi $d$ è un quadrato, quindi i sette campi $\mathbb{Q}(\sqrt d)$ sono distinti, e sono tutti i sottocampi quadratici.

Il test `TestExerciseThreeQuadratics` fornisce a `Correspondence` le radici $\pm\sqrt 2, \pm\sqrt 3, \pm\sqrt 5$ e i tre cambi di segno. Trova 16 sottogruppi: 1 di ordine 1, 7 di ordine 2, 7 di ordine 4 e 1 di ordine 8. Per i 7 sottogruppi di ordine 4 trova generatori con polinomi minimi $x^2 + bx + c$. Le parti prive di quadrati di $b^2 - 4c$ sono esattamente 2, 3, 5, 6, 10, 15 e 30.
:::

::: solution exr:ftgt-zeta8
$\zeta$ è una radice di $x^4 + 1$, che è irriducibile su $\mathbb{Q}$, quindi $[\mathbb{Q}(\zeta) : \mathbb{Q}] = 4$. Come nell'@ex:ftgt-zeta7, gli automorfismi sono $\sigma_a \colon \zeta \mapsto \zeta^a$ per $a = 1, 3, 5, 7$, e $\sigma_a \mapsto a$ è un isomorfismo con $(\mathbb{Z}/8)^\times$. Poiché $a^2 \equiv 1 \pmod 8$ per ogni $a$ dispari, ogni elemento ha ordine al più 2 e il gruppo è un gruppo di Klein. I suoi sottogruppi di ordine 2 sono $\langle\sigma_3\rangle$, $\langle\sigma_5\rangle$ e $\langle\sigma_7\rangle$.

- $\sigma_7$ è il coniugio complesso. La somma orbitale di $\zeta$ è $\zeta + \zeta^7 = 2\cos(\pi/4) = \sqrt 2$. Campo fisso $\mathbb{Q}(\sqrt 2)$.
- $\sigma_3$: la somma orbitale di $\zeta$ è $\zeta + \zeta^3 = e^{i\pi/4} + e^{3i\pi/4} = i\sqrt 2$. Campo fisso $\mathbb{Q}(\sqrt{-2})$.
- $\sigma_5$ manda $\zeta$ in $\zeta^5 = -\zeta$, quindi la somma orbitale di $\zeta$ è 0, che non genera nulla. La potenza successiva funziona: $\sigma_5(\zeta^2) = \zeta^{10} = \zeta^2 = i$, quindi l'orbita di $\zeta^2$ è $\{i\}$ e la sua somma orbitale è $i$. Campo fisso $\mathbb{Q}(i)$.

Ognuno dei generatori ha due coniugati, sé stesso e il suo opposto, quindi ogni campo ha grado 2, l'indice del suo sottogruppo.
:::

::: solution exr:ftgt-x4-minus-5-over-i
Sia $\beta = \sqrt[4]{5}$ reale e $L = \mathbb{Q}(\beta, i)$, il campo di spezzamento di $x^4 - 5$. Come per $x^4 - 2$ nella @sec:ftgt-x4-minus-2, $[\mathbb{Q}(\beta) : \mathbb{Q}] = 4$ per il criterio di Eisenstein con $p = 5$, e $i \notin \mathbb{Q}(\beta) \subset \mathbb{R}$, quindi $[L : \mathbb{Q}] = 8$ e $[L : \mathbb{Q}(i)] = 4$. Tutte le otto scelte $\beta \mapsto i^k\beta$, $i \mapsto \pm i$ danno automorfismi. Quelli su $\mathbb{Q}(i)$ fissano $i$, quindi sono le potenze di $\sigma \colon \beta \mapsto i\beta$, $i \mapsto i$, che ha ordine 4. Dunque $\operatorname{Gal}(L/\mathbb{Q}(i)) = \langle\sigma\rangle \cong \mathbb{Z}/4$.

Un gruppo ciclico di ordine 4 ha un sottogruppo di ordine 2, qui $\langle\sigma^2\rangle$, con $\sigma^2(\beta) = -\beta$. Esso fissa $\beta^2 = \sqrt 5$, e $\sqrt 5 \notin \mathbb{Q}(i)$, quindi il suo campo fisso è $\mathbb{Q}(i, \sqrt 5)$. I campi compresi tra $\mathbb{Q}(i)$ e $L$ sono $\mathbb{Q}(i)$, $\mathbb{Q}(i, \sqrt 5)$ e $L$.
:::

::: solution exr:ftgt-cyclic-four
Il gruppo ciclico $\mathbb{Z}/4$ ha esattamente tre sottogruppi, $\{0\}$, $\{0, 2\}$ e sé stesso. Per il @thm:ftgt-fundamental esiste esattamente un campo strettamente compreso tra $K$ e $L$, il campo fisso di $\{0, 2\}$. Il gruppo è abeliano, quindi questo sottogruppo è normale e il campo è di Galois su $K$.

Per $\zeta = e^{2\pi i/5}$, il gruppo è $(\mathbb{Z}/5)^\times$, ciclico di ordine 4 con generatore 2: le potenze di 2 sono $2, 4, 3, 1$. Il sottogruppo di ordine 2 è $\{1, 4\}$, generato dal coniugio complesso. Le somme orbitali $\eta = \zeta + \zeta^4$ e $\eta' = \zeta^2 + \zeta^3$ soddisfano $\eta + \eta' = -1$ e $\eta\eta' = \zeta^3 + \zeta^4 + \zeta + \zeta^2 = -1$. Quindi sono le radici di $x^2 + x - 1$, con $\eta = (-1 + \sqrt 5)/2$, e il campo è $\mathbb{Q}(\sqrt 5)$.
:::

::: solution exr:ftgt-a4-fields
I sottogruppi di $A_4$ sono i seguenti. Ci sono $\{1\}$ e $A_4$, e tre sottogruppi di ordine 2, generati da $(1\,2)(3\,4)$, $(1\,3)(2\,4)$ e $(1\,4)(2\,3)$. Ce ne sono quattro di ordine 3, generati da cicli di lunghezza 3. C'è il gruppo di Klein $V$ di ordine 4, formato da 1 e dalle tre doppie trasposizioni. Un sottogruppo di ordine 4 non ha elementi di ordine 3, quindi è $V$. Non esiste un sottogruppo di ordine 6. Avrebbe indice 2, quindi conterrebbe il quadrato di ogni elemento. Ogni ciclo di lunghezza 3 è un quadrato, $(a\,b\,c) = (a\,c\,b)^2$, quindi conterrebbe tutti gli otto cicli di lunghezza 3, troppi.

Per il @thm:ftgt-fundamental, $[L^H : K] = [A_4 : H]$. Quindi esistono: $L$, di grado 12; tre campi di grado 6; quattro di grado 4; uno di grado 3, fissato da $V$; e $K$. Si tratta di dieci campi, e nessuno di grado 2, poiché non esiste un sottogruppo di indice 2.

I sottogruppi normali sono $\{1\}$, $V$ e $A_4$. Il coniugio per $(1\,2\,3)$ permuta le tre doppie trasposizioni, quindi i sottogruppi di ordine 2 non sono normali. I sottogruppi di ordine 3 sono i quattro 3-sottogruppi di Sylow, coniugati tra loro per il secondo teorema di Sylow (@thm:syl-second), quindi non sono normali. I campi di Galois su $K$ sono dunque $L$, $L^V$ e $K$. Il campo $L^V$ ha gruppo $A_4/V \cong \mathbb{Z}/3$.
:::

::: solution exr:ftgt-sylow-subfield
Sia $G = \operatorname{Gal}(L/K)$, di ordine $2^km$. Per il @thm:syl-first ha un sottogruppo $P$ di ordine $2^k$. Il suo campo fisso $E = L^P$ soddisfa $[E : K] = [G : P] = m$ per il @thm:ftgt-fundamental.

Per $S_4$, di ordine $24 = 2^3 \cdot 3$, il campo $E$ ha grado 3 ed è fissato da un gruppo diedrale di ordine 8, per esempio $P = \langle(1\,2\,3\,4), (1\,3)\rangle$. I suoi elementi sono $1$, $(1\,2\,3\,4)$, $(1\,3)(2\,4)$, $(1\,4\,3\,2)$, $(1\,3)$, $(2\,4)$, $(1\,2)(3\,4)$ e $(1\,4)(2\,3)$. Il coniugio per $(1\,2)$ manda $(1\,3)$ in $(2\,3)$, che non appartiene a $P$. Quindi $P$ non è normale e $E$ non è di Galois su $K$.
:::

::: solution exr:ftgt-lean-card-aut
```lean
example (K L : Type*) [Field K] [Field L] [Algebra K L] [FiniteDimensional K L]
    [IsGalois K L] (h : Module.finrank K L = 6) :
    Nat.card (L ≃ₐ[K] L) = 6 := by
  rw [IsGalois.card_aut_eq_finrank, h]
```
`IsGalois.card_aut_eq_finrank` afferma che il numero di automorfismi di un'estensione di Galois è il suo grado, condizione (c) del @thm:ftgt-galois-equiv. Dopo la riscrittura l'obiettivo è `Module.finrank K L = 6`, che è l'ipotesi `h`.
:::

::: solution exr:ftgt-dedekind-embeddings
1. Ciascun $\sigma_i$ si restringe a un carattere $L^\times \to M^\times$, poiché è moltiplicativo e manda elementi non nulli in elementi non nulli. Omomorfismi distinti differiscono in qualche $a \neq 0$, dato che tutti mandano 0 in 0, quindi i caratteri sono distinti. Se $\sum c_i\sigma_i(a) = 0$ per ogni $a \in L$, allora il @thm:ftgt-dedekind con $G = L^\times$ dà $c_i = 0$.
2. Sia $m = [L : K]$ con base $w_1, \dots, w_m$ e supponiamo $n > m$. Le $m$ equazioni $\sum_{i=1}^n \sigma_i(w_j)x_i = 0$ in $n$ incognite ammettono una soluzione $x \in M^n$ con $x \neq 0$. Indichiamo con $\tau$ la restrizione comune dei $\sigma_i$ a $K$. Per $a = \sum_j b_jw_j$ con $b_j \in K$,
$$ \sum_i x_i\sigma_i(a) = \sum_j \tau(b_j)\sum_i x_i\sigma_i(w_j) = 0 . $$
Questa è una relazione non banale, che il punto 1 esclude. Quindi $n \leq m$.
:::

::: solution exr:ftgt-rational-functions
Le sostituzioni $t \mapsto 1 - t$ e $t \mapsto 1/t$ generano $H$, quindi basta che entrambe fissino $j$. Con $t \mapsto 1 - t$, $t^2 - t + 1 \mapsto (1 - t)^2 - (1 - t) + 1 = t^2 - t + 1$, e $t^2(t - 1)^2 \mapsto (1 - t)^2t^2$. Dunque $j$ è fisso. Con $t \mapsto 1/t$, il numeratore diventa $(t^2 - t + 1)^3/t^6$ e il denominatore diventa $(1 - t)^2/t^4$. Il loro quoziente è di nuovo $j$.

Dunque $k(j) \subseteq L^H$. Per il @thm:ftgt-artin, $[L : L^H] = 6$, quindi $[L : k(j)] \geq 6$. D'altra parte, $t$ è radice di
$$ P(X) = (X^2 - X + 1)^3 - jX^2(X - 1)^2 \in k(j)[X] . $$
Il primo termine ha grado 6 e il secondo grado 4, quindi $P$ è monico di grado 6. Poiché $L = k(j)(t)$, si ha $[L : k(j)] \leq 6$. Perciò $[L : k(j)] = 6 = [L : L^H]$, e la legge della torre dà $L^H = k(j)$.
:::

::: solution exr:ftgt-normal-closure-core
$M$ è il campo di spezzamento su $K$ del prodotto dei polinomi minimi distinti dei generatori di $L$, che sono separabili. Quindi $M/K$ è di Galois.

1. Sia $N$ il composto dei campi $\sigma(L)$, $\sigma \in G$. Allora $L \subseteq N \subseteq M$. Per $\tau \in G$, $\tau$ manda ogni $\sigma(L)$ su $\tau\sigma(L)$, un altro dei campi, quindi $\tau(N) = N$. Per la @prop:ftgt-conjugate-fields, $\tau\operatorname{Gal}(M/N)\tau^{-1} = \operatorname{Gal}(M/\tau(N)) = \operatorname{Gal}(M/N)$. Quindi $\operatorname{Gal}(M/N)$ è normale, e $N/K$ è di Galois per il punto 3 del @thm:ftgt-fundamental. In particolare $N/K$ è normale. Per la definizione di chiusura normale (@def:sepn-normal-closure), nessun campo strettamente compreso tra $L$ e $M$ è normale su $K$. Quindi $N = M$.
2. Per la @prop:ftgt-conjugate-fields, $\operatorname{Gal}(M/\sigma(L)) = \sigma H\sigma^{-1}$. Un automorfismo fissa il composto $N$ esattamente quando fissa ogni $\sigma(L)$. Quindi $\bigcap_\sigma \sigma H\sigma^{-1} = \operatorname{Gal}(M/N) = \operatorname{Gal}(M/M) = \{1\}$.
3. $M = \mathbb{Q}(\theta, \omega)$ con $\theta = \sqrt[3]{2}$, e i campi $\sigma(L)$ sono $\mathbb{Q}(\theta)$, $\mathbb{Q}(\omega\theta)$ e $\mathbb{Q}(\omega^2\theta)$. Il loro composto contiene $\theta$ e $\omega = \omega\theta/\theta$, quindi è $M$. Il sottogruppo $H = \langle\kappa\rangle$ ha come coniugati $\langle\kappa\rangle$, $\langle\rho\kappa\rangle$ e $\langle\rho^2\kappa\rangle$, la cui intersezione è $\{1\}$.
:::

::: solution exr:ftgt-finitely-many-fields
1. Sia $M$ una chiusura normale di $L/K$. Come nell'@exr:ftgt-normal-closure-core, $M/K$ è di Galois. Ogni campo intermedio di $L/K$ è un campo intermedio di $M/K$. Per il @thm:ftgt-fundamental questi corrispondono ai sottogruppi del gruppo finito $\operatorname{Gal}(M/K)$, quindi sono in numero finito.
2. Supponiamo $V = V_1 \cup \dots \cup V_r$ con sottospacci propri $V_i$, e $r$ il più piccolo possibile. Allora $r \geq 2$, e per la minimalità di $r$ esiste $u \in V_1$ che non appartiene a nessun altro $V_i$. Prendiamo $v \notin V_1$. I vettori $v + cu$, con $c$ nel campo, sono infiniti e nessuno appartiene a $V_1$, altrimenti $v \in V_1$. Quindi due di essi, $v + cu$ e $v + c'u$ con $c \neq c'$, appartengono allo stesso $V_i$ con $i \geq 2$. La loro differenza $(c - c')u$ appartiene a $V_i$, quindi $u \in V_i$, una contraddizione.
3. I campi intermedi $E \neq L$ sono sottospacci propri di $L$ su $K$, e per il punto 1 sono in numero finito. Per il punto 2 qualche $\alpha \in L$ non appartiene a nessuno di essi. Allora $K(\alpha)$ è un campo intermedio che non è nessuno di essi, quindi $K(\alpha) = L$.
:::

::: solution exr:ftgt-galois1846
1. Sia $\sigma \in \operatorname{Gal}(f)$ e $\pi = \pi_\sigma$. Se $P(\alpha_1, \dots, \alpha_n) = 0$, applichiamo $\sigma$. Esso fissa i coefficienti di $P$, quindi $0 = \sigma(P(\alpha_1, \dots, \alpha_n)) = P(\alpha_{\pi(1)}, \dots, \alpha_{\pi(n)})$. Dunque $\pi$ è ammissibile.

Viceversa, sia $\pi$ ammissibile. Ogni elemento di $L = K(\alpha_1, \dots, \alpha_n)$ è della forma $Q(\alpha_1, \dots, \alpha_n)$ per un opportuno polinomio $Q$ a coefficienti in $K$, poiché gli $\alpha_i$ sono algebrici. Definiamo $\sigma(Q(\alpha_1, \dots, \alpha_n)) = Q(\alpha_{\pi(1)}, \dots, \alpha_{\pi(n)})$. Se $Q(\alpha) = Q'(\alpha)$, allora $P = Q - Q'$ è una relazione, quindi $Q(\alpha_\pi) = Q'(\alpha_\pi)$ e $\sigma$ è ben definita. Rispetta somme e prodotti e fissa $K$, dunque è un omomorfismo di campi $L \to L$ su $K$. È iniettivo e $L$ è di dimensione finita su $K$, quindi è suriettivo. Così $\sigma \in \operatorname{Gal}(f)$, con $\sigma(\alpha_i) = \alpha_{\pi(i)}$, cioè $\pi = \pi_\sigma$.
2. Sia $a = Q(\alpha_1, \dots, \alpha_n)$ e supponiamo che $Q(\alpha_{\pi(1)}, \dots, \alpha_{\pi(n)}) = a$ per ogni $\pi$ ammissibile. Per il punto 1, $\sigma(a) = a$ per ogni $\sigma \in G = \operatorname{Gal}(f)$. Poiché $L$ è il campo di spezzamento del polinomio separabile $f$, la condizione (d) del @thm:ftgt-galois-equiv dà $L^G = K$, quindi $a \in K$.
:::

::: solution exr:ftgt-artin1944
Ogni $h' \in H$ permuta i fattori $x - h(\gamma)$, poiché $h'h$ percorre $H$ al variare di $h$. Dunque $h'$ fissa i coefficienti di $g_H$, e il campo $F$ che essi generano su $K$ è contenuto in $L^H$. L'elemento $\gamma$ è una radice di $g_H \in F[x]$, di grado $\lvert H\rvert$, e $L = F(\gamma)$. Quindi $[L : F] \leq \lvert H\rvert = [L : L^H]$, per il @thm:ftgt-artin. Poiché $F \subseteq L^H$, la legge della torre dà $F = L^H$.

Ogni campo intermedio $E$ è $L^H$ per $H = \operatorname{Gal}(L/E)$, per il @thm:ftgt-fundamental, quindi è generato dai coefficienti di $g_H$. I $\sigma(\gamma)$, con $\sigma \in G$, sono distinti, poiché $\gamma$ genera $L$. Per la @prop:ftgt-orbit-minpoly, $m_\gamma = \prod_{\sigma \in G}(x - \sigma(\gamma))$, e $g_H$ è il prodotto di alcuni di questi $n = [L : K]$ fattori lineari. Esistono $2^n$ prodotti di questo tipo, e campi distinti richiedono $g_H$ distinti. Quindi ci sono al più $2^n$ campi intermedi.
:::
