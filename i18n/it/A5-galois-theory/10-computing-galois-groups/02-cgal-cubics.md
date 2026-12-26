---
title: Polinomi di terzo grado
source: content/A5-galois-theory/10-computing-galois-groups/02-cgal-cubics.md
source_hash: "cad3c84c"
translator: agent
reviewed_by: ""
---

Un polinomio irriducibile di terzo grado ha un gruppo che agisce transitivamente sulle sue tre radici (@prop:ftgt-transitive). L'ordine di un gruppo transitivo di grado 3 è divisibile per 3, poiché l'orbita di una radice ha 3 elementi. I sottogruppi di $S_3$ con ordine divisibile per 3 sono $A_3$ e $S_3$. Quindi il @thm:cgal-discriminant-square decide tra questi due.

::: theorem thm:cgal-cubic (Il gruppo di un polinomio di terzo grado) {lean="none: the proof is long and is left to a later pass"}
Sia $K$ di caratteristica 0 e sia $f \in K[x]$ un polinomio irriducibile di terzo grado con radici $\alpha_1, \alpha_2, \alpha_3$ e discriminante $\Delta$. Allora $L = K(\alpha_1, \sqrt\Delta)$ è il campo di spezzamento di $f$ e
$$ \operatorname{Gal}(f) = \begin{cases} A_3, & \text{se } \Delta \text{ è un quadrato in } K, \text{ e allora } [L : K] = 3, \\ S_3, & \text{altrimenti, e allora } [L : K] = 6 . \end{cases} $$
:::

::: proof
Il gruppo $G$ è $A_3$ oppure $S_3$, per le osservazioni sopra, e il @thm:cgal-discriminant-square, punto 2, ci dice quale. Per il @thm:ftgt-fundamental, $[L : K] = \lvert G\rvert$.

Per i generatori, scriviamo $f = a(x - \alpha_1)(x - \alpha_2)(x - \alpha_3)$ e $\delta = (\alpha_1 - \alpha_2)(\alpha_1 - \alpha_3)(\alpha_2 - \alpha_3)$. Allora $f'(\alpha_1) = a(\alpha_1 - \alpha_2)(\alpha_1 - \alpha_3)$, quindi
$$ \alpha_2 - \alpha_3 = \frac{a\delta}{f'(\alpha_1)}, \qquad \alpha_2 + \alpha_3 = -\frac{b}{a} - \alpha_1 , $$
dove $b$ è il coefficiente di $x^2$. Entrambi appartengono a $K(\alpha_1, \delta)$, quindi anche $\alpha_2$ e $\alpha_3$, e $L = K(\alpha_1, \delta)$. Infine $K(\alpha_1, \delta) = K(\alpha_1, \sqrt\Delta)$, poiché $\sqrt\Delta = \pm a^2\delta$.
:::

Quindi per un polinomio di terzo grado il criterio è breve: si controlla che $f$ non abbia radici in $K$, si calcola $\Delta$ e si guarda se è un quadrato.

::: example ex:cgal-cubic-groups (Due polinomi del Capitolo 2)
Nel Capitolo 2 la @sec:splf-splitting confronta $x^3 - 2$ con $x^3 - 3x + 1$ e promette che il discriminante li distingue. Entrambi sono irriducibili su $\mathbb{Q}$: non hanno radici tra $\pm 1, \pm 2$.

1. $x^3 - 3x + 1$ ha $\Delta = 81 = 9^2$, quindi il suo gruppo è $A_3$ e $L = \mathbb{Q}(\alpha_1)$ ha grado 3. Le radici sono $2\cos(2\pi k/9)$ per $k = 1, 2, 4$, poiché $(2\cos t)^3 - 3(2\cos t) = 2\cos 3t$ e $2\cos(2\pi k/3) = -1$. L'applicazione $\alpha \mapsto \alpha^2 - 2$ manda $2\cos t$ in $2\cos 2t$, quindi manda ogni radice in un'altra radice, e genera il gruppo. Il campo $L$ è il sottocampo reale $\mathbb{Q}(\zeta_9 + \zeta_9^{-1})$ del campo ciclotomico nono (@thm:cycl-galois-group).
2. $x^3 - 2$ ha $\Delta = -108 = (6\sqrt{-3})^2$. Questo non è un quadrato in $\mathbb{Q}$, quindi il suo gruppo è $S_3$, come abbiamo trovato a mano nella @prop:splf-cbrt2-s3. Il campo fisso di $A_3$ è $\mathbb{Q}(\sqrt{-3}) = \mathbb{Q}(\omega)$, con $\omega = e^{2\pi i/3}$, il campo che la @prop:ftgt-s3 associa a $\langle\rho\rangle$.
:::

Il numero di radici reali non determina il gruppo: $x^3 - 3x + 1$ ha tre radici reali e $x^3 - 2$ ne ha una. Entrambi i gruppi, con i loro reticoli di sottocampi, sono nella @fig:cgal-cubic-lattices. In entrambi i casi $\sqrt\Delta$ genera il campo fisso di $G \cap A_3$.

::: figure fig:cgal-cubic-lattices {fig=a5-cgal-cubic-lattices width=0.95}
I sottogruppi di $G$ e i campi di $L$ per due polinomi di terzo grado. A sinistra: $x^3 - 3x + 1$, con $\sqrt\Delta = 9 \in \mathbb{Q}$, quindi $G = A_3$ e non c'è nessun campo strettamente compreso tra $\mathbb{Q}$ e $L$. A destra: $x^3 - 2$, con $\sqrt\Delta = 6\sqrt{-3}$, quindi $G = S_3$ e $A_3$ corrisponde a $\mathbb{Q}(\sqrt{-3})$, in grassetto. I tre campi cubici del reticolo di destra sono omessi.
:::

Un discriminante positivo dà tre radici reali ma non è necessariamente un quadrato. Il polinomio $x^3 - 4x + 2$ è irriducibile per il criterio di Eisenstein con $p = 2$, e $\Delta = 256 - 108 = 148 = 2^2 \cdot 37$. Quindi ha tre radici reali e gruppo $S_3$.

::: pitfall pit:cgal-cubic-reducible (Il polinomio deve essere irriducibile)
Il criterio richiede che $f$ sia irriducibile. Il polinomio $x^3 - x = x(x - 1)(x + 1)$ ha $\Delta = -4(-1)^3 = 4 = 2^2$, un quadrato, ma il suo gruppo è banale, non $A_3$. Il polinomio $x(x^2 - 2)$ ha $\Delta = 32$, non un quadrato, e il suo gruppo ha ordine 2, non 6. Per un polinomio di terzo grado riducibile il gruppo è quello del suo fattore di secondo grado.
:::

Con più esempi, i casi ciclici spiccano. Dei sei polinomi dell'@ex:cgal-cubic-discriminants, tre hanno discriminante quadrato: $x^3 - 3x + 1$, $x^3 - 7x + 7$ e $x^3 + x^2 - 2x - 1$. Ognuno di questi ha tre radici reali, come deve essere: un campo cubico ciclico contiene una radice, quindi contiene tutte e tre, e una radice reale lo rende un campo reale.

::: check chk:cgal-cubics
1. Trova il gruppo di $x^3 - 3x - 1$ su $\mathbb{Q}$.
2. Trova il gruppo di $x^3 - 2$ su $\mathbb{Q}(\sqrt{-3})$.
3. Esiste un polinomio irriducibile di terzo grado su $\mathbb{Q}$ con $\Delta < 0$ e gruppo $A_3$?
:::
