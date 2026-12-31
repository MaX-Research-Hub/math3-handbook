---
title: Aperti e incollamento di spazi
source: content/G13-schemes/01-locally-ringed-spaces/07-lrs-open.md
source_hash: "0125a56b"
translator: agent
reviewed_by: ""
---

## Sottospazi aperti

Sia $X$ uno spazio localmente anellato e $U \subseteq X$ un aperto. Allora $(U, \mathcal{O}_X|_U)$ è uno spazio localmente anellato con le stesse spighe nei punti di $U$. Lo chiamiamo un *sottospazio aperto* di $X$. L'inclusione $j : U \to X$ è un morfismo: $j^\flat$ è la restrizione $\mathcal{O}_X(V) \to \mathcal{O}_X(V \cap U)$, e sulle spighe è l'identità. Scrivi $f|_U$ per la composizione $f \circ j$ con un morfismo $f : X \to Y$.

Un morfismo $f : X \to Y$ tale che $f(X)$ stia in un aperto $V \subseteq Y$ è la stessa cosa di un morfismo $X \to V$. Infatti $f^{-1}(W) = f^{-1}(W \cap V)$ per ogni aperto $W \subseteq Y$, quindi $f^\flat_W$ è la restrizione a $W \cap V$ seguita da $f^\flat_{W \cap V}$.

::: proposition prop:lrs-glue-morphisms (I morfismi di spazi si incollano) {lean="none: the proof is long and is left to a later pass"}
Sia $X = \bigcup_i U_i$ un ricoprimento aperto di uno spazio localmente anellato e sia $Y$ uno spazio localmente anellato. Siano $f_i : U_i \to Y$ morfismi con $f_i = f_j$ su $U_i \cap U_j$ per ogni $i, j$. Esiste allora un unico morfismo $f : X \to Y$ con $f|_{U_i} = f_i$ per ogni $i$.
:::

::: proof
Le applicazioni $f_i$ definiscono un'unica applicazione $f : X \to Y$. È continua, poiché $f^{-1}(V)$ è l'unione degli aperti $f_i^{-1}(V)$. Sia $h \in \mathcal{O}_Y(V)$. Le funzioni $f_i^\flat(h)$ sugli insiemi $f^{-1}(V) \cap U_i$ coincidono sulle intersezioni. Esiste quindi un'unica funzione $f^\flat(h)$ su $f^{-1}(V)$ che si restringe a tutte loro. Questa è l'unica scelta possibile e definisce omomorfismi di anelli che commutano con le restrizioni. In $x \in U_i$ si ha $f^\flat_x = (f_i^\flat)_x$, che è un omomorfismo locale.
:::

Quindi, fissato $Y$, la regola $U \mapsto \{\text{morfismi } U \to Y\}$ è un fascio di insiemi su $X$.

## Incollamento di spazi

*I dati di incollamento per spazi localmente anellati* consistono di

- uno spazio localmente anellato $X_i$ per ogni $i$ in un insieme di indici $I$,
- un sottoinsieme aperto $U_{ij} \subseteq X_i$ per ogni coppia $(i, j)$, con $U_{ii} = X_i$,
- un isomorfismo $\varphi_{ij} : U_{ij} \to U_{ji}$ di spazi localmente anellati per ogni coppia,

tali che per ogni $i, j, l \in I$
$$ \varphi_{ij}(U_{ij} \cap U_{il}) = U_{ji} \cap U_{jl} \quad \text{e} \quad \varphi_{il} = \varphi_{jl} \circ \varphi_{ij} \ \text{ su } U_{ij} \cap U_{il} . $$ {#eq:lrs-space-cocycle}
Come per i fasci, la seconda condizione dà $\varphi_{ii} = \mathrm{id}$ e $\varphi_{ji} = \varphi_{ij}^{-1}$. La prima condizione rende definito la composizione a destra.

::: theorem thm:lrs-glue-spaces (Incollamento di spazi localmente anellati) {lean="none: the statement uses the gluing of locally ringed spaces, which this library has not stated yet"}
Siano dati i dati di incollamento $(X_i, U_{ij}, \varphi_{ij})$ con l'@eq:lrs-space-cocycle.

1. Esistono uno spazio localmente anellato $X$ e morfismi $\psi_i : X_i \to X$ tali che $\psi_i$ sia un isomorfismo da $X_i$ a un sottospazio aperto di $X$, gli insiemi $\psi_i(X_i)$ ricoprano $X$, $\psi_i(U_{ij}) = \psi_i(X_i) \cap \psi_j(X_j)$ e $\psi_i = \psi_j \circ \varphi_{ij}$ su $U_{ij}$.
2. Sia $Y$ uno spazio localmente anellato e siano $f_i : X_i \to Y$ morfismi con $f_i = f_j \circ \varphi_{ij}$ su $U_{ij}$ per ogni $i, j$. Esiste un unico morfismo $f : X \to Y$ con $f \circ \psi_i = f_i$ per ogni $i$.
3. Lo spazio $X$ con le $\psi_i$ è unico a meno di un unico isomorfismo che rispetta le $\psi_i$.
:::

::: proof
*L'insieme.* Sull'unione disgiunta degli $X_i$ diciamo che $x \in X_i$ è equivalente a $y \in X_j$ se $x \in U_{ij}$ e $y = \varphi_{ij}(x)$. Questa relazione è riflessiva e simmetrica, poiché $\varphi_{ii} = \mathrm{id}$ e $\varphi_{ji} = \varphi_{ij}^{-1}$. Per la transitività, siano $y = \varphi_{ij}(x)$ e $z = \varphi_{jl}(y)$. Allora $y \in U_{ji} \cap U_{jl} = \varphi_{ij}(U_{ij} \cap U_{il})$. Poiché $\varphi_{ij}$ è iniettiva, $x \in U_{il}$ e $\varphi_{il}(x) = \varphi_{jl}(\varphi_{ij}(x)) = z$. Sia $X$ l'insieme delle classi di equivalenza e sia $\psi_i : X_i \to X$ l'applicazione che manda $x$ nella sua classe.

L'applicazione $\psi_i$ è iniettiva, poiché $\varphi_{ii}$ è l'identità. Le immagini ricoprono $X$. Una classe sta in $\psi_i(X_i)$ e in $\psi_j(X_j)$ esattamente quando ha un rappresentante in $U_{ij}$, e $\psi_i = \psi_j \circ \varphi_{ij}$ su $U_{ij}$.

*La topologia.* Diciamo che $W \subseteq X$ è aperto se $\psi_i^{-1}(W)$ è aperto in $X_i$ per ogni $i$. Questa è una topologia e le $\psi_i$ sono continue. Per un aperto $V \subseteq X_i$, l'insieme $\psi_j^{-1}(\psi_i(V)) = \varphi_{ij}(V \cap U_{ij})$ è aperto in $U_{ji}$, e quindi in $X_j$, per ogni $j$. Quindi $\psi_i(V)$ è aperto in $X$. Perciò $\psi_i$ è un omeomorfismo da $X_i$ all'aperto $X_i' = \psi_i(X_i)$.

*Il fascio.* Su $X_i'$ abbiamo il fascio di anelli $\mathcal{O}_i = (\psi_i)_\ast \mathcal{O}_{X_i}$. Su $X_i' \cap X_j'$ il pullback delle funzioni lungo $\varphi_{ij}$ è un isomorfismo di fasci di anelli $\theta_{ji} : \mathcal{O}_j \to \mathcal{O}_i$. Il pullback inverte l'ordine di una composizione. Quindi $\varphi_{il} = \varphi_{jl} \circ \varphi_{ij}$ dà $\theta_{li} = \theta_{ji} \circ \theta_{lj}$ su $X_i' \cap X_j' \cap X_l'$. Questa è la condizione di cociclo @eq:lrs-cocycle per i fasci $\mathcal{O}_i$. Per il @thm:lrs-glue-sheaves esiste un fascio di anelli $\mathcal{O}_X$ su $X$ con isomorfismi $\mathcal{O}_X|_{X_i'} \cong \mathcal{O}_i$ compatibili con le $\theta_{ji}$. Quindi $\psi_i$ è un isomorfismo di spazi anellati da $X_i$ a $X_i'$, e $\psi_i = \psi_j \circ \varphi_{ij}$ vale come uguaglianza di morfismi. Ogni spiga di $\mathcal{O}_X$ è isomorfa a una spiga di qualche $\mathcal{O}_{X_i}$, quindi è un anello locale.

*Morfismi.* Nella parte 2 i morfismi $f_i \circ \psi_i^{-1} : X_i' \to Y$ coincidono sulle intersezioni, perché $f_i = f_j \circ \varphi_{ij}$. Per la @prop:lrs-glue-morphisms si incollano in un unico $f$. Abbiamo usato solo le proprietà della parte 1. Quindi per un altro spazio $X'$ con queste proprietà esistono unici morfismi $X \to X'$ e $X' \to X$ che rispettano le applicazioni dagli $X_i$. Anche le composizioni rispettano queste applicazioni, quindi sono le identità.
:::

La @fig:lrs-glue mostra il caso di due pezzi. Lì @eq:lrs-space-cocycle segue da $\varphi_{21} = \varphi_{12}^{-1}$.

::: figure fig:lrs-glue {fig=g13-lrs-glue width=0.95}
Due spazi localmente anellati con aperti isomorfi, e lo spazio incollato $X$. Una funzione su $X$ è una coppia di funzioni $a$ su $X_1$ e $b$ su $X_2$ con $a = \varphi_{12}^\flat(b)$ su $U_{12}$.
:::

## Due incollamenti lungo un aperto

::: example ex:lrs-disjoint-union (Unione disgiunta)
Se tutti gli $U_{ij}$ con $i \ne j$ sono vuoti, allora $X$ è l'*unione disgiunta* degli $X_i$, con $\Gamma(X, \mathcal{O}_X) = \prod_i \Gamma(X_i, \mathcal{O}_{X_i})$. Due copie del punto $(\{\ast\}, k)$ danno l'insieme finito con due punti e l'anello $k \times k$.
:::

::: example ex:lrs-two-gluings (Tre punti, due spazi)
Sia $X_1 = \{s_1, \eta_1\}$ lo spazio dell'@ex:lrs-two-point per l'anello $R_1 \subseteq k(t)$ delle funzioni razionali definite in $t = 0$. Sia $X_2 = \{s_2, \eta_2\}$ una seconda copia con $R_2 \subseteq k(u)$ e $u = 0$. Gli aperti sono $U_{12} = \{\eta_1\}$ e $U_{21} = \{\eta_2\}$. Un isomorfismo fra essi è un isomorfismo di campi $k(u) \to k(t)$. In entrambi i casi seguenti lo spazio incollato ha due punti chiusi $s_1$, $s_2$ e un punto aperto $\eta$.

1. *Prendi $u \mapsto t$.* Una funzione globale è una coppia $(a, b)$ con $a = b$ in $k(t)$. Quindi $\Gamma(X, \mathcal{O}_X) = R_1$, e ogni funzione ha lo stesso valore in $s_1$ e in $s_2$.
2. *Prendi $u \mapsto 1/t$.* Una funzione globale è una funzione razionale $a(t)$ definita in $t = 0$ per cui $a(1/u)$ è definita in $u = 0$. Per esempio, $1/(1 + t)$ ha valore $1$ in $s_1$ e $0$ in $s_2$.

I due spazi hanno spazi topologici omeomorfi e spighe isomorfe. Ma non sono isomorfi, poiché solo nel secondo una funzione globale può assumere i valori $1$ e $0$ nei due punti chiusi. Il Capitolo 3 incolla due rette negli stessi due modi, ottenendo la retta con due origini e la retta proiettiva.
:::

::: check chk:lrs-open
1. Nella dimostrazione del @thm:lrs-glue-spaces, dove usiamo che ogni $U_{ij}$ è aperto in $X_i$?
2. Sia $X$ incollato da $X_1$ e $X_2$ lungo $U_{12} \cong U_{21}$. Scrivi $\Gamma(X, \mathcal{O}_X)$ come nucleo di un omomorfismo di gruppi abeliani.
3. Prendi tre pezzi $X_1 = X_2 = X_3$, ciascuno un punto con anello $\mathbb{C}$, e $U_{ij} = X_i$ per ogni $i, j$. Siano $\varphi_{12}^\flat$ e $\varphi_{23}^\flat$ la coniugazione complessa. Quanto deve essere $\varphi_{13}^\flat$?
:::
