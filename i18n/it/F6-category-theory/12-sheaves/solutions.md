---
title: Soluzioni
source: content/F6-category-theory/12-sheaves/solutions.md
source_hash: "4ea0e2b4"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:shv-opening
1. Sì. La funzione incollata $f$ è continua, e $f(x) = f_i(x) > 0$ per un $i$ con $x \in U_i$. La positività è una condizione locale.
2. Una funzione localmente costante è costante su ciascuno dei $3$ intervalli, quindi ce ne sono $2^3 = 8$, e $2$ di esse sono costanti.
3. Se $|f_i| \le M_i$ su $U_i$ per $i = 1, \dots, n$, allora la funzione incollata soddisfa $|f| \le \max(M_1, \dots, M_n)$.
:::

::: answer chk:shv-presheaves
1. Un morfismo per ogni coppia $U \subseteq V$ di sottoinsiemi. Ciascun punto non appartiene a nessuno dei due, appartiene solo a $V$ o appartiene a entrambi, quindi ci sono $3^3 = 27$ morfismi.
2. Sì, poiché le applicazioni identità si compongono in applicazioni identità. Non è un fascio, poiché $F(\varnothing)$ ha $2$ elementi.
3. Gli aperti $W$ con $W \cap \{a, b\} = \{a\}$. Poiché $X \cap \{a, b\} = \{a, b\}$, solo $W = \{a\}$.
:::

::: answer chk:shv-sheaves
1. No. È il prefascio costante $P_{\mathbb{R}}$, e $(0, 1) \cup (2, 3)$ è un aperto non vuoto e non connesso, quindi si applica la @prop:shv-constant-connected.
2. Sì. $F(\varnothing)$ è un punto, quindi è un fascio per la @prop:shv-sierpinski.
3. Per l'@ex:shv-span, $F(\{a, b\}) \cong F(\{a\}) \times F(\{b\})$, con $2 \cdot 3 = 6$ elementi.
:::

::: answer chk:shv-stalks
1. Sono uguali. Un'applicazione continua è limitata su $[-1/2, 1/2]$, quindi il suo germe in $0$ è il germe di una funzione limitata su $(-1/2, 1/2)$. Quindi l'applicazione $B_0 \to C_0$ è una biiezione.
2. $U_0 = S$ e $U_1 = \{1\}$, quindi $F_0 = F(S)$ e $F_1 = F(\{1\})$.
3. In $0$, no: $\max(0, x) > 0$ per $x > 0$, quindi le funzioni differiscono su ogni intorno di $0$. In $-1$, sì: entrambe valgono $0$ su $(-2, 0)$.
:::

::: answer chk:shv-etale
1. L'insieme ha $3$ componenti, quindi ci sono $2^3 = 8$ sezioni.
2. L'applicazione $t \mapsto t^2$ su $\mathbb{R}$ non è iniettiva su alcun intorno aperto di $0$, quindi non è un omeomorfismo locale. Su $\mathbb{R} \setminus \{0\}$ manda ciascuna delle due semirette omeomorficamente sull'aperto $(0, \infty)$, quindi è un omeomorfismo locale.
3. $\pi$ manda l'aperto di base di $s \in F(U)$ su $U$, e ogni aperto di $\operatorname{Et}(F)$ è unione di aperti di base.
:::

::: answer chk:shv-sheafification
1. Il fascio $C$. Un'applicazione continua è limitata su un aperto intorno a ciascun punto, quindi l'inclusione $B \to C$ è una biiezione sulle spighe. Quindi il morfismo $B^{\#} \to C$ che induce è una biiezione sulle spighe, e un isomorfismo per il @thm:shv-stalks-iso.
2. $(a_\ast A)(\{b\})$ è un punto, poiché $a \notin \{b\}$. La spiga in $c$ è $(a_\ast A)(U_c) = (a_\ast A)(X) = A$.
3. Sì. Il conucleo ha come spighe $G_x / \varphi_x(F_x) = 0$ per il @thm:shv-abelian, quindi è $0$ per il @thm:shv-stalks-iso, e un morfismo con conucleo $0$ è un epimorfismo.
:::

::: answer chk:shv-images
1. $f_\ast F = F(p) \times F(q)$, un insieme con $6$ elementi, e il suo $f^{-1}$ è il fascio costante con questo valore. Le sue spighe in $p$ e $q$ hanno $6$ elementi, e le sue sezioni globali sono $36$.
2. $j_\ast \underline{\mathbb{Z}}((-1, 2)) = \underline{\mathbb{Z}}((-1, 2) \cap (0, 1)) = \underline{\mathbb{Z}}((0, 1)) = \mathbb{Z}$.
3. Per l'@eq:shv-inverse-stalk, la spiga è $G_y$ in ogni $x$.
:::

## Esercizi

::: solution exr:shv-continuous-presheaf
Somme, prodotti e costanti di applicazioni continue sono continue, e la restrizione le conserva, quindi la restrizione è un omomorfismo di anelli. Le funzioni $0$ e $\max(0, x - 1)$ coincidono su $(0, 1)$, quindi la restrizione non è iniettiva. La funzione $1/x$ su $(0, 1)$ non è limitata, mentre un'applicazione continua su $\mathbb{R}$ è limitata su $[0, 1]$, quindi la restrizione non è suriettiva.
:::

::: solution exr:shv-two-components
Gli intervalli non si intersecano, e $P(\varnothing)$ è un punto, quindi tutte le $4$ coppie sono compatibili. $P(X) = \{0, 1\}$ ha $2$ elementi, le cui restrizioni sono le coppie costanti. Per la @prop:shv-constant, $P^{\#}(X)$ è l'insieme delle funzioni localmente costanti, con $2^2 = 4$ elementi.
:::

::: solution exr:shv-constant-stalks
Una funzione localmente costante $f$ è costante su un aperto $V$ intorno a $x$, quindi il suo germe in $x$ è il germe della costante $f(x)$. Quindi $[f]_x \mapsto f(x)$ è un'applicazione ben definita $\underline{A}_x \to A$. È suriettiva, poiché le costanti sono localmente costanti. Se $f(x) = g(x)$, allora $f$ e $g$ coincidono su un aperto intorno a $x$ su cui entrambe sono costanti, quindi l'applicazione è iniettiva.
:::

::: solution exr:shv-section-restriction
Una sezione $s$ su $U$ soddisfa $s(x) = x$ per ogni $x \in U$, quindi esiste solo se $U \subseteq E$, e in tal caso è l'inclusione, che è continua per la topologia indotta. Per $V \subseteq U$, l'applicazione di restrizione manda il punto nel punto quando $U \subseteq E$, ed è l'applicazione vuota quando $U \not\subseteq E$. La spiga in $x$ è non vuota esattamente quando esiste un aperto $U$ con $x \in U \subseteq E$, cioè quando $x$ è un punto interno, e in tal caso è un punto.
:::

::: solution exr:shv-indiscrete
Un ricoprimento di $X$ ha unione $X$, quindi contiene $X$ e non impone alcuna condizione. Quindi l'unica condizione è il ricoprimento vuoto di $\varnothing$: $F(\varnothing)$ è un punto. Un morfismo di fasci è quindi un'applicazione $F(X) \to G(X)$, poiché la componente in $\varnothing$ è determinata. Ogni insieme $A$ è $F(X)$ per il fascio con $F(X) = A$ e $F(\varnothing)$ un punto, quindi $F \mapsto F(X)$ è un'equivalenza. L'unico aperto intorno a $x$ è $X$, quindi $F_x = F(X)$.
:::

::: solution exr:shv-sierpinski-morphisms
Ogni ricoprimento di $S$ contiene $S$, poiché solo $S$ contiene $0$, e ogni ricoprimento di $\{1\}$ contiene $\{1\}$. Un ricoprimento che contiene $U$ stesso non impone alcuna condizione, poiché una famiglia compatibile è la restrizione della sua componente su $U$. Quindi $F$ è un fascio esattamente quando $F(\varnothing)$ è un punto, e allora $F$ è l'applicazione $F(S) \to F(\{1\})$. Un morfismo ha le componenti $\varphi_S$ e $\varphi_{\{1\}}$, la componente in $\varnothing$ è determinata, e la naturalità per $\{1\} \subseteq S$ afferma che il quadrato commuta. Con $|F(S)|, |F(\{1\})| \in \{1, 2\}$, il numero di applicazioni è $1^1 + 1^2 + 2^1 + 2^2 = 8$.
:::

::: solution exr:shv-locally-bounded
Sia $L(U)$ l'insieme delle funzioni localmente limitate su $U$. La restrizione conserva la limitatezza locale. La località vale per le funzioni. Una funzione incollata è limitata su un aperto intorno a $x$ contenuto in qualche $U_i$, quindi l'incollamento vale. L'inclusione $B' \to L$ è iniettiva sulle spighe e suriettiva, poiché una funzione localmente limitata è limitata su un aperto intorno a $x$. Quindi il morfismo $B'^{\#} \to L$ è una biiezione sulle spighe, e un isomorfismo per il @thm:shv-stalks-iso. La funzione $1/x$ su $(0, 1)$ è localmente limitata e non limitata.
:::

::: solution exr:shv-skyscraper-image
$(i_\ast A)(U) = A(i^{-1}(U))$, che è $A$ quando $x \in U$ e l'insieme a un punto $A(\varnothing)$ quando $x \notin U$. Questi sono gli insiemi e le applicazioni di $x_\ast A$. Per il @thm:shv-image-adjunction e l'@eq:shv-inverse-stalk, i morfismi $O \to a_\ast A$ corrispondono alle applicazioni $O_a \to A$. Qui $O_a = O(\{a\}) = \{\varnothing, \{a\}\}$, quindi ci sono $2^2 = 4$ morfismi.
:::

::: solution exr:shv-germ-units
Se $f(x) \ne 0$, allora $f \ne 0$ su un aperto $V$ intorno a $x$, e $1/f \in C(V)$ dà il germe inverso. Se $[f]_x [g]_x = 1$, allora $f(x) g(x) = 1$, quindi $f(x) \ne 0$. I germi con $f(x) = 0$ formano il nucleo della valutazione $C_x \to \mathbb{R}$, un ideale con quoziente il campo $\mathbb{R}$, quindi un ideale massimale. Ogni ideale proprio è formato da elementi non invertibili, quindi è contenuto in questo nucleo, che è quindi l'unico ideale massimale.
:::

::: solution exr:shv-equalizer-ab
Per gli omomorfismi, $(p - q)(t) = 0$ esattamente quando $p(t) = q(t)$, quindi il nucleo di $p - q$ è l'insieme delle famiglie compatibili. L'esattezza in $F(U)$ dice che $e$ è iniettiva, e l'esattezza in $\prod F(U_i)$ dice che la sua immagine è questo nucleo. Insieme affermano che $e$ è una biiezione sulle famiglie compatibili, che è la condizione del @thm:shv-equalizer.
:::

::: solution exr:shv-separated
Supponiamo che valga la località, e sia $\eta_U(s) = \eta_U(t)$. Allora $s$ e $t$ hanno lo stesso germe in ogni $x \in U$, quindi coincidono su aperti $W_x$ intorno ai punti, che ricoprono $U$. La località dà $s = t$. Viceversa, supponiamo che ogni $\eta_U$ sia iniettiva, e sia $s|_{U_i} = t|_{U_i}$ per un ricoprimento. Allora $s$ e $t$ hanno gli stessi germi, quindi $\eta_U(s) = \eta_U(t)$ e $s = t$.
:::

::: solution exr:shv-double-cover
Su un arco aperto $A = \{ e^{i \theta} : \alpha < \theta < \beta \}$ con $\beta - \alpha \le 2 \pi$, le applicazioni $e^{i \theta} \mapsto \pm e^{i \theta / 2}$ sono due sezioni, e $p$ manda ciascuno dei due archi di $p^{-1}(A)$ omeomorficamente su $A$. Quindi $p$ è un omeomorfismo locale. Per due radici continue $s$ e $s'$ su $A$, il quoziente $s / s'$ è continuo a valori $\pm 1$ su un insieme connesso, quindi è costante, e ci sono esattamente $2$ sezioni. Una sezione $s$ su $S^1$ darebbe $s(e^{i \theta}) = \varepsilon e^{i \theta / 2}$ con un segno costante $\varepsilon$ per $0 \le \theta < 2 \pi$. Per $\theta \to 2 \pi$ questa tende a $-\varepsilon \ne s(1)$, una contraddizione. Su un arco $A$ con la radice $r$, l'applicazione $s \mapsto s / r$ è un isomorfismo verso le funzioni localmente costanti a valori in $\{\pm 1\}$, quindi il fascio è localmente costante. Un fascio costante con $2$ sezioni sugli archi avrebbe $2$ sezioni su $S^1$ connesso, non $0$.
:::

::: solution exr:shv-polynomial
Restringere due volte è come restringere una volta, quindi $\mathrm{Pol}$ è un prefascio, e la località vale poiché le sezioni sono funzioni. Le funzioni localmente polinomiali formano un fascio $L$, poiché la condizione è locale. L'inclusione $\mathrm{Pol} \to L$ è una biiezione sulle spighe, quindi il morfismo indotto $\mathrm{Pol}^{\#} \to L$ è una biiezione sulle spighe, e $\mathrm{Pol}^{\#} \cong L$ per il @thm:shv-stalks-iso. Su un intervallo, l'insieme dei punti intorno ai quali $f$ coincide con un polinomio fisso $q$ è aperto, e lo è anche il suo complementare, poiché due polinomi che coincidono su un aperto sono uguali. Quindi $f = q$ sull'intero intervallo. Su $(0, 1) \cup (2, 3)$, la funzione che vale $0$ su $(0, 1)$ e $x$ su $(2, 3)$ appartiene a $L$, e un polinomio che si annulla su $(0, 1)$ è $0$.
:::

::: solution exr:shv-images-compose
$(g \circ f)_\ast F(W) = F(f^{-1}(g^{-1}(W))) = (g_\ast f_\ast F)(W)$, con le stesse applicazioni di restrizione. Per il @thm:shv-image-adjunction, $f^{-1} \circ g^{-1}$ è aggiunto sinistro di $g_\ast \circ f_\ast = (g \circ f)_\ast$, e lo è anche $(g \circ f)^{-1}$. Due aggiunti sinistri di un funtore sono isomorfi. Per $W \subseteq U$ aperto, $j^{-1} G(W) = G(W)$ per l'@ex:shv-images, quindi $j^{-1} j_\ast F(W) = j_\ast F(W) = F(W \cap U) = F(W)$, con le stesse applicazioni di restrizione. Quindi $j^{-1} j_\ast F \cong F$.
:::

::: solution exr:shv-leray
Il complementare di $K$ è un'unione disgiunta di intervalli aperti. Estendi $f$ linearmente su ogni lacuna limitata $(a, b)$ con $a, b \in K$, e come costante su una lacuna non limitata. In un punto $x \in K$, l'estensione è continua da ciascun lato. Su una lacuna che termina in $x$ la funzione lineare tende a $f(x)$, e negli altri casi i nuovi valori vicini stanno tra i valori di $f$ in punti di $K$ vicini a $x$. Restringendo questa estensione a ogni aperto $U \supseteq K$ si vede che l'applicazione dal colimite è suriettiva. Per $K = \{0\}$ il colimite è la spiga $C_0$, e i germi di $0$ e di $x$ vanno entrambi in $0 \in C(\{0\}) = \mathbb{R}$, ma sono diversi.
:::

::: solution exr:shv-godement
Su un disco $D$ di centro $z_0$, solleviamo $t \mapsto g(z_0 + t (z - z_0))$ lungo $\exp$ da un logaritmo fissato di $g(z_0)$. I sollevamenti sono unici, e un ragionamento di compattezza mostra che gli estremi dipendono continuamente da $z$, quindi $g$ ha un logaritmo continuo su $D$ e $Q(D) = 0$. Per $g$ su $X$, un sollevamento $L$ su $[0, 2 \pi]$ esiste per lo stesso motivo, e $\exp(L(2 \pi)) = \exp(L(0))$, quindi il numero $(L(2 \pi) - L(0)) / (2 \pi i)$ è un intero. Si somma rispetto ai prodotti, e vale $0$ per $g = \exp \circ f$, con $L(t) = f(e^{it})$, quindi è definito su $Q(X)$. Vale $n$ per $g(z) = z^n$, quindi l'applicazione è suriettiva. Se vale $0$, il sollevamento lungo i raggi a partire dalla circonferenza dà un logaritmo continuo di $g$ su $X$, quindi l'applicazione è iniettiva.
:::

::: solution exr:shv-compute
Il programma stampa $904$ e $26$. Per l'@ex:shv-span, un fascio ha $F(\{a, b\}) \cong F(\{a\}) \times F(\{b\})$, quindi con insiemi di al massimo $2$ elementi uno tra $F(\{a\})$ e $F(\{b\})$ è un punto. Se entrambi sono punti, $F(X)$ ha $1$ o $2$ elementi: $2$ fasci. Se $|F(\{b\})| = 2$, l'applicazione $F(\{a, b\}) \to F(\{b\})$ è una delle $2$ biiezioni, e $F(X) \to F(\{a, b\})$ è una delle $2 + 4$ applicazioni: $12$ fasci. Il caso $|F(\{a\})| = 2$ ne dà altri $12$, quindi $2 + 12 + 12 = 26$. Nello spazio di Sierpiński, $\sum o^s e^o = 36$ al variare delle grandezze $e, o, s \in \{1, 2\}$ di $F(\varnothing)$, $F(\{1\})$ e $F(S)$, e gli $8$ fasci sono i termini con $e = 1$.
:::

::: solution exr:shv-lean
Il teorema `TopCat.Sheaf.eq_of_locally_eq` ha esattamente questo enunciato, quindi la dimostrazione è una riga.

```lean
example {X : TopCat.{0}} (F : TopCat.Sheaf (Type 0) X) {ι : Type} (U : ι → Opens X)
    (s t : F.1.obj (op (iSup U)))
    (h : ∀ i, F.1.map (Opens.leSupr U i).op s = F.1.map (Opens.leSupr U i).op t) :
    s = t :=
  F.eq_of_locally_eq U s t h
```
:::
