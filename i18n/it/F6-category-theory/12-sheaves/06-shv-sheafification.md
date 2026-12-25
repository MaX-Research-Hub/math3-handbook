---
title: Fascificazione
source: content/F6-category-theory/12-sheaves/06-shv-sheafification.md
source_hash: "b7f81d77"
translator: agent
reviewed_by: ""
---

Questa sezione trasforma ogni prefascio in un fascio nel modo migliore possibile, tramite le sezioni continue del suo spazio étalé. Calcola il risultato sugli spazi finiti, presenta i fasci grattacielo e mostra che i fasci di gruppi abeliani formano una categoria abeliana.

## Il fascio di un prefascio

::: definition def:shv-sheafification (Fascificazione)
Una **fascificazione** di un prefascio $F$ su $X$ è un fascio $F^{\#}$ con un morfismo $\eta \colon F \to F^{\#}$ tale che ogni morfismo $\varphi \colon F \to G$ verso un fascio $G$ sia $\psi \circ \eta$ per esattamente un morfismo $\psi \colon F^{\#} \to G$.
:::

::: lean def:shv-sheafification
:::

Due fascificazioni di $F$ sono isomorfe per esattamente un isomorfismo che rispetta $\eta$, come per ogni proprietà universale. Lo spazio étalé ne dà una.

::: theorem thm:shv-sheafification (Fascificazione)
Sia $F$ un prefascio su $X$, sia $F^{\#}(U)$ l'insieme delle sezioni continue di $\pi \colon \operatorname{Et}(F) \to X$ su $U$, e sia $\eta_U(s) = \hat{s}$. Allora $(F^{\#}, \eta)$ è una fascificazione di $F$, e $\eta_x \colon F_x \to F^{\#}_x$ è una biiezione per ogni $x \in X$. Quindi $\mathsf{Sh}(X)$ è una sottocategoria riflessiva di $\mathsf{PSh}(X)$ (@def:adj-reflective).
:::

::: proof
$F^{\#}$ è un fascio per la @prop:shv-continuous. Una sezione continua $\sigma$ coincide con qualche $\hat{s}$ intorno a ogni punto $x$, per la dimostrazione del @thm:shv-etale-equivalence, quindi $\eta_x$ è suriettiva. Se $\hat{s}$ e $\hat{t}$ hanno lo stesso germe in $x$, allora $[s]_x = \hat{s}(x) = \hat{t}(x) = [t]_x$, quindi $\eta_x$ è iniettiva.

Sia $\varphi \colon F \to G$ con $G$ un fascio. Le applicazioni $\varphi_x$ formano un'applicazione $\operatorname{Et}(F) \to \operatorname{Et}(G)$ su $X$, che è continua, poiché manda l'insieme di base di $s$ nell'insieme di base di $\varphi_U(s)$. Comporre sezioni con questa applicazione dà $F^{\#} \to G^{\#}$, e $G^{\#} \cong G$ per il @thm:shv-etale-equivalence. Questo è un morfismo $\psi$ con $\psi \circ \eta = \varphi$. Se $\psi'$ è un altro, allora $\psi_x \circ \eta_x = \psi'_x \circ \eta_x$, quindi $\psi_x = \psi'_x$ per ogni $x$. Quindi $\psi_U(\sigma)$ e $\psi'_U(\sigma)$ hanno gli stessi germi, e sono uguali per la @prop:shv-germs-equal. Per il @thm:adj-universal-arrows, $F \mapsto F^{\#}$ è un aggiunto sinistro dell'inclusione.
:::

::: lean thm:shv-sheafification
:::

In particolare, $\eta$ è un isomorfismo esattamente quando $F$ è un fascio, e un prefascio e la sua fascificazione hanno le stesse spighe.

## Fascificazione su spazi finiti

Su uno spazio finito, $F_x = F(U_x)$. Una sezione continua $\sigma$ su $U$ coincide con qualche $\hat{s}$ su un intorno aperto di $x$, che contiene $U_x$. Quindi $\sigma(y) = s|_{U_y}$ per $y \in U_x$, e i valori $g_x = \sigma(x)$ soddisfano $g_x|_{U_y} = g_y$. Viceversa, una famiglia con questa proprietà è $\hat{g}_x$ su ogni $U_x$, quindi è continua. Perciò
$$ F^{\#}(U) = \{ (g_x)_{x \in U} : g_x \in F(U_x), \ g_x|_{U_y} = g_y \text{ per ogni } x \in U, \ y \in U_x \} , \qquad \eta_U(s) = (s|_{U_x})_{x \in U} . $$ {#eq:shv-finite-sheafify}
Questo è il fascio della @prop:shv-finite con i valori $F(U_x)$. La funzione `Sheafify` elenca queste famiglie punto per punto, e restituisce anche l'applicazione $\eta$.

::: algorithm alg:shv-sheafify (Fascificazione su uno spazio finito) {lean="none: its spec is the description of sheaves on a finite space by families on the least open sets, which has no Lean form yet"}
1. per ogni insieme aperto $U$
2. | per i punti $x$ di $X$ in ordine, poni $g_x = -1$ fuori da $U$ e prova ogni $g_x \in F(U_x)$ dentro $U$
3. | tieni $g_x$ quando $g_x|_{U_y} = g_y$ oppure $g_y|_{U_x} = g_x$ vale per ogni punto precedente $y \in U$ a cui si applica
4. | le famiglie complete sono le sezioni $F^{\#}(U)$, e la restrizione a $V$ pone a $-1$ gli elementi fuori da $V$
5. sia $\eta_U$ l'applicazione che manda $s \in F(U)$ nella famiglia $(s|_{U_x})_{x \in U}$
:::

```go file=examples/F6/sheaf/sheaf.go region=sheafify
g := make([]int, s.N)
var walk func(x int)
walk = func(x int) {
    if x == s.N {
        where[i][key(g)] = len(sections[i])
        sections[i] = append(sections[i], append([]int(nil), g...))
        return
    }
    if u>>x&1 == 0 {
        g[x] = -1
        walk(x + 1)
        return
    }
    for t := 0; t < p.Stalk(x); t++ {
        g[x] = t
        if p.compatible(g, u, x) {
            walk(x + 1)
        }
    }
}
walk(0)
```

I test eseguono la funzione su tre prefasci per ciascuna delle $29$ topologie su $3$ punti. In ogni caso il risultato supera l'@alg:shv-check, le spighe non cambiano, e $\eta$ è una biiezione su ogni insieme aperto quando il prefascio è un fascio.

::: example ex:shv-sheafify (Tre fascificazioni)
1. *Lo spazio span.* Per il prefascio costante $P$ con valore $\{0, 1\}$, l'@eq:shv-finite-sheafify dà gli insiemi della @fig:shv-sheafification. L'unico cambiamento è su $\{a, b\}$, dove le $2$ costanti diventano tutte le $4$ coppie.
2. *Uno spazio discreto.* Nello spazio discreto $\{p, q\}$, il prefascio costante $P$ con valore $\{0, 1\}$ ha $P^{\#}(\{p, q\}) = \{0, 1\}^2$, con $4$ elementi, come richiede la @prop:shv-discrete.
3. *Troppe sezioni.* Per il prefascio $F$ dell'@ex:shv-non-sheaves con $F(\{p, q\}) = \{0, 1\}$, tutte le spighe sono punti. Quindi $F^{\#}$ è un punto su ogni insieme aperto, e $\eta$ non è iniettiva sulle sezioni globali.
:::

::: figure fig:shv-sheafification {fig=f6-shv-sheafification width=0.95}
Il prefascio costante sullo spazio span e la sua fascificazione. A sinistra: il prefascio costante $P$ con $P(U) = \{0, 1\}$ per $U \ne \varnothing$ e $P(\varnothing)$ un punto, con le applicazioni identità come restrizioni tra insiemi aperti non vuoti. Gli insiemi hanno $1$, $2$, $2$, $2$ e $2$ elementi, e l'incollamento non vale per il ricoprimento di $\{a, b\}$ tramite $\{a\}$ e $\{b\}$. A destra: la fascificazione $P^{\#}$ ha $1$, $2$, $2$, $4$ e $2$ elementi. Qui $P^{\#}(\{a, b\})$ è l'insieme di tutte le $4$ coppie, mentre $P^{\#}(X) = \{0, 1\}$, poiché $X$ è il più piccolo insieme aperto che contiene $c$. L'unità $P \to P^{\#}$ è una biiezione su ogni insieme aperto tranne $\{a, b\}$.
:::

I primi due esempi sono casi di un fatto che vale su ogni spazio.

::: proposition prop:shv-constant (Il fascio del prefascio costante) {lean="none: identifying the sheafification of the constant presheaf with the sheaf of locally constant maps needs the universal property of sheafification for this pair, which is long"}
Per ogni insieme $A$, la fascificazione del prefascio costante $P_A$ è il fascio costante $\underline{A}$. Se $U$ ha $n$ componenti e ciascuna è aperta, allora $\underline{A}(U) \cong A^n$.
:::

::: proof
Per la @sec:shv-etale, $\operatorname{Et}(P_A) = X \times A$ con $A$ discreto. Le sue sezioni continue su $U$ sono le applicazioni continue $U \to A$, le funzioni localmente costanti. Una funzione di questo tipo è costante su ogni insieme connesso, e le componenti sono aperte, quindi è la scelta di un valore su ogni componente.
:::

Su tutte le $29$ topologie su $3$ punti, il programma trova $|\underline{\{0, 1\}}(U)| = 2^k$ per un insieme aperto $U$ con $k$ componenti.

## Fasci grattacielo

::: definition def:shv-skyscraper (Fascio grattacielo)
Sia $x \in X$ e sia $A$ un insieme. Il **fascio grattacielo** $x_\ast A$ ha $x_\ast A(U) = A$ quando $x \in U$ e un insieme con un punto quando $x \notin U$. Le sue applicazioni di restrizione sono l'identità di $A$ e le applicazioni verso un punto.
:::

::: lean def:shv-skyscraper
:::

È un fascio: un ricoprimento di un insieme aperto $U$ con $x \in U$ ha un elemento $U_i$ che contiene $x$. La restrizione a $U_i$ è l'identità di $A$, quindi la località vale, e una famiglia compatibile si incolla nella sua componente su $U_i$. La sua spiga in $y$ è $A$ quando ogni intorno aperto di $y$ contiene $x$, cioè quando $y$ appartiene alla chiusura di $\{x\}$, e un punto altrimenti. La @fig:shv-skyscraper mostra due esempi, e nello spazio di Sierpiński, dove $\{1\}$ è aperto, $1_\ast A$ ha spiga $A$ in entrambi i punti.

::: figure fig:shv-skyscraper {fig=f6-shv-skyscraper width=0.95}
Fasci grattacielo. A sinistra: il fascio grattacielo in $0$ su $\mathbb{R}$ con valore $A$: $F(U) = A$ quando $0 \in U$, e $F(U)$ è un punto quando $0 \notin U$. La sua spiga è $A$ in $0$ e un punto in ogni $x \ne 0$. A destra: il fascio grattacielo in $a$ sullo spazio span, con $|A| = 3$. Gli insiemi $F(\varnothing)$, $F(\{a\})$, $F(\{b\})$, $F(\{a, b\})$, $F(X)$ hanno $1$, $3$, $1$, $3$ e $3$ elementi. Le spighe sono $A$ in $a$ e in $c$, e un punto in $b$, poiché la chiusura di $\{a\}$ è $\{a, c\}$.
:::

## Fasci di gruppi abeliani

I fasci di gruppi abeliani con i morfismi di prefasci di gruppi formano una categoria $\mathsf{Sh}(X, \mathsf{Ab})$. La costruzione di $F^{\#}$ conserva la struttura di gruppo, poiché le spighe sono gruppi abeliani e i germi si sommano punto per punto.

::: theorem thm:shv-abelian (I fasci di gruppi abeliani formano una categoria abeliana)
La categoria $\mathsf{Sh}(X, \mathsf{Ab})$ è abeliana (@def:abc-abelian). Il nucleo di $\varphi \colon F \to G$ è $U \mapsto \ker \varphi_U$, e il suo conucleo è la fascificazione del prefascio $U \mapsto G(U) / \varphi_U(F(U))$. Nuclei, conuclei e immagini commutano con il passaggio alle spighe, e una successione è esatta esattamente quando è esatta su ogni spiga.
:::

::: proof
Le somme di morfismi sono prese sezione per sezione, e $U \mapsto F(U) \times G(U)$ è un fascio, la somma diretta. Se $\varphi(s)$ è $0$ su ogni insieme di un ricoprimento, è $0$ per località, quindi i nuclei $\ker \varphi_U$ formano un fascio, ed è il nucleo in $\mathsf{Sh}(X, \mathsf{Ab})$. Il prefascio quoziente $Q$ è un conucleo tra prefasci. La fascificazione è un aggiunto sinistro, quindi conserva i colimiti (@thm:adj-preserves-limits), e $Q^{\#}$ è il conucleo tra fasci. Una spiga è un colimite filtrante. I colimiti filtranti e i limiti finiti di gruppi abeliani si calcolano sugli insiemi sottostanti, quindi commutano per il @thm:lim-filtered-commute, e i colimiti commutano con i colimiti. Con $Q_x \cong Q^{\#}_x$, il nucleo e il conucleo di $\varphi$ hanno spighe $\ker \varphi_x$ e $G_x / \varphi_x(F_x)$.

Sia $\varphi$ un monomorfismo, così che il suo nucleo è $0$. Il morfismo canonico da $F$ al nucleo di $G \to \operatorname{coker} \varphi$ è una biiezione su ogni spiga, poiché questo vale per i gruppi abeliani. Quindi è un isomorfismo per il @thm:shv-stalks-iso. Dualmente, un epimorfismo è il conucleo del suo nucleo. L'esattezza confronta un'immagine con un nucleo, ed entrambi commutano con le spighe, quindi il @thm:shv-stalks-iso permette di deciderla sulle spighe.
:::

::: lean thm:shv-abelian
:::

::: example ex:shv-abelian (Nuclei e conuclei di fasci)
1. *Un nucleo.* Sia $S$ il fascio delle funzioni lisce sugli insiemi aperti di $\mathbb{R}$, e $\partial \colon S \to S$ la derivata, un morfismo di fasci di gruppi abeliani. Una funzione liscia con derivata $0$ è costante su ogni componente, quindi $\ker \partial = \underline{\mathbb{R}}$.
2. *Un conucleo senza fascificazione.* Un insieme aperto di $\mathbb{R}$ è un'unione disgiunta di intervalli aperti, e su ogni intervallo una funzione liscia ha una primitiva liscia. Quindi ogni $\partial_U$ è suriettiva, il conucleo come prefascio è $0$, e $0 \to \underline{\mathbb{R}} \to S \to S \to 0$ è esatta su ogni insieme aperto.
3. *Un conucleo con fascificazione.* Nella @prop:shv-exponential, il conucleo come prefascio di $\exp$ è $0$ su ogni disco piccolo e diverso da $0$ su $\mathbb{C} \setminus \{0\}$. Il conucleo in $\mathsf{Sh}(X, \mathsf{Ab})$ è la sua fascificazione, che è $0$.
:::

Il conucleo richiede la fascificazione: il prefascio quoziente non è necessariamente un fascio, anche quando ogni applicazione sulle spighe è suriettiva.

::: proposition prop:shv-exponential (L'esponenziale è suriettivo solo localmente) {lean="none: local logarithms give exactness on stalks, but the proof that the identity of the punctured complex plane has no continuous logarithm needs a winding argument, which is long"}
Su $X = \mathbb{C} \setminus \{0\}$, la successione di fasci di gruppi abeliani $0 \to \underline{2 \pi i \mathbb{Z}} \to C(-, \mathbb{C}) \to C(-, \mathbb{C}^\times) \to 0$, con l'inclusione e $f \mapsto \exp \circ f$, è esatta. L'applicazione $C(X, \mathbb{C}) \to C(X, \mathbb{C}^\times)$ non è suriettiva.
:::

::: proof
L'applicazione è un omomorfismo dall'addizione alla moltiplicazione. Il suo nucleo consiste nelle applicazioni continue a valori in $2 \pi i \mathbb{Z}$, che sono quelle localmente costanti. Sulle spighe è suriettiva: per $g \in C(U, \mathbb{C}^\times)$ e $x \in U$, $g$ manda un disco piccolo intorno a $x$ nel disco intorno a $g(x)$ di raggio $|g(x)|$. Su quel disco $w \mapsto \log g(x) + \operatorname{Log}(w / g(x))$ è un logaritmo continuo, con il logaritmo principale $\operatorname{Log}$ sul semipiano destro. Supponiamo $\exp \circ f = z$ su $X$. Allora $f(e^{it}) - it \in 2 \pi i \mathbb{Z}$ è continua in $t \in [0, 2 \pi]$, quindi è costante. Per $t = 0$ e $t = 2 \pi$ dà $f(1) = f(1) - 2 \pi i$, una contraddizione.
:::

Quindi il conucleo come prefascio è $0$ su ogni disco piccolo e diverso da $0$ su $X$. La sua fascificazione è $0$, poiché le sue spighe sono $0$, e la successione è esatta benché $\exp$ non sia suriettiva sulle sezioni globali.

::: check chk:shv-sheafification
1. Qual è la fascificazione del prefascio delle applicazioni continue limitate su $\mathbb{R}$?
2. Nello spazio span, quanto vale $(a_\ast A)(\{b\})$, e qual è la spiga di $a_\ast A$ in $c$?
3. Un morfismo di fasci di gruppi abeliani che è suriettivo su ogni spiga è un epimorfismo in $\mathsf{Sh}(X, \mathsf{Ab})$?
:::
