---
title: Anelli e schemi affini
source: content/G13-schemes/02-spectrum-of-a-ring/04-aff-duality.md
source_hash: "363d7feb"
translator: agent
reviewed_by: ""
---

## Una funzione è un'applicazione nella retta

In G7 un morfismo da una varietà $X$ a $\mathbb{A}^n$ è la stessa cosa di $n$ funzioni regolari su $X$ (@prop:mrat-to-affine). Cerchiamo lo stesso enunciato per gli schemi affini. Un omomorfismo $\varphi : A \to B$ dà l'applicazione continua $\mathfrak{q} \mapsto \varphi^{-1}(\mathfrak{q})$ da $\operatorname{Spec} B$ a $\operatorname{Spec} A$ (@prop:prsp-functorial). Prima consideriamo un caso.

::: example ex:aff-squaring (L'applicazione quadrato)
Sia $\varphi : \mathbb{C}[t] \to \mathbb{C}[x]$ l'omomorfismo di $\mathbb{C}$-algebre con $\varphi(t) = x^2$. Un polinomio $g(t)$ va in $g(x^2)$. Il primo $(x - a)$ va in $\{ g : g(a^2) = 0 \} = (t - a^2)$. Quindi sui punti chiusi l'applicazione è $a \mapsto a^2$, e il pullback di una funzione $g$ è $g(x^2)$, la sua composizione con l'applicazione quadrato. Il punto generico va nel punto generico, poiché $\varphi$ è iniettivo.
:::

Nella direzione inversa ogni freccia di anelli dà una freccia di spazi (@fig:aff-duality).

::: figure fig:aff-duality {fig=g13-aff-duality width=0.95}
A sinistra: un quadrato di anelli e omomorfismi. A destra: il quadrato dei loro spettri, con tutte le frecce invertite. La classe di $i$ in $\mathbb{F}_5 \times \mathbb{F}_5$ è $(2, 3)$. I due punti di $\operatorname{Spec}(\mathbb{F}_5 \times \mathbb{F}_5)$ vanno nei due punti di $\operatorname{Spec}\mathbb{Z}[i]$ sopra $(5)$.
:::

## Applicazioni verso uno schema affine

::: theorem thm:aff-adjunction (Applicazioni verso uno schema affine)
Sia $A$ un anello e $X$ uno spazio localmente anellato. L'applicazione
$$ \operatorname{Hom}(X, \operatorname{Spec} A) \to \operatorname{Hom}(A, \Gamma(X, \mathcal{O}_X)) , \qquad f \mapsto f^\flat_{\operatorname{Spec} A} $$ {#eq:aff-adjunction}
dai morfismi di spazi localmente anellati agli omomorfismi di anelli è una biiezione. Il morfismo $f$ che corrisponde a $\varphi : A \to \Gamma(X, \mathcal{O}_X)$ è dato sui punti da
$$ \mathfrak{p}_{f(x)} = \{ a \in A : \varphi(a)(x) = 0 \} . $$ {#eq:aff-point-map}
:::

::: proof
Scrivi $Y = \operatorname{Spec} A$. Mostriamo prima che $\varphi$ determina $f$, e poi costruiamo $f$.

*Unicità.* Sia $f : X \to Y$ un morfismo di spazi localmente anellati con $f^\flat_Y = \varphi$. Sia $x \in X$ e $a \in A$. Per la @prop:lrs-vanish, $a$ ha valore $0$ in $f(x)$ esattamente quando $\varphi(a) = f^\flat(a)$ ha valore $0$ in $x$. Questa è l'@eq:aff-point-map, e determina il punto $f(x)$. Qui abbiamo usato che gli omomorfismi $\mathcal{O}_{Y,f(x)} \to \mathcal{O}_{X,x}$ sono locali.

Anche gli omomorfismi $f^\flat$ sugli aperti principali sono determinati. La restrizione di $\varphi(a)$ a $f^{-1}(D(a))$ è un'unità, perché $a$ è un'unità in $A_a$. Il quadrato
$$ \begin{array}{ccc} A & \xrightarrow{\ \varphi\ } & \Gamma(X, \mathcal{O}_X) \\ \downarrow & & \downarrow \\ A_a & \xrightarrow{\ f^\flat\ } & \mathcal{O}_X(f^{-1}(D(a))) \end{array} $$ {#eq:aff-square}
commuta. Per la proprietà universale (@thm:lclz-universal) l'omomorfismo inferiore è l'unico che lo rende commutativo. Un morfismo di fasci è determinato dai suoi valori su una base, poiché ogni sezione si ottiene incollando le sue restrizioni agli aperti principali. Quindi $\varphi$ determina $f^\flat$.

*L'applicazione sui punti.* Sia dato $\varphi$. Per $x \in X$ sia $\varphi_x : A \to \mathcal{O}_{X,x}$ la composizione di $\varphi$ con l'applicazione nella spiga. L'anello $\mathcal{O}_{X,x}$ è locale, quindi ha l'ideale primo $\mathfrak{m}_x$, e $\varphi_x^{-1}(\mathfrak{m}_x)$ è un ideale primo di $A$. Sia $f(x)$ questo punto di $Y$. Questa è la regola @eq:aff-point-map. Per $a \in A$ abbiamo
$$ f^{-1}(D(a)) = \{ x \in X : \varphi(a)(x) \ne 0 \} = X_{\varphi(a)} , $$ {#eq:aff-preimage}
e questo insieme è aperto per la @prop:lrs-invertible. Gli insiemi $D(a)$ formano una base, quindi $f$ è continua.

*L'applicazione di fasci.* Per la stessa proposizione $\varphi(a)$ è un'unità su $X_{\varphi(a)}$. Esiste quindi un unico omomorfismo
$$ A_a \to \mathcal{O}_X(X_{\varphi(a)}) , \qquad b/a^n \mapsto \varphi(b) \varphi(a)^{-n} , $$ {#eq:aff-sheaf-map}
che rende commutativo il quadrato @eq:aff-square. Sia $D(b) \subseteq D(a)$. Entrambi i modi di passare da $A_a$ a $\mathcal{O}_X(X_{\varphi(b)})$, restringendo all'inizio o alla fine, sono omomorfismi che rispettano gli omomorfismi da $A$. Esiste un solo omomorfismo di questo tipo, quindi coincidono. Lo stesso ragionamento mostra che l'omomorfismo dipende solo dall'insieme $D(a)$. Gli omomorfismi @eq:aff-sheaf-map commutano quindi con le restrizioni. Per la parte 3 del @thm:lrs-basis si estendono a un unico morfismo di fasci di anelli $f^\flat : \mathcal{O}_Y \to f_\ast\mathcal{O}_X$. Per $a = 1$ ottieni $f^\flat_Y = \varphi$.

*Le spighe.* Sia $x \in X$ e $\mathfrak{p} = \mathfrak{p}_{f(x)} = \varphi_x^{-1}(\mathfrak{m}_x)$. Per l'@eq:aff-sheaf-map l'omomorfismo sulle spighe è
$$ A_{\mathfrak{p}} \to \mathcal{O}_{X,x} , \qquad b/s \mapsto \varphi_x(b) \varphi_x(s)^{-1} . $$
Per $s \notin \mathfrak{p}$ il germe $\varphi_x(s)$ non sta in $\mathfrak{m}_x$, quindi è un'unità. Per $b \in \mathfrak{p}$ il germe $\varphi_x(b)$ sta in $\mathfrak{m}_x$. Quindi $\mathfrak{p}A_{\mathfrak{p}}$ va in $\mathfrak{m}_x$, e l'omomorfismo è locale. Perciò $f$ è un morfismo di spazi localmente anellati.
:::

::: lean thm:aff-adjunction
:::

Gli anelli locali sono usati in due punti. Il fatto che $\mathcal{O}_{X,x}$ sia un anello locale ci dà un ideale primo, e quindi un punto $f(x)$. Il fatto che un morfismo sia locale sulle spighe impone a $f(x)$ di essere questo punto. Senza la seconda condizione il teorema è falso.

::: pitfall pit:aff-not-local (Morfismi di spazi anellati che nessun omomorfismo dà)
Sia $R$ un anello di valutazione discreta con campo delle frazioni $K$. Lo spazio $\operatorname{Spec} R$ ha il punto chiuso $s$ dell'ideale massimale e il punto generico $\eta$, con le spighe $R$ e $K$. È lo spazio con due punti dell'@ex:lrs-not-local. Esistono due morfismi di spazi anellati da $\operatorname{Spec} K$ a $\operatorname{Spec} R$ che danno l'inclusione $R \to K$ sulle funzioni globali. Uno manda in $\eta$ e l'altro in $s$. Per l'@eq:aff-point-map solo il primo è un morfismo di spazi localmente anellati, poiché il nucleo di $R \to K$ è $(0)$.
:::

La biiezione @eq:aff-adjunction rispetta la composizione. Per un morfismo $h : X' \to X$ si ha $(f \circ h)^\flat = h^\flat \circ f^\flat$ sulle funzioni globali, e per un omomorfismo $\psi : A' \to A$ la composizione di $X \to \operatorname{Spec} A$ con $\operatorname{Spec} A \to \operatorname{Spec} A'$ corrisponde a $\varphi \circ \psi$. Quindi $\Gamma$ e $\operatorname{Spec}$ sono funtori aggiunti. Nell'@exr:aff-unit-counit trovi l'unità e la counità.

## La dualità

::: corollary cor:aff-duality (Gli schemi affini sono duali degli anelli)
1. Per anelli $A$ e $B$ i morfismi $\operatorname{Spec} B \to \operatorname{Spec} A$ di spazi localmente anellati sono in biiezione con gli omomorfismi di anelli $A \to B$. Il morfismo di $\varphi$ manda $\mathfrak{q}$ in $\varphi^{-1}(\mathfrak{q})$, su $D(a)$ dà il pullback delle funzioni con $A_a \to B_{\varphi(a)}$, e sulle spighe è $A_{\varphi^{-1}(\mathfrak{q})} \to B_{\mathfrak{q}}$.
2. $\operatorname{Spec}$ è una [[equivalence-of-categories|dualità]] tra la categoria degli anelli commutativi e la categoria degli schemi affini. La sua inversa è $X \mapsto \Gamma(X, \mathcal{O}_X)$.
:::

::: proof
1. Prendi $X = \operatorname{Spec} B$ nel @thm:aff-adjunction, con $\Gamma(X, \mathcal{O}_X) = B$. L'elemento $\varphi(a) \in B$ ha valore $0$ in $\mathfrak{q}$ esattamente quando $\varphi(a) \in \mathfrak{q}$. Quindi l'@eq:aff-point-map dice $\mathfrak{p}_{f(\mathfrak{q})} = \varphi^{-1}(\mathfrak{q})$, e le altre due affermazioni sono l'@eq:aff-sheaf-map e la formula sulle spighe.
2. Il funtore $\operatorname{Spec}$ manda $\varphi$ nel morfismo della parte 1, e inverte la direzione. Per la parte 1 è pienamente fedele. Per definizione ogni schema affine è isomorfo a un qualche $\operatorname{Spec} A$. Quindi è una dualità per il @thm:eqv-criterion (@def:eqv-dual). Per uno schema affine $X \cong \operatorname{Spec} A$ l'anello $\Gamma(X, \mathcal{O}_X)$ è isomorfo ad $A$, e $f \mapsto f^\flat$ è l'inversa sui morfismi.
:::

::: lean cor:aff-duality
:::

::: corollary cor:aff-canonical-map (L'applicazione canonica verso uno schema affine)
Sia $X$ uno spazio localmente anellato e $B = \Gamma(X, \mathcal{O}_X)$. L'identità di $B$ dà un morfismo $u_X : X \to \operatorname{Spec} B$. Lo spazio $X$ è uno schema affine esattamente quando $u_X$ è un isomorfismo. Inoltre, $\operatorname{Spec}\mathbb{Z}$ riceve esattamente un morfismo da ogni spazio localmente anellato, e $\operatorname{Spec} 0 = \varnothing$ ha esattamente un morfismo in ogni spazio localmente anellato.
:::

::: proof
Se $u_X$ è un isomorfismo, allora $X$ è affine per definizione. Viceversa, sia $g : X \to \operatorname{Spec} A$ un isomorfismo. Allora $\varphi = g^\flat : A \to B$ è un isomorfismo di anelli, e dà un isomorfismo $h : \operatorname{Spec} B \to \operatorname{Spec} A$. La composizione $h \circ u_X$ corrisponde a $\varphi$, come $g$. Quindi $h \circ u_X = g$ e $u_X = h^{-1} \circ g$ è un isomorfismo.

Da $\mathbb{Z}$ esiste esattamente un omomorfismo in ogni anello, quindi esiste un morfismo $X \to \operatorname{Spec}\mathbb{Z}$. Lo spazio vuoto ha esattamente un'applicazione continua in ogni spazio $Y$, e $f^\flat$ ha come codominio solo l'anello nullo.
:::

::: lean cor:aff-canonical-map
:::

Quindi ogni spazio localmente anellato sta sopra $\operatorname{Spec}\mathbb{Z}$ in un solo modo. Un punto $x$ va nel primo $(p)$ con $p = \operatorname{char}\kappa(x)$, oppure in $(0)$ se la caratteristica è $0$. Per $\operatorname{Spec}\mathbb{Z}[x]$ queste sono le fibre nella @fig:aff-zx.

::: example ex:aff-line-maps (Applicazioni verso una retta e verso una curva)
Sia $X$ uno spazio localmente anellato.

1. Un omomorfismo $\mathbb{Z}[t] \to B$ è determinato dall'immagine di $t$, che può essere qualunque elemento. Quindi i morfismi $X \to \operatorname{Spec}\mathbb{Z}[t]$ sono le funzioni globali su $X$.
2. I morfismi da $X$ a $\operatorname{Spec}\mathbb{Z}[x, y]/(x^2 + y^2 - 1)$ sono le coppie $(a, b)$ di funzioni su $X$ con $a^2 + b^2 = 1$. Per $X = \operatorname{Spec}\mathbb{Q}$ una di queste è $(3/5, 4/5)$.
:::

::: check chk:aff-duality
1. Quanti morfismi ci sono da $\operatorname{Spec}\mathbb{F}_5$ a $\operatorname{Spec}\mathbb{Z}[i]$? Quanti da $\operatorname{Spec}\mathbb{F}_3$?
2. Descrivi i morfismi da uno spazio localmente anellato $X$ a $\operatorname{Spec}\mathbb{Z}[t, t^{-1}]$ mediante funzioni su $X$.
3. L'omomorfismo $\mathbb{Z} \to \mathbb{Q}$ dà un morfismo $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$. Qual è la sua immagine? L'immagine è aperta o chiusa?
4. Esiste un morfismo da $\operatorname{Spec}\mathbb{F}_2$ a $\operatorname{Spec}\mathbb{Q}$? Ne esiste uno da $\operatorname{Spec} 0$?
:::
