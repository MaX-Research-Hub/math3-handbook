---
title: Il teorema di classificazione
source: content/G12-lie-groups/10-compact-classification/06-ccls-theorem.md
source_hash: "6b99ccf0"
translator: agent
reviewed_by: ""
---

Restano due domande. Un gruppo compatto connesso è determinato dal suo dato radicale? E ogni dato radicale appartiene a un gruppo? Per i tori le risposte sono facili: il dato è un reticolo senza radici, e un reticolo $X^\vee$ dà il toro $iV/2\pi iX^\vee$ con $V = X^\vee \otimes \mathbb{R}$. Ora aggiungiamo le radici.

## Unicità

::: theorem thm:ccls-uniqueness (Il dato radicale determina il gruppo) {lean="none: the proof is long and is left to a later pass"}
Siano $G$ e $G_1$ gruppi di Lie compatti e connessi con tori massimali $T$ e $T_1$, e sia $f \colon X_*(T) \to X_*(T_1)$ un isomorfismo dei loro dati radicali.

1. Esiste un isomorfismo $\phi \colon G \to G_1$ con $\phi(T) = T_1$ la cui derivata su $i\mathfrak{t}$ è $f$.
2. Se $\phi'$ è un altro isomorfismo con tale proprietà, esiste un $t \in T$ tale che $\phi'(x) = \phi(txt^{-1})$ per ogni $x \in G$.
:::

::: proof
Il piano è il seguente. Il teorema di isomorfismo esteso fornisce un isomorfismo delle algebre di Lie complesse. Scegli i vettori radicali in modo che esso mandi $\mathfrak{g}$ in $\mathfrak{g}_1$. Poi i reticoli mostrano che quest'isomorfismo scende dai gruppi rivestenti universali a $G$ e $G_1$.

*Parte 1, le algebre di Lie.* Estendiamo $f$ a un isomorfismo lineare $i\mathfrak{t} \to i\mathfrak{t}_1$. Manda le coroots di $G$ in quelle di $G_1$. Manda inoltre $i\mathfrak{z}$ in $i\mathfrak{z}_1$, perché questi sono gliinsiemi degli zeri comuni di tutte le radici. Sia $\{\alpha_1, \dots, \alpha_\ell\}$ una base di $\Phi$. Gli elementi $\beta_i = f_*\alpha_i$ formano una base delle radici di $G_1$, e $f_*$ dà un isomorfismo di sistemi radicali. Per il @thm:mtor-su2-root esistono $E_i \in \mathfrak{g}_{\alpha_i}$ tali che $F_i = -\sigma E_i$ soddisfi $[E_i, F_i] = \alpha_i^\vee$. Scegli $E'_i$ e $F'_i = -\sigma_1E'_i$ per $\beta_i$ nello stesso modo, dove $\sigma_1$ è la coniugazione di $(\mathfrak{g}_1)_{\mathbb{C}}$. Per il @thm:ccls-isomorphism esiste un isomorfismo $g \colon \mathfrak{s}_{\mathbb{C}} \to (\mathfrak{s}_1)_{\mathbb{C}}$ con $E_i \mapsto E'_i$ e $F_i \mapsto F'_i$. Se $\Phi = \varnothing$, tutte e due le algebre sono $0$.

Le applicazioni $g\sigma$ e $\sigma_1g$ sono semilineari, conservano le parentesi di Lie e coincidono sugli $E_i$ e sugli $F_i$. Questi generano $\mathfrak{s}_{\mathbb{C}}$, quindi $g\sigma = \sigma_1g$, e $g(\mathfrak{s}) = \mathfrak{s}_1$. Inoltre $g(\alpha_i^\vee) = \beta_i^\vee = f(\alpha_i^\vee)$, quindi $g = f$ su $i\mathfrak{t}_{\mathfrak{s}}$. Insieme a $f$ su $i\mathfrak{z}$ si ottiene un isomorfismo $\psi \colon \mathfrak{g} \to \mathfrak{g}_1$ di algebre di Lie la cui estensione lineare complessa è $f$ su $i\mathfrak{t}$.

*Parte 1, i gruppi.* Siano $q \colon \widehat G \to G$ e $q_1 \colon \widehat G_1 \to G_1$ i rivestimenti universali. Per il @thm:lcor-integrate $\psi$ è la derivata di un isomorfismo $\Psi \colon \widehat G \to \widehat G_1$. La dimostrazione del @thm:ccls-fundamental-group mostra che
$$ \ker q = \{ \widehat{\exp}(2\pi iH) : H \in X_*(T) \} , $$ {#eq:ccls-kernel}
e lo stesso vale per $q_1$. Poiché $f$ manda $X_*(T)$ su $X_*(T_1)$, si ha $\Psi(\ker q) = \ker q_1$. Quindi $\Psi$ induce un isomorfismo $\phi \colon G \to G_1$ con derivata $\psi$. Inoltre $\phi(T) = \exp(\psi(\mathfrak{t})) = T_1$.

*Parte 2.* L'automorfismo $\chi = \phi^{-1} \circ \phi'$ di $G$ è l'identità su $T$. Quindi $d\chi$ manda ogni spazio della radice in se stesso, e $d\chi(E_i) = c_iE_i$ con un $c_i \in \mathbb{C}$. Poiché $d\chi$ commuta con $\sigma$, si ha $d\chi(F_i) = \bar c_iF_i$. La parentesi $\alpha_i^\vee$ resta fissa, quindi $|c_i| = 1$. Le $\alpha_i$ sono linearmente indipendenti su $i\mathfrak{t}$, quindi esiste un $H \in i\mathfrak{t}$ tale che $e^{i\alpha_i(H)} = c_i$ per ogni $i$. Per $t = \exp(iH)$ le applicazioni $\operatorname{Ad}(t)$ e $d\chi$ coincidono su $\mathfrak{t}$, sugli $E_i$ e sugli $F_i$. Questi generano $\mathfrak{g}_{\mathbb{C}}$, quindi $\chi(x) = txt^{-1}$.
:::

::: corollary cor:ccls-isomorphic (Gruppi isomorfi) {lean="none: the proof needs the uniqueness and existence theorems for root data, which this library has not stated yet"}
Due gruppi di Lie compatti e connessi sono isomorfi esattamente quando i loro dati radicali sono isomorfi.
:::

::: proof
Se $\phi \colon G \to G_1$ è un isomorfismo, allora $\phi(T)$ è un toro massimale di $G_1$, e si applica la @prop:ccls-datum-of-group. Il viceversa è il @thm:ccls-uniqueness.
:::

Il teorema descrive anche gli automorfismi di $G$. Sia $\operatorname{Inn}(G)$ il gruppo degli automorfismi interni $x \mapsto gxg^{-1}$, e sia $\operatorname{Aut}(R)$ il gruppo degli automorfismi del dato radicale $R$ di $G$. Contiene $W$.

::: corollary cor:ccls-automorphisms (Automorfismi esterni) {lean="none: the proof needs the uniqueness theorem for root data, which this library has not stated yet"}
Sia $G$ un gruppo di Lie compatto e connesso con dato radicale $R$ e una base $B$ delle radici. Allora
$$ \operatorname{Aut}(G)/\operatorname{Inn}(G) \cong \operatorname{Aut}(R)/W \cong \{ f \in \operatorname{Aut}(R) : f_*(B) = B \} . $$ {#eq:ccls-outer}
:::

::: proof
Per $f \in \operatorname{Aut}(R)$ sia $\phi_f$ un automorfismo di $G$ con derivata $f$ su $i\mathfrak{t}$. È unico a meno di un automorfismo interno, quindi $f \mapsto \phi_f$ dà un omomorfismo $\operatorname{Aut}(R) \to \operatorname{Aut}(G)/\operatorname{Inn}(G)$. È suriettivo: un automorfismo di $G$ manda $T$ in un coniugato di $T$, quindi a meno di un automorfismo interno manda $T$ in $T$. Se $\phi_f$ è il coniugio con $g$, allora $g \in N(T)$, e $f$ è l'azione della sua classe in $W$. Quindi il nucleo è $W$. Per il secondo isomorfismo si usa il fatto che le basi corrispondono alle camere, e che per due basi esiste esattamente un elemento di $W$ che manda la prima nella seconda (@thm:mtor-weyl-roots). Così ogni classe laterale di $W$ in $\operatorname{Aut}(R)$ contiene esattamente un $f$ che lascia invariata $B$.
:::

## Esistenza

Il primo passo porta da un'algebra di Lie complessa semisemplice a un gruppo compatto.

::: corollary cor:ccls-compact-group (Un gruppo compatto per ogni algebra) {lean="none: the proof needs the compact real form of a complex Lie algebra, which this library has not stated yet"}
Sia $L$ un'algebra di Lie complessa semisemplice, con $H$, $\mathfrak{u}$ e $\mathfrak{t}$ come nel @thm:ccls-compact-form. Esiste un gruppo di Lie compatto e semplicemente connesso $G$ con algebra di Lie $\mathfrak{u}$, quindi $\mathfrak{g}_{\mathbb{C}} \cong L$. Le radici di $G$ rispetto al toro con algebra di Lie $\mathfrak{t}$ sono le radici di $L$ rispetto a $H$.
:::

::: proof
Per il @thm:lhaa-compact-algebra esiste un gruppo di Lie compatto con algebra di Lie $\mathfrak{u}$, il cui centro è $0$. La sua componente dell'identità ha un gruppo rivestente universale compatto $G$ (@thm:ccls-weyl-finite). Le radici coincidono per la @prop:mtor-roots-a9.
:::

::: theorem thm:ccls-existence (Ogni dato radicale appartiene a un gruppo) {lean="none: the proof is long and is left to a later pass"}
Per ogni dato radicale $(X, \Phi, X^\vee, \Phi^\vee)$ esiste un gruppo di Lie compatto e connesso il cui dato radicale gli è isomorfo. (Se $\Phi$ ha una parte di tipo $E_6$, $E_7$, $E_8$ o $F_4$, la dimostrazione usa il teorema di Serre che A9 enuncia senza dimostrazione.)
:::

::: proof
Se $\Phi = \emptyset$, allora $\Phi^\vee = \emptyset$, e il toro $iV/2\pi iX^\vee$ con $V = X^\vee \otimes \mathbb{R}$ ha questo dato. Sia $\Phi \ne \emptyset$.

*L'algebra di Lie.* Per il @lem:ccls-datum-space $\Phi$ è un sistema di radici nel suo span reale $E$. È unione ortogonale di sistemi di radici irriducibili (@prop:rsys-decomposition), e ognuno di essi ha uno dei tipi del @thm:dynk-root-systems. Per i tipi $A_n$–$D_n$ le algebre di Lie $\mathfrak{sl}(n + 1, \mathbb{C})$, $\mathfrak{so}(2n + 1, \mathbb{C})$, $\mathfrak{sp}(2n, \mathbb{C})$ e $\mathfrak{so}(2n, \mathbb{C})$ hanno questi sistemi di radici. Per i tipi eccezionali si usa il teorema di Serre, che A9 enuncia senza dimostrazione (@thm:dynk-serre). Per $G_2$ si può usare l'algebra del @thm:ccls-g2 in alternativa, la cui dimostrazione non richiede questa sezione. La somma diretta di queste algebre è un'algebra di Lie semisemplice con sistema di radici $\Phi$.

*Il gruppo rivestente.* Per il @cor:ccls-compact-group esiste un gruppo compatto e semplicemente connesso $\widetilde S$ con questa algebra di Lie complessa. Sia $T_S$ il suo toro massimale con radici $\Phi$. Sia $V = X^\vee \otimes \mathbb{R} = V_0 \oplus V_1$ come nel @lem:ccls-datum-space. Lo spazio $V_1$ è duale di $E$, quindi lo si può identificare con $i\mathfrak{t}_S$ in modo che gli elementi $\alpha^\vee \in \Phi^\vee$ siano le coroots. Allora $\widehat G = iV_0 \times \widetilde S$ è un gruppo di Lie con algebra di Lie $iV_0 \oplus \mathfrak{s}$, e $iV$ è una sottoalgebra abeliana massima di essa. Sia $\Gamma = \{ \widehat{\exp}(2\pi iv) : v \in X^\vee \}$.

*$\Gamma$ è centrale e discreto.* Per $v = v_0 + v_1 \in X^\vee$ e $\alpha \in \Phi$ si ha $\alpha(v_1) = \alpha(v) \in \mathbb{Z}$, quindi $\exp(2\pi iv_1) \in Z(\widetilde S)$ per il @thm:ccls-center. Quindi $\Gamma$ è centrale. L'applicazione $v \mapsto \widehat{\exp}(2\pi iv)$ da $V$ al sottogruppo chiuso $iV_0 \times T_S$ è un rivestimento con nucleo $\{0\} \times X_*(T_S)$. Questo è $\mathbb{Z}\Phi^\vee$ per il @lem:ccls-simply-connected-lattice. Il reticolo $X^\vee$ contiene $\mathbb{Z}\Phi^\vee$ e è discreto in $V$. Quindi la sua immagine $\Gamma$ è discreta.

*Il gruppo.* Sia $G = \widehat G/\Gamma$. È un gruppo di Lie connesso con algebra di Lie $iV_0 \oplus \mathfrak{s}$. L'immagine $T$ di $iV$ è isomorfa a $iV/2\pi iX^\vee$, quindi è un toro. $G$ è il prodotto di $T$ e dell'immagine di $\widetilde S$, tutti e due compatti. Quindi $G$ è compatto, e $T$ è un toro massimale. Per $H \in V$ si ha $\exp(2\pi iH) = e$ in $G$ esattamente quando $\widehat{\exp}(2\pi iH) \in \Gamma$. Questo significa che $H \in X^\vee + \mathbb{Z}\Phi^\vee = X^\vee$. Quindi $X_*(T) = X^\vee$, e $X^*(T) = X$. Le radici di $G$ sono quelle di $\widetilde S$, estese con $0$ su $V_0$. Sono gli elementi di $\Phi$, e le coroots sono quelle di $\Phi^\vee$.
:::

::: theorem thm:ccls-classification (Classificazione dei gruppi di Lie compatti e connessi) {lean="none: the proof needs the uniqueness and existence theorems for root data, which this library has not stated yet"}
Il dato radicale fornisce una biiezione tra le classi di isomorfismo dei gruppi di Lie compatti e connessi e le classi di isomorfismo dei dati radicali. Sia $G$ un gruppo con dato radicale $(X, \Phi, X^\vee, \Phi^\vee)$. Allora:

1. $\dim G$ è il rango di $X$ più $|\Phi|$.
2. $G$ è un toro esattamente quando $\Phi$ è vuoto. È semisemplice esattamente quando $\Phi$ genera $X \otimes \mathbb{R}$.
3. $\pi_1(G) \cong X^\vee/\mathbb{Z}\Phi^\vee$ e $Z(G) \cong \operatorname{Hom}(X/\mathbb{Z}\Phi, U(1))$. Quindi $G$ è semplicemente connesso esattamente quando $X^\vee = \mathbb{Z}\Phi^\vee$, e ha centro banale esattamente quando $X = \mathbb{Z}\Phi$.
:::

::: proof
L'applicazione è ben definita e iniettiva per il @cor:ccls-isomorphic, e suriettiva per il @thm:ccls-existence. L'enunciato 1 fa parte della @prop:mtor-roots-a9, così come la prima metà dell'enunciato 2. Le radici generano $i\mathfrak{t}^*$ esattamente quando non hanno uno zero comune $\ne 0$, quindi esattamente quando $\mathfrak{z} = 0$. L'enunciato 3 raccoglie il @thm:ccls-fundamental-group e il @thm:ccls-center.
:::

Un passo si basa su un teorema che questo manuale non dimostra. Per i tipi $E_6$, $E_7$, $E_8$ e $F_4$ l'esistenza dell'algebra di Lie deriva dal teorema di Serre. Per $G_2$ la Sezione 10.8 dà una costruzione che non lo richiede. Tutti gli altri enunciati di questa sezione hanno dimostrazioni complete.

## I gruppi con una coppia di radici

Come esempio determiniamo tutti i gruppi compatti e connessi con $\mathfrak{s} \cong \mathfrak{su}(2)$. Quindi $\Phi = \{\pm\alpha\}$.

::: proposition prop:ccls-one-root (Una coppia di radici) {lean="none: the proof needs the classification by root data, which this library has not stated yet"}
Sia $k \ge 1$. Un gruppo compatto e connesso con algebra di Lie $\mathfrak{su}(2) \oplus \mathbb{R}^k$ è isomorfo esattamente a uno dei seguenti:
$$ SU(2) \times U(1)^k , \qquad SO(3) \times U(1)^k , \qquad U(2) \times U(1)^{k - 1} . $$
:::

::: proof
Classifichiamo le coppie $\alpha \in X$, $\alpha^\vee \in X^\vee$ con $\langle\alpha, \alpha^\vee\rangle = 2$. Scrivi $\alpha = a\alpha_0$ e $\alpha^\vee = b\beta_0$ con interi $a, b \ge 1$ e elementi $\alpha_0$, $\beta_0$ che non sono $m$ volte un elemento dei rispettivi reticoli per alcun intero $m \ge 2$. Allora $ab\langle\alpha_0, \beta_0\rangle = 2$. Quindi $(a, b)$ è $(2, 1)$, $(1, 2)$ oppure $(1, 1)$. Un isomorfismo conserva $a$ e $b$, quindi i tre casi si escludono a vicenda.

Sia $K \subset X^\vee$ il nucleo di $\alpha_0$, di rango $k$. Nei primi due casi $\alpha_0(\beta_0) = 1$, quindi $X^\vee = \mathbb{Z}\beta_0 \oplus K$. Nella base $\beta_0$ e una base di $K$ si ha $\alpha = (2, 0)$ e $\alpha^\vee = (1, 0)$, oppure $\alpha = (1, 0)$ e $\alpha^\vee = (2, 0)$. Questi sono i dati di $SU(2) \times U(1)^k$ e di $SO(3) \times U(1)^k$.

Nel terzo caso esiste un $v \in X^\vee$ con $\alpha(v) = 1$, perché $\alpha = \alpha_0$ non è $m$ volte un elemento di $X$ per alcun $m \ge 2$. Allora $X^\vee = \mathbb{Z}v \oplus K$ e $\alpha^\vee = 2v + u$ con $u \in K$. Poiché $\alpha^\vee$ non è il doppio di un elemento, $u \notin 2K$. Se si sostituisce $v$ con $v + w$ con $w \in K$, allora $u$ diventa $u - 2w$. Così si può arrivare al fatto che $u$ ha solo coordinate $0$ e $1$ in una base di $K$, e non tutte sono $0$. Un tale $u$ fa parte di una base di $K$. Quindi tutti i dati del terzo caso sono isomorfi. Il gruppo $U(2) \times U(1)^{k - 1}$ appartiene a questo caso, perché $\alpha$ e $\alpha^\vee$ di $U(2)$ sono tutti e due $(1, -1)$.
:::

Per $k = 1$ questi sono i tre gruppi compatti e connessi con algebra di Lie $\mathfrak{u}(2)$. Per $k = 0$ ci sono due gruppi, $SU(2)$ e $SO(3)$.

::: check chk:ccls-theorem
1. Ogni automorfismo di un toro di dimensione $2$ è interno? Che cosa è $\operatorname{Aut}(R)$ in questo caso?
2. Nella dimostrazione del @thm:ccls-existence, perché $X^\vee$ contiene $\mathbb{Z}\Phi^\vee$?
3. A quale dato radicale appartiene $SO(3) \times SO(3)$? Determina $\operatorname{Aut}(G)/\operatorname{Inn}(G)$ per questo gruppo.
4. Due gruppi compatti e connessi con reticoli $X$ isomorfi e sistemi di radici $\Phi$ isomorfi possono essere diversi?
:::
