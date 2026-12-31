---
title: Fasci di moduli
source: content/G13-schemes/08-quasi-coherent-sheaves/02-qcoh-modules.md
source_hash: "2ffa86e8"
translator: agent
reviewed_by: ""
---

## Moduli sul fascio strutturale

::: definition def:qcoh-module (Fascio di moduli)
Sia $X$ uno spazio anellato. Un **fascio di moduli** su $X$, oppure un $\mathcal{O}_X$-*modulo*, è un fascio $\mathcal{F}$ di gruppi abeliani dotato della struttura di $\mathcal{O}_X(U)$-modulo su $\mathcal{F}(U)$ per ogni aperto $U$, tale che
$$ (as)|_V = a|_V \, s|_V \qquad \text{per } V \subseteq U,\ a \in \mathcal{O}_X(U),\ s \in \mathcal{F}(U) . $$
Un *morfismo* $\varphi : \mathcal{F} \to \mathcal{G}$ di $\mathcal{O}_X$-moduli è un morfismo di fasci tale che ogni $\varphi_U$ è $\mathcal{O}_X(U)$-lineare. Un $\mathcal{O}_X$-*sottomodulo* di $\mathcal{F}$ è un sottofascio $\mathcal{F}'$ tale che ogni $\mathcal{F}'(U)$ è un sottomodulo di $\mathcal{F}(U)$.
:::

::: lean def:qcoh-module
:::

Il fascio strutturale $\mathcal{O}_X$ è un $\mathcal{O}_X$-modulo. La spiga $\mathcal{F}_x$ è un modulo su $\mathcal{O}_{X, x}$, con $a_x s_x = (as)_x$. Scrivi $\mathcal{F}|_U$ per la restrizione a un aperto $U$. È un modulo su $\mathcal{O}_U = \mathcal{O}_X|_U$.

Quali costruzioni sui fasci di gruppi abeliani danno $\mathcal{O}_X$-moduli? Il nucleo di un morfismo $\varphi$ è $U \mapsto \ker \varphi_U$, ed è un sottomodulo. Per il conucleo e l'immagine serve la fascificazione di un prefascio $\mathcal{P}$ di $\mathcal{O}_X$-moduli. Una sezione della fascificazione su $U$ è una famiglia di germi $(p_x)_{x \in U}$ che localmente proviene da sezioni di $\mathcal{P}$ (@thm:shv-sheafification). Se $a \in \mathcal{O}_X(U)$, allora $(a_x p_x)_x$ è di nuovo una famiglia di questo tipo. Quindi la fascificazione è un $\mathcal{O}_X$-modulo, e ogni morfismo da $\mathcal{P}$ a un $\mathcal{O}_X$-modulo si fattorizza attraverso di esso mediante un'applicazione lineare.

::: proposition prop:qcoh-abelian (Nuclei, conuclei, successioni esatte)
Sia $X$ uno spazio anellato. Il nucleo, l'immagine e il conucleo di un morfismo di $\mathcal{O}_X$-moduli, presi come fasci di gruppi abeliani, sono $\mathcal{O}_X$-moduli. Gli $\mathcal{O}_X$-moduli formano una categoria abeliana. Una successione di $\mathcal{O}_X$-moduli è esatta esattamente quando le successioni delle spighe in tutti i punti sono esatte.
:::

::: proof
Abbiamo visto la prima affermazione. Le proprietà universali del nucleo e del conucleo valgono per le applicazioni lineari, poiché le applicazioni che esse forniscono sono lineari. Un morfismo che è un isomorfismo di fasci di gruppi abeliani ha un inverso lineare. Quindi gli assiomi di una [[abelian-category|categoria abeliana]] seguono da quelli dei fasci di gruppi abeliani, e lo stesso vale per il criterio sulle spighe (@thm:shv-abelian).
:::

::: lean prop:qcoh-abelian
:::

La *somma diretta* $\bigoplus_i \mathcal{F}_i$ è la fascificazione di $U \mapsto \bigoplus_i \mathcal{F}_i(U)$. Per un numero finito di addendi questo prefascio è già un fascio. Le sue spighe sono le somme dirette delle spighe, e un morfismo da esso è una famiglia di morfismi $\mathcal{F}_i \to \mathcal{G}$.

Una sezione $s \in \Gamma(X, \mathcal{F})$ equivale a un morfismo $\mathcal{O}_X \to \mathcal{F}$, mediante $a \mapsto as$. Quindi una famiglia $(s_i)_{i \in I}$ di sezioni equivale a un morfismo da $\mathcal{O}_X^{(I)}$, la somma diretta di copie di $\mathcal{O}_X$. Le sezioni *generano* $\mathcal{F}$ se questo morfismo è suriettivo, cioè se i germi delle $s_i$ generano ogni spiga $\mathcal{F}_x$.

## Prodotti tensoriali e fascio di omomorfismi

::: definition def:qcoh-tensor (Prodotto tensoriale e fascio di omomorfismi) {lean="none: the definition is left to a later pass, with the results that use it"}
Siano $\mathcal{F}$ e $\mathcal{G}$ due $\mathcal{O}_X$-moduli.

1. Il **prodotto tensoriale di fasci di moduli** $\mathcal{F} \otimes_{\mathcal{O}_X} \mathcal{G}$ è la fascificazione del prefascio $U \mapsto \mathcal{F}(U) \otimes_{\mathcal{O}_X(U)} \mathcal{G}(U)$.
2. Il **fascio di omomorfismi** $\mathcal{H}om_{\mathcal{O}_X}(\mathcal{F}, \mathcal{G})$ ha come sezioni su $U$ i morfismi $\mathcal{F}|_U \to \mathcal{G}|_U$ di $\mathcal{O}_U$-moduli, con la restrizione usuale.
:::

La seconda regola è già un fascio, perché i morfismi si incollano (@lem:lrs-glue-maps). Non è $U \mapsto \operatorname{Hom}(\mathcal{F}(U), \mathcal{G}(U))$: un'applicazione lineare $\mathcal{F}(U) \to \mathcal{G}(U)$ non dice nulla sugli aperti più piccoli, quindi questa regola non ha applicazioni di restrizione.

La prima regola richiede la fascificazione. Nella @sec:qcoh-proj incontriamo due fasci su $\mathbb{P}^1$ tali che uno di essi ha solo la sezione $0$, ma il prodotto tensoriale è $\mathcal{O}$ (@ex:qcoh-minus-one). Le spighe sono come ci si aspetta:
$$ (\mathcal{F} \otimes_{\mathcal{O}_X} \mathcal{G})_x \cong \mathcal{F}_x \otimes_{\mathcal{O}_{X,x}} \mathcal{G}_x . $$ {#eq:qcoh-tensor-stalk}
Infatti la fascificazione non cambia le spighe. I germi $s_x \otimes t_x \mapsto (s \otimes t)_x$ danno un'applicazione da destra a sinistra, e il prefascio dà un'applicazione da sinistra a destra. Sono inverse l'una dell'altra. La proprietà universale è quella dei moduli: un morfismo $\mathcal{F} \otimes \mathcal{G} \to \mathcal{H}$ equivale a una famiglia di applicazioni bilineari $\mathcal{F}(U) \times \mathcal{G}(U) \to \mathcal{H}(U)$ che commutano con la restrizione. La restrizione a un aperto commuta con entrambe le costruzioni.

## Fasci localmente liberi

::: definition def:qcoh-locally-free (Fascio localmente libero) {lean="none: the definition is left to a later pass, with the results that use it"}
Un $\mathcal{O}_X$-modulo è *libero* se è isomorfo a $\mathcal{O}_X^{(I)}$ per un insieme $I$. È un **fascio localmente libero** se $X$ ha un ricoprimento aperto con insiemi $U$ tali che ogni $\mathcal{F}|_U$ è libero. È *localmente libero di rango* $r$ se ogni $\mathcal{F}|_U$ è isomorfo a $\mathcal{O}_U^r$ per gli insiemi $U$ di un ricoprimento aperto.
:::

I fasci $\mathcal{O}(d)$ sullo spazio proiettivo sono localmente liberi di rango $1$ (@sec:qcoh-proj). Per i moduli localmente liberi di A7 vedi la @prop:qcoh-free-modules.

## Cambio dello spazio

Sia $f : X \to Y$ un morfismo di spazi anellati, con l'omomorfismo $f^\flat : \mathcal{O}_Y \to f_\ast \mathcal{O}_X$. Se $\mathcal{F}$ è un $\mathcal{O}_X$-modulo, allora l'immagine diretta $f_\ast \mathcal{F}$ è un $\mathcal{O}_Y$-modulo: una funzione $b \in \mathcal{O}_Y(V)$ agisce su $\mathcal{F}(f^{-1}(V))$ con $f^\flat(b)$.

Nell'altra direzione, la controimmagine $f^{-1}\mathcal{G}$ di un $\mathcal{O}_Y$-modulo è solo un modulo sul fascio di anelli $f^{-1}\mathcal{O}_Y$. L'omomorfismo $f^{-1}\mathcal{O}_Y \to \mathcal{O}_X$ associato a $f^\flat$ ci permette di estendere gli scalari.

::: definition def:qcoh-pullback (Pullback)
Il **pullback di un fascio di moduli** $\mathcal{G}$ su $Y$ mediante $f : X \to Y$ è l'$\mathcal{O}_X$-modulo $f^\ast \mathcal{G} = \mathcal{O}_X \otimes_{f^{-1}\mathcal{O}_Y} f^{-1}\mathcal{G}$.
:::

::: lean def:qcoh-pullback
:::

Per l'@eq:lrs-pullback-stalk e l'@eq:qcoh-tensor-stalk, le sue spighe sono
$$ (f^\ast \mathcal{G})_x = \mathcal{O}_{X, x} \otimes_{\mathcal{O}_{Y, f(x)}} \mathcal{G}_{f(x)} . $$ {#eq:qcoh-pullback-stalk}
Per l'inclusione di un aperto $U$ il pullback è la restrizione $\mathcal{G}|_U$. Una sezione $t$ di $\mathcal{G}$ su $V$ dà la sezione $f^\ast t = 1 \otimes t$ di $f^\ast \mathcal{G}$ su $f^{-1}(V)$.

::: proposition prop:qcoh-adjunction (Pullback e immagine diretta)
Sia $f : X \to Y$ un morfismo di spazi anellati, $\mathcal{F}$ un $\mathcal{O}_X$-modulo e $\mathcal{G}$ un $\mathcal{O}_Y$-modulo. Esiste una biiezione, naturale in $\mathcal{F}$ e $\mathcal{G}$,
$$ \operatorname{Hom}_{\mathcal{O}_X}(f^\ast \mathcal{G}, \mathcal{F}) \cong \operatorname{Hom}_{\mathcal{O}_Y}(\mathcal{G}, f_\ast \mathcal{F}) . $$ {#eq:qcoh-adjunction}
Essa manda $\varphi$ nel morfismo $t \mapsto \varphi(f^\ast t)$.
:::

::: proof
Per i fasci di gruppi abeliani, il @thm:shv-image-adjunction dà una biiezione naturale tra i morfismi $\psi : \mathcal{G} \to f_\ast \mathcal{F}$ e i morfismi $\varphi_0 : f^{-1}\mathcal{G} \to \mathcal{F}$. Sui germi è $\varphi_0(t_{f(x)}) = \psi(t)_x$ per $x \in X$. Ora $\psi$ è $\mathcal{O}_Y$-lineare quando $\psi(bt) = f^\flat(b)\psi(t)$ per tutte le sezioni $b, t$. Due sezioni di $\mathcal{F}$ sono uguali quando lo sono i loro germi. Quindi la condizione dice che $\varphi_0(b_{f(x)} t_{f(x)}) = f^\flat(b)_x\, \varphi_0(t_{f(x)})$ per ogni $x$, cioè $\varphi_0$ è lineare su $f^{-1}\mathcal{O}_Y$. Per la proprietà universale del prodotto tensoriale, un $\varphi_0$ di questo tipo equivale a un'applicazione $\mathcal{O}_X$-lineare $\varphi : f^\ast\mathcal{G} \to \mathcal{F}$, con $\varphi(a \otimes t) = a\varphi_0(t)$.
:::

::: lean prop:qcoh-adjunction
:::

::: proposition prop:qcoh-pullback-rules (Regole per il pullback)
Sia $f : X \to Y$ un morfismo di spazi anellati.

1. $f^\ast \mathcal{O}_Y = \mathcal{O}_X$. Il funtore $f^\ast$ conserva i conuclei e le somme dirette.
2. $f^\ast(\mathcal{G} \otimes \mathcal{G}') \cong f^\ast\mathcal{G} \otimes f^\ast\mathcal{G}'$, e $(g \circ f)^\ast \cong f^\ast g^\ast$ per $g : Y \to Z$.
3. Se $\mathcal{G}$ è localmente libero di rango $r$, allora anche $f^\ast\mathcal{G}$ lo è.
:::

::: proof
1. La prima affermazione è $\mathcal{O}_X \otimes_{f^{-1}\mathcal{O}_Y} f^{-1}\mathcal{O}_Y = \mathcal{O}_X$. Per l'@eq:qcoh-adjunction un morfismo da $f^\ast \mathcal{G}$ è un morfismo da $\mathcal{G}$, e le proprietà universali dei conuclei e delle somme dirette riguardano i morfismi da essi.
2. Le applicazioni bilineari $(t, t') \mapsto f^\ast t \otimes f^\ast t'$ danno un morfismo $\mathcal{G} \otimes \mathcal{G}' \to f_\ast(f^\ast\mathcal{G} \otimes f^\ast\mathcal{G}')$, quindi un morfismo da $f^\ast(\mathcal{G} \otimes \mathcal{G}')$. Sulle spighe è l'isomorfismo $B \otimes_A (M \otimes_A M') \cong (B \otimes_A M) \otimes_B (B \otimes_A M')$. Per la seconda affermazione, $(g \circ f)_\ast = g_\ast f_\ast$, e un funtore aggiunto è unico a meno di isomorfismo (@thm:adj-unique).
3. Se $\mathcal{G}|_V \cong \mathcal{O}_V^r$, allora il pullback è $\mathcal{O}^r$ su $f^{-1}(V)$ per la parte 1.
:::

::: lean prop:qcoh-pullback-rules
:::

Il pullback non conserva i nuclei, perché il prodotto tensoriale di moduli non li conserva. L'immagine diretta conserva i nuclei ma non i conuclei (@prop:lrs-exact, @ex:lrs-not-exact).

::: check chk:qcoh-modules
1. Sia $s$ una sezione di un $\mathcal{O}_X$-modulo $\mathcal{F}$. Dimostra che il morfismo $\mathcal{O}_X \to \mathcal{F}$, $a \mapsto as$, è iniettivo quando $X$ è integro, $\mathcal{F} = \mathcal{O}_X$ e $s \ne 0$.
2. Sia $X$ un punto con anello $A$. Che cos'è un $\mathcal{O}_X$-modulo? Che cosa sono $\otimes$ e $\mathcal{H}om$?
3. Sia $\mathcal{F}$ localmente libero di rango $r$ e $\mathcal{G}$ localmente libero di rango $s$. Dimostra che $\mathcal{F} \otimes \mathcal{G}$ e $\mathcal{H}om(\mathcal{F}, \mathcal{G})$ sono localmente liberi, e trova i ranghi.
4. Sia $i : \{\mathfrak{p}\} \to \operatorname{Spec}\mathbb{Z}$ l'inclusione del punto $(5)$, come morfismo da $\operatorname{Spec}\mathbb{F}_5$. Calcola $i^\ast$ dell'applicazione $\mathbb{Z}$-lineare $5 : \mathcal{O} \to \mathcal{O}$. $i^\ast$ è esatto?
:::
