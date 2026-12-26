---
title: Il teorema fondamentale
source: content/A5-galois-theory/06-galois-fundamental-theorem/04-ftgt-fundamental.md
source_hash: "168b1dde"
translator: agent
reviewed_by: ""
---

Ora tutte le parti sono al loro posto. Per un'estensione di Galois $L/K$ con gruppo $G$, le due applicazioni della @sec:ftgt-fixed tra i sottogruppi di $G$ e i campi intermedi di $L/K$ sono inverse l'una dell'altra. Questa coppia di applicazioni è la **corrispondenza di Galois**.

## L'enunciato

Prima vediamo come il coniugio in $G$ sposta i campi: è un risultato utile di per sé.

::: proposition prop:ftgt-conjugate-fields (Campi coniugati e sottogruppi coniugati)
Sia $L/K$ di Galois con gruppo $G$, sia $E$ un campo intermedio, $H$ un sottogruppo di $G$ e $\sigma \in G$. Allora
$$ \operatorname{Gal}(L/\sigma(E)) = \sigma\operatorname{Gal}(L/E)\sigma^{-1}, \qquad L^{\sigma H\sigma^{-1}} = \sigma(L^H) . $$
:::

::: proof
Sia $\tau \in G$. Allora $\tau$ fissa ogni $\sigma(a)$ con $a \in E$ esattamente quando $\sigma^{-1}\tau\sigma$ fissa ogni $a \in E$, cioè quando $\sigma^{-1}\tau\sigma \in \operatorname{Gal}(L/E)$, cioè quando $\tau \in \sigma\operatorname{Gal}(L/E)\sigma^{-1}$. Per la seconda uguaglianza, $\sigma h\sigma^{-1}$ fissa $b \in L$ esattamente quando $h$ fissa $\sigma^{-1}(b)$. Dunque $b$ è fissato da tutto $\sigma H\sigma^{-1}$ esattamente quando $\sigma^{-1}(b) \in L^H$, cioè quando $b \in \sigma(L^H)$.
:::

::: lean prop:ftgt-conjugate-fields
:::

Così i sottogruppi coniugati a $\operatorname{Gal}(L/E)$ (@def:hom-conjugation) corrispondono ai campi $\sigma(E)$, i campi coniugati di $E$. Ecco il teorema.

::: theorem thm:ftgt-fundamental (Teorema fondamentale della teoria di Galois)
Sia $L/K$ un'estensione di Galois finita con gruppo $G = \operatorname{Gal}(L/K)$.

1. Le applicazioni $H \mapsto L^H$ ed $E \mapsto \operatorname{Gal}(L/E)$ sono biiezioni, una inversa dell'altra, tra i sottogruppi $H$ di $G$ e i campi intermedi $E$ di $L/K$. Invertono l'inclusione.
2. Per ogni campo intermedio $E$ vale $[L : E] = \lvert\operatorname{Gal}(L/E)\rvert$ e $[E : K] = [G : \operatorname{Gal}(L/E)]$.
3. $E/K$ è di Galois esattamente quando $\operatorname{Gal}(L/E)$ è un sottogruppo normale di $G$. Allora la restrizione $\sigma \mapsto \sigma|_E$ è un omomorfismo suriettivo $G \to \operatorname{Gal}(E/K)$ con kernel $\operatorname{Gal}(L/E)$, quindi
$$ \operatorname{Gal}(E/K) \cong G/\operatorname{Gal}(L/E) . $$
:::

::: proof
1. Sia $E$ un campo intermedio. Per la @prop:ftgt-galois-over-intermediate, $L/E$ è di Galois, quindi la condizione (d) del @thm:ftgt-galois-equiv per $L/E$ dà $L^{\operatorname{Gal}(L/E)} = E$. Sia $H$ un sottogruppo di $G$. È finito, e il punto 2 del @thm:ftgt-artin dà $\operatorname{Gal}(L/L^H) = H$. Dunque le due applicazioni sono inverse l'una dell'altra. Abbiamo visto nella @sec:ftgt-fixed che entrambe invertono l'inclusione.

2. Poiché $L/E$ è di Galois, la condizione (c) dà $\lvert\operatorname{Gal}(L/E)\rvert = [L : E]$. Per la legge della torre e il teorema di Lagrange (@thm:cos-lagrange),
$$ [E : K] = \frac{[L : K]}{[L : E]} = \frac{\lvert G\rvert}{\lvert\operatorname{Gal}(L/E)\rvert} = [G : \operatorname{Gal}(L/E)] . $$

3. Sia $H = \operatorname{Gal}(L/E)$. Supponiamo anzitutto che $E/K$ sia di Galois, e sia $\sigma \in G$. Per $a \in E$, $\sigma(a)$ è una radice di $m_a$, e tutte le sue radici stanno in $E$ perché $E/K$ è normale. Dunque $\sigma(E) \subseteq E$, e poiché entrambi hanno lo stesso grado su $K$, $\sigma(E) = E$. Per la @prop:ftgt-conjugate-fields, $\sigma H\sigma^{-1} = \operatorname{Gal}(L/\sigma(E)) = H$. Quindi $H$ è normale.

Viceversa, supponiamo che $H$ sia normale e sia $\sigma \in G$. Per la @prop:ftgt-conjugate-fields, $\sigma(E) = \sigma(L^H) = L^{\sigma H\sigma^{-1}} = L^H = E$. Sia $a \in E$. Per la @prop:ftgt-orbit-minpoly, $m_a$ è il prodotto degli $x - \sigma(a)$ al variare dei $\sigma(a)$ distinti, e tutti stanno in $E$. Dunque $m_a$ si spezza su $E$ con radici distinte. Perciò $E/K$ è normale e separabile.

In entrambi i casi $\sigma(E) = E$ per ogni $\sigma \in G$, così la restrizione $\sigma|_E$ appartiene a $\operatorname{Gal}(E/K)$. La restrizione rispetta la composizione, quindi è un omomorfismo $G \to \operatorname{Gal}(E/K)$. Il suo kernel è l'insieme dei $\sigma$ che fissano $E$, cioè $H$. Per il primo teorema di isomorfismo (@thm:hom-first-isomorphism), l'immagine ha ordine $\lvert G\rvert/\lvert H\rvert = [E : K]$. Poiché $E/K$ è di Galois, anche $\lvert\operatorname{Gal}(E/K)\rvert = [E : K]$, dunque la restrizione è suriettiva e $\operatorname{Gal}(E/K) \cong G/H$.
:::

::: lean thm:ftgt-fundamental
:::

Il teorema trasforma il reticolo dei campi intermedi nel [[subgroup-lattice|reticolo dei sottogruppi]] di $G$ (@def:cos-subgroup-lattice), capovolto. Il gruppo banale va a $L$ e $G$ va a $K$. Un campo di grado $d$ su $K$ va in un sottogruppo di indice $d$. Un passo di grado $d$ in una catena di campi diventa un passo di indice $d$ nella catena dei sottogruppi.

## Il quoziente

Il punto 3 si chiarisce meglio con un esempio. Prendiamo $L = \mathbb{Q}(\theta, \omega)$ con $\theta = \sqrt[3]{2}$, $G = S_3$, ed $E = \mathbb{Q}(\omega)$. L'automorfismo $\rho$ fissa $\omega$, quindi $\operatorname{Gal}(L/E) = \langle\rho\rangle = A_3$, il gruppo alterno delle permutazioni pari. Ha indice 2, dunque è normale, e $E/\mathbb{Q}$ è di Galois, essendo il campo di spezzamento di $x^2 + x + 1$. Restringendo a $E$ i tre elementi di $A_3$ vanno nell'identità e le tre riflessioni $\kappa, \rho\kappa, \rho^2\kappa$ vanno nel coniugio complesso su $\mathbb{Q}(\omega)$ (@fig:ftgt-quotient).

::: figure fig:ftgt-quotient {fig=a5-ftgt-quotient width=0.8}
La restrizione da $S_3 = \operatorname{Gal}(\mathbb{Q}(\theta, \omega)/\mathbb{Q})$ a $\mathbb{Q}(\omega)$. La classe laterale $A_3 = \{1, \rho, \rho^2\}$ fissa $\omega$ e va nell'identità; la classe laterale $\kappa A_3$ manda $\omega$ in $\omega^2$ e va nel coniugio complesso. Il kernel è $A_3 = \operatorname{Gal}(L/\mathbb{Q}(\omega))$.
:::

Ora prendiamo $E = \mathbb{Q}(\theta)$, con $\operatorname{Gal}(L/E) = \langle\kappa\rangle$ per l'@ex:ftgt-fixed-kappa. Questo sottogruppo non è normale: $\rho\kappa\rho^{-1} = \rho^2\kappa$. Quindi $\mathbb{Q}(\theta)/\mathbb{Q}$ non è di Galois, come sapevamo. La @prop:ftgt-conjugate-fields dice di più. Il sottogruppo coniugato $\langle\rho^2\kappa\rangle$ corrisponde al campo $\rho(\mathbb{Q}(\theta)) = \mathbb{Q}(\omega\theta)$. I tre sottogruppi di ordine 2 sono coniugati, e così pure i tre campi cubici $\mathbb{Q}(\theta)$, $\mathbb{Q}(\omega\theta)$ e $\mathbb{Q}(\omega^2\theta)$. Sono campi distinti isomorfi su $\mathbb{Q}$, ciascuno generato da una radice di $x^3 - 2$.

::: example ex:ftgt-abelian (Gruppi abeliani)
Se $G$ è abeliano, ogni sottogruppo è normale. Dunque ogni campo intermedio di $L/K$ è di Galois su $K$, e il suo gruppo è un quoziente di $G$. Ciò vale per $\mathbb{Q}(\sqrt 2, \sqrt 3)$ con $G = V_4$, per i campi finiti con $G$ ciclico e per $\mathbb{Q}(\zeta_7)$ con $G \cong (\mathbb{Z}/7)^\times$. Per esempio $\operatorname{Gal}(\mathbb{Q}(\sqrt{-7})/\mathbb{Q}) \cong (\mathbb{Z}/7)^\times/\{1, 2, 4\}$, di ordine 2.
:::

## Intersezioni e campi composti

La corrispondenza inverte l'inclusione, quindi scambia tra loro le due operazioni di un reticolo. Per i campi intermedi $E_1, E_2$ il campo più grande contenuto in entrambi è $E_1 \cap E_2$, e il campo più piccolo che li contiene entrambi è il composto $E_1E_2$ (@def:fext-compositum). Per i sottogruppi le operazioni sono $H_1 \cap H_2$ e $\langle H_1, H_2\rangle$, il sottogruppo generato da entrambi. Ponendo $H_i = \operatorname{Gal}(L/E_i)$,
$$ \operatorname{Gal}(L/E_1E_2) = H_1 \cap H_2, \qquad \operatorname{Gal}(L/E_1 \cap E_2) = \langle H_1, H_2\rangle . $$
Per la prima: un automorfismo fissa $E_1E_2$ esattamente quando fissa $E_1$ ed $E_2$, poiché $E_1E_2$ è generato dai due. Per la seconda: $E_1 \cap E_2$ è il campo più grande contenuto in entrambi. Per il punto 1 corrisponde al sottogruppo più piccolo che contiene entrambi gli $H_i$.

Per esempio, in $\mathbb{Q}(\theta, \omega)$ i campi $\mathbb{Q}(\theta)$ e $\mathbb{Q}(\omega)$ hanno per gruppi $\langle\kappa\rangle$ e $\langle\rho\rangle$. Questi si intersecano in $\{1\}$ e generano $S_3$, quindi $\mathbb{Q}(\theta)\mathbb{Q}(\omega) = L$ e $\mathbb{Q}(\theta) \cap \mathbb{Q}(\omega) = \mathbb{Q}$.

::: pitfall pit:ftgt-needs-galois (La corrispondenza richiede un'estensione di Galois)
Per un'estensione che non è di Galois, le due applicazioni non sono biiezioni inverse. $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ ha due campi intermedi, $\mathbb{Q}$ e $\mathbb{Q}(\sqrt[3]{2})$, ma il suo gruppo è banale, con un solo sottogruppo. Il rimedio è passare alla chiusura normale, qui $\mathbb{Q}(\sqrt[3]{2}, \omega)$. I sottocampi di $\mathbb{Q}(\sqrt[3]{2})$ corrispondono allora ai sottogruppi che contengono $\langle\kappa\rangle$.
:::

::: check chk:ftgt-fundamental
1. Un'estensione di Galois ha gruppo $S_3$. Quanti campi intermedi ha, e quanti sono di Galois sul campo base?
2. Sia $L/K$ di Galois di grado 12 ed $E$ un campo intermedio di grado 3 su $K$. Quanto vale $\lvert\operatorname{Gal}(L/E)\rvert$?
3. In $\mathbb{Q}(\sqrt 2, \sqrt 3)$ calcola $\mathbb{Q}(\sqrt 2) \cap \mathbb{Q}(\sqrt 6)$ e $\mathbb{Q}(\sqrt 2)\mathbb{Q}(\sqrt 6)$ usando i sottogruppi.
:::
