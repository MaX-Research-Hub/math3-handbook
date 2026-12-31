---
title: Le curve non hanno buchi
source: content/G13-schemes/06-separated-and-proper/08-vlc-curves.md
source_hash: "47c349dc"
translator: agent
reviewed_by: ""
---

## Da un anello locale a un intorno

Sia $C$ una curva normale privata di un punto e sia $X$ proprio. Un morfismo dalla curva a $X$ è un punto mobile. Il punto mancante ha come anello locale un anello di valutazione discreta. Quindi il criterio dà un limite lì (@fig:vlc-extend).

::: figure fig:vlc-extend {fig=g13-vlc-extend width=0.95}
Un morfismo $u$ da una curva $C$ privata del punto $c$ a uno schema proprio $X$. Il criterio valutativo dà l'immagine di $c$ come sollevamento su $\operatorname{Spec}\mathcal{O}_{C,c}$. Per il @lem:vlc-spread il sollevamento è definito su un intorno $V$ di $c$. La figura mostra curve reali. Non mostra il punto generico, dove $u$ e il sollevamento coincidono.
:::

Il criterio dà un morfismo da $\operatorname{Spec}\mathcal{O}_{C,c}$ soltanto. Questo schema è più piccolo di ogni intorno di $c$. È la condizione di tipo finito che ci permette di uscirne.

::: lemma lem:vlc-spread (Estensione da un anello locale) {lean="none: the proof is long and is left to a later pass"}
Siano $C$ e $X$ schemi su $S$, con $C$ integro e $X$ localmente di tipo finito su $S$. Sia $c \in C$ e sia $h : \operatorname{Spec}\mathcal{O}_{C,c} \to X$ un $S$-morfismo. Allora esistono un intorno aperto $V$ di $c$ e un $S$-morfismo $v : V \to X$ che dà $h$ per composizione con $\operatorname{Spec}\mathcal{O}_{C,c} \to V$.
:::

::: proof
Sia $x$ l'immagine del punto chiuso con $h$ e sia $s$ l'immagine comune di $c$ e $x$ in $S$. Scegli intorni aperti affini $\operatorname{Spec} D$ di $s$, $\operatorname{Spec} B$ di $x$ e $\operatorname{Spec} A$ di $c$, gli ultimi due sopra $\operatorname{Spec} D$. Un sottoinsieme aperto di $\operatorname{Spec}\mathcal{O}_{C,c}$ che contiene il punto chiuso è tutto lo spazio. Quindi $h$ è dato da un omomorfismo $\varphi : B \to \mathcal{O}_{C,c}$ di $D$-algebre. Per la @def:mph-finite-type possiamo scrivere $B = D[b_1, \dots, b_m]$. L'anello $A$ è un dominio e $\mathcal{O}_{C,c}$ è la sua localizzazione in un primo $\mathfrak{p}$. Quindi esistono $a_1, \dots, a_m \in A$ e $g \in A \setminus \mathfrak{p}$ con $\varphi(b_i) = a_i/g$. Allora
$$ \varphi(B) \subseteq A_g \subseteq \mathcal{O}_{C,c} . $$ {#eq:vlc-spread}
Sia $V = \operatorname{Spec} A_g$ e sia $v$ il morfismo dato da $\varphi : B \to A_g$.
:::

## Estensione su un punto mancante

Una *curva normale* su un campo $k$ è qui uno schema integro, normale e separato di tipo finito e di dimensione $1$ su $k$.

::: theorem thm:vlc-extend (I morfismi da curve normali si estendono) {lean="none: the proof is long and is left to a later pass"}
Sia $C$ una curva normale su un campo $k$, sia $U$ un sottoschema aperto non vuoto di $C$ e sia $X$ proprio su $k$. Allora ogni $k$-morfismo $u : U \to X$ si estende a un unico $k$-morfismo $C \to X$.
:::

::: proof
*Unicità.* L'aperto $U$ è denso in $C$, lo schema $C$ è ridotto e $X$ è separato. Quindi si applica la parte 1 della @prop:vlc-agree.

*Un sollevamento in ogni punto mancante.* Sia $K$ il campo delle funzioni di $C$ e sia $c \in C \setminus U$. Allora $c$ non è il punto generico. L'anello $O = \mathcal{O}_{C,c}$ è un dominio noetheriano integralmente chiuso con campo delle frazioni $K$ e non è un campo. Per la @prop:mph-dimension la sua dimensione è al più $1$, quindi è $1$. Per il @thm:dede-dvr $O$ è un anello di valutazione discreta. La restrizione di $u$ al punto generico è un morfismo $a : \operatorname{Spec} K \to X$. Con $\operatorname{Spec} O \to C \to \operatorname{Spec} k$ è un diagramma valutativo per $X \to \operatorname{Spec} k$. Sia $h_c : \operatorname{Spec} O \to X$ il suo sollevamento dal @thm:vlc-proper. Per il @lem:vlc-spread si estende a un $k$-morfismo $v_c : V_c \to X$ su un intorno $V_c$ di $c$.

*Incollamento.* I morfismi $u$ e $v_c$ danno tutti $a$ nel punto generico. Ogni intersezione $U \cap V_c$ oppure $V_c \cap V_{c'}$ è uno schema integro con lo stesso punto generico. Per la parte 2 della @prop:vlc-agree i morfismi coincidono lì. Quindi si incollano in un morfismo $C \to X$.
:::

La dimostrazione non usa che $C$ sia separato. Per la retta affine con due origini, tutte e due le origini sono punti mancanti della retta privata di esse, e tutte e due ricevono un'immagine. È la stessa immagine. Per l'unicità nel criterio, un morfismo a uno schema separato non può distinguere le origini.

Il teorema generalizza la @prop:cdiv-extend. Lì $k$ è algebricamente chiuso, la curva è liscia e quasi-proiettiva, e il codominio è proiettivo. La dimostrazione di G7 divide per la più bassa potenza di un uniformizzante. Abbiamo fatto lo stesso nell'@ex:vlc-projective-space, e ora il criterio sostituisce le coordinate.

::: example ex:vlc-extend-fails (Ogni ipotesi è necessaria)
1. *Il codominio non è proprio.* Il morfismo $1/t$ da $\mathbb{A}^1_k \setminus \{0\}$ a $\mathbb{A}^1_k$ non si estende a $\mathbb{A}^1_k$. Come morfismo in $\mathbb{P}^1_k$ si estende, con valore $\infty$ in $0$.
2. *La curva non è normale.* Sia $2 \ne 0$ in $k$ e sia $C$ la curva $y^2 = x^2(x + 1)$ con il nodo $o = (0, 0)$. Su $U = C \setminus \{o\}$ prendi $u = y/x$, come morfismo in $\mathbb{P}^1_k$. Il morfismo $n : \mathbb{A}^1_k \to C$, $s \mapsto (s^2 - 1, s(s^2 - 1))$, soddisfa $u(n(s)) = s$ per $s \ne \pm 1$. Se $u$ si estendesse a $w : C \to \mathbb{P}^1_k$, allora $w \circ n$ sarebbe l'inclusione di $\mathbb{A}^1_k$, per la @prop:vlc-agree. Ma $n(1) = n(-1) = o$, una contraddizione. I due rami nel nodo hanno due limiti.
3. *La dimensione è $2$.* Il morfismo $(x : y)$ dal piano privato dell'origine a $\mathbb{P}^1_k$ non si estende (@exr:vlc-plane). L'anello locale nell'origine è normale, ma non è un anello di valutazione.
:::

## Punti interi e punti razionali

Nella dimostrazione del teorema abbiamo usato il campo $k$ solo per trovare anelli di valutazione discreta. Anche i primi di un dominio di Dedekind li danno.

::: proposition prop:vlc-dedekind (I punti razionali sono punti interi) {lean="none: the proof is long and is left to a later pass"}
Sia $A$ un [[dedekind-domain|dominio di Dedekind]] con campo delle frazioni $K$ e sia $X$ proprio su $\operatorname{Spec} A$. Allora ogni punto di $X$ con valori in $K$ su $\operatorname{Spec} A$ si estende a un unico punto con valori in $A$:
$$ X(A) = X(K) . $$ {#eq:vlc-dedekind}
:::

::: proof
Se $A = K$, non c'è nulla da dimostrare. Sia $A \ne K$ e $C = \operatorname{Spec} A$. Lo schema $C$ è integro. I suoi anelli locali nei primi non nulli sono anelli di valutazione discreta per la @prop:dede-local. Quindi per ogni punto chiuso il criterio dà un sollevamento, e il @lem:vlc-spread con $S = \operatorname{Spec} A$ estende il sollevamento a un intorno. Questi intorni ricoprono $C$. I morfismi coincidono nel punto generico, quindi si incollano, e il risultato è unico, sempre per la @prop:vlc-agree.
:::

Per $A = \mathbb{Z}$ questo dice $X(\mathbb{Z}) = X(\mathbb{Q})$. Quindi ogni punto razionale di uno schema proprio su $\mathbb{Z}$ ha una riduzione modulo ogni primo $p$, con $X(\mathbb{Q}) = X(\mathbb{Z}) \to X(\mathbb{F}_p)$. La @fig:vlc-reduction mostra un punto razionale di $\mathbb{P}^1$ come un cammino attraverso le fibre. Per $\mathbb{A}^1_{\mathbb{Z}}$ i due insiemi sono $\mathbb{Z}$ e $\mathbb{Q}$. Un primo al denominatore è un buco, in cui il cammino esce dalla retta affine.

::: figure fig:vlc-reduction {fig=g13-vlc-reduction width=0.95}
Il punto $(2/3 : 4/5) = (5 : 6)$ di $\mathbb{P}^1(\mathbb{Q})$ sopra i primi fino a $13$. Ogni colonna mostra i $p + 1$ punti di $\mathbb{P}^1(\mathbb{F}_p)$, con la coordinata $u = b/a$ di $(a : b)$ e $\infty$ in cima. I punti contrassegnati sono le riduzioni. Il cammino passa per $\infty$ solo sopra $p = 5$. La linea tra le colonne serve solo a guidare l'occhio, poiché $\operatorname{Spec}\mathbb{Z}$ non ha punti tra i primi.
:::

## Aggiunta dei punti mancanti

Uno schema che non è proprio può essere uno schema proprio a cui mancano dei punti. La retta affine è $\mathbb{P}^1_k$ senza $\infty$. Un sottoschema aperto di uno schema proprio su $k$ è separato e di tipo finito su $k$. Nagata dimostrò che non serve nient'altro.

::: theorem thm:vlc-nagata (Compattificazione) {lean="none: the proof needs Nagata's compactification theorem, which Mathlib does not have"}
Sia $S$ uno schema quasicompatto e quasiseparato e sia $X \to S$ separato e di tipo finito. Allora esiste uno schema $\overline{X}$ proprio su $S$ e un'immersione aperta $X \to \overline{X}$ su $S$.
:::

Questo è il **teorema di compattificazione di Nagata**. Non lo dimostriamo. L'enunciato è [@stacksproject2026, Tag 0F41]. Nagata lo dimostrò prima per le varietà [@nagata1962b]. Lo schema $\overline{X}$ non è unico: il piano è un sottoschema aperto sia di $\mathbb{P}^2_k$ sia di $\mathbb{P}^1_k \times_k \mathbb{P}^1_k$. Per le curve normali su $k$ esiste al più una scelta normale, a meno di isomorfismo (@exr:vlc-curves-isomorphic).

::: check chk:vlc-curves
1. Estendi il morfismo $t \mapsto (t^2 : t^3 : t)$ da $\mathbb{A}^1_k \setminus \{0\}$ a $\mathbb{P}^2_k$, in $0$ e nel punto $\infty$ di $\mathbb{P}^1_k$.
2. Sia $C$ una curva normale su $k$. Dimostra che ogni elemento del campo delle funzioni di $C$ dà un morfismo $C \to \mathbb{P}^1_k$. Quale morfismo non proviene da una funzione?
3. Perché il @lem:vlc-spread richiede il tipo finito? Considera $h = \mathrm{id}$ con $C = \mathbb{A}^1_k$ e $X = \operatorname{Spec} k[t]_{(t)}$.
4. Vale $X(\mathbb{Z}) = X(\mathbb{Q})$ per $X = \operatorname{Spec}\mathbb{Z}[x]/(2x - 1)$? Quale ipotesi non è soddisfatta?
:::
