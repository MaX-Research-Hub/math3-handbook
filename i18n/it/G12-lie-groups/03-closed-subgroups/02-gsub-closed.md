---
title: Il teorema del sottogruppo chiuso
source: content/G12-lie-groups/03-closed-subgroups/02-gsub-closed.md
source_hash: "270b13ea"
translator: agent
reviewed_by: ""
---

Un sottogruppo di $GL(n, \mathbb{R})$ che è un insieme chiuso è un gruppo di Lie. G4 dimostra questo [[closed-subgroup-theorem|teorema del sottogruppo chiuso]] (@thm:lgp-closed-subgroup) con prodotti di matrici $e^Xe^Y$. In un gruppo di Lie generale non ci sono matrici. L'applicazione esponenziale ne prende il posto, e il lavoro lo fa un lemma sulle successioni.

Sia $G$ un gruppo di Lie con algebra di Lie $\mathfrak{g}$, e sia $H$ un sottogruppo chiuso. Fissa una norma su $\mathfrak{g}$. Se $H$ deve essere un gruppo di Lie, la sua algebra di Lie deve essere
$$ \mathfrak{h} = \{ X \in \mathfrak{g} : \exp(tX) \in H \text{ per ogni } t \in \mathbb{R} \} . $$ {#eq:gsub-algebra}

## Limiti di direzioni

::: lemma lem:gsub-limit (Limiti di direzioni) {lean="none: Mathlib has no exponential map of a Lie group"}
Sia $H$ un sottogruppo chiuso di $G$. Siano $X_k \in \mathfrak{g}$ con $X_k \ne 0$, $X_k \to 0$ e $\exp X_k \in H$ per ogni $k$. Se $X_k/|X_k| \to X$, allora $X \in \mathfrak{h}$.
:::

::: proof
Fissa $t \in \mathbb{R}$, e sia $m_k$ il più grande intero tale che $m_k|X_k| \le t$. Allora $\big| m_k|X_k| - t \big| \le |X_k| \to 0$. Quindi
$$ m_kX_k = \big( m_k|X_k| \big) \, \frac{X_k}{|X_k|} \longrightarrow tX . $$
Ora $\exp(m_kX_k) = (\exp X_k)^{m_k} \in H$. L'applicazione esponenziale è continua e $H$ è chiuso, quindi $\exp(tX) \in H$.
:::

Il lemma dice che una successione di elementi di $H$ che tende a $e$ dà origine a un intero sottogruppo a un parametro di $H$, se le sue direzioni convergono (@fig:gsub-limit). Passi piccoli in direzione quasi $X$ si sommano in un cammino lungo nella direzione $X$. Gli elementi $X_k$ non stanno per forza in $\mathfrak{h}$.

::: figure fig:gsub-limit {fig=g12-gsub-limit width=1.0}
Il lemma sui limiti di direzioni. (a) Logaritmi $X_k$ di elementi di $H$, con i loro multipli $m_kX_k$ vicini alla circonferenza di raggio $t$. Le direzioni tendono a $X$, e gli ultimi multipli tendono a $tX$. (b) La retta densa $L$ di pendenza $\sqrt 2$ sul toro, con i suoi ritorni sull'asse verticale. Tendono a $(0, 0)$ nella direzione $(0, 1)$. Ma $(0, t)$ sta in $L$ solo per un'infinità numerabile di $t$. Il lemma non vale, perché $L$ non è chiuso.
:::

## Il teorema

::: theorem thm:gsub-closed-subgroup (I sottogruppi chiusi sono gruppi di Lie) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
Sia $H$ un sottogruppo chiuso di un gruppo di Lie $G$. Allora $H$ è una [[embedded-submanifold|sottovarietà regolare]] di $G$ e un gruppo di Lie con questa struttura liscia. La sua algebra di Lie è la sottoalgebra $\mathfrak{h}$ dell'@eq:gsub-algebra.
:::

::: proof
*Passo 1: $\mathfrak{h}$ è una sottoalgebra, e $\operatorname{Ad}(h)\mathfrak{h} = \mathfrak{h}$ per $h \in H$.* Per definizione $\mathfrak{h}$ contiene i multipli dei suoi elementi. Siano $X, Y \in \mathfrak{h}$ con $X + Y \ne 0$. Per $k$ grande la formula di Baker-Campbell-Hausdorff (@thm:gexp-dynkin, con @eq:gexp-remainder) dà
$$ \exp(X/k) \exp(Y/k) = \exp Z_k , \qquad Z_k = \frac{1}{k}(X + Y) + O(k^{-2}) . $$ {#eq:gsub-sum}
Quindi $Z_k \to 0$, e $Z_k \ne 0$ per $k$ grande. La direzione $Z_k/|Z_k|$ tende a $(X + Y)/|X + Y|$, e $\exp Z_k \in H$. Per il @lem:gsub-limit, $X + Y \in \mathfrak{h}$. Per $h \in H$ e $Y \in \mathfrak{h}$ si ha $\exp(t\operatorname{Ad}(h)Y) = h\exp(tY)h^{-1} \in H$ per il @thm:gliea-ad, quindi $\operatorname{Ad}(h)Y \in \mathfrak{h}$. Per $X, Y \in \mathfrak{h}$ la curva $\operatorname{Ad}(\exp tX)Y$ sta quindi nello spazio vettoriale $\mathfrak{h}$, e così anche la sua derivata $[X, Y]$ in $t = 0$.

*Passo 2: vicino a $e$, solo $\exp \mathfrak{h}$ sta in $H$.* Scegli uno spazio vettoriale $\mathfrak{m}$ tale che $\mathfrak{g} = \mathfrak{m} \oplus \mathfrak{h}$. Affermazione: esiste un $\varepsilon > 0$ con la proprietà seguente: se $Y \in \mathfrak{m}$, $|Y| < \varepsilon$ e $\exp Y \in H$, allora $Y = 0$. In caso contrario esistono $Y_k \in \mathfrak{m}$ con $Y_k \ne 0$, $Y_k \to 0$ e $\exp Y_k \in H$. La sfera unitaria di $\mathfrak{m}$ è compatta, quindi si può estrarre una sottosuccessione con $Y_k/|Y_k| \to Y \in \mathfrak{m}$ e $|Y| = 1$. Per il @lem:gsub-limit, $Y \in \mathfrak{h}$. Ma $\mathfrak{m} \cap \mathfrak{h} = \{0\}$, e questa è e questa è una contraddizione.

*Passo 3: una [[slice-chart|carta a fette]] in $e$.* Sia
$$ \Phi \colon \mathfrak{m} \times \mathfrak{h} \to G , \qquad \Phi(Y, X) = \exp Y \, \exp X . $$ {#eq:gsub-phi}
Il suo differenziale in $(0, 0)$ è $(Y, X) \mapsto Y + X$, che è invertibile. Per il teorema della funzione inversa esistono palle $U_{\mathfrak{m}}$ e $U_{\mathfrak{h}}$ attorno a $0$ tali che $\Phi$ è un diffeomorfismo di $U_{\mathfrak{m}} \times U_{\mathfrak{h}}$ su un insieme aperto $W$. Scegli il raggio di $U_{\mathfrak{m}}$ minore di $\varepsilon$. Sia $\exp Y \exp X \in W \cap H$. Allora $\exp Y \in H$, e $Y = 0$ per il Passo 2. Quindi
$$ H \cap W = \Phi(\{0\} \times U_{\mathfrak{h}}) = \exp U_{\mathfrak{h}} . $$ {#eq:gsub-slice}

*Passo 4: tutto $H$.* Per l'@eq:gsub-slice, $\Phi^{-1}$ è una carta a fette per $H$ in $e$. Per $h \in H$ l'applicazione $L_h$ è un diffeomorfismo di $G$ con $L_h(H) = H$, quindi trasporta la carta a fette in una carta a fette in $h$. Per il @thm:sie-slice-chart, $H$ è una sottovarietà regolare con $T_eH = \mathfrak{h}$. Il prodotto $H \times H \to G$ e l'inverso $H \to G$ sono lisci a valori in $H$. Quindi sono lisci come applicazioni in $H$, per il @thm:sie-immersed-smooth, e $H$ è un gruppo di Lie. L'inclusione $H \to G$ è un omomorfismo di gruppi di Lie. Quindi per il @thm:lgp-homomorphism la parentesi di Lie e l'applicazione esponenziale di $\mathfrak{h}$ sono quelle di $\mathfrak{g}$.
:::

I casi $\mathfrak{h} = 0$ e $\mathfrak{h} = \mathfrak{g}$ sono ammessi. Nel primo, $H \cap W = \{e\}$ e $H$ è discreto. Nel secondo, $H$ è aperto. La @fig:gsub-chart mostra l'insieme $W$, diviso in pezzi delle classi laterali $gH$ dalla coordinata $Y$.

::: figure fig:gsub-chart {fig=g12-gsub-chart width=1.0}
Un intorno $W$ di $e$, per $G = T^2$ e $H = L_{2/3}$. (a) $W$ sul toro. La circonferenza $H$ ritorna nell'intorno di $e$, e il suo filo successivo è alla distanza $1/\sqrt{13} \approx 0.277$. (b) $W$ nelle coordinate $(Y, X)$. Solo la retta $Y = 0$ sta in $H$. Ognuna delle altre rette $Y = c$ è un pezzo della classe laterale $(\exp Y)H$.
:::

## Sottogruppi definiti da una condizione

Un sottogruppo definito da equazioni tra funzioni continue è chiuso. Quindi è un gruppo di Lie, e resta da determinare solo la sua algebra di Lie.

::: corollary cor:gsub-centralizer (Centralizzatori, normalizzatori e stabilizzatori) {lean="none: the proof needs the closed subgroup theorem, which this library has not stated yet"}
Sia $G$ un gruppo di Lie.

1. Per un sottoinsieme $S$ di $G$ il [[centralizer|centralizzatore]] $Z_G(S) = \{ g : gs = sg \text{ per ogni } s \in S \}$ è un sottogruppo chiuso. La sua algebra di Lie è $\{ X : \operatorname{Ad}(s)X = X \text{ per ogni } s \in S \}$.
2. Per un sottogruppo chiuso $H$ il [[normalizer|normalizzatore]] $N_G(H) = \{ g : gHg^{-1} = H \}$ è un sottogruppo chiuso. Se $H$ è connesso, la sua algebra di Lie è $\{ X : [X, \mathfrak{h}] \subseteq \mathfrak{h} \}$.
3. Supponi che $G$ agisca in modo liscio su una varietà $M$, e sia $x \in M$. Lo [[stabilizer|stabilizzatore]] $G_x$ è un sottogruppo chiuso. La sua algebra di Lie è $\{ X : V_X(x) = 0 \}$, dove $V_X$ è il campo vettoriale dell'@eq:lgp-generator.
:::

::: proof
1\. L'insieme è chiuso come intersezione degli insiemi chiusi $\{ g : gsg^{-1} = s \}$. L'elemento $\exp(tX)$ commuta con $s$ esattamente quando $\exp(t\operatorname{Ad}(s)X) = s\exp(tX)s^{-1} = \exp(tX)$. Se questo vale per ogni $t$, la derivata in $0$ dà $\operatorname{Ad}(s)X = X$. Viceversa, se $\operatorname{Ad}(s)X = X$, la stessa formula mostra che $\exp(tX)$ commuta con $s$.

2\. $N_G(H)$ è l'insieme dei $g$ tali che $ghg^{-1} \in H$ e $g^{-1}hg \in H$ per ogni $h \in H$. Per ogni $h$ queste sono condizioni chiuse. Se $\exp(tX) \in N_G(H)$ per ogni $t$, allora $\operatorname{Ad}(\exp tX)\mathfrak{h} = \mathfrak{h}$, e la derivata in $0$ dà $[X, \mathfrak{h}] \subseteq \mathfrak{h}$. Viceversa, sia $[X, \mathfrak{h}] \subseteq \mathfrak{h}$. Allora $\operatorname{Ad}(\exp tX) = e^{t\operatorname{ad} X}$ manda $\mathfrak{h}$ in $\mathfrak{h}$, per ogni $t$. Quindi il coniugio per $\exp(\pm tX)$ porta $\exp \mathfrak{h}$ dentro $H$. Se $H$ è connesso, $\exp \mathfrak{h}$ lo genera (@lem:lgp-generated), e $\exp(tX) \in N_G(H)$.

3\. $G_x$ è la controimmagine dell'insieme chiuso $\{x\}$ rispetto a $g \mapsto gx$. Se $\exp(tX)x = x$ per ogni $t$, allora $V_X(x) = 0$. Viceversa, $t \mapsto \exp(tX)x$ è la curva integrale di $V_X$ per $x$. Se $V_X(x) = 0$, la curva costante è anch'essa una curva integrale, e le due sono uguali.
:::

::: example ex:gsub-normalizer (La connessità è necessaria nella parte 2)
Sia $G = SL(2, \mathbb{R})$ e sia $H$ il gruppo delle matrici $\begin{pmatrix} 1 & n \\ 0 & 1 \end{pmatrix}$ con $n \in \mathbb{Z}$. È chiuso e discreto, quindi $\mathfrak{h} = 0$, e $[X, \mathfrak{h}] \subseteq \mathfrak{h}$ vale per ogni $X$. Un elemento che normalizza $H$ lascia fissa la retta $\mathbb{R}e_1$ che $H$ fissa, quindi è triangolare superiore. Con la diagonale $(a, 1/a)$ manda $n$ in $a^2n$, quindi $a = \pm 1$. Il normalizzatore ha dimensione $1$, non $3$.
:::

::: check chk:gsub-closed
1. Dove nella dimostrazione del @lem:gsub-limit si usa che $H$ è chiuso?
2. Trova l'algebra di Lie del centralizzatore di $\operatorname{diag}(1, 1, 2)$ in $GL(3, \mathbb{R})$, e la sua dimensione.
3. Sia $H$ un sottogruppo chiuso di $G$ con $\mathfrak{h} = 0$. Dimostra che un sottoinsieme compatto di $G$ contiene solo un numero finito di elementi di $H$.
:::
