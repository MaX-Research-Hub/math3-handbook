---
title: Estensioni normali
source: content/A5-galois-theory/04-separability-normality/04-sepn-normal.md
source_hash: "ef095cc5"
translator: agent
reviewed_by: ""
---

Il campo $\mathbb{Q}(\sqrt[3]{2})$ è contenuto in $\mathbb{R}$. Contiene una radice di $x^3 - 2$ ma non le altre due, che non sono reali. Un automorfismo deve mandare $\sqrt[3]{2}$ in una radice di $x^3 - 2$ nel campo, quindi ha una sola scelta, e $\operatorname{Aut}(\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q})$ è banale (@ex:splf-cbrt2-trivial). Le estensioni normali sono quelle in cui ciò non accade.

::: definition def:sepn-normal (Estensione normale)
Un'estensione algebrica $L/K$ è un'**estensione normale** quando ogni polinomio irriducibile in $K[x]$ che ha una radice in $L$ si spezza su $L$.
:::

::: lean def:sepn-normal
:::

In altre parole, per ogni elemento $\alpha \in L$ il campo $L$ contiene tutte le radici di $m_\alpha$. La @fig:sepn-normal mostra le radici cubiche di 2 rispetto a due campi.

::: figure fig:sepn-normal {fig=a5-sepn-normal width=0.95}
Le tre radici $\theta = \sqrt[3]{2}$, $\omega\theta$ e $\omega^2\theta$ di $x^3 - 2$ nel piano complesso. A sinistra: $\mathbb{Q}(\sqrt[3]{2})$ sta sull'asse reale e contiene solo $\theta$, quindi non è normale su $\mathbb{Q}$. A destra: $\mathbb{Q}(\sqrt[3]{2}, \omega)$ contiene tutte e tre.
:::

## Normale significa campo di spezzamento

La parte destra della figura è un campo di spezzamento, e non è un caso.

::: theorem thm:sepn-normal-splitting (Le estensioni normali sono campi di spezzamento)
Un'estensione finita $L/K$ è normale esattamente quando $L$ è un campo di spezzamento su $K$ di un opportuno polinomio $f \in K[x]$.
:::

::: proof
Supponiamo che $L/K$ sia normale. Un'estensione finita è generata da un numero finito di elementi, $L = K(\alpha_1, \dots, \alpha_n)$ (@prop:fext-finite-generated). Sia $f = m_{\alpha_1}\cdots m_{\alpha_n}$. Ciascun $m_{\alpha_i}$ ha la radice $\alpha_i$ in $L$, quindi si spezza su $L$, e così pure $f$ (@prop:splf-split-factors). Il campo $L$ è generato su $K$ dagli $\alpha_i$, quindi è generato dalle radici di $f$. Dunque $L$ è un campo di spezzamento di $f$.

Supponiamo ora che $L$ sia un campo di spezzamento di $f$ su $K$. Sia $g \in K[x]$ irriducibile con una radice $\beta \in L$. Sia $M$ un campo di spezzamento di $g$ su $L$ e sia $\beta' \in M$ una qualsiasi radice di $g$. Mostriamo che $\beta' \in L$.

Per il @thm:splf-extension esiste un isomorfismo $\tau \colon K(\beta) \to K(\beta')$ che fissa $K$ e manda $\beta$ in $\beta'$. Il campo $L$ è un campo di spezzamento di $f$ su $K(\beta)$, poiché contiene $\beta$ ed è generato dalle radici di $f$. Allo stesso modo $L(\beta')$ è un campo di spezzamento di $f$ su $K(\beta')$. Poiché $\tau$ fissa i coefficienti di $f$, il @thm:splf-uniqueness estende $\tau$ a un isomorfismo $L \to L(\beta')$. Quindi $[L : K(\beta)] = [L(\beta') : K(\beta')]$.

Sia $K(\beta)$ sia $K(\beta')$ hanno grado $\deg g$ su $K$ (@thm:fext-degree-minpoly). Per la legge della torre $[L : K] = [L(\beta') : K]$. Poiché $L \subseteq L(\beta')$, la legge della torre dà $[L(\beta') : L] = 1$, quindi $\beta' \in L$. Ogni radice di $g$ sta in $L$ e $g$ si spezza su $L$.
:::

::: lean thm:sepn-normal-splitting
:::

::: example ex:sepn-normal-examples (Normali e non normali)
1. $\mathbb{Q}(\sqrt 2, \sqrt 3)$ è il campo di spezzamento di $(x^2 - 2)(x^2 - 3)$, quindi è normale su $\mathbb{Q}$.
2. $\mathbb{Q}(\sqrt[3]{2}, \omega)$ è il campo di spezzamento di $x^3 - 2$, quindi è normale su $\mathbb{Q}$.
3. $\mathbb{Q}(\sqrt[3]{2})$ non è normale su $\mathbb{Q}$: il polinomio irriducibile $x^3 - 2$ ha in esso la radice $\sqrt[3]{2}$ ma non si spezza su di esso.
4. Ogni estensione $L/K$ di grado 2 è normale. Prendiamo $\alpha \in L$ non in $K$. Allora $L = K(\alpha)$ e $m_\alpha = x^2 + bx + c$. L'altra sua radice è $-b - \alpha$, che sta in $L$. Quindi $L$ è il campo di spezzamento di $m_\alpha$.
5. Un campo finito $\mathbb{F}_{p^n}$ è il campo di spezzamento di $x^{p^n} - x$ su $\mathbb{F}_p$, come mostra il Capitolo 5, quindi è normale su $\mathbb{F}_p$.
:::

## Torri di estensioni normali

Sia $K \subseteq E \subseteq L$. Se $L/K$ è normale, allora $L/E$ è normale: $L$ è il campo di spezzamento dello stesso $f$ su $E$. Ma $E/K$ non è necessariamente normale. In $\mathbb{Q} \subset \mathbb{Q}(\sqrt[3]{2}) \subset \mathbb{Q}(\sqrt[3]{2}, \omega)$ l'ultimo campo è normale su $\mathbb{Q}$ e quello di mezzo non lo è.

La normalità non si trasmette nemmeno verso l'alto lungo una torre. La @fig:sepn-not-transitive mostra una torre in cui ogni passo ha grado 2, quindi ogni passo è normale per il punto 4 dell'@ex:sepn-normal-examples, mentre l'intera estensione non lo è.

::: example ex:sepn-not-transitive (Normale su normale non è normale)
Sia $\alpha = \sqrt[4]{2}$, la radice reale positiva, e consideriamo $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\alpha)$. Poiché $\alpha^2 = \sqrt 2$, ogni passo ha grado al più 2. Il polinomio $x^4 - 2$ è irriducibile per il criterio di Eisenstein con $p = 2$, quindi $[\mathbb{Q}(\alpha) : \mathbb{Q}] = 4$ e ogni passo ha grado esattamente 2. Entrambi i passi sono normali. Ma $x^4 - 2$ ha radici $\pm\alpha$ e $\pm i\alpha$, e $\mathbb{Q}(\alpha) \subset \mathbb{R}$ non contiene $i\alpha$. Quindi $\mathbb{Q}(\alpha)/\mathbb{Q}$ non è normale.
:::

::: figure fig:sepn-not-transitive {fig=a5-sepn-not-transitive width=0.8}
La torre $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\sqrt[4]{2})$. Ogni passo ha grado 2 ed è normale, ma l'estensione di grado 4 non è normale. Aggiungendo $i$ si ottiene $\mathbb{Q}(\sqrt[4]{2}, i)$, il campo di spezzamento di $x^4 - 2$, di grado 8 e normale su $\mathbb{Q}$.
:::

## La chiusura normale

Un'estensione finita che non è normale sta dentro una che lo è, ed esiste la più piccola di queste.

::: definition def:sepn-normal-closure (Chiusura normale)
Sia $L/K$ un'estensione finita. Una **chiusura normale di un'estensione** $L/K$ è un'estensione $M$ di $L$ tale che $M/K$ sia normale e che nessun campo $N$ con $L \subseteq N \subsetneq M$ sia normale su $K$.
:::

::: lean def:sepn-normal-closure
:::

Per costruirla, scriviamo $L = K(\alpha_1, \dots, \alpha_n)$ e sia $M$ un campo di spezzamento su $L$ di $f = m_{\alpha_1}\cdots m_{\alpha_n}$, i polinomi minimi su $K$. Gli $\alpha_i$ sono tra le radici di $f$, quindi $M$ è generato su $K$ dalle radici di $f$. Dunque $M$ è un campo di spezzamento di $f$ su $K$ ed è normale per il @thm:sepn-normal-splitting. Se $L \subseteq N \subseteq M$ con $N/K$ normale, allora ogni $m_{\alpha_i}$ ha la radice $\alpha_i$ in $N$, quindi si spezza su $N$. Allora $N$ contiene ogni radice di $f$ e $N = M$.

Per il @thm:splf-uniqueness, due chiusure normali di $L/K$ sono isomorfe tramite un isomorfismo che fissa $L$. Per $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ la chiusura normale è $\mathbb{Q}(\sqrt[3]{2}, \omega)$, di grado 6. Mathlib ha la chiusura normale come `IntermediateField.normalClosure`, dentro una data estensione normale.

::: check chk:sepn-normal
1. $\mathbb{Q}(\sqrt[4]{2}, i)$ è normale su $\mathbb{Q}(i)$? $\mathbb{Q}(i)$ è normale su $\mathbb{Q}$?
2. $\mathbb{Q}(\omega)$ è normale su $\mathbb{Q}$, dove $\omega = e^{2\pi i/3}$?
3. Trova la chiusura normale di $\mathbb{Q}(\sqrt 2 + \sqrt 3)/\mathbb{Q}$.
:::
