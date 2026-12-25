---
title: Immagini diretta e inversa
source: content/F6-category-theory/12-sheaves/07-shv-images.md
source_hash: "8b7758ba"
translator: agent
reviewed_by: ""
---

Questa sezione sposta i fasci lungo un'applicazione continua $f \colon X \to Y$. I fasci su $X$ vengono spinti in avanti tramite le controimmagini degli insiemi aperti, i fasci su $Y$ vengono tirati indietro tramite i germi, e i due funtori sono aggiunti.

## I due funtori

::: definition def:shv-images (Immagine diretta e controimmagine)
Sia $f \colon X \to Y$ continua. Per un fascio $F$ su $X$, l'**immagine diretta del fascio** $f_\ast F$ è il fascio su $Y$ con $f_\ast F(V) = F(f^{-1}(V))$ e con le applicazioni di restrizione di $F$. Per un fascio $G$ su $Y$, la **controimmagine del fascio** $f^{-1} G$ è la fascificazione del prefascio
$$ P(U) = \operatorname{colim}_{V \supseteq f(U)} G(V) , $$ {#eq:shv-inverse-image}
con colimite sugli insiemi aperti $V$ di $Y$ che contengono $f(U)$, ordinati per inclusione inversa.
:::

::: lean def:shv-images
:::

Gli insiemi $f^{-1}(V)$ sono aperti poiché $f$ è continua (@def:tmap-continuous), e le controimmagini di un ricoprimento di $V$ ricoprono $f^{-1}(V)$, quindi $f_\ast F$ è un fascio. Il colimite nell'@eq:shv-inverse-image è filtrante, come per una spiga. Per ogni aperto $V \ni f(x)$, l'insieme aperto $f^{-1}(V)$ contiene $x$ e $f(f^{-1}(V)) \subseteq V$. Quindi il doppio colimite per la spiga di $P$ in $x$ è il colimite sui $V \ni f(x)$, e le spighe di $P$, e per il @thm:shv-sheafification quelle di $f^{-1} G$, sono
$$ (f^{-1} G)_x \cong G_{f(x)} . $$ {#eq:shv-inverse-stalk}
In termini di spazi étalé, $f^{-1} G$ è il fascio delle sezioni continue dell'applicazione da $\{ (x, g) : g \in G_{f(x)} \} \subseteq X \times \operatorname{Et}(G)$ a $X$.

::: theorem thm:shv-image-adjunction (La controimmagine è aggiunta sinistra dell'immagine diretta)
Per un'applicazione continua $f \colon X \to Y$, la controimmagine $f^{-1} \colon \mathsf{Sh}(Y) \to \mathsf{Sh}(X)$ è aggiunta sinistra dell'immagine diretta $f_\ast \colon \mathsf{Sh}(X) \to \mathsf{Sh}(Y)$ (@def:adj-adjunction).
:::

::: proof
Sia $G$ un fascio su $Y$ e $F$ un fascio su $X$. Per la @def:shv-sheafification, i morfismi $f^{-1} G \to F$ corrispondono ai morfismi di prefasci $P \to F$. Per la proprietà universale del colimite, un morfismo di questo tipo è una famiglia di applicazioni $\alpha_{U, V} \colon G(V) \to F(U)$ per $f(U) \subseteq V$, compatibile con le restrizioni in $U$ e in $V$. Un morfismo $G \to f_\ast F$ è una famiglia di applicazioni $\beta_V \colon G(V) \to F(f^{-1}(V))$, naturale in $V$. Ora $f(U) \subseteq V$ vale esattamente quando $U \subseteq f^{-1}(V)$. Quindi $\beta$ dà $\alpha_{U, V}(t) = \beta_V(t)|_U$, e $\alpha$ dà $\beta_V = \alpha_{f^{-1}(V), V}$. Le due assegnazioni sono inverse e naturali in $F$ e $G$.
:::

::: lean thm:shv-image-adjunction
:::

La @fig:shv-images disegna i due funtori e verifica l'aggiunzione in un caso piccolo.

::: figure fig:shv-images {fig=f6-shv-images width=0.95}
Immagine diretta e controimmagine lungo un'applicazione continua. A sinistra: un'applicazione continua $f \colon X \to Y$ dà l'immagine diretta $f_\ast \colon \mathsf{Sh}(X) \to \mathsf{Sh}(Y)$ e la controimmagine $f^{-1} \colon \mathsf{Sh}(Y) \to \mathsf{Sh}(X)$, con $f^{-1} \dashv f_\ast$. A destra: per l'applicazione $f$ dallo spazio discreto $\{p, q\}$ a un punto, un fascio $F$ su $\{p, q\}$ è una coppia di insiemi, e $f_\ast F = F(p) \times F(q)$. Per $|A| = 2$, $|F(p)| = 2$ e $|F(q)| = 3$, il programma conta $2^2 \cdot 3^2 = 36$ morfismi $f^{-1} A \to F$ e $6^2 = 36$ applicazioni $A \to f_\ast F$, e verifica che la biiezione dell'aggiunzione le metta in corrispondenza.
:::

::: example ex:shv-images (Tre coppie di immagini)
1. *Un sottoinsieme aperto.* Per l'inclusione $j \colon U \to X$ di un insieme aperto, $j_\ast F(V) = F(V \cap U)$. Per $W \subseteq U$ aperto, $W$ è il più piccolo insieme aperto di $X$ che contiene $W$, quindi $j^{-1} G(W) = G(W)$, la restrizione di $G$ agli aperti contenuti in $U$.
2. *Un'applicazione a un punto.* Per $f \colon X \to \{\ast\}$, $f_\ast F$ è l'insieme $F(X)$ delle sezioni globali. Il prefascio dell'@eq:shv-inverse-image è il prefascio costante $P_A$, quindi $f^{-1} A = \underline{A}$ per la @prop:shv-constant. L'aggiunzione dice che un morfismo $\underline{A} \to F$ è un'applicazione $A \to F(X)$, come nella @fig:shv-images.
3. *Un punto.* Per l'inclusione $i \colon \{x\} \to X$, $i_\ast A$ è il fascio grattacielo $x_\ast A$ della @def:shv-skyscraper, il che ne spiega la notazione. Per l'@eq:shv-inverse-stalk, $i^{-1} G = G_x$. L'aggiunzione dà $\operatorname{Hom}(G_x, A) \cong \operatorname{Hom}(G, x_\ast A)$.
:::

Per $g \colon Y \to Z$, l'uguaglianza $(g \circ f)^{-1}(W) = f^{-1}(g^{-1}(W))$ dà $(g \circ f)_\ast = g_\ast \circ f_\ast$. Quindi anche gli aggiunti sinistri coincidono a meno di isomorfismo, $(g \circ f)^{-1} \cong f^{-1} \circ g^{-1}$, poiché gli aggiunti sono unici a meno di isomorfismo.

## Funzioni olomorfe {#sec:shv-link-n5 link=N5}

Questa sezione collega il capitolo a N5, e il resto del libro non dipende da essa. Le funzioni olomorfe sugli insiemi aperti di $\mathbb{C}$ formano un fascio $\mathcal{O}$, poiché essere olomorfa è una condizione locale, come nella @prop:shv-continuous. Un germe in $z_0$ è una serie di potenze in $z - z_0$ con raggio di convergenza positivo. Per il teorema dell'identità, una sezione su un insieme aperto connesso è determinata dal suo germe in un punto. Quindi, a differenza di quello di $C$, lo spazio étalé di $\mathcal{O}$ è di Hausdorff. Il prolungamento analitico di un germe lungo i cammini descrive una componente connessa di $\operatorname{Et}(\mathcal{O})$. Per il germe di un logaritmo in $1$, questa componente è la superficie di Riemann del logaritmo, uno spazio su $\mathbb{C} \setminus \{0\}$ come l'elica della @fig:shv-covering. L'esponenziale complesso e il numero di avvolgimento della @prop:shv-exponential riappaiono in N5.

G13 costruisce schemi da fasci di anelli, e G7 studia le funzioni regolari sulle varietà, che formano un fascio. G4 lavora con funzioni lisce su varietà, che formano anch'esse un fascio, e G5 studia i rivestimenti e i fasci localmente costanti.

::: check chk:shv-images
1. Per $f \colon \{p, q\} \to \{\ast\}$ e il fascio $F$ della figura, quanto vale $f^{-1} f_\ast F$?
2. Per l'inclusione $j$ di $(0, 1)$ in $\mathbb{R}$, quanto vale $j_\ast \underline{\mathbb{Z}}$ su $(-1, 2)$?
3. Qual è la spiga di $f^{-1} G$ in $x$ quando $f$ è un'applicazione costante di valore $y$?
:::
