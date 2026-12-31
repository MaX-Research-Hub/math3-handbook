---
title: Trasporto di fasci lungo un'applicazione
source: content/G13-schemes/01-locally-ringed-spaces/04-lrs-images.md
source_hash: "9cad64f0"
translator: agent
reviewed_by: ""
---

## Immagine diretta e controimmagine

Sia $f : X \to Y$ continua. L'immagine diretta (@def:shv-images) di un fascio $\mathcal{F}$ su $X$ è il fascio $f_\ast \mathcal{F}$ su $Y$ definito da
$$ (f_\ast \mathcal{F})(V) = \mathcal{F}(f^{-1}(V)) . $$
La controimmagine $f^{-1}\mathcal{G}$ di un fascio $\mathcal{G}$ su $Y$ è il fascio associato del prefascio $U \mapsto \operatorname{colim}_{V \supseteq f(U)} \mathcal{G}(V)$. L'immagine diretta conserva la struttura di gruppo abeliano o di anello. Anche la controimmagine la conserva, poiché i colimiti filtrati e la fascificazione lo fanno.

L'immagine diretta è facile sulle sezioni e la controimmagine è facile sulle spighe: per l'@eq:shv-inverse-stalk esiste un isomorfismo, naturale in $\mathcal{G}$,
$$ (f^{-1}\mathcal{G})_x \cong \mathcal{G}_{f(x)} \quad \text{per } x \in X . $$ {#eq:lrs-pullback-stalk}
La controimmagine trasporta una copia della spiga nel punto immagine (@fig:lrs-stalks).

::: figure fig:lrs-stalks {fig=g13-lrs-stalks width=0.9}
L'applicazione $f(x) = x^2$ dalla retta $X$ alla retta $Y$. La spiga di $f^{-1}\mathcal{G}$ in $x$ e in $-x$ è la spiga di $\mathcal{G}$ in $x^2$. Nella direzione opposta, una sezione di $f_\ast\mathcal{F}$ sull'intervallo $V$ è una sezione di $\mathcal{F}$ sui due intervalli di $f^{-1}(V)$.
:::

I due funtori sono aggiunti (@thm:shv-image-adjunction): un morfismo $\beta : \mathcal{G} \to f_\ast\mathcal{F}$ su $Y$ coincide con un morfismo $f^{-1}\mathcal{G} \to \mathcal{F}$ su $X$. Sulle spighe otteniamo l'applicazione seguente. Sia $x \in X$ e sia $t \in \mathcal{G}(V)$ con $f(x) \in V$. La sezione $\beta(t)$ sta in $\mathcal{F}(f^{-1}(V))$ e $x \in f^{-1}(V)$. Poni
$$ \beta_x : \mathcal{G}_{f(x)} \to \mathcal{F}_x , \qquad \beta_x(t_{f(x)}) = \beta(t)_x . $$ {#eq:lrs-stalk-map}
Se due sezioni coincidono su un aperto $V'$ intorno a $f(x)$, le loro immagini coincidono su $f^{-1}(V')$, quindi $\beta_x$ è ben definita. Le applicazioni $\beta_x$ determinano tutti i germi delle sezioni $\beta(t)$, e quindi determinano $\beta$.

## Esempi di immagini dirette

::: example ex:lrs-skyscraper (Il fascio a grattacielo come immagine diretta)
Sia $i : \{x\} \to X$ l'inclusione di un punto. Un gruppo abeliano $A$ è un fascio su $\{x\}$, e $(i_\ast A)(U)$ vale $A$ se $x \in U$ e $0$ se $x \notin U$. Questo è il fascio a grattacielo della @def:shv-skyscraper. La sua spiga in $y$ è $A$ se ogni intorno aperto di $y$ contiene $x$, cioè se $y$ appartiene alla chiusura di $\{x\}$. Altrimenti è $0$. Se $\{x\}$ è chiuso, la spiga è $A$ in $x$ e $0$ altrove. Se $x$ non è chiuso, il nome è fuorviante: sullo spazio $\{s, \eta\}$ dell'@ex:lrs-two-point, il fascio a grattacielo in $\eta$ ha spiga $A$ in entrambi i punti.
:::

::: example ex:lrs-square-map (Due fogli, un foglio, nessun foglio)
Sia $f : \mathbb{R} \to \mathbb{R}$, $f(x) = x^2$. Determiniamo le spighe di $f_\ast\underline{\mathbb{Z}}$ in $y$ con piccoli intervalli $V$ intorno a $y$.

- Per $y > 0$ la controimmagine di $V$ è composta da due intervalli, quindi la spiga è $\mathbb{Z}^2$.
- Per $y = 0$ la controimmagine di $(-r^2, r^2)$ è l'intervallo $(-r, r)$, quindi la spiga è $\mathbb{Z}$.
- Per $y < 0$ la controimmagine è vuota, quindi la spiga è $0$.

Il numero di copie di $\mathbb{Z}$ salta in $y = 0$, dove due punti si incontrano. Nell'@ex:lrs-parabola un anello conservava il numero $2$ in questo punto.
:::

## Esattezza

::: proposition prop:lrs-exact (Immagini e successioni esatte) {lean="none: the proof is long and is left to a later pass"}
Sia $f : X \to Y$ continua.

1. Il funtore $f^{-1}$ è esatto sui fasci di gruppi abeliani: trasforma una successione esatta di fasci su $Y$ in una successione esatta su $X$.
2. Il funtore $f_\ast$ è esatto a sinistra: se $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}''$ è esatta su $X$, allora $0 \to f_\ast\mathcal{F}' \to f_\ast\mathcal{F} \to f_\ast\mathcal{F}''$ è esatta su $Y$. In particolare $\Gamma(X, -)$ è esatto a sinistra.
3. Se $f$ è un omeomorfismo da $X$ a un sottoinsieme chiuso di $Y$, allora $f_\ast$ è esatto. La spiga di $f_\ast\mathcal{F}$ è $\mathcal{F}_x$ in $f(x)$ ed è $0$ nei punti esterni a $f(X)$.
:::

::: proof
Una successione di fasci di gruppi abeliani è esatta esattamente quando lo è su ogni spiga (@thm:shv-abelian).

1. Per l'@eq:lrs-pullback-stalk, la successione delle spighe di $f^{-1}\mathcal{G}' \to f^{-1}\mathcal{G} \to f^{-1}\mathcal{G}''$ in $x$ è $\mathcal{G}'_{f(x)} \to \mathcal{G}_{f(x)} \to \mathcal{G}''_{f(x)}$, che è esatta.
2. Il nucleo di un morfismo di fasci ha come sezioni i nuclei su ogni aperto (@thm:shv-abelian). Quindi l'esattezza di $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}''$ significa che $0 \to \mathcal{F}'(U) \to \mathcal{F}(U) \to \mathcal{F}''(U)$ è esatta per ogni aperto $U \subseteq X$. Gli insiemi $U = f^{-1}(V)$ danno l'affermazione per $f_\ast$. Per $\Gamma(X, -)$ basta prendere come $Y$ un punto.
3. Possiamo supporre che $X$ sia un sottoinsieme chiuso di $Y$. Se $y \notin X$, allora $V = Y \setminus X$ è un intorno aperto di $y$ con $f_\ast\mathcal{F}(V) = \mathcal{F}(\varnothing) = 0$. Quindi la spiga in $y$ è $0$. Se $y \in X$, gli intorni aperti di $y$ in $X$ sono gli insiemi $V \cap X$ con $V$ aperto intorno a $y$ in $Y$, e $f_\ast\mathcal{F}(V) = \mathcal{F}(V \cap X)$. Quindi la spiga è $\mathcal{F}_y$. Quindi una successione esatta resta esatta su ogni spiga.
:::

::: example ex:lrs-not-exact (Un'immagine diretta non esatta)
Sia $X = \mathbb{C} \setminus \{0\}$ e sia $f$ l'applicazione da $X$ a un punto. Allora $f_\ast\mathcal{F}$ è il gruppo $\Gamma(X, \mathcal{F})$. Per la @prop:shv-exponential, la successione
$$ 0 \to \underline{2 \pi i \mathbb{Z}} \to C(-, \mathbb{C}) \to C(-, \mathbb{C}^\times) \to 0 $$
con l'applicazione $g \mapsto \exp \circ g$ è esatta su $X$. Dopo aver applicato $f_\ast$, l'ultima applicazione non è più suriettiva, poiché la funzione $z$ non ha un logaritmo continuo su $X$.
:::

L'@exr:lrs-flasque dà una condizione su $\mathcal{F}'$ affinché l'ultima applicazione resti suriettiva.

::: check chk:lrs-images
1. Sia $j : U \to X$ l'inclusione di un aperto. Quali sono le spighe di $j^{-1}\mathcal{F}$? Qual è la spiga di $j_\ast\underline{\mathbb{Z}}$ in $0$ per $U = \mathbb{R} \setminus \{0\}$ in $X = \mathbb{R}$?
2. Sia $f$ l'applicazione costante nel punto chiuso $y \in Y$. Descrivi $f_\ast\mathcal{F}$.
3. Perché la parte 3 della @prop:lrs-exact richiede un sottoinsieme chiuso? Considera l'inclusione di $\{\eta\}$ in $\{s, \eta\}$ e la spiga in $s$.
:::
