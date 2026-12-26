---
title: Il gruppo duale
source: content/N8-fourier-analysis/10-pontryagin-duality/03-pont-dual.md
source_hash: "b46868c2"
translator: agent
reviewed_by: ""
---

## Caratteri

::: definition def:pont-character (Carattere di un gruppo LCA)
Un carattere di un gruppo LCA $G$ è un omomorfismo continuo $\chi \colon G \to \mathbb{T}$. Come funzione a valori complessi è continuo e soddisfa l'@eq:pont-wave.
:::

::: lean def:pont-character
:::

In un gruppo finito ogni omomorfismo è continuo, e questi sono i caratteri di A5, *Teoria di Galois*, e della @def:fagr-character. Anche il gruppo $\mathbb{R}$ ha omomorfismi in $\mathbb{T}$ che non sono continui (@exr:pont-dual-examples).

Il prodotto $(\chi \psi)(x) = \chi(x) \psi(x)$ di due caratteri è un carattere. La funzione costante $1$ è l'elemento neutro, e l'inverso di $\chi$ è $\overline{\chi}$. Quindi i caratteri formano un gruppo abeliano, e gli diamo una topologia. Per un compatto $K \subseteq G$ e $\varepsilon > 0$ sia
$$ W(K, \varepsilon) = \{ \chi : |\chi(x) - 1| < \varepsilon \text{ per ogni } x \in K \} . $$ {#eq:pont-neighbourhood}

::: definition def:pont-dual (Gruppo duale)
Il **duale di Pontryagin** $\hat G$ di un gruppo LCA $G$ è il gruppo dei suoi caratteri con la [[compact-open-topology|topologia compatto-aperta]] (@def:fsp-compact-open).
:::

::: lean def:pont-dual
:::

Per il @thm:fsp-compact-open-metric questa è la topologia della convergenza uniforme sui compatti. Gli insiemi $\chi \, W(K, \varepsilon)$ formano una base di intorni di $\chi$, poiché $|\chi \psi - \chi| = |\psi - 1|$. Le operazioni di gruppo sono continue, perché $|\chi \psi - \chi' \psi'| \le |\chi - \chi'| + |\psi - \psi'|$ e $|\overline{\chi} - \overline{\chi'}| = |\chi - \chi'|$. Quindi $\hat G$ è un gruppo topologico, ed è di Hausdorff per la @prop:fsp-hausdorff.

La @fig:pont-compact-open mostra un intorno di questo tipo per $G = \mathbb{R}$. Un carattere che appartiene all'intorno deve restare vicino a $1$ su $K$, e può avvolgersi intorno alla circonferenza fuori da $K$.

::: figure fig:pont-compact-open {fig=n8-pont-compact-open width=0.95}
L'intorno $W(K, \varepsilon)$ del carattere banale di $\mathbb{R}$ per $K = [-1, 1]$ e $\varepsilon = \frac12$. Le curve sono gli angoli $2\pi x \xi$ di $e^{2\pi i x \xi}$, ridotti a $(-\pi, \pi]$. Il riquadro è il prodotto di $K$ per gli angoli con $|e^{i\alpha} - 1| < \frac12$, cioè $|\alpha| < 0.5054$. Il carattere con $\xi = 0.06$ (linea continua) resta nel riquadro su $K$, mentre quello con $\xi = 0.3$ (linea tratteggiata) ne esce. L'intorno è l'intervallo $|\xi| < 0.0804$.
:::

## I duali della retta, della circonferenza e degli interi

::: theorem thm:pont-dual-examples (Quattro duali) {lean="none: Mathlib has no identification of the duals of R, Z, the circle and Z/n as topological groups"}
1. I caratteri di $\mathbb{R}$ sono $\chi_\xi(x) = e^{2\pi i x\xi}$, $\xi \in \mathbb{R}$, e $\xi \mapsto \chi_\xi$ è un isomorfismo di gruppi topologici $\mathbb{R} \cong \hat{\mathbb{R}}$.
2. I caratteri di $\mathbb{T}$ sono $e_n(\theta) = e^{in\theta}$, $n \in \mathbb{Z}$, e $n \mapsto e_n$ è un isomorfismo di gruppi topologici $\mathbb{Z} \cong \hat{\mathbb{T}}$.
3. I caratteri di $\mathbb{Z}$ sono $n \mapsto e^{in\theta}$, $\theta \in \mathbb{T}$, e questo dà un isomorfismo di gruppi topologici $\mathbb{T} \cong \hat{\mathbb{Z}}$.
4. I caratteri di $\mathbb{Z}/N\mathbb{Z}$ sono $\chi_k(j) = e^{2\pi i jk/N}$, $k \in \mathbb{Z}/N\mathbb{Z}$, e $k \mapsto \chi_k$ è un isomorfismo $\mathbb{Z}/N\mathbb{Z} \cong \widehat{\mathbb{Z}/N\mathbb{Z}}$.
:::

::: proof
1. Ogni $\chi_\xi$ è un carattere, e $\xi \mapsto \chi_\xi$ è un omomorfismo iniettivo. Sia $\chi$ un carattere di $\mathbb{R}$. Poiché $\chi(0) = 1$ e $\chi$ è continua, esiste $a > 0$ tale che $c = \int_0^a \chi(t) \, dt \ne 0$. Allora
$$ c \, \chi(x) = \int_0^a \chi(x + t) \, dt = \int_x^{x + a} \chi(t) \, dt . $$
Il secondo membro è derivabile, quindi lo è anche $\chi$. Derivando $\chi(x + y) = \chi(x) \chi(y)$ rispetto a $y$ in $0$ ottieni $\chi' = \lambda \chi$ con $\lambda = \chi'(0)$, quindi $\chi(x) = e^{\lambda x}$. Poiché $|\chi| = 1$, $\lambda$ è immaginario, e $\chi = \chi_\xi$ con $\lambda = 2\pi i \xi$. Per la topologia, sia $K = [-R, R]$. Se $|\xi| < \frac{\varepsilon}{2\pi R}$, allora $|e^{2\pi i x \xi} - 1| \le 2\pi |x| |\xi| < \varepsilon$ su $K$, quindi $\chi_\xi \in W(K, \varepsilon)$, e l'applicazione è continua. Viceversa sia $\chi_\xi \in W([-1, 1], \varepsilon)$ con $\varepsilon \le 2$. Allora $|\xi| < \frac12$, altrimenti $x = \frac{1}{2\xi}$ appartiene a $[-1, 1]$ e $\chi_\xi(x) = -1$. Con $x = 1$ ottieni $\varepsilon > |e^{2\pi i \xi} - 1| = 2 \sin \pi |\xi| \ge 4 |\xi|$. Quindi l'applicazione inversa è continua.
2. Sia $\chi$ un carattere di $\mathbb{T}$. Allora $\theta \mapsto \chi(\theta)$ è un carattere di $\mathbb{R}$, quindi è $e^{i\lambda\theta}$ con $\lambda \in \mathbb{R}$ per la parte 1. Vale $1$ in $\theta = 2\pi$, quindi $\lambda \in \mathbb{Z}$. Per $n \ne 0$ vale $e_n(\frac{\pi}{n}) = -1$, quindi $W(\mathbb{T}, 1) = \{1\}$. Perciò $\hat{\mathbb{T}}$ è discreto, come $\mathbb{Z}$.
3. Un carattere di $\mathbb{Z}$ è determinato da $\chi(1) = e^{i\theta}$, e ogni $\theta$ si realizza. I sottoinsiemi compatti di $\mathbb{Z}$ sono finiti. Quindi la topologia di $\hat{\mathbb{Z}}$ è quella della convergenza in ogni $n$. Poiché $e^{in\theta}$ è continua in $\theta$, e $\chi \mapsto \chi(1)$ è continua su $\hat{\mathbb{Z}}$, la biiezione è un omeomorfismo.
4. Qui $\chi(1)$ è una radice $N$-esima dell'unità $e^{2\pi i k/N}$, e determina $\chi$. Entrambi i gruppi sono finiti e di Hausdorff, quindi sono discreti.
:::

I duali vengono a coppie, come mostra la @fig:pont-dual-pairs. Gli isomorfismi sono scelte di coordinate. Su $\mathbb{R}$ si potrebbero anche scrivere i caratteri come $e^{ix\xi}$ (Sezione 10.6).

::: figure fig:pont-dual-pairs {fig=n8-pont-dual-pairs width=0.8}
I quattro gruppi e i loro duali. Una freccia conduce da un gruppo al suo duale. I gruppi compatti sono colorati, e i gruppi discreti hanno una cornice doppia. Le frecce scambiano le due proprietà.
:::

## I caratteri dell'algebra $L^1(G)$

Per $\ell^1(\mathbb{Z})$ N7, *Analisi funzionale*, trova che i caratteri dell'algebra di Banach sono i punti della circonferenza (@prop:gelf-l1-characters). Lì la circonferenza compare come duale di $\mathbb{Z}$, e lo stesso vale per ogni $G$. Chiamiamo un funzionale lineare $\varphi \ne 0$ su $L^1(G)$ con $\varphi(f * g) = \varphi(f) \varphi(g)$ un [[banach-algebra-character|carattere dell'algebra]] $L^1(G)$. N7 suppone che ci sia un'unità. Qui l'unità c'è solo se $G$ è discreto, quindi dimostriamo direttamente quello che ci serve.

::: proposition prop:pont-gelfand (Caratteri di $G$ e di $L^1(G)$) {lean="none: Mathlib has no characters of the algebra L1 of a group and no Gelfand transform for it"}
1. Per $\chi \in \hat G$ l'applicazione $\varphi_\chi(f) = \int_G f(x) \overline{\chi(x)} \, dx$ è un carattere dell'algebra $L^1(G)$. Ogni carattere di $L^1(G)$ è $\varphi_\chi$ per un unico $\chi \in \hat G$.
2. La topologia compatto-aperta di $\hat G$ è la topologia debole\* dei funzionali $\varphi_\chi$.
3. Il duale $\hat G$ è un gruppo LCA.
:::

::: proof
Parte 1. Vale $|\varphi_\chi(f)| \le \lVert f \rVert_1$. Siano $f, g \in C_c(G)$. Poiché $\varphi_\chi(\tau_y f) = \overline{\chi(y)} \, \varphi_\chi(f)$, l'@eq:pont-sums dà $\varphi_\chi(f * g)$ come limite delle somme $\sum_j c_j \overline{\chi(y_j)} \, \varphi_\chi(f)$. Qui $\sum_j c_j \overline{\chi(y_j)} = \int g \sum_j h_j \overline{\chi(y_j)}$. Se $|\chi - 1| < \varepsilon$ su $V$, questa somma differisce da $\int g \overline{\chi} = \varphi_\chi(g)$ al più di $\varepsilon \lVert g \rVert_1$. Quindi
$$ \varphi_\chi(f * g) = \varphi_\chi(f) \varphi_\chi(g) , $$ {#eq:pont-multiplicative}
e per densità questo vale su $L^1(G)$. Il funzionale non è $0$, poiché $\varphi_\chi(g\chi) = \int g > 0$ per qualche $g \ge 0$ in $C_c(G)$. Se $\varphi_\chi = \varphi_\psi$, allora $\int f (\overline{\chi} - \overline{\psi}) = 0$ per ogni $f \in C_c(G)$, e $\chi = \psi$.

Sia $\varphi$ un carattere di $L^1(G)$. Allora $|\varphi(f)| \le \lVert f \rVert_1$. Altrimenti qualche $f$ avrebbe $\lVert f \rVert_1 < 1$ e $\varphi(f) = 1$. La somma $g$ delle potenze $f, f * f, \dots$ converge e soddisfa $g = f + f * g$, quindi $\varphi(g) = 1 + \varphi(g)$, e questo è impossibile. Scegli $f \in C_c(G)$ con $\varphi(f) \ne 0$, e definisci $\chi$ ponendo $\overline{\chi(y)} = \varphi(\tau_y f) / \varphi(f)$. È continuo per il @lem:pont-translation. Da $\tau_y f * g = f * \tau_y g$ ottieni $\varphi(\tau_y f) \varphi(g) = \varphi(f) \varphi(\tau_y g)$, quindi
$$ \varphi(\tau_y g) = \overline{\chi(y)} \, \varphi(g) \qquad \text{per ogni }  g \in L^1(G) . $$ {#eq:pont-translate-character}
Con $g = \tau_z f$ questo dà $\chi(y + z) = \chi(y) \chi(z)$. Inoltre $|\chi| \le \lVert f \rVert_1 / |\varphi(f)|$. Un omomorfismo limitato nei numeri complessi non nulli ha $|\chi| = 1$, poiché le potenze di $\chi(y)$ e $\chi(-y)$ sono limitate. Quindi $\chi \in \hat G$. Il calcolo del primo paragrafo, con l'@eq:pont-translate-character, dà $\varphi(f * g) = \varphi(f) \varphi_\chi(g)$ per $g \in C_c(G)$. Perciò $\varphi = \varphi_\chi$.

Parte 2. Sia $f \in L^1(G)$ e $\varepsilon > 0$. Scegli $g \in C_c(G)$ con $\lVert f - g \rVert_1 < \varepsilon$ e sia $K = \operatorname{supp} g$. Se $\psi \in \chi W(K, \varepsilon)$, allora $|\varphi_\psi(f) - \varphi_\chi(f)| \le 2\varepsilon + \varepsilon \lVert g \rVert_1$. Quindi $\chi \mapsto \varphi_\chi(f)$ è continuo su $\hat G$, e la topologia debole\* è contenuta nella topologia compatto-aperta.

Per il viceversa, dai a $\hat G$ la topologia debole\*. Vale
$$ |\varphi_\psi(\tau_y f) - \varphi_\chi(\tau_x f)| \le \lVert \tau_y f - \tau_x f \rVert_1 + |\varphi_\psi(\tau_x f) - \varphi_\chi(\tau_x f)| , $$
quindi $(\psi, y) \mapsto \varphi_\psi(\tau_y f)$ è continuo su $\hat G \times G$. Prendi $\chi \in \hat G$ e $f$ con $\varphi_\chi(f) \ne 0$. Per l'@eq:pont-translate-character la funzione $(\psi, y) \mapsto \psi(y)$ è continua dove $\varphi_\psi(f) \ne 0$, cioè in un intorno di $\{\chi\} \times G$. Sia $K \subseteq G$ un compatto. L'insieme aperto dei $(\psi, y)$ con $|\psi(y) - \chi(y)| < \varepsilon$ contiene $\{\chi\} \times K$. Per il @thm:tcpt-tube contiene $U \times K$ per un intorno $U$ di $\chi$ nella topologia debole\*, e $U \subseteq \chi W(K, \varepsilon)$.

Parte 3. Sia $D$ l'insieme di tutti i funzionali lineari $\varphi$ su $L^1(G)$ di norma al più $1$ con $\varphi(f * g) = \varphi(f) \varphi(g)$ per ogni $f, g$. Per la parte 1 è formato da $0$ e dai $\varphi_\chi$. Le condizioni sono chiuse nella topologia debole\*, quindi $D$ è un sottoinsieme chiuso della palla unitaria, che è compatto per il teorema di Banach-Alaoglu (@thm:wtop-alaoglu). Per la parte 2, $\hat G$ è omeomorfo al sottoinsieme aperto $D \setminus \{0\}$ di uno spazio di Hausdorff compatto, quindi è localmente compatto. Abbiamo già visto che è un gruppo topologico di Hausdorff.
:::

Per $G = \mathbb{Z}$ il carattere $\varphi_w(x) = \sum_n x_n w^n$ di N7 corrisponde al $\chi$ con $\chi(1) = \overline{w}$. Ci sono sempre abbastanza caratteri: per $x \ne 0$ in un gruppo LCA qualche $\chi \in \hat G$ ha $\chi(x) \ne 1$. Questo segue da un teorema di Gelfand e Raikov sui gruppi localmente compatti [@gelfandraikov1943], che non dimostriamo. Per i gruppi del @thm:pont-dual-examples si vede dall'elenco.

::: check chk:pont-dual
1. Per quali $\xi$ il carattere $\chi_\xi$ di $\mathbb{R}$ è uguale a $1$ su tutto $\mathbb{Z}$?
2. Trova un compatto $K \subseteq \mathbb{Z}$ e un $\varepsilon > 0$ tali che $W(K, \varepsilon)$ sia l'arco $|\theta| < \frac{\pi}{6}$ di $\hat{\mathbb{Z}} = \mathbb{T}$.
3. Perché l'applicazione $f \mapsto \int f$ è un carattere dell'algebra $L^1(G)$, e a quale $\chi$ corrisponde?
:::
