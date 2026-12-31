---
title: Incollamento
source: content/G13-schemes/03-schemes-and-gluing/04-schm-gluing.md
source_hash: "bc08e8ca"
translator: agent
reviewed_by: ""
---

## Il teorema

I **dati di incollamento per schemi** sono dati di incollamento per spazi localmente anellati in cui ogni pezzo è uno schema (@sec:lrs-open). Consistono di schemi $X_i$, aperti $U_{ij} \subseteq X_i$ con $U_{ii} = X_i$, e isomorfismi $\varphi_{ij} : U_{ij} \to U_{ji}$ con $\varphi_{ii} = \mathrm{id}$ e $\varphi_{ji} = \varphi_{ij}^{-1}$. Per ogni $i, j, l$ soddisfano la *condizione di cociclo*
$$ \varphi_{ij}(U_{ij} \cap U_{il}) = U_{ji} \cap U_{jl} \quad \text{e} \quad \varphi_{il} = \varphi_{jl} \circ \varphi_{ij} \ \text{ su } U_{ij} \cap U_{il} . $$ {#eq:schm-cocycle}
Alcuni $U_{ij}$ possono essere vuoti. Per due pezzi la condizione vale automaticamente: in ogni terna due indici sono uguali, e allora essa afferma solo che $\varphi_{ji} = \varphi_{ij}^{-1}$.

::: theorem thm:schm-glue (Incollamento di schemi)
Prendi dati di incollamento $(X_i, U_{ij}, \varphi_{ij})$ per schemi.

1. Esistono uno schema $X$ e morfismi $\psi_i : X_i \to X$ con le seguenti proprietà. Ciascun $\psi_i$ è un isomorfismo da $X_i$ a un sottoschema aperto di $X$, e gli insiemi $\psi_i(X_i)$ ricoprono $X$. Per tutti gli $i, j$ si ha $\psi_i(U_{ij}) = \psi_i(X_i) \cap \psi_j(X_j)$, e $\psi_i = \psi_j \circ \varphi_{ij}$ su $U_{ij}$. Lo schema $X$ con i $\psi_i$ è unico a meno di un unico isomorfismo che rispetta i $\psi_i$.
2. Per ogni schema $Y$ l'applicazione $f \mapsto (f \circ \psi_i)_i$ è una biiezione dai morfismi $X \to Y$ alle famiglie di morfismi $f_i : X_i \to Y$ con $f_i = f_j \circ \varphi_{ij}$ su $U_{ij}$ per tutti gli $i, j$.
3. L'applicazione $a \mapsto (\psi_i^\flat(a))_i$ è un isomorfismo da $\Gamma(X, \mathcal{O}_X)$ all'anello delle famiglie $a_i \in \Gamma(X_i, \mathcal{O}_{X_i})$ con $a_i|_{U_{ij}} = \varphi_{ij}^\flat(a_j|_{U_{ji}})$ per tutti gli $i, j$.
4. Sia $A$ un anello e supponi che ogni $X_i$ abbia un morfismo $\pi_i$ verso $\operatorname{Spec} A$. Se $\pi_i = \pi_j \circ \varphi_{ij}$ su $U_{ij}$ per tutti gli $i, j$, allora esiste esattamente un morfismo $\pi : X \to \operatorname{Spec} A$ con $\pi \circ \psi_i = \pi_i$ per tutti gli $i$.
:::

::: proof
1. Il @thm:lrs-glue-spaces fornisce uno spazio localmente anellato $X$ con i $\psi_i$ e la sua unicità. Mostriamo che $X$ è uno schema. Sia $x \in X$. Allora $x = \psi_i(y)$ per un certo $i$ e un certo $y \in X_i$. Poiché $X_i$ è uno schema, $y$ ha un intorno aperto affine $U \subseteq X_i$. La sua immagine $\psi_i(U)$ è aperta in $\psi_i(X_i)$, quindi è aperta in $X$. È isomorfa a $U$ come spazio localmente anellato, quindi è un intorno aperto affine di $x$.
2. Questa è la parte 2 del @thm:lrs-glue-spaces, poiché i morfismi di schemi sono tutti morfismi di spazi localmente anellati.
3. Prendi $Y = \operatorname{Spec}\mathbb{Z}[t]$ nella parte 2. Per il @thm:aff-adjunction un morfismo $X \to Y$ è un elemento di $\Gamma(X, \mathcal{O}_X)$, e la composizione con $\psi_i$ è il pullback di funzioni. La condizione $f_i = f_j \circ \varphi_{ij}$ diventa $a_i|_{U_{ij}} = \varphi_{ij}^\flat(a_j|_{U_{ji}})$. L'applicazione è un omomorfismo di anelli, poiché ogni $\psi_i^\flat$ lo è.
4. Questa è la parte 2 per $Y = \operatorname{Spec} A$.
:::

::: lean thm:schm-glue
:::

Per il @thm:aff-adjunction i $\pi_i$ nella parte 4 sono omomorfismi di anelli $A \to \Gamma(X_i, \mathcal{O}_{X_i})$. Quindi la condizione afferma che le applicazioni di transizione sono $A$-lineari.

## Due incollamenti di due rette

Sia $k$ un campo. Prendi due rette $X_1 = \operatorname{Spec} k[t]$ e $X_2 = \operatorname{Spec} k[u]$, con $U_{12} = D(t)$ e $U_{21} = D(u)$. Ci sono due modi naturali di incollarle: con $u = t$ e con $u = 1/t$ (@fig:schm-two-gluings).

::: figure fig:schm-two-gluings {fig=g13-schm-two-gluings width=0.95}
Due rette incollate fuori dalle loro origini. A sinistra: la regola $u = t$ manda ogni punto nel punto sottostante, e le due origini restano due punti nello stesso posto. A destra: la regola $u = 1/t$ inverte la seconda retta, e la sua origine chiude la prima retta.
:::

::: example ex:schm-two-origins (La retta e il piano con due origini)
1. *La retta.* Incolla con $u = t$ e chiama il risultato $X$. Per il @thm:schm-glue una funzione globale è una coppia $a(t)$, $b(u)$ con $a(t) = b(t)$ in $k[t, t^{-1}]$. Quindi $\Gamma(X, \mathcal{O}_X) = k[t]$. Il morfismo $u_X : X \to \operatorname{Spec} k[t]$ del @cor:aff-canonical-map manda entrambe le origini nel punto $(t)$. Non è iniettivo, quindi $X$ non è affine. Le due rette affini in $X$ si incontrano in $D(t)$, che è affine.
2. *Il piano.* Incolla due copie di $\operatorname{Spec} k[x, y]$ lungo i complementi delle origini mediante l'identità. I due piani sono aperti affini nel risultato, e si incontrano nel piano privato di un punto, che non è affine (@prop:aff-punctured). Quindi l'intersezione di due aperti affini di uno schema non è necessariamente affine.
:::

Per il @thm:schm-glue l'incollamento con $u = 1/t$ dà la retta proiettiva su $k$. I due schemi hanno gli stessi pezzi affini e le stesse intersezioni. Solo la regola sull'intersezione è diversa. Il Capitolo 6 esclude il primo tipo con la condizione di essere *separato*.

## Spazio proiettivo

In G7, $\mathbb{P}^n$ è ricoperto da $n + 1$ [[standard-affine-piece|pezzi affini standard]] $U_i$, e le coordinate su $U_i$ sono i quozienti $x_j/x_i$ (@def:pvar-piece). Prendi questi pezzicon coefficienti in un anello qualsiasi $A$. Per vedere che la condizione di cociclo vale, mettiamo tutti gli anelli in un unico anello grande. Sia
$$ L = A[x_0^{\pm 1}, \dots, x_n^{\pm 1}] , \qquad A_i = A\Bigl[ \frac{x_0}{x_i}, \dots, \frac{x_n}{x_i} \Bigr] \subseteq L . $$ {#eq:schm-pieces}
Gli $n$ quozienti $x_j/x_i$ con $j \ne i$ sono algebricamente indipendenti su $A$, quindi $A_i$ è un anello di polinomi in $n$ variabili. Per $i \ne j$ si ha $x_l/x_j = (x_l/x_i)(x_j/x_i)^{-1}$. Quindi
$$ A_i\Bigl[\Bigl( \frac{x_j}{x_i} \Bigr)^{-1}\Bigr] = A_j\Bigl[\Bigl( \frac{x_i}{x_j} \Bigr)^{-1}\Bigr] =: A_{ij} \qquad \text{come sottoanelli di } L . $$ {#eq:schm-overlap}

::: definition def:schm-projective-space (Spazio proiettivo su un anello) {lean="none: Mathlib has no projective space over a ring as a scheme"}
Sia $A$ un anello e $n \ge 0$. Sia $U_i = \operatorname{Spec} A_i$ per $i = 0, \dots, n$, sia $U_{ij} = D(x_j/x_i) = \operatorname{Spec} A_{ij} \subseteq U_i$, e sia $\varphi_{ij} : U_{ij} \to U_{ji}$ il morfismo dell'identità di $A_{ij}$. Lo **spazio proiettivo $n$-dimensionale su un anello** $A$ è lo schema $\mathbb{P}^n_A$ incollato da questi dati. Ha un morfismo $\mathbb{P}^n_A \to \operatorname{Spec} A$.
:::

La *condizione di cociclo* vale per questa ragione. L'insieme $U_{ij} \cap U_{il}$ è lo spettro del sottoanello $A_{ijl} \subseteq L$ generato da $A_{ij}$ e $A_{il}$. Questo anello è simmetrico in $i$, $j$ e $l$, e tutti e tre i morfismi su di esso sono dati dall'identità di $A_{ijl}$. Gli anelli $A_{ij}$ contengono $A$, e le applicazioni di transizione sono $A$-lineari, quindi la parte 4 del @thm:schm-glue dà il morfismo verso $\operatorname{Spec} A$. La @fig:schm-p2 mostra i tre pezzi per $n = 2$.

::: figure fig:schm-p2 {fig=g13-schm-p2 width=0.95}
Il piano proiettivo da tre piani affini. A sinistra: i punti di $\mathbb{P}^2(\mathbb{F}_2)$, con i quattro punti di $U_0$ e i tre punti fuori da esso. A destra: gli anelli dei pezzi, delle intersezioni e dell'intersezione tripla, tutti come sottoanelli di $L$.
:::

Se $A = k$ è un campo, allora l'insieme $\mathbb{P}^n_k(k)$ dei $k$-morfismi $\operatorname{Spec} k \to \mathbb{P}^n_k$ è lo spazio proiettivo di G7. Se $A = 0$, allora tutti gli $U_i$ sono vuoti, e $\mathbb{P}^n_0 = \varnothing$. Per $n = 0$ c'è un solo pezzo $\operatorname{Spec} A$. Un omomorfismo $A \to B$ dà un morfismo $\mathbb{P}^n_B \to \mathbb{P}^n_A$, incollato dai morfismi $\operatorname{Spec} B_i \to \operatorname{Spec} A_i$.

::: proposition prop:schm-projective-functions (Funzioni sullo spazio proiettivo) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
Sia $A$ un anello e $n \ge 0$. Allora $\Gamma(\mathbb{P}^n_A, \mathcal{O}) = A$. Se $n \ge 1$ e $A \ne 0$, allora $\mathbb{P}^n_A$ non è affine.
:::

::: proof
Per la parte 3 del @thm:schm-glue una funzione globale è una famiglia di $a_i \in A_i$ con $a_i = a_j$ in $A_{ij} \subseteq L$. Quindi è un elemento di $\bigcap_i A_i$. L'anello $L$ è un $A$-modulo libero con base i monomi $x^e = x_0^{e_0} \cdots x_n^{e_n}$ per $e \in \mathbb{Z}^{n+1}$. Il sottomodulo $A_i$ è generato da quelli con $e_0 + \dots + e_n = 0$ e $e_j \ge 0$ per tutti i $j \ne i$. Per $n \ge 1$ un elemento di $A_0 \cap A_1$ ha solo monomi con tutti gli $e_j \ge 0$ e somma $0$, quindi solo il monomio $1$. Per $n = 0$ si ha $A_0 = A$.

Sia $n \ge 1$, sia $\mathfrak{m}$ un ideale massimale di $A$, e supponi che $\mathbb{P}^n_A$ sia affine. Allora $\mathbb{P}^n_A \to \operatorname{Spec} A$ è un isomorfismo (@cor:aff-canonical-map). Ma $U_0 = \operatorname{Spec} A[t_1, \dots, t_n]$ ha i due punti distinti $(\mathfrak{m}, t_1, t_2, \dots, t_n)$ e $(\mathfrak{m}, t_1 - 1, t_2, \dots, t_n)$ sopra $\mathfrak{m}$.
:::

G7 dimostrò su un campo algebricamente chiuso che una funzione regolare su una varietà proiettiva irriducibile è costante (@cor:mrat-constant). Qui abbiamo confrontato i monomi, e l'anello dei coefficienti non ha avuto alcun ruolo. Il Capitolo 7 costruisce $\mathbb{P}^n_A$ in un solo passo dall'anello graduato $A[x_0, \dots, x_n]$.

::: check chk:schm-gluing
1. Incolla due copie di $\operatorname{Spec} k[t]$ lungo $U_{12} = U_{21} = \varnothing$. Che cosa ottieni? È affine?
2. Sia $A \ne 0$. Quali tra $x_1/x_0$, $x_0/x_1$ e $x_2/x_1$ appartengono ad $A_{12}$, e quali lì sono unità?
3. Qual è $\Gamma(\mathbb{P}^2_{\mathbb{Z}/6}, \mathcal{O})$? $\mathbb{P}^2_{\mathbb{Z}/6}$ è connesso?
4. Tre pezzi $X_1 = X_2 = X_3 = \operatorname{Spec} k[t]$ sono incollati lungo $D(t)$ in ogni coppia, con $\varphi_{12}$ e $\varphi_{23}$ dati da $t \mapsto t^{-1}$. Che cosa deve essere $\varphi_{13}$?
:::
