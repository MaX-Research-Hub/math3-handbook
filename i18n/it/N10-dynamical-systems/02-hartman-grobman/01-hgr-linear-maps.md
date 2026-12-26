---
title: Applicazioni lineari
source: content/N10-dynamical-systems/02-hartman-grobman/01-hgr-linear-maps.md
source_hash: "83d244c0"
translator: agent
reviewed_by: ""
---

Un'applicazione lineare $x \mapsto Ax$ di $\mathbb{R}^n$ è l'applicazione più semplice con un punto fisso, e le sue orbite $A^k x$ si possono calcolare. Questa sezione classifica le applicazioni lineari secondo i moduli degli autovalori, come N4 classificava i flussi lineari secondo le parti reali. Le orbite di un flusso $e^{tA}$ crescono o decrescono come $e^{t \operatorname{Re} \lambda}$. Quelle di un'applicazione crescono o decrescono come $|\lambda|^k$, quindi la circonferenza unitaria prende il posto dell'asse immaginario.

## Applicazioni contraenti, espandenti e iperboliche

::: definition def:hgr-hyperbolic-linear (Applicazione lineare iperbolica)
Sia $A$ una matrice reale invertibile $n \times n$. L'applicazione lineare $x \mapsto Ax$ è *contraente* se ogni autovalore di $A$ ha modulo minore di $1$, ed *espandente* se ogni autovalore ha modulo maggiore di $1$. È una **applicazione lineare iperbolica** se nessun autovalore di $A$ ha modulo $1$.
:::

Gli autovalori sono quelli complessi, quindi una rotazione del piano di angolo $\theta$, con autovalori $e^{\pm i\theta}$, non è iperbolica, benché non abbia autovalori reali. Un'applicazione contraente o espandente è iperbolica.

Sia $A$ iperbolica. Lo **spazio stabile** $E^s$ di $A$ è la somma degli autospazi generalizzati (@def:jor-generalized-eigenspace) degli autovalori di modulo minore di $1$. Lo **spazio instabile** $E^u$ è la somma di quelli di modulo maggiore di $1$. Per una coppia di autovalori complessi prendi le parti reale e immaginaria degli autovettori generalizzati, come in N4, così i due spazi sono sottospazi reali.

::: proposition prop:hgr-splitting (La scomposizione)
Sia $A$ iperbolica. Allora $\mathbb{R}^n = E^s \oplus E^u$, i due sottospazi sono invarianti per $A$, e

1. $A^k x \to 0$ per $k \to \infty$ se e solo se $x \in E^s$;
2. $A^{-k} x \to 0$ per $k \to \infty$ se e solo se $x \in E^u$;
3. se $x \notin E^s \cup E^u$, allora $|A^k x| \to \infty$ sia per $k \to \infty$ sia per $k \to -\infty$.
:::

::: proof
La somma diretta e l'invarianza seguono dal @thm:jor-decomposition, poiché ogni autovalore appartiene a uno dei due gruppi. Su $E^s$ la restrizione $A_s$ di $A$ ha raggio spettrale $\rho_s < 1$. Per la formula di Gelfand (@thm:man-gelfand), $\lVert A_s^k \rVert^{1/k} \to \rho_s$, quindi $\lVert A_s^k \rVert \le c^k$ per un $c < 1$ e per ogni $k$ abbastanza grande, e $A^k x \to 0$ per $x \in E^s$. Allo stesso modo $A^{-1}$ ha raggio spettrale minore di $1$ su $E^u$, e $A^{-k} x \to 0$ per $x \in E^u$. Scrivi $x = x_s + x_u$. Se $x_u \ne 0$, allora $x_u = A^{-k}(A^k x_u)$ con $|A^{-k}(A^k x_u)| \le c^k |A^k x_u|$ per $k$ abbastanza grande e un opportuno $c < 1$, quindi $|A^k x_u| \to \infty$, mentre $A^k x_s \to 0$. Quindi $A^k x \to 0$ solo se $x_u = 0$, e questo dimostra la parte 1, e la parte 2 è lo stesso enunciato per $A^{-1}$. Se $x$ non appartiene a nessuno dei due sottospazi, $x_s$ e $x_u$ sono diversi da zero, e il ragionamento dà la parte 3.
:::

## Una norma adattata

La norma euclidea può nascondere una contrazione. La matrice con righe $(0.5, 1)$ e $(0, 0.5)$ è contraente, ma manda $(0, 1)$ in $(1, 0.5)$, che è più lungo. Le sue potenze riducono ogni vettore solo dopo qualche passo. Una norma diversa rende visibile la contrazione già al primo passo.

::: theorem thm:hgr-adapted-norm (Norma adattata)
Sia $A$ iperbolica, sia $\rho_s < 1$ il raggio spettrale di $A$ su $E^s$, e sia $\rho_u < 1$ quello di $A^{-1}$ su $E^u$. Per ogni $\lambda$ con $\max(\rho_s, \rho_u) < \lambda < 1$ esistono norme su $E^s$ e $E^u$ tali che
$$ \lVert A x \rVert \le \lambda \lVert x \rVert \ (x \in E^s), \qquad \lVert A^{-1} x \rVert \le \lambda \lVert x \rVert \ (x \in E^u) . $$ {#eq:hgr-adapted}
Con $\lVert x \rVert = \max(\lVert x_s \rVert, \lVert x_u \rVert)$ per $x = x_s + x_u$, questa è una norma su $\mathbb{R}^n$.
:::

::: proof
Scegli una base di $E^s$ e considera $A_s$ come una matrice reale $k \times k$. Per il @lem:man-norm-near-rho, applicato con $\varepsilon = \lambda - \rho_s$, esiste una norma su $\mathbb{C}^k$ la cui norma operatore dà $\lVert A_s \rVert \le \lambda$. La sua restrizione a $\mathbb{R}^k$ è una norma, e $\lVert A_s x \rVert \le \lambda \lVert x \rVert$ anche per $x$ reale. Lo stesso ragionamento con $A^{-1}$ su $E^u$ dà la seconda disuguaglianza. Il massimo di due norme sulle due parti di una somma diretta è una norma.
:::

Una norma che soddisfa l'@eq:hgr-adapted è una *norma adattata* ad $A$. Rispetto a questa norma le proiezioni $x \mapsto x_s$ e $x \mapsto x_u$ hanno norma al più $1$. Tutte le norme su $\mathbb{R}^n$ sono equivalenti, quindi un enunciato sulla convergenza o sulla limitatezza non dipende dalla norma, mentre un enunciato su un singolo passo sì. La @fig:hgr-adapted-norm mostra le palle unitarie delle due norme per una matrice con un blocco di Jordan. N4 costruisce un prodotto scalare adattato per i flussi (@lem:lzn-adapted); qui basta una norma, e il massimo delle due parti è più comodo di un prodotto scalare.

::: figure fig:hgr-adapted-norm {fig=n10-hgr-adapted-norm panels=2 width=1.0}
La matrice contraente con righe $(0.5, 1)$ e $(0, 0.5)$. (a) Il disco euclideo unitario e la sua immagine, un'ellisse che sporge dal disco. (b) La palla unitaria della norma $\max(|x|/4, |y|)$, il rettangolo $|x| \le 4$, $|y| \le 1$, e la sua immagine, un parallelogramma che sta dentro il rettangolo riscalato del fattore $\lambda = 0.75$ (tratteggiata).
:::

## Applicazioni lineari del piano

Nel piano sono gli autovalori a decidere il quadro. Sia $A$ con autovalori reali $\lambda_1$ e $\lambda_2$ e autovettori $v_1$ e $v_2$. Nelle coordinate $x = a v_1 + b v_2$ l'applicazione è $(a, b) \mapsto (\lambda_1 a, \lambda_2 b)$. Le sue orbite stanno sulle curve
$$ |b| = C \, |a|^{\gamma}, \qquad \gamma = \frac{\log |\lambda_2|}{\log |\lambda_1|} , $$ {#eq:hgr-invariant-curves}
poiché $|\lambda_2 b| = |\lambda_1|^{\gamma} |b|$. Se i due moduli sono minori di $1$, l'origine è un *pozzo*, e le curve sono simili a parabole che la attraversano. Se sono tutti e due maggiori di $1$ è una *sorgente*, e se uno è minore di $1$ e l'altro maggiore è un *punto di sella*, con $\gamma < 0$ e curve simili a iperboli. Un autovalore negativo aggiunge una riflessione: l'orbita salta da un lato dell'asse all'altro a ogni passo, e i suoi punti stanno a turno su due rami della curva. Una coppia di autovalori complessi $r e^{\pm i\theta}$ dà una rotazione di $\theta$ combinata con una dilatazione di fattore $r$ in coordinate opportune, e le orbite stanno su spirali. La @fig:hgr-linear-types mostra sei casi.

::: figure fig:hgr-linear-types {fig=n10-hgr-linear-types panels=6 width=1.0}
Orbite di sei applicazioni lineari del piano, con una freccia da ogni punto alla sua immagine e le curve dell'@eq:hgr-invariant-curves (una spirale in (f)) tratteggiate. (a) Un pozzo, $\operatorname{diag}(0.8, 0.5)$. (b) Una sorgente, $\operatorname{diag}(1.25, 2)$. (c) Un punto di sella, $\operatorname{diag}(0.6, 1.5)$, con le orbite su curve simili a iperboli. (d) Un pozzo con una riflessione, $\operatorname{diag}(-0.8, 0.5)$, dove le orbite passano da un lato all'altro. (e) Un punto di sella con una riflessione, $\operatorname{diag}(0.6, -1.5)$. (f) Un pozzo a spirale, $0.9$ volte la rotazione di $\pi/6$.
:::

Il quadro di un'applicazione è un insieme di punti, non di curve, e le curve dell'@eq:hgr-invariant-curves sono solo un aiuto per l'occhio. Quando $A = e^{B}$ è l'applicazione al tempo uno di un flusso lineare, l'orbita dell'applicazione è l'insieme dei punti in cui la soluzione di $x' = Bx$ passa agli istanti interi. Un'applicazione con un autovalore negativo in generale non è un'applicazione al tempo uno di questo tipo, poiché $e^{B}$ non ha autovalori reali negativi di molteplicità dispari. Questa è la forma lineare del ragionamento della @sec:orb-systems.

::: check chk:hgr-linear-maps
1. Quali tra le matrici $\operatorname{diag}(2, 1)$, $\operatorname{diag}(3, \frac13)$ e la matrice con righe $(1, 1)$ e $(1, 0)$ sono iperboliche? Trova $E^s$ e $E^u$ per quelle che lo sono.
2. Per $A = \operatorname{diag}(\frac12, 4)$, trova l'esponente $\gamma$ nell'@eq:hgr-invariant-curves e la curva per $(1, 1)$.
3. Perché l'applicazione $(x, y) \mapsto (y, -x/4)$ è un pozzo? Descrivi le sue orbite.
:::
