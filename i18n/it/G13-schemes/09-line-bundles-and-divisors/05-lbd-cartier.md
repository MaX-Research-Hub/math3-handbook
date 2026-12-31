---
title: Divisori di Cartier
source: content/G13-schemes/09-line-bundles-and-divisors/05-lbd-cartier.md
source_hash: "cf896a8a"
translator: agent
reviewed_by: ""
---

## Equazioni locali

Un divisore di Weil è una somma di sottoinsiemi chiusi. Un divisore di Cartier è un insieme di equazioni locali. Ha senso su ogni schema integro, normale o meno. Sia $X$ uno schema integro con campo delle funzioni $K = K(X)$.

::: definition def:lbd-cartier (Divisore di Cartier) {lean="none: Mathlib has no Cartier divisors"}
Un **divisore di Cartier** su $X$ è dato da un ricoprimento aperto $X = \bigcup_i U_i$ con $U_i$ non vuoti ed elementi $f_i \in K^\times$ tali che $f_i/f_j \in \mathcal{O}_X(U_i \cap U_j)^\times$ per ogni $i, j$. Gli $f_i$ sono le sue *equazioni locali*. Due famiglie $(U_i, f_i)$ e $(V_j, g_j)$ danno lo stesso divisore di Cartier se $f_i/g_j \in \mathcal{O}_X(U_i \cap V_j)^\times$ per ogni $i, j$.
:::

Quindi un divisore di Cartier è una sezione globale del fascio quoziente $\mathcal{K}^\times/\mathcal{O}_X^\times$, dove $\mathcal{K}$ è il fascio costante di valore $K$. Poiché $X$ è irriducibile, $\mathcal{K}(U) = K$ per ogni aperto non vuoto $U$. Scrivi il gruppo additivamente: $D + E$ ha le equazioni locali $f_ig_i$ su un ricoprimento comune. Per $f \in K^\times$ il divisore di Cartier *principale* $\operatorname{div} f$ ha un'unica equazione locale $f$ su $X$. Scrivi $D \sim E$ se $D - E$ è principale.

Su uno schema che non è integro serve un fascio che sostituisca $\mathcal{K}$. La sua descrizione usuale, con gli anelli totali delle frazioni degli anelli $\mathcal{O}_X(U)$, in generale non dà un prefascio. Kleiman spiega gli errori che ne derivano [@kleiman1979]. Noi non abbiamo bisogno di questo fascio.

::: definition def:lbd-sheaf-of-divisor (Il fascio di un divisore) {lean="none: the definition uses Cartier divisors, which Mathlib does not have"}
Sia $D$ un divisore di Cartier su $X$ con equazioni locali $f_i$ su $U_i$. Il **fascio di un divisore di Cartier** $D$ è il sottomodulo $\mathcal{O}_X(D)$ di $\mathcal{K}$ generato da $f_i^{-1}$ su $U_i$.
:::

È ben definito, poiché $f_i^{-1}$ e $f_j^{-1}$ differiscono per un'unità su $U_i \cap U_j$. È invertibile con base $f_i^{-1}$ su $U_i$. Un elemento non nullo $g \in K$ è una sezione di $\mathcal{O}_X(D)$ su $U_i$ esattamente quando $gf_i \in \mathcal{O}_X(U_i)$. Quindi le sezioni sono le funzioni i cui poli sono al più quelli permessi da $D$.

::: example ex:lbd-hyperplane (Multipli di un iperpiano)
Sia $A$ un dominio e $H = V_+(x_0)$ in $\mathbb{P}^n_A$, con equazione locale $x_0/x_i$ su $U_i$. Il fascio $\mathcal{O}(dH)$ ha base $(x_i/x_0)^d$ su $U_i$. Quindi $s \mapsto s/x_0^d$ è un isomorfismo $\mathcal{O}(d) \to \mathcal{O}(dH)$. Per $d \geq 0$ e $n \geq 1$ le sezioni sono le frazioni $F/x_0^d$ con $F$ una forma di grado $d$.
:::

::: theorem thm:lbd-cartier-pic (Divisori di Cartier e fibrati in rette) {lean="none: the statement uses Cartier divisors, which Mathlib does not have"}
Sia $X$ uno schema integro.

1. L'applicazione $D \mapsto \mathcal{O}_X(D)$ è una biiezione dai divisori di Cartier ai sottomoduli invertibili di $\mathcal{K}$. Soddisfa $\mathcal{O}_X(D) \otimes \mathcal{O}_X(E) \cong \mathcal{O}_X(D + E)$ e $\mathcal{O}_X(D)^\vee \cong \mathcal{O}_X(-D)$.
2. Si ha $\mathcal{O}_X(D) \cong \mathcal{O}_X(E)$ esattamente quando $D \sim E$.
3. Ogni fascio invertibile su $X$ è isomorfo a qualche $\mathcal{O}_X(D)$.

Quindi il gruppo dei divisori di Cartier modulo quelli principali è isomorfo a $\operatorname{Pic}(X)$.
:::

::: proof
1. Sia $\mathcal{L} \subseteq \mathcal{K}$ invertibile. Su ogni elemento di un ricoprimento ha una base $e_i \in K^\times$. Gli $f_i = e_i^{-1}$ sono equazioni locali di un divisore di Cartier, poiché due basi differiscono per un'unità. È l'unico $D$ tale che $\mathcal{O}_X(D) = \mathcal{L}$. La moltiplicazione di $K$ dà un morfismo $\mathcal{O}_X(D) \otimes \mathcal{O}_X(E) \to \mathcal{O}_X(D + E)$. Manda la base $f_i^{-1} \otimes g_i^{-1}$ nella base $(f_ig_i)^{-1}$, quindi è un isomorfismo. Per $E = -D$ ottieni il duale.
2. Per la parte 1 basta considerare $E = 0$. Se $D = \operatorname{div} f$, allora $\mathcal{O}_X(D) = \mathcal{O}_Xf^{-1} \cong \mathcal{O}_X$. Viceversa, sia $\mathcal{O}_X \to \mathcal{O}_X(D)$ un isomorfismo e sia $h \in K^\times$ l'immagine di $1$. Allora $\mathcal{O}_X(D) = \mathcal{O}_Xh = \mathcal{O}_X(\operatorname{div} h^{-1})$. Quindi $D = \operatorname{div} h^{-1}$ per la parte 1.
3. Sia $\mathcal{L}$ invertibile e $\eta$ il punto generico di $X$. La spiga $\mathcal{L}_\eta$ è uno spazio vettoriale di dimensione $1$ su $\mathcal{O}_{X, \eta} = K$. Scegli un isomorfismo $\mathcal{L}_\eta \cong K$. Le applicazioni $\mathcal{L}(U) \to \mathcal{L}_\eta$ per $U$ aperto non vuoto danno un morfismo $\mathcal{L} \to \mathcal{K}$. È iniettivo: su un aperto dove $\mathcal{L}$ ha una base, è l'applicazione iniettiva di una funzione nel suo germe in $\eta$ (@prop:schm-function-field), seguita dalla moltiplicazione per un elemento di $K^\times$. Quindi $\mathcal{L}$ è isomorfo a un sottomodulo invertibile di $\mathcal{K}$, e la parte 1 si applica.
:::

Per $X = \operatorname{Spec} A$ con $A$ un dominio, i sottomoduli invertibili di $\mathcal{K}$ sono i fasci degli ideali frazionari invertibili. Quindi il teorema contiene la prima parte della @prop:lbd-dedekind.

## Divisori effettivi

Se tutte le equazioni locali sono funzioni regolari, esse definiscono un sottoschema chiuso. Questo ha senso su ogni schema.

::: definition def:lbd-effective (Divisore di Cartier effettivo) {lean="none: the definition uses Cartier divisors, which Mathlib does not have"}
Un **divisore di Cartier effettivo** su uno schema $X$ è un sottoschema chiuso $D$ il cui [[sheaf-of-ideals|fascio di ideali]] $\mathcal{I}_D$ è invertibile. Equivalentemente, $X$ ha un ricoprimento con aperti affini $\operatorname{Spec} A$ su cui $D$ è dato da un'unica equazione $f = 0$, con $f \in A$ che non è un divisore dello zero.
:::

Le due definizioni coincidono, poiché $A \to fA$, $a \mapsto af$, è iniettiva esattamente quando $f$ non è un divisore dello zero. Su uno schema integro i divisori di Cartier effettivi sono i divisori di Cartier con $f_i \in \mathcal{O}_X(U_i)$. Allora
$$ \mathcal{I}_D = \mathcal{O}_X(-D) , $$ {#eq:lbd-ideal-sheaf}
poiché tutti e due hanno base $f_i$ su $U_i$. Usa questa uguaglianza come definizione di $\mathcal{O}_X(-D)$ per $D$ effettivo su uno schema arbitrario, e poni $\mathcal{O}_X(D) = \mathcal{I}_D^\vee$. L'inclusione $\mathcal{I}_D \to \mathcal{O}_X$ è una sezione di $\mathcal{I}_D^\vee$. La chiamiamo la *sezione canonica* $1_D$ di $\mathcal{O}_X(D)$. Su uno schema integro è la funzione $1 \in K$.

::: example ex:lbd-effective (Quali equazioni vanno bene)
1. In $\operatorname{Spec}\mathbb{Z}[x]$ l'equazione $6 = 0$ dà un divisore di Cartier effettivo, l'unione delle fibre sopra $2$ e $3$. L'equazione $x^2 = 0$ dà un divisore non ridotto.
2. Sia $X = \operatorname{Spec} k[x, \varepsilon]/(\varepsilon^2)$. L'equazione $x = 0$ dà un divisore di Cartier effettivo, lo schema $\operatorname{Spec} k[\varepsilon]/(\varepsilon^2)$. L'equazione $\varepsilon = 0$ non ne dà uno, poiché $\varepsilon \cdot \varepsilon = 0$. Il suo sottoschema chiuso è la retta $\operatorname{Spec} k[x]$, che ha gli stessi punti di $X$.
3. L'origine di $\mathbb{A}^2_k$ non è un divisore di Cartier effettivo. Il suo ideale $(x, y)$ richiede due generatori nell'origine.
:::

Sia $\mathcal{L}$ invertibile su $X$ e $s \in \Gamma(X, \mathcal{L})$. Lo *schema degli zeri* $Z(s)$ è il sottoschema chiuso il cui fascio di ideali è generato da $s/e$ su ogni aperto dove $\mathcal{L}$ ha una base $e$. Un'altra base cambia $s/e$ per un'unità. La sezione $s$ è *regolare* se ogni $s/e$ di questo tipo non è un divisore dello zero negli anelli locali. Su uno schema integro ogni sezione $s \neq 0$ è regolare.

::: proposition prop:lbd-zeros (I divisori sono zeri di sezioni) {lean="none: the statement uses Cartier divisors, which Mathlib does not have"}
Sia $X$ uno schema.

1. Se $s$ è una sezione regolare di $\mathcal{L}$, allora $Z(s)$ è un divisore di Cartier effettivo ed esiste un isomorfismo $\mathcal{O}_X(Z(s)) \cong \mathcal{L}$ che manda la sezione canonica in $s$.
2. Per ogni divisore di Cartier effettivo $D$ la sezione canonica $1_D$ è regolare, e $Z(1_D) = D$.
:::

::: proof
1. Il morfismo $\mathcal{L}^\vee \to \mathcal{O}_X$, $\lambda \mapsto \lambda(s)$, manda la base duale $e^\vee$ in $s/e$. Quindi la sua immagine è il fascio di ideali di $Z(s)$, ed è iniettivo poiché $s$ è regolare. Quindi $\mathcal{I}_{Z(s)} \cong \mathcal{L}^\vee$. L'isomorfismo duale è $\mathcal{L} \cong \mathcal{O}_X(Z(s))$. Rispetto a questo isomorfismo $s$, come applicazione $\lambda \mapsto \lambda(s)$ su $\mathcal{L}^\vee$, corrisponde all'inclusione di $\mathcal{I}_{Z(s)}$.
2. Sia $f$ un'equazione locale di $D$. Allora $f$ è una base di $\mathcal{I}_D$, e $1_D = f \cdot f^\vee$. Quindi $1_D/f^\vee = f$.
:::

Per l'ideale $P$ della @sec:lbd-opening la sezione $2$ di $\widetilde{P}$ ha schema degli zeri $\operatorname{Spec} A/P$, un punto ridotto. Quindi $\widetilde{P} \cong \mathcal{O}_X(P)$ con $P$ come divisore. Come fascio di ideali, $\widetilde{P} = \mathcal{O}_X(-P)$. Tutte e due le cose sono vere, perché $2P \sim 0$.

::: check chk:lbd-cartier
1. Trova le equazioni locali su $\mathbb{P}^1_k$ del divisore di Cartier del punto $(1 : 1)$. Quale $\mathcal{O}(d)$ è il suo fascio?
2. Sia $D$ il divisore del punto $0$ su $\mathbb{A}^1_k$. Calcola $\Gamma(\mathbb{A}^1_k, \mathcal{O}(nD))$ per $n \in \mathbb{Z}$.
3. Quale degli elementi $x$, $y$, $x + y$ definisce un divisore di Cartier effettivo su $\operatorname{Spec} k[x, y]/(xy)$?
4. Il fascio $\mathcal{O}(1)$ su $\mathbb{P}^2_k$ ha la sezione $x_0$, e $\mathcal{O}(3)$ ha la sezione $x_0x_1^2$. Trova gli schemi degli zeri e indica in quali punti $Z(x_0x_1^2)$ non è ridotto.
:::
