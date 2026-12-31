---
title: I prodotti fibrati esistono
source: content/G13-schemes/04-fibre-products/03-fpr-existence.md
source_hash: "255f9be4"
translator: agent
reviewed_by: ""
---

## Il caso affine

Per gli anelli il pullback diventa un pushout, e il pushout di anelli commutativi è il prodotto tensoriale.

::: lemma lem:fpr-affine (Prodotti fibrati di schemi affini)
Siano $R \to A$ e $R \to B$ omomorfismi di anelli. Allora $\operatorname{Spec}(A \otimes_R B)$ è un prodotto fibrato di $\operatorname{Spec} A$ e $\operatorname{Spec} B$ su $\operatorname{Spec} R$. Le proiezioni sono date da $a \mapsto a \otimes 1$ e $b \mapsto 1 \otimes b$.
:::

::: proof
Sia $T$ uno schema e $\Gamma = \Gamma(T, \mathcal{O}_T)$. Per il @thm:aff-adjunction una coppia di morfismi $T \to \operatorname{Spec} A$ e $T \to \operatorname{Spec} B$ corrisponde a una coppia di omomorfismi $\alpha : A \to \Gamma$ e $\beta : B \to \Gamma$. I morfismi coincidono su $\operatorname{Spec} R$ esattamente quando $\alpha$ e $\beta$ coincidono su $R$. Per la parte 3 del @thm:tnsm-algebra queste coppie corrispondono agli omomorfismi $\gamma : A \otimes_R B \to \Gamma$ con $\gamma(a \otimes 1) = \alpha(a)$ e $\gamma(1 \otimes b) = \beta(b)$. Ancora per il @thm:aff-adjunction, questi sono i morfismi $T \to \operatorname{Spec}(A \otimes_R B)$ con le composizioni giuste.
:::

::: lean lem:fpr-affine
:::

Lo schema di prova $T$ qui è uno schema qualsiasi. Quindi lo schema affine $\operatorname{Spec}(A \otimes_R B)$ ha la proprietà universale nella categoria di tutti gli schemi. Il lemma successivo scompone i prodotti fibrati in pezzi.

::: lemma lem:fpr-open (Pezzi aperti di un prodotto fibrato) {lean="none: the proof is long and is left to a later pass"}
Sia $P = X \times_S Y$ con le proiezioni $p$ e $q$ esistenti. Siano $U \subseteq X$ e $V \subseteq Y$ sottoschemi aperti. Allora il sottoschema aperto $p^{-1}(U) \cap q^{-1}(V)$ di $P$, con le restrizioni di $p$ e $q$, è un prodotto fibrato di $U$ e $V$ su $S$. In particolare $p^{-1}(U) = U \times_S Y$.
:::

::: proof
Siano $a : T \to U$ e $b : T \to V$ morfismi che coincidono su $S$. Come morfismi verso $X$ e $Y$ essi danno esattamente un $h : T \to P$ con $p \circ h = a$ e $q \circ h = b$. L'immagine di $h$ sta in $p^{-1}(U) \cap q^{-1}(V)$. Quindi $h$ è la stessa cosa di un morfismo verso questo sottoschema aperto (@sec:lrs-open).
:::

## I due incollamenti

::: theorem thm:fpr-existence (I prodotti fibrati esistono)
Siano $f : X \to S$ e $g : Y \to S$ morfismi di schemi.

1. Il prodotto fibrato $X \times_S Y$ esiste.
2. Sia $W = \operatorname{Spec} R$ un aperto affine di $S$. Siano $U = \operatorname{Spec} A$ e $V = \operatorname{Spec} B$ aperti affini di $X$ e $Y$ con $f(U) \subseteq W$ e $g(V) \subseteq W$. Allora $p^{-1}(U) \cap q^{-1}(V)$ è l'aperto affine $\operatorname{Spec}(A \otimes_R B)$ di $X \times_S Y$. Gli insiemi di questa forma ricoprono $X \times_S Y$.
:::

::: proof
*Passo 1. Incollamento su un ricoprimento di $X$.* Sia $X = \bigcup_i X_i$ un ricoprimento aperto per cui tutti i prodotti fibrati $P_i = X_i \times_S Y$ esistono, con proiezioni $p_i$ e $q_i$. Mostriamo che $X \times_S Y$ esiste. Poni $X_{ij} = X_i \cap X_j$ e $P_{ij} = p_i^{-1}(X_{ij})$, un sottoschema aperto di $P_i$.

*Le applicazioni di transizione.* Per il @lem:fpr-open sia $P_{ij}$ sia $P_{ji}$ sono prodotti fibrati di $X_{ij}$ e $Y$ su $S$. Quindi esiste esattamente un isomorfismo $\varphi_{ij} : P_{ij} \to P_{ji}$ tale che
$$ p_j \circ \varphi_{ij} = p_i , \qquad q_j \circ \varphi_{ij} = q_i . $$ {#eq:fpr-transition}

*La condizione di cociclo.* Poni $X_{ijl} = X_i \cap X_j \cap X_l$. Allora $P_{ij} \cap P_{il} = p_i^{-1}(X_{ijl})$. Per l'@eq:fpr-transition l'isomorfismo $\varphi_{ij}$ manda questo insieme su $p_j^{-1}(X_{ijl}) = P_{ji} \cap P_{jl}$. Su $P_{ij} \cap P_{il}$ abbiamo due morfismi verso $p_l^{-1}(X_{ijl})$, cioè $\varphi_{jl} \circ \varphi_{ij}$ e $\varphi_{il}$. Per l'@eq:fpr-transition entrambi hanno come composizione $p_i$ con $p_l$ e $q_i$ con $q_l$. Il codominio è un prodotto fibrato di $X_{ijl}$ e $Y$, quindi i due morfismi sono uguali.

*Lo schema incollato.* Per il @thm:schm-glue esiste uno schema $P$ con isomorfismi $\psi_i$ da $P_i$ verso sottoschemi aperti che ricoprono $P$. Inoltre $\psi_i(P_{ij}) = \psi_i(P_i) \cap \psi_j(P_j)$, e $\psi_i = \psi_j \circ \varphi_{ij}$ su $P_{ij}$. Per l'@eq:fpr-transition e la parte 2 di quel teorema i $p_i$ si incollano in un morfismo $p : P \to X$, e i $q_i$ si incollano in $q : P \to Y$. Abbiamo $f \circ p = g \circ q$, poiché questo vale su ogni pezzo. Inoltre,
$$ p^{-1}(X_i) = \psi_i(P_i) . $$ {#eq:fpr-preimage}
L'inclusione $\supseteq$ vale per costruzione. Viceversa, sia $z = \psi_j(w)$ con $p(z) \in X_i$. Allora $p_j(w) \in X_{ij}$, quindi $w \in P_{ji}$ e $z \in \psi_j(P_{ji}) \subseteq \psi_i(P_i)$.

*La proprietà universale.* Siano $a : T \to X$ e $b : T \to Y$ che coincidono su $S$. Gli aperti $T_i = a^{-1}(X_i)$ ricoprono $T$. Per ogni $i$ esiste esattamente un $h_i : T_i \to P_i$ con $p_i \circ h_i = a|_{T_i}$ e $q_i \circ h_i = b|_{T_i}$. Se $h : T \to P$ ha composizioni $a$ e $b$, allora $h(T_i) \subseteq p^{-1}(X_i) = \psi_i(P_i)$. Quindi $h|_{T_i} = \psi_i \circ h_i$ per l'unicità di $h_i$. Quindi esiste al più un $h$.

Resta da mostrare che i morfismi $\psi_i \circ h_i$ coincidono sulle intersezioni. Su $T_i \cap T_j = a^{-1}(X_{ij})$ i morfismi $\varphi_{ij} \circ h_i$ e $h_j$ vanno in $P_{ji}$. Hanno le stesse composizioni con $p_j$ e con $q_j$, quindi sono uguali. Così lì $\psi_i \circ h_i = \psi_j \circ \varphi_{ij} \circ h_i = \psi_j \circ h_j$. Per la @prop:lrs-glue-morphisms i morfismi $\psi_i \circ h_i$ si incollano in un morfismo $h : T \to P$. Le uguaglianze $p \circ h = a$ e $q \circ h = b$ valgono su ogni $T_i$, quindi valgono su $T$.

*Passo 2. $S$ e $Y$ sono affini.* Prendi un ricoprimento aperto affine di $X$. Per i suoi elementi i prodotti fibrati esistono per il @lem:fpr-affine. Quindi $X \times_S Y$ esiste per il Passo 1.

*Passo 3. $S$ è affine.* Prendi un ricoprimento aperto affine di $Y$, con elementi $Y_j$. Per il Passo 2 i prodotti $X \times_S Y_j$ esistono. La definizione è simmetrica in $X$ e $Y$. Quindi $X \times_S Y$ esiste per il Passo 1 con i ruoli di $X$ e $Y$ scambiati.

*Passo 4. $S$ è uno schema qualsiasi.* Prendi un ricoprimento aperto affine $S = \bigcup_i S_i$, e poni $X_i = f^{-1}(S_i)$ e $Y_i = g^{-1}(S_i)$. Per il Passo 3 il prodotto $X_i \times_{S_i} Y_i$ esiste. È un prodotto fibrato di $X_i$ e $Y$ su $S$. Infatti siano $a : T \to X_i$ e $b : T \to Y$ che coincidono su $S$. Allora $g(b(T)) = f(a(T)) \subseteq S_i$, quindi $b(T) \subseteq Y_i$. Quindi queste coppie sono le coppie di morfismi verso $X_i$ e $Y_i$ che coincidono su $S_i$. Gli insiemi $X_i$ ricoprono $X$, e il Passo 1 dà $X \times_S Y$.

*Parte 2.* Per il @lem:fpr-open il sottoschema aperto $p^{-1}(U) \cap q^{-1}(V)$ è $U \times_S V$. È $U \times_W V$, perché due morfismi verso $W$ sono uguali quando lo sono come morfismi verso $S$. Per il @lem:fpr-affine esso è $\operatorname{Spec}(A \otimes_R B)$. Sia $z \in X \times_S Y$. Scegli $W$ intorno a $f(p(z)) = g(q(z))$, e poi $U$ in $f^{-1}(W)$ intorno a $p(z)$ e $V$ in $g^{-1}(W)$ intorno a $q(z)$. Allora $z \in p^{-1}(U) \cap q^{-1}(V)$.
:::

::: lean thm:fpr-existence
:::

La costruzione non guarda mai un prodotto tensoriale dopo il Passo 2 (@fig:fpr-gluing). Tutti i pezzi coincidono sulle intersezioni perché ogni pezzo è la soluzione di un problema universale, e una soluzione di questo tipo è unica. Nessuna applicazione di transizione viene scelta.

::: figure fig:fpr-gluing {fig=g13-fpr-gluing width=0.95}
I due incollamenti per una base affine. A sinistra: prodotti di schemi affini, uno per ogni coppia $(X_i, Y_j)$. Al centro: per un $Y_j$ fissato i pezzi vengono incollati in $X \times_S Y_j$. A destra: queste strisce vengono incollate in $X \times_S Y$.
:::

## Primi esempi

::: example ex:fpr-affine-spaces (Prodotti di spazi affini e proiettivi)
1. Per un anello $A$ si ha $A[x_1, \dots, x_m] \otimes_A A[y_1, \dots, y_n] = A[x_1, \dots, x_m, y_1, \dots, y_n]$, usando i monomi come basi. Quindi $\mathbb{A}^m_A \times_A \mathbb{A}^n_A = \mathbb{A}^{m + n}_A$.
2. Allo stesso modo $\mathbb{A}^n_{\mathbb{Z}} \times \operatorname{Spec} A = \mathbb{A}^n_A$. Questa formula ha senso per ogni schema $S$, quindi definiamo
$$ \mathbb{A}^n_S = \mathbb{A}^n_{\mathbb{Z}} \times_{\mathbb{Z}} S , \qquad \mathbb{P}^n_S = \mathbb{P}^n_{\mathbb{Z}} \times_{\mathbb{Z}} S . $$ {#eq:fpr-spaces}
Per $S = \operatorname{Spec} A$ il secondo è lo schema della @def:schm-projective-space. I pezzi di $\mathbb{P}^n_{\mathbb{Z}}$ danno i pezzi di $\mathbb{P}^n_A$, con le stesse applicazioni di transizione. Gli $S$-morfismi $T \to \mathbb{A}^n_S$ sono le $n$-ple di funzioni su $T$.
3. Lo schema $\mathbb{P}^1_k \times_k \mathbb{P}^1_k$ su un campo $k$ è ricoperto da quattro piani affini $U_i \times_k U_j$, con le coordinate $t$ oppure $1/t$ e $u$ oppure $1/u$.
:::

::: example ex:fpr-open-intersection (Controimmagini e intersezioni)
Sia $f : X \to S$ un morfismo e $V \subseteq S$ un sottoschema aperto. Per il @lem:fpr-open, applicato a $X \times_S S = X$, il prodotto $X \times_S V$ è il sottoschema aperto $f^{-1}(V)$. Se $X = U$ è un altro sottoschema aperto di $S$, allora $U \times_S V = U \cap V$. Quindi la controimmagine di un aperto e l'intersezione di due aperti sono prodotti fibrati. Nell'@exr:fpr-basic-intersection vedi questo negli anelli.
:::

::: check chk:fpr-existence
1. Dove nella dimostrazione si usa che $T$ è uno schema qualsiasi, e non solo affine?
2. Sia $S = S_1 \cup S_2$ un'unione disgiunta di due sottoschemi aperti, $X \to S$ con immagine in $S_1$ e $Y \to S$ con immagine in $S_2$. Che cosa è $X \times_S Y$?
3. Siano $X$ e $Y$ incollati da $m$ e $n$ aperti affini, su una base affine. Quanti aperti affini usa la dimostrazione per $X \times_S Y$?
4. Trova le funzioni globali di $\mathbb{A}^1_k \times_k \mathbb{P}^1_k$.
:::
