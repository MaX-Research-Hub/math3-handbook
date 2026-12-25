---
title: Equalizzatori e coequalizzatori
source: content/F6-category-theory/05-limits/02-lim-equalizers.md
source_hash: "7d14f16f"
translator: agent
reviewed_by: ""
---

Un prodotto mette gli oggetti uno accanto all'altro. La costruzione successiva parte da due morfismi paralleli $f, g \colon X \to Y$ e li rende uguali nel modo migliore. A sinistra di $X$ si ottiene il sottooggetto dove $f$ e $g$ coincidono. A destra di $Y$ si ottiene il quoziente che costringe $f$ e $g$ a coincidere.

## Equalizzatori

::: definition def:lim-equalizer (Equalizzatori e coequalizzatori)
Siano $f, g \colon X \to Y$ morfismi di una categoria $\mathcal{C}$. Un **equalizzatore** di $f$ e $g$ è un morfismo $e \colon E \to X$ con $f \circ e = g \circ e$, tale che valga quanto segue. Per ogni morfismo $h \colon T \to X$ con $f \circ h = g \circ h$, esiste un unico $u \colon T \to E$ tale che $e \circ u = h$.

Un **coequalizzatore** di $f$ e $g$ è un morfismo $q \colon Y \to Q$ con $q \circ f = q \circ g$, tale che per ogni $k \colon Y \to Z$ con $k \circ f = k \circ g$ esista un unico $v \colon Q \to Z$ con $v \circ q = k$.
:::

::: lean def:lim-equalizer
:::

Un coequalizzatore in $\mathcal{C}$ è un equalizzatore in $\mathcal{C}^{\mathrm{op}}$. La @fig:lim-equalizer illustra entrambe le proprietà per una coppia di applicazioni tra insiemi finiti.

::: figure fig:lim-equalizer {fig=f6-lim-equalizer width=0.95}
A sinistra: l'equalizzatore $e \colon E \to X$ di $f, g \colon X \to Y$, e un'applicazione $h \colon T \to X$ con $f h = g h$, che si fattorizza attraverso $E$ per un'unica applicazione tratteggiata. A destra: il coequalizzatore $q \colon Y \to Q$ della stessa coppia, e un'applicazione $k \colon Y \to Z$ con $k f = k g$, che si fattorizza attraverso $Q$. Il programma prende $f, g \colon \{0, \dots, 5\} \to \{0, \dots, 3\}$ con $f(x) = x \bmod 4$ e $g(x) = 3x \bmod 4$. Trova $E = \{0, 2, 4\}$ e tre classi $\{0\}$, $\{1, 3\}$, $\{2\}$ per $Q$. Verifica entrambe le proprietà per tutti gli insiemi $T$ con al massimo due elementi e tutti gli insiemi $Z$ con al massimo tre.
:::

Un equalizzatore è sempre un monomorfismo (@def:cat-mono-epi). Sia $e \circ u = e \circ u'$ per $u, u' \colon T \to E$. Sia $u$ sia $u'$ sono fattorizzazioni del morfismo $h = e \circ u$ attraverso $e$, e ce n'è solo una. Quindi $u = u'$. Allo stesso modo un coequalizzatore è un epimorfismo.

::: example ex:lim-equalizers (Equalizzatori in tre categorie)
1. *Insiemi.* Sia $E = \{x \in X : f(x) = g(x)\}$ e sia $e$ l'inclusione. Allora $f \circ e = g \circ e$. Se $f \circ h = g \circ h$, allora ogni $h(t)$ appartiene a $E$. Quindi $u(t) = h(t)$ è un'applicazione $T \to E$ con $e \circ u = h$, ed è l'unica, poiché $e$ è iniettiva.
2. *Gruppi.* Per omomorfismi $f, g \colon G \to H$, lo stesso insieme $E$ è un sottogruppo: $f(xy^{-1}) = f(x) f(y)^{-1} = g(x) g(y)^{-1} = g(x y^{-1})$ per $x, y \in E$. L'applicazione $u$ di insiemi è allora un omomorfismo, poiché $h$ lo è. Quindi il sottogruppo $E$ è un equalizzatore in $\mathsf{Grp}$. Lo stesso vale in $\mathsf{Ab}$, $\mathsf{Ring}$ e $\mathsf{Vect}_K$.
3. *Spazi.* Per applicazioni continue $f, g \colon X \to Y$, si dà a $E$ la [[subspace-topology|topologia sottospazio]]. Un'applicazione in $E$ è continua esattamente quando la sua composizione con l'inclusione lo è (@thm:spq-subspace-universal). Quindi $u$ è continua, e $E$ è un equalizzatore in $\mathsf{Top}$.
:::

Per le applicazioni della @fig:lim-equalizer, $f(x) = g(x)$ significa $x \equiv 3x \pmod 4$, cioè $2x \equiv 0 \pmod 4$. Quindi $E$ è l'insieme degli elementi pari, $\{0, 2, 4\}$.

Il nucleo di un omomorfismo è un equalizzatore particolare. In $\mathsf{Grp}$, si scriva $1 \colon G \to H$ per l'omomorfismo banale, che manda ogni elemento in $1$.

::: proposition prop:lim-kernel-equalizer (Il nucleo è un equalizzatore)
Sia $f \colon G \to H$ un omomorfismo di gruppi. L'inclusione $\ker f \to G$ è un equalizzatore di $f$ e dell'omomorfismo banale $1 \colon G \to H$. Per omomorfismi $f, g \colon A \to B$ di gruppi abeliani, l'inclusione di $\ker(f - g)$ è un equalizzatore di $f$ e $g$.
:::

::: proof
Per l'@ex:lim-equalizers, l'equalizzatore di $f$ e $1$ è il sottogruppo $\{x \in G : f(x) = 1\}$, che è il [[group-kernel|nucleo]] di $f$. Per gruppi abeliani, $f(x) = g(x)$ esattamente quando $(f - g)(x) = 0$, quindi l'equalizzatore di $f$ e $g$ è $\ker(f - g)$, che è l'equalizzatore di $f - g$ e $0$.
:::

::: lean prop:lim-kernel-equalizer
:::

Quindi in $\mathsf{Ab}$ ogni equalizzatore è un nucleo. Il Capitolo 9 fa dei nuclei e dei conuclei la base delle categorie abeliane.

## Coequalizzatori

Un coequalizzatore è un quoziente. In ciascuna delle nostre categorie è il quoziente rispetto alla più piccola relazione del tipo giusto che identifica $f(x)$ con $g(x)$ per ogni $x$.

::: example ex:lim-coequalizers (Coequalizzatori in tre categorie)
1. *Insiemi.* Sia $\sim$ la relazione di equivalenza su $Y$ generata da $f(x) \sim g(x)$ per $x \in X$. Cioè, $\sim$ è l'intersezione di tutte le relazioni di equivalenza che contengono queste coppie. Sia $q \colon Y \to Y/{\sim}$ che manda $y$ nella sua classe, come per ogni [[quotient-set|insieme quoziente]]. Allora $q \circ f = q \circ g$. Sia $k \colon Y \to Z$ tale che $k \circ f = k \circ g$. La relazione $k(y) = k(y')$ è una relazione di equivalenza che contiene le coppie $(f(x), g(x))$, quindi contiene $\sim$. Quindi $v([y]) = k(y)$ è ben definita, ed è l'unica applicazione con $v \circ q = k$, poiché $q$ è suriettiva.
2. *Gruppi.* Per omomorfismi $f, g \colon G \to H$, sia $N$ la chiusura normale in $H$ degli elementi $f(x) g(x)^{-1}$ (@def:pres-normal-closure), e sia $q \colon H \to H/N$ l'applicazione quoziente. Se $k \circ f = k \circ g$, allora il nucleo di $k$ è un sottogruppo normale che contiene ogni $f(x) g(x)^{-1}$, quindi contiene $N$. Per la @prop:hom-universal, $k$ si fattorizza attraverso $H/N$ in un unico modo.
3. *Spazi.* Per applicazioni continue $f, g \colon X \to Y$, si dà a $Y/{\sim}$ la [[quotient-topology|topologia quoziente]]. Un'applicazione uscente dal quoziente è continua esattamente quando la sua composizione con $q$ lo è (@thm:spq-quotient-universal). Quindi il coequalizzatore di insiemi, con questa topologia, è un coequalizzatore in $\mathsf{Top}$.
:::

Nella @fig:lim-equalizer le coppie generatrici sono $f(x) \sim g(x)$ per $x = 0, \dots, 5$: queste sono $0 \sim 0$, $1 \sim 3$, $2 \sim 2$, $3 \sim 1$, $0 \sim 0$ e $1 \sim 3$. Quindi le classi sono $\{0\}$, $\{1, 3\}$ e $\{2\}$, e $Q$ ha tre elementi.

Ecco altri coequalizzatori. In $\mathsf{Ab}$, il coequalizzatore di $f, g \colon A \to B$ è l'applicazione quoziente $B \to B / \operatorname{im}(f - g)$, poiché ogni sottogruppo di un gruppo abeliano è normale. Per esempio, il coequalizzatore dell'applicazione $n \mapsto m n$ e dell'applicazione nulla $\mathbb{Z} \to \mathbb{Z}$ è l'applicazione quoziente $\mathbb{Z} \to \mathbb{Z}/m$. In $\mathsf{Top}$, siano $f, g \colon \{\ast\} \to [0, 1]$ che scelgono i punti $0$ e $1$. Il loro coequalizzatore incolla i due estremi dell'intervallo e dà la circonferenza. Nella categoria di un insieme parzialmente ordinato, due morfismi paralleli sono sempre uguali. Quindi una coppia $f = g \colon x \to y$ ha come coequalizzatore $1_y$, e come equalizzatore $1_x$. I coequalizzatori in un insieme parzialmente ordinato non ci dicono nulla di nuovo.

## Coequalizzatori con union-find

Per insiemi finiti, la relazione di equivalenza generata dalle coppie $(f(x), g(x))$ è un calcolo. Il pacchetto `finlim` memorizza l'insieme $\{0, \dots, m - 1\}$ come una partizione, con la struttura union-find di Tarjan. Ogni classe ha una radice, `Find` restituisce la radice della classe di un elemento e `Union` unisce due classi.

::: algorithm alg:lim-coeq (Coequalizzatore di due applicazioni tra insiemi finiti)
1. parti dalla partizione di $\{0, \dots, m - 1\}$ in classi con un solo elemento
2. per ogni $x$ nel dominio
3. | unisci le classi di $f(x)$ e $g(x)$
4. numera le classi nell'ordine dei loro elementi minimi, e restituisci la classe di ogni elemento
:::

::: lean alg:lim-coeq
:::

```go file=examples/F6/finlim/finlim.go region=coequalizer
u := NewUnionFind(m)
for a := range f {
    u.Union(f[a], g[a]) // f(a) and g(a) must have the same image
}
return u.Classes()
```

La partizione finale è la relazione di equivalenza generata dalle coppie. Ogni unione mette una coppia generatrice nella stessa classe, quindi la relazione finale contiene le coppie. Ogni unione fonde due classi che anche la relazione generata deve fondere, quindi la relazione finale è la più piccola. Il test `TestCoequalizer` prende le due applicazioni $\{0, 1\} \to \{0, 1, 2\}$ date da $0 \mapsto 0$, $1 \mapsto 1$ e da $0 \mapsto 1$, $1 \mapsto 2$. Trova una sola classe: le coppie generatrici $0 \sim 1$ e $1 \sim 2$ collegano tra loro tutti e tre gli elementi. Lo stesso test verifica che l'equalizzatore di queste applicazioni è vuoto, poiché $x \ne x + 1$.

La funzione `Pushout` della @sec:lim-pullbacks esegue lo stesso ciclo su un'unione disgiunta, e la funzione `Colimit` della @sec:lim-general lo esegue sull'unione disgiunta di tutti gli insiemi di un diagramma.

::: check chk:lim-equalizers
1. Trova l'equalizzatore in $\mathsf{Set}$ di $f(x) = x^2$ e $g(x) = x$, come applicazioni $\mathbb{R} \to \mathbb{R}$.
2. Trova il coequalizzatore in $\mathsf{Ab}$ delle applicazioni $n \mapsto 2n$ e $n \mapsto 5n$ da $\mathbb{Z}$ a $\mathbb{Z}$.
3. Siano $f, g \colon \{0, 1, 2\} \to \{0, \dots, 5\}$ date da $f(x) = x$ e $g(x) = x + 3$. Quante classi ha il coequalizzatore?
:::
