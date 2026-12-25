---
title: Categorie abeliane
source: content/F6-category-theory/09-abelian-categories/04-abc-abelian.md
source_hash: "f9700579"
translator: agent
reviewed_by: ""
---

Questa sezione definisce una categoria abeliana: una categoria additiva con nuclei e conuclei in cui ogni monomorfismo è un nucleo e ogni epimorfismo è un conucleo. Ogni morfismo si fattorizza allora attraverso la sua coimmagine e la sua immagine, e il teorema principale afferma che l'applicazione fra le due è un isomorfismo. Questo è il primo teorema di isomorfismo, senza elementi. I gruppi abeliani liberi e i gruppi abeliani topologici danno categorie additive che non sono abeliane.

## La definizione

In $\mathsf{Ab}$ un omomorfismo iniettivo $m \colon A \to B$ è il nucleo dell'applicazione quoziente $B \to B / m(A)$, e un omomorfismo suriettivo $e \colon A \to C$ è il conucleo dell'inclusione del suo nucleo. In $\mathsf{Grp}$ il primo enunciato non vale: l'inclusione di un sottogruppo non normale è un monomorfismo, ma non è il nucleo di alcun omomorfismo.

::: definition def:abc-abelian (Categoria abeliana)
Una **categoria abeliana** è una categoria additiva $\mathcal{A}$ tale che

1. ogni morfismo di $\mathcal{A}$ ha un nucleo e un conucleo,
2. ogni monomorfismo di $\mathcal{A}$ è il nucleo del suo conucleo, e
3. ogni epimorfismo di $\mathcal{A}$ è il conucleo del suo nucleo.
:::

::: lean def:abc-abelian
:::

Se un monomorfismo $m$ è il nucleo di un qualche morfismo $g$, allora è il nucleo del suo conucleo $c$. Infatti $g m = 0$, quindi $g = v c$, e ogni $h$ con $c h = 0$ soddisfa $g h = v c h = 0$, quindi $h$ si fattorizza attraverso $m$. Quindi la condizione 2 afferma che ogni monomorfismo è il nucleo di un qualche morfismo. Le condizioni 2 e 3 sono duali fra loro, e la categoria opposta di una categoria abeliana è abeliana (@def:cat-opposite).

In una categoria abeliana un morfismo che è insieme mono ed epi è un isomorfismo. Sia $f \colon X \to Y$ mono ed epi. Il suo conucleo $c \colon Y \to C$ soddisfa $c f = 0 = 0 f$, quindi $c = 0$. Un conucleo è epi, e $1_C c = 0 = 0 c$, quindi $1_C = 0$ e $C$ è un oggetto nullo, e $c$ è il morfismo $Y \to 0$. Per la condizione 2, $f$ è un nucleo di $Y \to 0$. L'identità $1_Y$ è un altro nucleo di $Y \to 0$, quindi $f = 1_Y u$ per un isomorfismo $u$, e $f$ è un isomorfismo. In $\mathsf{Ring}$ l'inclusione $\mathbb{Z} \to \mathbb{Q}$ è mono ed epi e non è un isomorfismo, ma $\mathsf{Ring}$ non è additiva.

## Coimmagine e immagine

Sia $\mathcal{A}$ una categoria additiva con nuclei e conuclei, e sia $f \colon X \to Y$ con nucleo $k \colon \ker f \to X$ e conucleo $c \colon Y \to \operatorname{coker} f$. La **coimmagine** di $f$ è il conucleo $q \colon X \to \operatorname{coim} f$ di $k$. L'immagine di $f$ è il nucleo $i \colon \operatorname{im} f \to Y$ di $c$. Poiché $f k = 0$, esiste un unico $f' \colon \operatorname{coim} f \to Y$ con $f = f' q$. Allora $c f' q = c f = 0$, e $q$ è epi, quindi $c f' = 0$. Quindi $f' = i \bar f$ per un unico $\bar f \colon \operatorname{coim} f \to \operatorname{im} f$, e
$$ f = i \, \bar f \, q . $$
La @fig:abc-coimage-image mostra questa fattorizzazione, e un'applicazione fra gruppi ciclici finiti.

::: figure fig:abc-coimage-image {fig=f6-abc-coimage-image width=0.95}
Ogni morfismo si fattorizza attraverso la sua coimmagine e la sua immagine, e in una categoria abeliana l'applicazione fra le due è un isomorfismo. A sinistra: per $f \colon A \to B$, la coimmagine è il conucleo del nucleo $\ker f \to A$, e l'immagine è il nucleo del conucleo $B \to \operatorname{coker} f$. L'applicazione tratteggiata $\bar f \colon \operatorname{coim} f \to \operatorname{im} f$ è l'unica applicazione che rende commutativo il diagramma. A destra: l'applicazione $f \colon \mathbb{Z}/12 \to \mathbb{Z}/8$ con $f(x) = 2x$. Il suo nucleo $\langle 4 \rangle = \{0, 4, 8\}$ ha $3$ elementi, la sua coimmagine e la sua immagine $\langle 2 \rangle = \{0, 2, 4, 6\}$ hanno ciascuno $4$ elementi, e il suo conucleo ne ha $2$. Il programma verifica che $f$ è ben definita, elenca i quattro gruppi e verifica che $\bar f$ manda le $4$ classi laterali di $\langle 4 \rangle$ sugli $4$ elementi di $\langle 2 \rangle$ in modo iniettivo.
:::

::: theorem thm:abc-coimage-image (Coimmagine e immagine)
Sia $\mathcal{A}$ una categoria additiva in cui ogni morfismo ha un nucleo e un conucleo. Allora $\mathcal{A}$ è abeliana esattamente quando l'applicazione $\bar f \colon \operatorname{coim} f \to \operatorname{im} f$ è un isomorfismo per ogni morfismo $f$.
:::

::: proof
Sia $\mathcal{A}$ abeliana, e usiamo la notazione di sopra. Mostriamo prima che $f' = i \bar f$ è mono. Per la @prop:abc-mono-kernel basta mostrare che ogni $g \colon W \to \operatorname{coim} f$ con $f' g = 0$ è $0$. Sia $e \colon \operatorname{coim} f \to E$ un conucleo di $g$. Poiché $f' g = 0$, si ha $f' = h e$ per un qualche $h \colon E \to Y$. Il composto $e q$ è epi, quindi per la condizione 3 è un conucleo del suo nucleo $m \colon M \to X$. Ora $f m = h e q m = 0$, quindi $m = k u$ per un qualche $u$, e $q m = q k u = 0$. Quindi $q$ si fattorizza attraverso il conucleo $e q$ di $m$: $q = v e q$ per un qualche $v \colon E \to \operatorname{coim} f$. Poiché $q$ è epi, $v e = 1$. Allora $e v e = e$, ed $e$ è epi, quindi $e v = 1$. Quindi $e$ è un isomorfismo, e $e g = 0$ dà $g = 0$.

Il ragionamento duale mostra che $\bar f q$ è epi. Poiché $i \bar f$ è mono, $\bar f$ è mono, e poiché $\bar f q$ è epi, $\bar f$ è epi. Per l'osservazione dopo la @def:abc-abelian, $\bar f$ è un isomorfismo.

Viceversa, supponiamo che ogni $\bar f$ sia un isomorfismo, e sia $m \colon X \to Y$ mono. Per la @prop:abc-mono-kernel il suo nucleo è $0 \to X$. L'identità $1_X$ è un conucleo di $0 \to X$, quindi possiamo prendere $q = 1_X$. Allora $m = i \bar m$ con $\bar m$ un isomorfismo. Poiché $i$ è il nucleo del conucleo $c$ di $m$, lo è anche $m = i \bar m$. Quindi la condizione 2 vale, e la condizione 3 è la duale.
:::

::: lean thm:abc-coimage-image
:::

Seguono tre casi.

1. *Moduli.* La categoria $\mathsf{Mod}_R$ è abeliana, così come $\mathsf{Ab}$ e $\mathsf{Vect}_K$. La coimmagine di $f$ è $M / \ker f$, l'immagine è il sottomodulo $f(M)$, e $\bar f$ è l'isomorfismo del primo teorema di isomorfismo (@thm:modh-isomorphism-theorems). L'@exr:abc-prove-coimage verifica queste identificazioni.
2. *Gruppi abeliani finiti.* I gruppi abeliani finiti formano una categoria abeliana. I nuclei e i conuclei in $\mathsf{Ab}$ di applicazioni fra gruppi finiti sono finiti, quindi la sottocategoria piena ha i nuclei e i conuclei di $\mathsf{Ab}$, e le applicazioni $\bar f$ sono quelle di $\mathsf{Ab}$. I gruppi abeliani finitamente generati e gli spazi vettoriali a dimensione finita formano categorie abeliane nello stesso modo.
3. *Categorie di funtori.* Per la @prop:abc-functor-category qui sotto, i funtori da una categoria piccola a una categoria abeliana formano una categoria abeliana.

## Categorie additive che non sono abeliane

Una categoria additiva con nuclei e conuclei può non essere abeliana. La @fig:abc-not-abelian mostra il motivo nei gruppi abeliani liberi di rango finito.

::: figure fig:abc-not-abelian {fig=f6-abc-not-abelian width=0.9}
La moltiplicazione per $2$ su $\mathbb{Z}$ è un monomorfismo e un epimorfismo nella categoria dei gruppi abeliani liberi di rango finito, ma non è un isomorfismo. A sinistra: l'applicazione $2 \colon \mathbb{Z} \to \mathbb{Z}$ ha nucleo $0$. Il suo conucleo in $\mathsf{Ab}$ è $\mathbb{Z}/2$, che non è libero, e il suo conucleo fra i gruppi liberi è $0$. A destra: se $g, h \colon \mathbb{Z} \to \mathbb{Z}^n$ soddisfano $g \circ 2 = h \circ 2$, allora $2(g(1) - h(1)) = 0$ in $\mathbb{Z}^n$, quindi $g = h$. Il programma verifica i test per mono ed epi su tutte le applicazioni fra $\mathbb{Z}$ e $\mathbb{Z}^2$ con elementi da $-3$ a $3$. Verifica che ogni applicazione $q$ di questo tipo con $q \circ 2 = 0$ è $0$, e che $2k$ è pari per ogni intero $k$, quindi $2k = 1$ non ha soluzione.
:::

::: proposition prop:abc-free-not-abelian (I gruppi abeliani liberi non formano una categoria abeliana)
La sottocategoria piena $\mathcal{F}$ di $\mathsf{Ab}$ dei gruppi abeliani liberi di rango finito è additiva e ha nuclei e conuclei, ma non è abeliana.
:::

::: proof
La categoria $\mathcal{F}$ contiene $0$ ed è chiusa rispetto alle somme dirette, quindi è additiva. Sia $f \colon \mathbb{Z}^k \to \mathbb{Z}^n$. Il suo nucleo in $\mathsf{Ab}$ è un sottogruppo di $\mathbb{Z}^k$, quindi è libero di rango finito (@thm:snf-submodule-free). Appartiene a $\mathcal{F}$, quindi è un nucleo in $\mathcal{F}$. Per il conucleo, sia $S$ l'insieme dei $y \in \mathbb{Z}^n$ tali che $a y \in \operatorname{im} f$ per un qualche intero $a \ne 0$. Allora $S$ è un sottogruppo, e $\mathbb{Z}^n / S$ non ha torsione, quindi è libero (@cor:snf-torsion-free). Sia $h \colon \mathbb{Z}^n \to F$ con $F$ libero e $h f = 0$. Per $y \in S$ con $a y \in \operatorname{im} f$, si ha $a h(y) = 0$, quindi $h(y) = 0$ poiché $F$ non ha torsione. Quindi $h$ si annulla su $S$ e si fattorizza attraverso $\mathbb{Z}^n \to \mathbb{Z}^n / S$ in un unico modo. Quindi questa applicazione è un conucleo di $f$ in $\mathcal{F}$.

Ora sia $f = 2 \colon \mathbb{Z} \to \mathbb{Z}$. Il suo nucleo è $0$, quindi $f$ è mono per la @prop:abc-mono-kernel. Qui $S = \mathbb{Z}$, quindi il suo conucleo in $\mathcal{F}$ è $\mathbb{Z} \to 0$, e $f$ è epi per l'enunciato duale. Ma $f$ non è un isomorfismo, poiché $1 \notin 2 \mathbb{Z}$. Per l'osservazione dopo la @def:abc-abelian, $\mathcal{F}$ non è abeliana.
:::

::: lean prop:abc-free-not-abelian
:::

Nel linguaggio del @thm:abc-coimage-image, l'applicazione $2$ ha coimmagine $\mathbb{Z} / 0 = \mathbb{Z}$ e immagine $\ker(\mathbb{Z} \to 0) = \mathbb{Z}$, e $\bar f = 2$ non è un isomorfismo. Altre due categorie non sono abeliane per altri motivi.

1. *Gruppi abeliani topologici.* Formano una categoria additiva con nuclei e conuclei. L'identità di $\mathbb{R}$, dalla topologia discreta alla topologia usuale, è continua, mono ed epi. La sua coimmagine è $\mathbb{R}$ con la topologia discreta e la sua immagine è $\mathbb{R}$ con la topologia usuale, e $\bar f$ non è un omeomorfismo.
2. *Gruppi e insiemi puntati.* $\mathsf{Grp}$ e $\mathsf{Set}_\ast$ hanno oggetti nulli, nuclei e conuclei, ma non sono additive. In $\mathsf{Grp}$ un sottogruppo non normale è un monomorfismo e non un nucleo.

## Categorie di funtori

::: proposition prop:abc-functor-category (Le categorie di funtori sono abeliane)
Sia $\mathcal{C}$ una categoria piccola e $\mathcal{A}$ una categoria abeliana. Allora la [[functor-category|categoria di funtori]] $[\mathcal{C}, \mathcal{A}]$ è abeliana. Le sue somme, l'oggetto nullo, i biprodotti, i nuclei e i conuclei si calcolano in ogni oggetto $X$ di $\mathcal{C}$, e una trasformazione naturale $\alpha$ è mono, epi o un isomorfismo esattamente quando lo è ogni $\alpha_X$.
:::

::: proof
Per le trasformazioni naturali $\alpha, \beta \colon F \Rightarrow G$, la famiglia $(\alpha_X + \beta_X)_X$ è naturale, poiché $G(g) \circ (\alpha_X + \beta_X) = (\alpha_{X'} + \beta_{X'}) \circ F(g)$ per bilinearità. Quindi $[\mathcal{C}, \mathcal{A}]$ è preadditiva. I biprodotti, i nuclei e i conuclei sono limiti e colimiti finiti, e per il @thm:lim-pointwise e il suo duale esistono in $[\mathcal{C}, \mathcal{A}]$ e si calcolano in ogni $X$. Il funtore costante $0$ è un oggetto nullo. Una trasformazione $\alpha$ è mono esattamente quando il suo nucleo è $0$ (@prop:abc-mono-kernel), cioè quando ogni $\ker \alpha_X$ è $0$, cioè quando ogni $\alpha_X$ è mono. Se $\alpha$ è mono, allora ogni $\alpha_X$ è il nucleo del suo conucleo, quindi $\alpha$ è un nucleo del suo conucleo, poiché entrambi si calcolano in ogni $X$. Per gli epimorfismi vale il ragionamento duale. Una trasformazione in cui ogni $\alpha_X$ è un isomorfismo è un isomorfismo, con inverso $(\alpha_X^{-1})_X$.
:::

::: lean prop:abc-functor-category
:::

Seguono tre casi.

1. *Rappresentazioni.* Per un gruppo $G$ e un campo $K$, i funtori $\mathsf{B}G \to \mathsf{Vect}_K$ sono le rappresentazioni di $G$ su spazi vettoriali, e formano una categoria abeliana. Il nucleo di un'applicazione fra rappresentazioni è il nucleo dell'applicazione lineare, con l'azione di $G$ ristretta.
2. *Catene di applicazioni.* Per l'insieme parzialmente ordinato $\{0 < 1 < 2\}$, i funtori in $\mathsf{Ab}$ sono i diagrammi $A_0 \to A_1 \to A_2$ di gruppi abeliani. Un morfismo è una scala commutativa di tre applicazioni, e il suo nucleo è il diagramma dei tre nuclei.
3. *Prefasci.* Per uno spazio $T$, i [[presheaf|prefasci]] di gruppi abeliani su $T$ sono i funtori dall'opposto dell'insieme parzialmente ordinato degli aperti in $\mathsf{Ab}$, e formano una categoria abeliana. Il Capitolo 12 mostra che anche i fasci formano una categoria abeliana, ma i loro conuclei non si calcolano in ogni aperto.

::: check chk:abc-abelian
1. Per $f \colon \mathbb{Z}/12 \to \mathbb{Z}/8$, $f(x) = 2x$, scrivi $\bar f$ come applicazione fra classi laterali.
2. In $\mathsf{Ab}$, l'inclusione $\mathbb{Z} \to \mathbb{Q}$ è un epimorfismo? Trova la sua coimmagine, la sua immagine e il suo conucleo.
3. Nella categoria dei gruppi abeliani liberi di rango finito, trova il conucleo di $\left(\begin{smallmatrix} 2 \\ 4 \end{smallmatrix}\right) \colon \mathbb{Z} \to \mathbb{Z}^2$.
:::
