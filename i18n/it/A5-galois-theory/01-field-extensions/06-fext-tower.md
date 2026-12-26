---
title: Torri e campi composti
source: content/A5-galois-theory/01-field-extensions/06-fext-tower.md
source_hash: "4c245b34"
translator: agent
reviewed_by: ""
---

In A2 abbiamo dimostrato la legge della torre (@thm:fld-tower): se $K \subseteq E \subseteq L$ sono campi, allora
$$ [L : K] = [L : E] \cdot [E : K] , $$
con una base di $L$ su $K$ formata dai prodotti di una base di $L$ su $E$ e una base di $E$ su $K$. In questo capitolo la legge diventa uno strumento per calcolare gradi. Il suo uso principale è una divisibilità.

::: corollary cor:fext-degree-divides (Divisibilità dei gradi)
Sia $L/K$ un'estensione finita.

1. Se $E$ è un campo intermedio, allora $[E : K]$ divide $[L : K]$.
2. Se $\alpha \in L$, allora $\deg m_{\alpha, K}$ divide $[L : K]$.
:::

::: proof
Il punto 1 segue dalla legge della torre. Per il punto 2, prendi $E = K(\alpha)$, il cui grado su $K$ è $\deg m_{\alpha, K}$ per il @thm:fext-degree-minpoly.
:::

::: lean cor:fext-degree-divides
:::

Quindi un elemento di un campo di grado 4 ha grado 1, 2 o 4 su $\mathbb{Q}$, mai 3. Un campo intermedio $E$ di $\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$ ha grado 1, 2 o 4. Il grado 1 significa $E = \mathbb{Q}$, e il grado 4 significa $E = \mathbb{Q}(\sqrt 2, \sqrt 3)$ per la legge della torre, quindi tutti gli altri hanno grado 2, come promesso nella @sec:fext-extensions. Inoltre un campo di grado primo non ha campi intermedi oltre ai due estremi (@exr:fext-prime-degree).

## Il campo Q(∛2, ω)

Il polinomio $x^3 - 2$ ha le tre radici complesse $\theta$, $\omega\theta$ e $\omega^2\theta$, dove $\theta = \sqrt[3]{2}$ è reale e $\omega = e^{2\pi i/3}$ (@fig:fext-cube-roots). Il più piccolo campo che contiene tutte e tre è $L = \mathbb{Q}(\theta, \omega)$: le contiene, e un campo che contiene $\theta$ e $\omega\theta$ contiene il loro quoziente $\omega$.

::: example ex:fext-cbrt2-omega (Il grado di Q(∛2, ω) è 6)
Il polinomio minimo di $\theta$ su $\mathbb{Q}$ è $x^3 - 2$ (@ex:fext-cbrt2-degree), quindi $[\mathbb{Q}(\theta) : \mathbb{Q}] = 3$. Il numero $\omega$ è una radice di $x^2 + x + 1$ su $\mathbb{Q}(\theta)$. Non appartiene a $\mathbb{Q}(\theta)$, poiché $\mathbb{Q}(\theta) \subset \mathbb{R}$ e $\omega$ non è reale. Quindi $x^2 + x + 1$ non ha radici in $\mathbb{Q}(\theta)$ e, poiché ha grado 2, è irriducibile su $\mathbb{Q}(\theta)$. Perciò $[L : \mathbb{Q}(\theta)] = 2$ e
$$ [\mathbb{Q}(\sqrt[3]{2}, \omega) : \mathbb{Q}] = 2 \cdot 3 = 6 , $$
con la base $1, \theta, \theta^2, \omega, \omega\theta, \omega\theta^2$. Questa è la torre di sinistra della @fig:fext-cbrt2-tower.
:::

::: figure fig:fext-cbrt2-tower {fig=a5-fext-cbrt2-tower width=0.8}
Due torri da $\mathbb{Q}$ a $\mathbb{Q}(\sqrt[3]{2}, \omega)$. A sinistra: attraverso $\mathbb{Q}(\sqrt[3]{2})$, con i gradi 3 e poi 2. A destra: attraverso $\mathbb{Q}(\omega)$, con i gradi 2 e poi 3. Entrambi i prodotti danno 6.
:::

L'altra torre della @fig:fext-cbrt2-tower passa attraverso $\mathbb{Q}(\omega)$, di grado 2. La legge della torre con 6 dà $[L : \mathbb{Q}(\omega)] = 3$, quindi $x^3 - 2$ resta irriducibile su $\mathbb{Q}(\omega)$, fatto che sarebbe più difficile da verificare direttamente. I campi $\mathbb{Q}(\omega\theta)$ e $\mathbb{Q}(\omega^2\theta)$ sono altri due campi intermedi di grado 3. Il Capitolo 6 mostra che questi quattro, insieme ai due estremi, sono tutti.

## Un elemento di grado 6

Sia $\gamma = \sqrt 2 + \sqrt[3]{3}$. Il suo grado su $\mathbb{Q}$ è il grado di un campo, e la legge della torre lo calcola senza usare una sola potenza di $\gamma$.

::: example ex:fext-sqrt2-cbrt3 (Il grado di √2 + ∛3)
Innanzitutto, $\mathbb{Q}(\gamma) = \mathbb{Q}(\sqrt 2, \sqrt[3]{3})$. L'inclusione $\subseteq$ è chiara. Per $\supseteq$, eleva al cubo $\gamma - \sqrt 2 = \sqrt[3]{3}$:
$$ \gamma^3 - 3\sqrt 2\,\gamma^2 + 6\gamma - 2\sqrt 2 = 3 , \qquad\text{quindi}\qquad \sqrt 2 = \frac{\gamma^3 + 6\gamma - 3}{3\gamma^2 + 2} . $$
Quindi $\sqrt 2 \in \mathbb{Q}(\gamma)$, e allora anche $\sqrt[3]{3} = \gamma - \sqrt 2$. Ora sia $L = \mathbb{Q}(\sqrt 2, \sqrt[3]{3})$. Contiene $\mathbb{Q}(\sqrt 2)$ di grado 2 e $\mathbb{Q}(\sqrt[3]{3})$ di grado 3, quindi 2 e 3 dividono $[L : \mathbb{Q}]$ per il @cor:fext-degree-divides, e lo divide anche 6. D'altra parte, $\sqrt[3]{3}$ è radice di $x^3 - 3$ su $\mathbb{Q}(\sqrt 2)$, quindi $[L : \mathbb{Q}(\sqrt 2)] \le 3$ e $[L : \mathbb{Q}] \le 6$. Dunque
$$ [\mathbb{Q}(\sqrt 2 + \sqrt[3]{3}) : \mathbb{Q}] = 6 . $$
:::

La @fig:fext-tower mostra le due torri usate nell'argomento.

Quindi il polinomio minimo di $\gamma$ ha grado 6. L'@exr:fext-sqrt2-cbrt3-minpoly lo calcola come
$$ x^6 - 6x^4 - 6x^3 + 12x^2 - 36x + 1 , $$
e i test di `numfield` trovano lo stesso polinomio con il metodo della sezione successiva.

::: figure fig:fext-tower {fig=a5-fext-tower width=0.8}
Le due torri di $\mathbb{Q}(\sqrt 2, \sqrt[3]{3})$. Attraverso $\mathbb{Q}(\sqrt 2)$ i passi hanno gradi 2 e 3, e attraverso $\mathbb{Q}(\sqrt[3]{3})$ hanno gradi 3 e 2. Il grado 6 della cima è multiplo di 2 e di 3.
:::

## Il campo composto

In entrambi gli esempi il campo superiore è il più piccolo campo che contiene due campi dati.

::: definition def:fext-compositum (Campo composto)
Siano $E$ e $F$ sottocampi di un campo $L$. Il **campo composto**, o composto, $EF$ è il più piccolo sottocampo di $L$ che contiene $E$ e $F$, cioè l'intersezione di tutti i sottocampi di questo tipo.
:::

::: lean def:fext-compositum
:::

Se $E = K(\alpha_1, \dots, \alpha_r)$ e $F = K(\beta_1, \dots, \beta_s)$, allora $EF = K(\alpha_1, \dots, \alpha_r, \beta_1, \dots, \beta_s)$. Quindi $\mathbb{Q}(\sqrt 2)\mathbb{Q}(\sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$. Il composto dipende da $L$: $E$ e $F$ devono stare in un campo prima che possiamo combinarli. Per limitare il suo grado serve un lemma sui domini.

::: lemma lem:fext-domain-field (Un dominio di dimensione finita è un campo)
Sia $K$ un campo e $R$ un [[integral-domain|dominio d'integrità]] che contiene $K$ come sottoanello. Se $R$ ha dimensione finita come spazio su $K$, allora $R$ è un campo.
:::

::: proof
Sia $r \in R$ non nullo. L'applicazione $\mu_r \colon R \to R$, $x \mapsto rx$, è $K$-lineare. È iniettiva, poiché $rx = 0$ implica $x = 0$ in un dominio. Un'applicazione lineare iniettiva di uno spazio di dimensione finita in sé stesso è suriettiva, quindi $rx = 1$ per un certo $x$.
:::

::: lean lem:fext-domain-field
:::

::: proposition prop:fext-compositum-degree (Il grado di un composto)
Siano $E$ e $F$ campi intermedi di $L/K$, con $E/K$ finita. Allora:

1. $[EF : F] \le [E : K]$, e quindi $[EF : K] \le [E : K] \cdot [F : K]$.
2. Se $[E : K]$ e $[F : K]$ sono finiti e coprimi, allora $[EF : K] = [E : K] \cdot [F : K]$.
:::

::: proof
1. Sia $e_1, \dots, e_n$ una base di $E$ su $K$, e sia $R$ l'insieme delle somme $\sum_i f_ie_i$ con $f_i \in F$. È chiuso rispetto ai prodotti, poiché ogni $e_ie_j$ sta in $E$ ed è una combinazione $K$-lineare degli $e_k$. Quindi $R$ è un sottoanello di $L$ che contiene $E$ e $F$. È un dominio, come sottoanello di un campo, e ha dimensione al più $n$ su $F$. Per il @lem:fext-domain-field è un campo, quindi $EF \subseteq R$. L'altra inclusione vale perché $EF$ è un campo che contiene gli elementi di $F$ e gli $e_i$. Quindi $EF = R$ e $[EF : F] \le n$. La legge della torre su $F$ dà la seconda limitazione.
2. Per il punto 1, $[EF : K]$ è finito. Per il @cor:fext-degree-divides, $[E : K]$ e $[F : K]$ dividono $[EF : K]$. Sono coprimi, quindi il loro prodotto lo divide, e per il punto 1 $[EF : K]$ non lo supera. Quindi i due numeri sono uguali.
:::

::: lean prop:fext-compositum-degree
:::

Il punto 2 dà di nuovo il grado 6 dell'@ex:fext-sqrt2-cbrt3, con $E = \mathbb{Q}(\sqrt 2)$ e $F = \mathbb{Q}(\sqrt[3]{3})$. Quando i gradi non sono coprimi, la disuguaglianza può essere stretta.

::: example ex:fext-compositum-strict (Un composto di grado 6, non 9)
Sia $E = \mathbb{Q}(\theta)$ e $F = \mathbb{Q}(\omega\theta)$ con $\theta = \sqrt[3]{2}$, due campi di grado 3. Il loro composto contiene $\omega = \omega\theta/\theta$, quindi è $\mathbb{Q}(\theta, \omega)$, di grado $6 < 3 \cdot 3$. Qui $[EF : F] = 2$, minore di $[E : K] = 3$.
:::

::: pitfall pit:fext-compositum-intersection (Un'intersezione banale non fa moltiplicare i gradi)
Per i sottospazi vettoriali, $\dim(U + W) = \dim U + \dim W$ quando $U \cap W = 0$. L'analogo non vale per i campi. Nell'@ex:fext-compositum-strict, $E \cap F$ ha grado che divide 3 su $\mathbb{Q}$, e non è 3 poiché $E \neq F$ ($E$ è reale e $F$ no). Quindi $E \cap F = \mathbb{Q}$, eppure $[EF : \mathbb{Q}] = 6$, non 9. I gradi coprimi, come nella @prop:fext-compositum-degree, danno un criterio sicuro, un'intersezione banale no.
:::

::: check chk:fext-tower
1. Un elemento di $\mathbb{Q}(\sqrt[3]{2}, \omega)$ può avere grado 4 su $\mathbb{Q}$?
2. Trova $[\mathbb{Q}(\sqrt[4]{2}, i) : \mathbb{Q}]$, sapendo che $x^4 - 2$ è irriducibile su $\mathbb{Q}$.
3. Qual è il composto di $\mathbb{Q}(\sqrt 2)$ e $\mathbb{Q}(\sqrt 8)$ in $\mathbb{R}$, e qual è il suo grado?
:::
