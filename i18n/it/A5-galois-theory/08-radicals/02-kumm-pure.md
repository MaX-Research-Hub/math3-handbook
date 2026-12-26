---
title: Equazioni pure
source: content/A5-galois-theory/08-radicals/02-kumm-pure.md
source_hash: "46fb98ec"
translator: agent
reviewed_by: ""
---

Le equazioni più semplici da risolvere per radicali sono le equazioni pure $x^n = a$. Questa sezione determina i loro gruppi di Galois. Quando il campo di base contiene le radici $n$-esime dell'unità, il gruppo è ciclico. Su $\mathbb{Q}$ bisogna aggiungere anche le radici dell'unità, e per $x^5 - 2$ il gruppo ha ordine 20.

## Su un campo con le radici dell'unità

Sia $n \geq 1$. Una radice primitiva $n$-esima dell'unità in un campo $K$ è un elemento $\zeta \in K^\times$ di ordine esattamente $n$. Se $K$ ne contiene una, allora $1, \zeta, \dots, \zeta^{n-1}$ sono $n$ radici distinte di $x^n - 1$, quindi sono tutte le sue radici. In $\mathbb{C}$ poniamo $\zeta_n = e^{2\pi i/n}$. Se $\alpha^n = a \neq 0$, allora le radici di $x^n - a$ sono $\alpha, \zeta\alpha, \dots, \zeta^{n-1}\alpha$.

::: theorem thm:kumm-pure (Equazioni pure su un campo con le radici dell'unità)
Sia $K$ un campo di caratteristica 0 che contiene una radice primitiva $n$-esima dell'unità $\zeta$. Sia $a \in K$, $a \neq 0$, e sia $L = K(\alpha)$ con $\alpha^n = a$. Allora:

1. $L$ è un campo di spezzamento di $x^n - a$, e $L/K$ è di Galois.
2. Per ogni $\sigma \in \operatorname{Gal}(L/K)$ esiste un unico $k_\sigma \in \mathbb{Z}/n$ tale che $\sigma(\alpha) = \zeta^{k_\sigma}\alpha$. L'applicazione $\sigma \mapsto k_\sigma$ è un omomorfismo iniettivo $\operatorname{Gal}(L/K) \to \mathbb{Z}/n$.
3. Quindi $\operatorname{Gal}(L/K)$ è ciclico di un ordine $d$ che divide $n$, $[L : K] = d$, e $\alpha^d \in K$. In particolare $d = n$ esattamente quando $x^n - a$ è irriducibile su $K$.
:::

::: proof
1. Le radici $\zeta^k\alpha$ stanno tutte in $L$, e sono distinte poiché $\alpha \neq 0$. Quindi $L$ è un campo di spezzamento del polinomio separabile $x^n - a$, e $L/K$ è di Galois per il @thm:ftgt-galois-equiv.
2. $\sigma(\alpha)$ è una radice di $x^n - a$, quindi $\sigma(\alpha) = \zeta^k\alpha$ per un unico $k$ modulo $n$. Poiché $\sigma$ fissa $\zeta \in K$,
$$ \sigma\tau(\alpha) = \sigma(\zeta^{k_\tau}\alpha) = \zeta^{k_\tau}\zeta^{k_\sigma}\alpha , $$
quindi $k_{\sigma\tau} = k_\sigma + k_\tau$. Se $k_\sigma = 0$, allora $\sigma$ fissa $\alpha$ e $K$, quindi $\sigma$ è l'identità su $L = K(\alpha)$.
3. Un sottogruppo del gruppo ciclico $\mathbb{Z}/n$ è ciclico di ordine $d$ che divide $n$. Allora $[L : K] = \lvert\operatorname{Gal}(L/K)\rvert = d$ per il @thm:ftgt-galois-equiv. Sia $\sigma$ un generatore del gruppo. La sua immagine $k_\sigma$ ha ordine $d$ in $\mathbb{Z}/n$, quindi $dk_\sigma \equiv 0 \pmod n$ e
$$ \sigma(\alpha^d) = \zeta^{dk_\sigma}\alpha^d = \alpha^d . $$
Quindi $\alpha^d$ è fissato da tutto il gruppo, e $\alpha^d \in K$ per il @thm:ftgt-galois-equiv. Infine, $x^n - a$ è irriducibile esattamente quando $\alpha$ ha grado $n$ su $K$, cioè quando $d = n$.
:::

::: lean thm:kumm-pure
:::

::: definition def:kumm-kummer (Estensione di Kummer)
Sia $K$ un campo di caratteristica 0 che contiene una radice primitiva $n$-esima dell'unità. Un'estensione $K(\alpha)/K$ con $\alpha^n \in K$ è un'**estensione di Kummer** di esponente $n$.
:::

::: lean def:kumm-kummer
:::

::: example ex:kumm-pure-examples (Tre equazioni pure)
1. Su $K = \mathbb{Q}(\omega)$, il polinomio $x^3 - 2$ è irriducibile: una radice in $K$ avrebbe grado al più 2 su $\mathbb{Q}$, ma $\sqrt[3]{2}$ ha grado 3. Quindi $\operatorname{Gal}(K(\sqrt[3]{2})/K)$ è ciclico di ordine 3, generato da $\sqrt[3]{2} \mapsto \omega\sqrt[3]{2}$.
2. Su $K = \mathbb{Q}(i)$, con $\zeta = i$ e $n = 4$, prendiamo $a = 4$ e $\alpha = \sqrt 2$. Qui $d = 2$, e infatti $\alpha^2 = 2 \in K$ e $x^4 - 4 = (x^2 - 2)(x^2 + 2)$.
3. Su $K = \mathbb{Q}(i)$, il campo $\mathbb{Q}(\sqrt[4]{2}, i)$ ha grado 8 su $\mathbb{Q}$ (Capitolo 6), quindi grado 4 su $K$. Dunque $x^4 - 2$ è irriducibile su $K$, e il gruppo è ciclico di ordine 4, generato da $\sqrt[4]{2} \mapsto i\sqrt[4]{2}$.
:::

## L'equazione $x^5 = 2$ sui razionali

Su $\mathbb{Q}$ mancano le radici dell'unità, e il gruppo si ingrandisce. Sia $\alpha = \sqrt[5]{2}$ la quinta radice reale e $\zeta = \zeta_5$. Le cinque radici di $x^5 - 2$ sono $\alpha_k = \zeta^k\alpha$ per $k \in \mathbb{Z}/5$, i vertici di un pentagono regolare (@fig:kumm-x5-minus-2-roots).

::: figure fig:kumm-x5-minus-2-roots {fig=a5-kumm-x5-minus-2-roots width=0.7}
Le cinque radici $\alpha_k = \zeta^k\alpha$ di $x^5 - 2$ formano un pentagono regolare sulla circonferenza di raggio $\alpha = \sqrt[5]{2} \approx 1.1487$. La radice reale $\alpha_0$ si trova sull'asse positivo. Il coniugio complesso scambia $\alpha_1$ con $\alpha_4$ e $\alpha_2$ con $\alpha_3$.
:::

::: proposition prop:kumm-x5-minus-2 (Il gruppo di Galois di x⁵ − 2) {lean="none: the statement is a computation in the splitting field of x^5 - 2 over Q, which Mathlib does not carry out"}
Il campo di spezzamento $L = \mathbb{Q}(\alpha, \zeta)$ di $x^5 - 2$ ha grado 20 su $\mathbb{Q}$. Ogni $\sigma \in \operatorname{Gal}(L/\mathbb{Q})$ soddisfa $\sigma(\zeta) = \zeta^a$ e $\sigma(\alpha) = \zeta^b\alpha$ per un opportuno $a \in (\mathbb{Z}/5)^\times$ e $b \in \mathbb{Z}/5$, e allora $\sigma(\alpha_k) = \alpha_{ak + b}$. L'applicazione che manda $\sigma$ in $k \mapsto ak + b$ è un isomorfismo da $\operatorname{Gal}(L/\mathbb{Q})$ al gruppo $F_{20}$ delle applicazioni $k \mapsto ak + b$ su $\mathbb{Z}/5$ con $a \neq 0$.
:::

::: proof
Per il criterio di Eisenstein con $p = 2$ (@thm:irrt-eisenstein), $x^5 - 2$ è irriducibile, quindi $[\mathbb{Q}(\alpha) : \mathbb{Q}] = 5$. Per il @lem:rcc-prime-power, $[\mathbb{Q}(\zeta) : \mathbb{Q}] = 4$. Entrambi dividono $[L : \mathbb{Q}]$ per la legge della torre, quindi 20 lo divide. Ma $L = \mathbb{Q}(\zeta)(\alpha)$, e $\alpha$ ha grado al più 5 su $\mathbb{Q}(\zeta)$, quindi $[L : \mathbb{Q}] \leq 20$. Dunque $[L : \mathbb{Q}] = 20$, e il gruppo di Galois $G$ ha 20 elementi.

Ogni $\sigma \in G$ manda $\zeta$ in una radice primitiva quinta dell'unità, cioè in $\zeta^a$ con $a \neq 0$, e $\alpha$ in una radice $\zeta^b\alpha$. Allora $\sigma(\alpha_k) = \sigma(\zeta)^k\sigma(\alpha) = \zeta^{ak + b}\alpha = \alpha_{ak + b}$. Quindi $\sigma$ agisce sugli indici tramite $k \mapsto ak + b$. Questo è un omomorfismo, poiché componendo automorfismi si compongono le loro azioni sulle radici. È iniettivo, poiché $\sigma$ è determinato da $\sigma(\alpha)$ e $\sigma(\zeta)$. Entrambi i gruppi hanno 20 elementi, quindi è un isomorfismo.
:::

Il gruppo $F_{20}$ ha un sottogruppo normale $T = \{k \mapsto k + b\}$ di traslazioni, ciclico di ordine 5, e $F_{20}/T \cong (\mathbb{Z}/5)^\times$ è ciclico di ordine 4. Quindi $F_{20}$ è risolubile, con serie derivata $F_{20} \supset T \supset 1$. A meno di coniugio i suoi sottogruppi sono: il gruppo banale, $\{k \mapsto \pm k\}$ di ordine 2, $\{k \mapsto ak\}$ di ordine 4, $T$ di ordine 5, $D_5 = \{k \mapsto \pm k + b\}$ di ordine 10, e $F_{20}$ stesso. Per il teorema fondamentale ciascuno ha un campo fisso:

- le applicazioni $k \mapsto ak$ fissano $\alpha_0 = \alpha$, e hanno ordine 4 $= [L : \mathbb{Q}(\alpha)]$, quindi il loro campo fisso è $\mathbb{Q}(\alpha)$;
- le traslazioni fissano $\zeta$, quindi il loro campo fisso è $\mathbb{Q}(\zeta)$, di grado 4 $= 20/5$;
- $D_5$ fissa $\sqrt 5 = \zeta - \zeta^2 - \zeta^3 + \zeta^4$, poiché $a = \pm 1$ manda $\{\zeta, \zeta^4\}$ e $\{\zeta^2, \zeta^3\}$ in sé, quindi il suo campo fisso è $\mathbb{Q}(\sqrt 5)$;
- le applicazioni $k \mapsto \pm k$ fissano $\alpha$ e $\sqrt 5$, quindi il loro campo fisso è $\mathbb{Q}(\alpha, \sqrt 5)$, di grado $10$.

L'applicazione $k \mapsto -k$ è il coniugio complesso. La @fig:kumm-f20-lattices disegna i due reticoli.

::: figure fig:kumm-f20-lattices {fig=a5-kumm-f20-lattices width=0.95}
A sinistra: i sottogruppi di $F_{20}$ a meno di coniugio, con i loro ordini, e quelli normali $1$, $T$, $D_5$ e $F_{20}$ contrassegnati. A destra: i campi corrispondenti fra $\mathbb{Q}$ e $L = \mathbb{Q}(\sqrt[5]{2}, \zeta_5)$, con i loro gradi su $\mathbb{Q}$. Il sottogruppo di ordine 4 corrisponde a $\mathbb{Q}(\sqrt[5]{2})$, e i suoi cinque coniugati corrispondono ai cinque campi $\mathbb{Q}(\alpha_k)$.
:::

Lo stesso ragionamento funziona per qualsiasi $n$ e qualsiasi $a \neq 0$ in un campo $K$ di caratteristica 0. Sia $\alpha$ una radice di $x^n - a$, sia $\zeta$ una radice primitiva $n$-esima dell'unità, e sia $\alpha_k = \zeta^k\alpha$. Allora ogni automorfismo di $K(\alpha, \zeta)$ su $K$ agisce sugli indici tramite $k \mapsto ck + b$, con $c \in (\mathbb{Z}/n)^\times$ e $b \in \mathbb{Z}/n$. Quindi il gruppo di Galois di $x^n - a$ è un sottogruppo del gruppo di queste applicazioni, che è il [[semidirect-product|prodotto semidiretto]] $\mathbb{Z}/n \rtimes (\mathbb{Z}/n)^\times$ di A3. Quel gruppo è risolubile, con le traslazioni come sottogruppo normale abeliano e un quoziente abeliano. Quindi il gruppo di Galois di ogni equazione pura è risolubile (@thm:solv-closure).

::: check chk:kumm-pure
1. Qual è il gruppo di Galois di $x^3 - 5$ su $\mathbb{Q}(\omega)$? Di $x^3 - 8$?
2. Su $\mathbb{Q}(i)$, trova $d$ per $x^4 + 4$, e verifica che $\alpha^d \in \mathbb{Q}(i)$ per una radice $\alpha$.
3. In $F_{20}$, calcola la composizione di $k \mapsto 2k + 1$ e $k \mapsto 3k$ in entrambi gli ordini.
:::
