---
title: Limiti che l'integrale di Riemann perde
source: content/N6-measure/01-riemann-not-enough/01-riem-limits.md
source_hash: "5aa84518"
translator: agent
reviewed_by: ""
---

L'integrale di Riemann si comporta bene in un caso: se $f_n \to f$ uniformemente su $[a, b]$ e ogni $f_n$ è integrabile, allora $f$ è integrabile e $\int f_n \to \int f$ (@thm:uniform-limit-integral). La maggior parte dei limiti non è uniforme. Questa sezione presenta tre esempi in cui l'integrale di Riemann non riesce a seguire un limite.

## Picchi nei razionali

Elenca i [[rational-number|numeri razionali]] di $[0, 1]$ per denominatore in forma irriducibile e, per un dato denominatore, da sinistra a destra:
$$ r_1 = 0, \quad r_2 = 1, \quad r_3 = \tfrac12, \quad r_4 = \tfrac13, \quad r_5 = \tfrac23, \quad r_6 = \tfrac14, \quad r_7 = \tfrac34, \quad r_8 = \tfrac15, \quad \dots $$
Ogni razionale di $[0, 1]$ compare esattamente una volta, poiché solo un numero finito di frazioni ha un dato denominatore. Sia $f_n$ la funzione su $[0, 1]$ che vale $1$ in $r_1, \dots, r_n$ e $0$ altrove. La @fig:riem-rational-spikes disegna $f_3$, $f_7$ e $f_{23}$, e il limite.

::: figure fig:riem-rational-spikes {fig=n6-riem-rational-spikes width=1.0}
Le funzioni $f_3$, $f_7$ e $f_{23}$, che valgono $1$ nei razionali di $[0, 1]$ con denominatore al più $2$, $4$ e $8$, e $0$ altrove. Ognuna ha integrale di Riemann $0$. Il loro limite puntuale $D$ vale $1$ in ogni razionale e $0$ in ogni irrazionale, disegnato come due linee tratteggiate.
:::

La funzione $f_n$ vale $0$ tranne in $n$ punti. Cambiare una funzione in un punto non cambia né la sua integrabilità né il suo integrale (@exr:ri-change-one-point), quindi dopo $n$ modifiche $f_n$ è integrabile con $\int_0^1 f_n = \int_0^1 0 = 0$. La successione cresce: $f_n \le f_{n+1}$, poiché $f_{n+1}$ ha un picco in più. In un punto razionale $x = r_m$ si ha $f_n(x) = 1$ per ogni $n \ge m$, e in un punto irrazionale $f_n(x) = 0$ per ogni $n$. Quindi $f_n$ converge in ogni punto alla funzione di Dirichlet
$$ D(x) = \begin{cases} 1 & \text{se } x \text{ è razionale}, \\ 0 & \text{se } x \text{ è irrazionale}, \end{cases} \qquad x \in [0, 1] . $$
Ogni pezzo di ogni partizione di $[0, 1]$ contiene razionali e irrazionali. Quindi ogni somma superiore di $D$ è $1$ e ogni somma inferiore è $0$, e $D$ non è integrabile secondo Riemann (@prop:ri-dirichlet).

::: theorem thm:riem-limit-not-integrable (Un limite monotono senza integrale di Riemann)
Esistono funzioni integrabili secondo Riemann $0 \le f_1 \le f_2 \le \dots \le 1$ su $[0, 1]$, ciascuna con $\int_0^1 f_n = 0$, tali che $f_n(x)$ converge in ogni $x$ a una funzione non integrabile secondo Riemann.
:::

::: proof
Prendi le $f_n$ sopra; il loro limite è $D$.
:::

Ogni integrale ragionevole dovrebbe dare $\int_0^1 D = 0$. L'integrale di Riemann non può farlo, poiché la convergenza non è uniforme: $D - f_n$ vale $1$ in $r_{n+1}$.

## Successioni di Cauchy senza limite

La distanza di N3 tra funzioni integrabili su $[0, 1]$ è $d_1(f, g) = \int_0^1 |f - g|$ (@eq:leb-d1). In N3 gli stadi $S_k$ dell'insieme di Cantor «grasso» hanno fornito una successione di Cauchy $\varphi_k = \mathbf 1_{S_k}$ rispetto a $d_1$ senza limite integrabile secondo Riemann (@prop:leb-l1-not-complete). Lo stadio $S_k$ si ottiene da $S_{k-1}$ rimuovendo un intervallo aperto di lunghezza $4^{-k}$ dal centro di ciascuno dei suoi $2^{k-1}$ pezzi, e $|S_k| = \frac12 + 2^{-k-1}$ (@eq:leb-fat-length). La @fig:riem-volterra mostra i primi stadi.

Il problema non deriva dai salti di $\varphi_k$: la stessa cosa accade per funzioni continue.

::: theorem thm:riem-not-complete (Funzioni continue senza limite integrabile secondo Riemann)
Esistono funzioni continue $g_k \colon [0, 1] \to [0, 1]$ che formano una successione di Cauchy rispetto a $d_1$, tali che non esiste alcuna funzione integrabile secondo Riemann $g$ su $[0, 1]$ con $d_1(g_k, g) \to 0$.
:::

::: proof
Sia $g_k$ uguale a $1$ su $S_k$, uguale a $0$ a distanza almeno $\delta_k = 8^{-k}$ da $S_k$, e lineare sulle rampe tra i due. Le lacune di $S_k$ hanno lunghezza almeno $4^{-k} \ge 2\delta_k$, quindi $g_k$ è continua, e differisce da $\varphi_k$ al più di $1$ su al più $2^{k+1}$ rampe di lunghezza $\delta_k$. Quindi
$$ d_1(g_k, \varphi_k) \le 2^{k+1} \, 8^{-k} = 2 \cdot 4^{-k} \le 2^{-k} \qquad (k \ge 1) , $$
e $g_0 = \varphi_0 = 1$. Per $l > k$, la disuguaglianza triangolare e la stima $d_1(\varphi_k, \varphi_l) < 2^{-k-1}$ dalla dimostrazione della @prop:leb-l1-not-complete danno
$$ d_1(g_k, g_l) \le d_1(g_k, \varphi_k) + d_1(\varphi_k, \varphi_l) + d_1(\varphi_l, g_l) \le 2^{-k} + 2^{-k-1} + 2^{-l} < 2^{1-k} . $$
Quindi $(g_k)$ è una successione di Cauchy. Se una funzione integrabile secondo Riemann $g$ avesse $d_1(g_k, g) \to 0$, allora
$$ d_1(\varphi_k, g) \le d_1(\varphi_k, g_k) + d_1(g_k, g) \le 2^{-k} + d_1(g_k, g) \to 0 , $$
il che è escluso dalla @prop:leb-l1-not-complete.
:::

Quindi il [[complete-metric-space|completamento]] di $C[0, 1]$ rispetto a $d_1$ è più grande dell'insieme delle funzioni integrabili secondo Riemann. Il limite a cui la successione punta è la funzione indicatrice dell'insieme di Cantor grasso $S = \bigcap_k S_k$, con integrale $\lim \int \varphi_k = \frac12$. Per attribuirle quell'integrale dobbiamo dire che $S$, che non contiene alcun intervallo, ha lunghezza $\frac12$.

## Una derivata senza integrale

Se $F$ è derivabile su $[a, b]$ e $F'$ è integrabile secondo Riemann, allora $\int_a^b F' = F(b) - F(a)$. L'integrabilità di $F'$ è un'ipotesi vera e propria, anche quando $F'$ è limitata.

::: remark rem:riem-volterra (La funzione di Volterra)
Volterra costruì una funzione derivabile $V$ su $[0, 1]$ con derivata limitata non integrabile secondo Riemann [@volterra1881] (@rem:leb-volterra, @exr:leb-volterra). Vale $0$ sull'insieme di Cantor grasso $S$, e su ogni intervallo $(a, b)$ rimosso per costruire $S$ assomiglia vicino a $a$ a $(x - a)^2 \sin \frac{1}{x - a}$ e vicino a $b$ all'immagine speculare. Vicino a ogni estremo $a$ la derivata $2(x - a) \sin \frac{1}{x - a} - \cos \frac{1}{x - a}$ oscilla tra valori vicini a $-1$ e $1$ (@fig:riem-volterra). Ogni punto di $S$ è limite di estremi di questo tipo, quindi $V'$, che vale $0$ su $S$, è discontinua su $S$, un insieme di lunghezza $\frac12$, e $V'$ non è integrabile secondo Riemann per il @thm:leb-criterion.
:::

::: figure fig:riem-volterra {fig=n6-riem-volterra width=0.95}
A sinistra: gli stadi $S_0, \dots, S_5$ dell'insieme di Cantor grasso, di lunghezze $\frac12 + 2^{-k-1}$. A destra: vicino all'estremo sinistro $a$ di un intervallo rimosso, la funzione di Volterra è $V(x) = (x - a)^2 \sin \frac{1}{x - a}$, disegnata come $8V$ in nero. La sua derivata $V'$ (a colori) oscilla tra valori vicini a $-1$ e $1$ per quanto ci si avvicini ad $a$.
:::

Quindi $\int_0^1 V' = V(1) - V(0)$ non si può scrivere con l'integrale di Riemann. Il Capitolo 10 dimostra che con l'integrale di Lebesgue una funzione con derivata limitata è sempre l'integrale della sua derivata.

Tutti e tre gli esempi hanno una radice comune: un limite, o una derivata, produce una funzione le cui discontinuità riempiono un insieme che non ha [[measure-zero|misura nulla]]. L'integrale di Riemann vede il dominio solo attraverso intervalli e non sa trattare un insieme di questo tipo.

::: check chk:riem-limits
1. Trova $r_9, \dots, r_{13}$ nell'elenco dei razionali di $[0, 1]$.
2. Sia $h_n(x) = x^n$ su $[0, 1]$. $h_n$ converge puntualmente a una funzione integrabile secondo Riemann? La convergenza è uniforme?
3. Nella dimostrazione del @thm:riem-not-complete, calcola esattamente $d_1(g_1, \varphi_1)$.
:::
