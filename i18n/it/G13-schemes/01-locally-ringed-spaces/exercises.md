---
title: Esercizi
source: content/G13-schemes/01-locally-ringed-spaces/exercises.md
source_hash: "68362dce"
translator: agent
reviewed_by: ""
---

Gli anelli sono commutativi con $1$, e $k$ è un campo.

::: exercise exr:lrs-skyscraper {level=1}
Sia $X = \{s, \eta\}$ lo spazio dell'@ex:lrs-two-point, e sia $A \ne 0$ un gruppo abeliano. Trova tutte le sezioni, le applicazioni di restrizione e le spighe dei fasci a grattacielo $s_\ast A$ e $\eta_\ast A$. Quale dei due è un fascio costante?
:::

::: exercise exr:lrs-double-point {level=1}
Sia $n \ge 1$. Dimostra che $k[x]/(x^n)$ ha esattamente un ideale primo ed esattamente $n + 1$ ideali. Quali elementi dell'anello sono invertibili?
:::

::: exercise exr:lrs-support {level=1}
Sia $X = \{s_1, s_2, \eta\}$ lo spazio con i sottoinsiemi aperti minimi $U_{s_i} = \{s_i, \eta\}$ e $\{\eta\}$. Per la @prop:shv-finite un fascio di spazi vettoriali su $k$ definito su $X$ è determinato dai suoi valori su questi tre insiemi e da due applicazioni lineari.

1. Supponi che i valori siano $k$, $k$ e $0$. Trova $\Gamma(X, \mathcal{F})$ e il supporto della sezione $(1, 0)$.
2. Sia $\mathcal{F}$ il fascio costante $\underline{k}$. Quali sottoinsiemi di $X$ sono supporti di sezioni globali?
:::

::: exercise exr:lrs-one-point {level=1}
Descrivi tutti gli spazi anellati con un punto e tutti i morfismi tra loro. Quali spazi sono localmente anellati, e quali morfismi sono morfismi di spazi localmente anellati? Dai un morfismo di spazi anellati tra due spazi localmente anellati con un punto che non è un morfismo di spazi localmente anellati.
:::

::: exercise exr:lrs-basis-morphisms {level=2}
Sia $\mathcal{B}$ una base della topologia di $X$ che non è necessariamente chiusa per intersezioni. Siano $\mathcal{F}$ e $\mathcal{G}$ fasci di gruppi abeliani su $X$, e siano $\varphi_U : \mathcal{F}(U) \to \mathcal{G}(U)$ per $U \in \mathcal{B}$ omomorfismi che commutano con le applicazioni di restrizione tra elementi di $\mathcal{B}$.

1. Dimostra che esiste esattamente un morfismo $\varphi : \mathcal{F} \to \mathcal{G}$ con queste applicazioni sugli elementi di $\mathcal{B}$.
2. Dimostra che $\varphi$ è un isomorfismo se tutte le applicazioni $\varphi_U$ con $U \in \mathcal{B}$ sono biiettive.
3. Nello spazio $X$ dell'@exr:lrs-support sia $\mathcal{G} = \underline{\mathbb{Z}}$. Sia $\mathcal{F}$ il fascio con il valore $\mathbb{Z}$ su $U_{s_1}$ e $U_{s_2}$ e il valore $\mathbb{Z}^2$ su $\{\eta\}$, con le applicazioni di restrizione $m \mapsto (m, 0)$ e $m \mapsto (0, m)$. Trova un morfismo $\varphi : \mathcal{F} \to \mathcal{G}$ che sia suriettivo su ogni elemento della base $\{U_{s_1}, U_{s_2}, \{\eta\}\}$, ma non su $X$.
:::

::: exercise exr:lrs-basis-stalks {level=2}
Sia $\mathcal{B}$ una base chiusa per intersezioni finite. Sia $P$ un prefascio di gruppi abeliani su $X$ i cui valori su $\mathcal{B}$ formano un fascio su $\mathcal{B}$, e sia $\mathcal{F}'$ il fascio che estende questi valori (@thm:lrs-basis).

1. Costruisci un morfismo di prefasci $\theta : P \to \mathcal{F}'$ che sia biiettivo su ogni $U \in \mathcal{B}$ e su ogni spiga.
2. Dimostra che $\mathcal{F}'$ con $\theta$ è la fascificazione di $P$ (@def:shv-sheafification).
3. Applica questo al prefascio su $\mathbb{R}$ con $P(\varnothing) = 0$ e $P(U) = A$ per tutte le altre $U$, con l'identità come applicazione di restrizione.
:::

::: exercise exr:lrs-direct-products {level=2}
Per fasci di gruppi abeliani $\mathcal{F}_i$ su $X$, sia $\prod_i \mathcal{F}_i$ il prefascio con le sezioni $\prod_i \mathcal{F}_i(U)$.

1. Dimostra che è un fascio, e che $f_\ast \prod_i \mathcal{F}_i = \prod_i f_\ast \mathcal{F}_i$ per ogni applicazione continua $f : X \to Y$.
2. Dimostra che per un numero finito di fasci la spiga del prodotto è il prodotto delle spighe.
3. Sia $X = \mathbb{R}$, e siano tutti gli $\mathcal{F}_i$ per $i = 1, 2, 3, \dots$ il fascio delle funzioni continue. Trova una sezione del prodotto che ha un germe non nullo in $0$, benché ciascuna delle sue componenti abbia germe $0$ in $0$.
:::

::: exercise exr:lrs-smooth {level=2}
Sia $C^\infty$ il fascio delle funzioni reali su $\mathbb{R}$ con derivate di ogni ordine.

1. Dimostra che $(\mathbb{R}, C^\infty)$ è uno spazio localmente anellato, e trova i suoi campi residui.
2. Dimostra che l'identità di $\mathbb{R}$ con le inclusioni $C^\infty(V) \to \mathcal{C}(V)$ è un morfismo di spazi localmente anellati $(\mathbb{R}, \mathcal{C}) \to (\mathbb{R}, C^\infty)$.
3. Dimostra che $(\mathbb{R}, \mathcal{C})$ e $(\mathbb{R}, C^\infty)$ non sono isomorfi con nessuna applicazione. Quali germi sono cubi?
:::

::: exercise exr:lrs-local-compose {level=2}
Siano $\varphi : A \to B$ e $\psi : B \to C$ omomorfismi di anelli locali.

1. Dimostra che $\psi \circ \varphi$ è locale se $\varphi$ e $\psi$ sono locali.
2. Dimostra che $\varphi$ è locale se $\psi \circ \varphi$ è locale. Dai un esempio in cui $\psi \circ \varphi$ è locale e $\psi$ non lo è.
3. Dimostra che $\varphi$ è locale se è suriettivo.
:::

::: exercise exr:lrs-functions {level=3}
Dimostra la @prop:lrs-functions. Per un morfismo $k$-lineare $(f, f^\flat)$, sia $h \in \mathcal{O}_Y(V)$ e $x \in f^{-1}(V)$, e mostra che $f^\flat(h)(x) = h(f(x))$. Dove usi che $f^\flat$ è lineare su $k$, e dove la terza condizione della @def:vspc-space?
:::

::: exercise exr:lrs-monodromy {level=3}
Sia $S^1$ la circonferenza che si ottiene da $[0, 1]$ incollando $0$ e $1$ in un punto $o$, con l'applicazione $p : [0, 1] \to S^1$. Sia $\mathcal{F}$ un fascio di spazi vettoriali su $k$ su $S^1$, localmente costante con spighe di dimensione finita.

1. Dimostra che ogni fascio localmente costante $\mathcal{G}$ di spazi vettoriali su $[0, 1]$ è isomorfo a un fascio costante, cosicché $\Gamma([0, 1], \mathcal{G}) \to \mathcal{G}_t$ è biiettivo per ogni $t$.
2. Sia $V = \mathcal{F}_o$ e $\mathcal{G} = p^{-1}\mathcal{F}$. Allora $\mathcal{G}_0 = \mathcal{G}_1 = V$. Sia $T : V \to V$ l'applicazione che manda il germe in $0$ di una sezione globale di $\mathcal{G}$ nel suo germe in $1$. Dimostra che $\mathcal{F}$ è isomorfo al fascio $\mathcal{F}_T$ le cui sezioni su $W$ sono le applicazioni localmente costanti $v : p^{-1}(W) \to V$ con $v(0) = T v(1)$ se $o \in W$.
3. Dimostra che $\mathcal{F}_T$ e $\mathcal{F}_{T'}$ per matrici invertibili $T$ e $T'$ sono isomorfi esattamente quando $T' = A T A^{-1}$ per una matrice invertibile $A$.
4. Trova $\Gamma(S^1, \mathcal{F}_T)$, e confrontalo con l'@ex:lrs-twisted.
:::

::: exercise exr:lrs-germs-square {level=3}
Sia $\mathfrak{m}$ l'ideale massimale dell'anello $\mathcal{C}_{\mathbb{R}, 0}$ dei germi di funzioni continue in $0$.

1. Dimostra che $\mathfrak{m} = \mathfrak{m}^2$.
2. Dimostra che $\mathfrak{m}$ non è finitamente generato.
3. Sia $\mathfrak{n}$ l'ideale massimale dell'anello dei germi in $0$ delle funzioni con derivate di ogni ordine. Dimostra che $\mathfrak{n} = (x)$ e $\mathfrak{n}^2 \ne \mathfrak{n}$. Qual è la dimensione di $\mathfrak{n}/\mathfrak{n}^2$ su $\mathbb{R}$?
:::

::: exercise exr:lrs-flasque {level=3}
Chiama un fascio $\mathcal{F}$ di gruppi abeliani su $X$ *fiacco* se $\mathcal{F}(U) \to \mathcal{F}(V)$ è suriettiva per tutti gli aperti $V \subseteq U \subseteq X$.

1. Dimostra che $f_\ast\mathcal{F}$ è fiacco se $\mathcal{F}$ è fiacco.
2. Sia $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$ esatta con $\mathcal{F}'$ fiacco. Dimostra che $0 \to \mathcal{F}'(X) \to \mathcal{F}(X) \to \mathcal{F}''(X) \to 0$ è esatta. Usa il lemma di Zorn per le coppie $(U, s)$ in cui $s \in \mathcal{F}(U)$ solleva una data sezione di $\mathcal{F}''(X)$ su $U$.
3. Dimostra che $\mathcal{F}''$ è fiacco se $\mathcal{F}'$ e $\mathcal{F}$ sono fiacchi.
4. Cosa dice la parte 2 sul fascio $\underline{2 \pi i \mathbb{Z}}$ dell'@ex:lrs-not-exact? Dai una sezione che non si estende.
:::

::: exercise exr:lrs-inverse-presheaf {level=3}
Per un'applicazione continua $f : X \to Y$ e un fascio di gruppi abeliani $\mathcal{G}$ su $Y$, sia $P(U) = \operatorname{colim}_{V \supseteq f(U)} \mathcal{G}(V)$. La fascificazione del prefascio $P$ è $f^{-1}\mathcal{G}$.

1. Sia $X$ composto da due punti aperti e $Y$ da un punto, e sia $\mathcal{G} = \underline{\mathbb{Z}}$. Dimostra che $P$ non è un fascio.
2. Sia $Y = \{a, b, \eta\}$ con i sottoinsiemi aperti minimi $\{a, \eta\}$, $\{b, \eta\}$ e $\{\eta\}$, sia $X = \{a, b\}$ con l'inclusione, e sia $\mathcal{G} = \underline{\mathbb{Z}}$. Dimostra che $P$ non è un fascio, benché $f$ sia iniettiva e un omeomorfismo su un chiuso.
3. Dimostra che $P$ è un fascio se $f$ è iniettiva e manda aperti in aperti.
4. Dimostra che $P(U) \to f^{-1}\mathcal{G}(U)$ è sempre iniettiva.
:::

::: exercise exr:lrs-tensor {level=3}
Siano $\mathcal{A} \to \mathcal{B}$ e $\mathcal{A} \to \mathcal{C}$ morfismi di fasci di anelli su $Y$. Sia $\mathcal{B} \otimes_{\mathcal{A}} \mathcal{C}$ la fascificazione del prefascio di anelli $V \mapsto \mathcal{B}(V) \otimes_{\mathcal{A}(V)} \mathcal{C}(V)$.

1. Dimostra che $(\mathcal{B} \otimes_{\mathcal{A}} \mathcal{C})_y \cong \mathcal{B}_y \otimes_{\mathcal{A}_y} \mathcal{C}_y$ per ogni $y \in Y$. Confronta gli omomorfismi da entrambi gli anelli verso un anello $D$.
2. Sia $f : X \to Y$ continua. Costruisci un isomorfismo di fasci di anelli da $f^{-1}\mathcal{B} \otimes_{f^{-1}\mathcal{A}} f^{-1}\mathcal{C}$ a $f^{-1}(\mathcal{B} \otimes_{\mathcal{A}} \mathcal{C})$.
:::

::: exercise exr:lrs-gelfand {level=4 source=gelfandkolmogorov1939}
Sia $C(X) = \Gamma(X, \mathcal{C}_X)$, e per $x \in X$ sia $\mathfrak{n}_x$ l'ideale delle funzioni $h \in C(X)$ con $h(x) = 0$. Siano $X$ e $Y$ spazi di Hausdorff compatti.

1. Dimostra che $x \mapsto \mathfrak{n}_x$ è una biiezione da $X$ all'insieme degli ideali massimali di $C(X)$.
2. Dimostra che gli insiemi $X_h$ per $h \in C(X)$ formano una base della topologia di $X$.
3. Dimostra che ogni omomorfismo di anelli $C(Y) \to C(X)$ è della forma $h \mapsto h \circ f$ per esattamente un'applicazione continua $f : X \to Y$. Concludi che $X$ e $Y$ sono omeomorfi se gli anelli $C(X)$ e $C(Y)$ sono isomorfi.
4. Dimostra che $C(\mathbb{R})$ ha un ideale massimale che non è uno dei $\mathfrak{n}_x$.
:::

::: exercise exr:lrs-five-points {level=2 compute=true}
Sia $X = \{a_1, a_2, a_3, d, e\}$ con i sottoinsiemi aperti minimi $U_{a_i} = \{a_i, d, e\}$, $\{d\}$ e $\{e\}$. Sia $\mathcal{F}$ il fascio di spazi vettoriali su $\mathbb{F}_5$ con valore $\mathbb{F}_5$ su ciascuno di questi cinque insiemi. Le applicazioni di restrizione da $a_i$ a $d$ sono $1$, e quelle da $a_1$, $a_2$ e $a_3$ a $e$ sono $1$, $2$ e $2$. Usa l'@alg:lrs-sections per trovare la dimensione di $\mathcal{F}(W)$ per ogni aperto $W$. Spiega il risultato a mano per tre fattori qualsiasi $q_1, q_2, q_3 \in \mathbb{F}_5^\times$ al posto di $1$, $2$ e $2$. Per quali fattori $\mathcal{F}$ è isomorfo a un fascio costante?
:::

::: exercise exr:lrs-lean-field {level=2 lean=true}
Dimostra che ogni omomorfismo di anelli da un campo a un anello locale è locale. Cosa dice questo sui morfismi di spazi anellati da uno spazio localmente anellato al punto $(\{\ast\}, K)$ con $K$ campo? Poi dimostra la prima affermazione in Lean.

```lean
import Mathlib.RingTheory.LocalRing.RingHom.Basic

example {K R : Type*} [Field K] [CommRing R] [IsLocalRing R] (f : K →+* R) : IsLocalHom f := by
  sorry
```
:::

::: lean exr:lrs-lean-field
:::

## Discutiamone

- Spiega a un amico cosa la funzione $\varepsilon$ sul punto doppio ricorda di una curva.
- Discuti con il tuo gruppo: quali fasci sono costanti su ogni pezzo di un ricoprimento, ma non costanti? Guarda le sezioni di un nastro di Möbius.
- Spiega l'idea principale con parole tue: cos'è un valore di una funzione su uno spazio localmente anellato, e perché un morfismo deve rispettare il valore $0$?
- Progetto: disegna uno spazio finito con sei punti che imita una sfera, due punti per ciascuna delle dimensioni $0$, $1$ e $2$. Metti uno spazio unidimensionale in ogni punto e un segno su ogni freccia. Quali scelte di segni danno un fascio, e quali di questi fasci sono costanti? Usa il programma della @sec:lrs-computing.
