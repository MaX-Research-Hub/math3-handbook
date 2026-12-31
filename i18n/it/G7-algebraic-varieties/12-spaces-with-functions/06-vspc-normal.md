---
title: Normalizzazione
source: content/G7-algebraic-varieties/12-spaces-with-functions/06-vspc-normal.md
source_hash: "847dc543"
translator: agent
reviewed_by: ""
---

## Varietà normali

La cuspide $y^2 = x^3$ ha la funzione $t = y/x$, che non è regolare nell'origine. Ma $t^2 = x$, quindi $t$ soddisfa un'equazione con coefficiente direttore $1$ sull'anello della curva. Le varietà sulle quali ogni funzione razionale di questo tipo è regolare si dicono normali.

::: definition def:vspc-normal (Varietà normale) {lean="none: Mathlib has no local rings of a variety as a space with functions, so normal varieties have no statement there"}
Una varietà irriducibile $X$ è una **varietà normale** se per ogni $p \in X$ l'anello locale $\mathcal{O}_{X,p}$ è [[integrally-closed-domain|integralmente chiuso]] nel suo campo delle frazioni $k(X)$.
:::

Per la @prop:intx-normal-local una varietà affine irriducibile $X$ è normale se e solo se $k[X]$ è integralmente chiuso in $k(X)$. Quindi $\mathbb{A}^n$ e $\mathbb{P}^n$ sono normali, poiché gli anelli polinomiali sono domini a fattorizzazione unica (@prop:intx-ufd-normal).

::: example ex:vspc-cone-normal (Il cono è normale)
L'applicazione $k[x, y, z] \to k[s, t]$ con $x \mapsto s^2$, $y \mapsto st$, $z \mapsto t^2$ ha immagine $A = k[s^2, st, t^2]$ di dimensione $2$, perché $k[s, t]$ è finito su $A$. Quindi il suo nucleo è un ideale primo di altezza $1$. Contiene il polinomio irriducibile $xz - y^2$, quindi è generato da questo. Quindi il cono $X = V(xz - y^2)$ ha anello $A$, i cui elementi sono le somme di forme di grado pari in $s$ e $t$. Sia $f = a/b$ con $a, b \in A$ intero su $A$. Allora $f$ è intero su $k[s, t]$, quindi $f \in k[s, t]$. Scriviamo $f = f_0 + f_1$ con le parti $f_0$ di grado pari e $f_1$ di grado dispari. Da $a = bf_0 + bf_1$ ottieni $bf_1 = 0$, quindi $f_1 = 0$ e $f \in A$. Quindi il cono è normale in ogni caratteristica, anche se il vertice è un punto singolare.
:::

## La chiusura integrale è finita

Sia $A$ un dominio affine con campo delle frazioni $K$. Perché sia un anello di funzioni, la chiusura integrale di $A$ in $K$ deve essere finitamente generata. A7 lo dimostra per estensioni separabili (@thm:intx-finite-closure), e il lemma successivo dà la separabilità.

::: lemma lem:vspc-separable (Una normalizzazione di Noether separabile) {lean="none: Mathlib has Noether normalization, but not one with a separable extension of fields of fractions"}
Sia $A = k[a_1, \dots, a_n]$ un dominio affine con campo delle frazioni $K$. Esistono elementi algebricamente indipendenti $y_1, \dots, y_d \in A$ tali che $A$ sia un'algebra finita su $k[y_1, \dots, y_d]$ e $K$ sia un'estensione separabile finita di $k(y_1, \dots, y_d)$.
:::

::: proof
Per induzione su $n$. Se $a_1, \dots, a_n$ sono algebricamente indipendenti, prendili. Questo include il caso $n = 0$. Altrimenti sia $G \in k[T_1, \dots, T_n]$ un polinomio non nullo di grado totale minimo tale che $G(a_1, \dots, a_n) = 0$. La dimostrazione del @lem:vdim-separating mostra che una qualche derivata parziale di $G$ non è nulla. Dopo una rinumerazione è $\partial_nG = \partial G/\partial T_n$. Ha grado minore di $G$, quindi $(\partial_nG)(a_1, \dots, a_n) \ne 0$.

Per $c = (c_1, \dots, c_{n - 1}) \in k^{n - 1}$ poni $a_i' = a_i - c_ia_n$ per $i < n$, e sia $A' = k[a_1', \dots, a_{n - 1}']$. Allora $A = A'[a_n]$, e $a_n$ è uno zero del polinomio
$$ g(T) = G(a_1' + c_1T, \dots, a_{n - 1}' + c_{n - 1}T, T) \in A'[T] . $$ {#eq:vspc-noether}
Sia $e$ il grado di $G$ e $G_e$ la sua parte di grado $e$. Il coefficiente di $T^e$ in $g$ è $G_e(c_1, \dots, c_{n - 1}, 1) \in k$. La derivata di $g$ in $a_n$ è $\sum_{i < n} c_i \, (\partial_iG)(a_1, \dots, a_n) + (\partial_nG)(a_1, \dots, a_n)$. Come polinomio in $c$ ha un termine costante che non è $0$. Quindi tutte e due le espressioni sono polinomi non nulli in $c$ con coefficienti in $K$. Poiché $k$ è infinito, esiste $c \in k^{n - 1}$ per cui tutte e due sono non nulle.

Per questo $c$ l'elemento $a_n$ è intero su $A'$, ed è uno zero semplice di $g$. Quindi $A$ è finita su $A'$, e $K$ è finita e separabile sul campo delle frazioni di $A'$. Per induzione il lemma vale per $A'$, e i $y_j$ per $A'$ funzionano per $A$. Le algebre finite si possono comporre (@prop:intx-tower), e anche le estensioni separabili (A5, @cor:sepn-separable-tower).
:::

::: proposition prop:vspc-finite (La chiusura integrale di un dominio affine) {lean="none: Mathlib has the finiteness of integral closures for separable extensions of Dedekind domains, but not for affine domains over a field in general"}
Sia $A$ un dominio affine su $k$ con campo delle frazioni $K$. La chiusura integrale $\overline{A}$ di $A$ in $K$ è un $A$-modulo finitamente generato. Quindi $\overline{A}$ è un dominio affine.
:::

::: proof
Scegli $P = k[y_1, \dots, y_d]$ come nel @lem:vspc-separable. L'anello $P$ è noetheriano e integralmente chiuso, e $K$ è finito e separabile sul suo campo delle frazioni. Per il @thm:intx-finite-closure la chiusura integrale di $P$ in $K$ è un $P$-modulo finitamente generato. Contiene $A$ ed è intero su $A$, e contiene ogni elemento di $K$ che è intero su $A$. Quindi è $\overline{A}$. Un insieme finito di generatori su $P$ genera anche $\overline{A}$ su $A$, e insieme a generatori di $A$ genera l'$k$-algebra $\overline{A}$.
:::

## La normalizzazione

Un morfismo $\nu : X' \to X$ tra varietà è *finito* come nel Capitolo 4: ogni punto di $X$ ha un intorno aperto affine $V$ per cui $\nu^{-1}(V)$ è affine e il suo anello è un'algebra finita su $k[V]$. Un morfismo è *dominante* se la sua immagine è densa.

::: theorem thm:vspc-normalization (Normalizzazione) {lean="none: Mathlib has no normal varieties as spaces with functions and no finite morphisms of them, so the normalization has no statement there"}
Sia $X$ una varietà irriducibile. Esistono una varietà normale $\tilde{X}$ e un morfismo finito $\nu : \tilde{X} \to X$, che è un isomorfismo sopra un sottoinsieme aperto non vuoto di $X$, con la seguente proprietà. Per ogni morfismo dominante $\varphi : Z \to X$ da una varietà normale $Z$ esiste esattamente un morfismo $\psi : Z \to \tilde{X}$ tale che $\varphi = \nu \circ \psi$. La coppia $(\tilde{X}, \nu)$ è unica a meno di esattamente un isomorfismo sopra $X$.
:::

La varietà $\tilde{X}$ con l'applicazione $\nu$ è la **normalizzazione di una varietà** $X$.

::: proof
L'unicità segue dalla proprietà. Se anche $\nu'$ ha la proprietà, allora $\nu' = \nu \circ \psi$ e $\nu = \nu' \circ \psi'$, e $\psi \circ \psi'$ e $\psi' \circ \psi$ sono applicazioni identità, per le parole «esattamente uno».

*$X$ affine.* Sia $A = k[X]$, e sia $\tilde{X}$ la varietà affine con anello $\overline{A}$ della @prop:vspc-finite. L'inclusione $A \subseteq \overline{A}$ dà un morfismo finito $\nu$, e $\tilde{X}$ è normale. Il modulo $\overline{A}$ ha un numero finito di generatori, che sono fratti di elementi di $A$. Per un denominatore comune $h$ ottieni $\overline{A}_h = A_h$, quindi $\nu$ è un isomorfismo sopra $D(h)$.

Sia $\varphi : Z \to X$ dominante con $Z$ normale. Allora $\varphi^* : A \to \mathcal{O}_Z(Z)$ è iniettiva, e si estende a $\varphi^* : k(X) \to k(Z)$. Sia $b \in \overline{A}$. Per ogni $z \in Z$ l'elemento $\varphi^*(b)$ è intero su $\mathcal{O}_{Z,z}$, quindi appartiene a questo anello. Quindi $\varphi^*(b)$ è regolare in ogni punto, e $\varphi^*(b) \in \mathcal{O}_Z(Z)$. Quindi $\varphi^*$ dà un omomorfismo $\overline{A} \to \mathcal{O}_Z(Z)$, e per la @prop:vspc-to-affine corrisponde a un morfismo $\psi : Z \to \tilde{X}$. Si ha $\nu \circ \psi = \varphi$, poiché tutti e due i membri danno lo stesso omomorfismo su $A$. Se $\psi'$ è un'altra soluzione e $b = a/h$ con $a, h \in A$, allora $\psi'^*(b) \, \varphi^*(h) = \varphi^*(a)$ in $k(Z)$ con $\varphi^*(h) \ne 0$. Quindi $\psi'^*(b) = \varphi^*(b)$, e $\psi' = \psi$.

*Restrizione.* Supponi che $\nu : \tilde{X} \to X$ abbia la proprietà, e sia $V \subseteq X$ aperto e non vuoto. Allora ce l'ha anche $\nu^{-1}(V) \to V$. Infatti un morfismo dominante $Z \to V$ è anche un morfismo dominante verso $X$, e l'immagine di $\psi$ sta in $\nu^{-1}(V)$.

*Incollamento.* Sia $X$ l'unione degli aperti affini non vuoti $X_1, \dots, X_r$ con le normalizzazioni $\nu_i : \tilde{X}_i \to X_i$. Sia $U_{ij} = \nu_i^{-1}(X_i \cap X_j)$. Sia $U_{ij}$ sia $U_{ji}$ hanno la proprietà sopra $X_i \cap X_j$. Quindi esiste esattamente un isomorfismo $\varphi_{ij} : U_{ij} \to U_{ji}$ sopra $X_i \cap X_j$. Le condizioni dell'@eq:vspc-inverse e dell'@eq:vspc-triple valgono, perché da tutte e due le parti ci sono isomorfismi sopra lo stesso aperto, e ce n'è solo uno. Per il @thm:vspc-gluing si ottiene una prevarietà $\tilde{X}$ e un morfismo $\nu : \tilde{X} \to X$ con $\nu^{-1}(X_i) = \tilde{X}_i$. È finito, ed è un isomorfismo sopra un aperto non vuoto. $\tilde{X}$ è irriducibile, poiché le $\tilde{X}_i$ sono irriducibili e si incontrano, e i suoi anelli locali sono integralmente chiusi.

*Separazione.* L'insieme $E = \{ (z, z') : \nu(z) = \nu(z') \}$ è chiuso in $\tilde{X} \times \tilde{X}$, perché $X$ è separata. È ricoperto dagli aperti $\tilde{X}_i \times \tilde{X}_i$, e in ognuno di questi la diagonale è chiusa, poiché $\tilde{X}_i$ è affine. Quindi la diagonale di $\tilde{X}$ è chiusa in $E$, e $\tilde{X}$ è una varietà.

*La proprietà.* Sia $\varphi : Z \to X$ dominante con $Z$ normale. Su ogni $X_i$ esiste esattamente un sollevamento $\varphi^{-1}(X_i) \to \tilde{X}_i$. Sulle intersezioni i sollevamenti coincidono per unicità, quindi sono i pezzi di un solo morfismo $\psi$.
:::

::: example ex:vspc-normalize (La cuspide, il nodo e l'ombrello)
1. La cuspide $y^2 = x^3$ ha anello $A = k[t^2, t^3]$ (@ex:avar-cusp). Il suo campo è $k(t)$, e $t$ è intero su $A$. Poiché $k[t]$ è integralmente chiuso, $\overline{A} = k[t]$, e $\nu(t) = (t^2, t^3)$. Questa applicazione è biiettiva, ma non è un isomorfismo.
2. Sia $\operatorname{char} k \ne 2$. Il nodo $y^2 = x^2(x + 1)$ ha come anello i polinomi $g \in k[t]$ con $g(1) = g(-1)$ (@prop:avar-node-ring). Anche qui $t = y/x$ è intero, poiché $t^2 = x + 1$. La normalizzazione è $\nu(t) = (t^2 - 1, t^3 - t)$, e due punti stanno sopra il punto doppio (@fig:vspc-normalize).
3. *L'ombrello di Whitney* è la superficie $X = V(x^2 - y^2z)$. L'applicazione $\nu(u, v) = (uv, u, v^2)$ manda $\mathbb{A}^2$ in $X$. Il polinomio $x^2 - y^2z$ ha grado $1$ in $z$ e i suoi coefficienti non hanno fattori comuni, quindi è irriducibile. Il nucleo di $\nu^* : k[x, y, z] \to k[u, v]$ è un ideale primo che lo contiene. L'immagine $k[uv, u, v^2]$ ha dimensione $2$, perché $k[u, v]$ è finito su questa. Quindi il nucleo ha altezza $1$, ed è generato da $x^2 - y^2z$. Il fratto $x/y$ va in $v$, e $v^2 = z$. Quindi $k[u, v]$ è la chiusura integrale di $k[X]$, e $\nu$ è la normalizzazione, in ogni caratteristica. Il punto $(0, 0, c)$ ha controimmagini $(0, v)$ con $v^2 = c$. Per $c \ne 0$ queste sono due punti se $\operatorname{char} k \ne 2$ e un punto se $\operatorname{char} k = 2$ (@fig:vspc-umbrella).
:::

::: figure fig:vspc-normalize {fig=g7-vspc-normalize width=0.9}
La normalizzazione del nodo separa i due rami nel punto doppio. La normalizzazione della cuspide è biiettiva. In tutti e due i casi la retta sopra ha coordinata $t$.
:::

::: figure fig:vspc-umbrella {fig=g7-vspc-umbrella width=0.95}
L'ombrello di Whitney $x^2 = y^2z$ con i punti reali e il piano che gli sta sopra. I due punti segnati $(0, v)$ e $(0, -v)$ vanno in un punto della retta doppia. La parte tratteggiata di questa retta, con $z < 0$, appartiene comunque a $X$, e i suoi punti vengono da valori immaginari di $v$.
:::

Una varietà normale può avere punti singolari, ma non troppi.

::: proposition prop:vspc-codimension-two (Punti singolari di una varietà normale) {lean="none: Mathlib has Serre's criterion only in parts, and no singular locus of a normal variety with its dimension"}
Sia $X$ una varietà normale di dimensione $n$. Allora $\dim \operatorname{Sing} X \le n - 2$ oppure $\operatorname{Sing} X = \emptyset$. In particolare una curva normale è liscia.
:::

::: proof
L'enunciato si può verificare su un ricoprimento aperto affine, quindi sia $X$ affine con anello $A$. Supponi che $\dim \operatorname{Sing} X \ge n - 1$. Per il @thm:tspc-smooth-dense l'insieme $\operatorname{Sing} X$ è chiuso e diverso da $X$. Quindi ha una componente irriducibile $Z$ di dimensione $n - 1$, e $n \ge 1$. Sia $\mathfrak{p} \subseteq A$ l'ideale primo di $Z$. La sua altezza è $1$ per la @prop:nlst-catenary. L'anello $A_{\mathfrak{p}}$ è un dominio locale noetheriano integralmente chiuso di dimensione $1$. Per il @thm:dede-dvr il suo ideale massimale è generato da un elemento $t$, e si può prendere $t \in \mathfrak{p}$. Siano $g_1, \dots, g_m$ generatori di $\mathfrak{p}$. Esiste $h \in A \setminus \mathfrak{p}$ tale che $hg_i \in tA$ per ogni $i$. Quindi $t$ genera l'ideale di $Z$ nell'anello $A_h$.

Per il @thm:tspc-smooth-dense esiste un punto liscio $z$ di $Z$ nel sottoinsieme aperto non vuoto $Z \cap D(h)$. L'anello locale di $Z$ in $z$ è $\mathcal{O}_{X,z}/(t)$. Per il @thm:tspc-cotangent il suo ideale massimale è generato modulo il suo quadrato da $n - 1$ elementi, e per il lemma di Nakayama (A6, @thm:jrad-nakayama) questi lo generano. Insieme a $t$ si ottengono $n$ generatori dell'ideale massimale di $\mathcal{O}_{X,z}$. Quindi $\dim T_zX \le n$, e $z$ è un punto liscio di $X$. Questo contraddice $z \in \operatorname{Sing} X$.
:::

L'ombrello è singolare lungo la retta $x = y = 0$, quindi la proposizione mostra di nuovo che non è normale.

::: check chk:vspc-normal
1. La curva $xy = 0$ è una varietà normale? E la curva $y = x^2$?
2. Trova la normalizzazione di $y^2 = x^5$.
3. Sia $\nu : \tilde{C} \to C$ la normalizzazione di una curva proiettiva irriducibile. Perché $\tilde{C}$ è liscia? È anche completa. Che cosa dice allora la @prop:vspc-curves?
:::
