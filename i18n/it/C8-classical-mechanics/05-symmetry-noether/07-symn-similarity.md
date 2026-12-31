---
title: Similitudine e teorema del viriale
source: content/C8-classical-mechanics/05-symmetry-noether/07-symn-similarity.md
source_hash: "6341753b"
translator: agent
reviewed_by: ""
---

Un pianeta quattro volte più lontano dal sole impiega otto volte più tempo a percorrere la sua orbita. Per vederlo basta sapere come si comporta l'energia potenziale quando tutte le lunghezze crescono di un fattore [@landau1976, §10; @arnold1989, §11].

## Moti simili

Una funzione $U$ su un aperto $Q \subseteq (\mathbb{R}^3)^N$ con $cQ = Q$ per ogni $c > 0$ è omogenea di grado $k$ se
$$ U(c\mathbf{x}) = c^kU(\mathbf{x}) , \qquad c > 0 , \ \mathbf{x} \in Q . $$ {#eq:symn-homogeneous}
La gravità ha $k = -1$, le molle hanno $k = 2$, e la forza peso $U = mgz$ ha $k = 1$.

::: proposition prop:symn-similarity (Moti simili)
Sia $U$ liscia su $Q$ e omogenea di grado $k$. Sia $\mathbf{x}(t)$, $t \in (a, b)$, una soluzione di $m_i\mathbf{x}_i'' = -\partial U/\partial\mathbf{x}_i$. Per $c > 0$ poni $\lambda = c^{1 - k/2}$. Allora
$$ \mathbf{y}(t) = c\,\mathbf{x}(t/\lambda) , \qquad t \in (\lambda a, \lambda b) , $$ {#eq:symn-similar}
è ancora una soluzione. Le sue velocità sono $c^{k/2}$ volte le precedenti, la sua energia è $c^k$ volte la precedente e il suo momento angolare è $c^{1 + k/2}$ volte il precedente.
:::

::: proof
Deriva l'@eq:symn-homogeneous rispetto a $\mathbf{x}_i$. Si ottiene $c\,\partial_iU(c\mathbf{x}) = c^k\,\partial_iU(\mathbf{x})$, quindi $\partial_iU(\mathbf{y}(t)) = c^{k-1}\,\partial_iU(\mathbf{x}(t/\lambda))$. D'altra parte $\mathbf{y}_i'' = c\lambda^{-2}\mathbf{x}_i''(t/\lambda)$, e $c\lambda^{-2} = c^{k-1}$. Quindi $m_i\mathbf{y}_i'' = -\partial_iU(\mathbf{y})$. La velocità ha il fattore $c/\lambda = c^{k/2}$. Gli altri fattori seguono.
:::

::: lean prop:symn-similarity
:::

Questa è la **similitudine meccanica**. Se un moto è periodico di periodo $T$, quello simile ha periodo $c^{1 - k/2}T$.

| $k$ | Esempio | Fattore di tempo $c^{1 - k/2}$ |
| --- | --- | --- |
| $-1$ | gravità | $c^{3/2}$ |
| $1$ | caduta libera | $c^{1/2}$ |
| $2$ | molle, piccole oscillazioni | $1$ |

Per $k = -1$ questa è la terza legge di Keplero per orbite simili. La @prop:nwtn-third-law dice di più, poiché confronta anche ellissi di forma diversa. Per $k = 2$ il periodo non dipende dall'ampiezza (@exr:symn-oscillator).

::: example ex:symn-kepler-scaling (Due orbite kepleriane simili)
Prendi l'orbita di esempio dell'@ex:nwtn-running-elements e il fattore $c = 2.25$. Il fattore di tempo è $2.25^{3/2} = 3.375$. La nuova orbita parte da $r = 2.25$ con velocità $1.2/\sqrt{2.25} = 0.8$. Il suo periodo è $3.375 \cdot 14.993321 = 50.60246$, la sua energia è $-0.28/2.25$ e il suo momento angolare è $1.5 \cdot 1.2 = 1.8$. Un calcolo di tutti e due i periodi con il metodo di Runge-Kutta dà il rapporto $3.375$ a meno di $10^{-9}$. La @fig:symn-similarity mostra tutte e due le orbite.
:::

::: figure fig:symn-similarity {fig=c8-symn-similarity width=0.9}
L'orbita kepleriana di esempio e l'orbita simile con $c = 2.25$, con il sole nel fuoco comune. I punti dividono ogni periodo in $12$ intervalli di tempo uguali. I punti della stessa fase stanno su un raggio uscente dal sole.
:::

Le applicazioni della @prop:symn-similarity mandano moti in moti, ma non sono simmetrie di $L$. Lungo il nuovo moto, $L$ vale $c^k$ volte il valore precedente. L'azione prende il fattore $c^{1 + k/2}$. Quindi per $k \ne -2$ il teorema di Noether non si applica, e si ottiene una legge di scala e nessun integrale. Per $k = -2$ le applicazioni di posizioni e tempi lasciano invariata $\hat{L}$ dell'@eq:symn-extended, e $\sum_i m_i\mathbf{x}_i \cdot \mathbf{x}_i' - 2Et$ è costante.

## Il teorema del viriale

Per una funzione $f$ del tempo scrivi $\langle f\rangle_\tau = \frac1\tau\int_0^\tau f\,dt$ per la sua media fino al tempo $\tau$, e $\langle f\rangle$ per il limite per $\tau \to \infty$, se esiste.

::: proposition prop:symn-virial (Teorema del viriale)
Sia $U$ liscia su $Q$ e omogenea di grado $k$. Sia $\mathbf{x}(t)$ un moto che esiste per ogni $t \ge 0$, e siano tutti i $\lvert\mathbf{x}_i(t)\rvert$ e $\lvert\mathbf{x}_i'(t)\rvert$ limitati. Allora
$$ 2\langle T\rangle_\tau - k\langle U\rangle_\tau \to 0 \qquad (\tau \to \infty) , $$ {#eq:symn-virial}
e la differenza è al più $C/\tau$ per una costante $C$. Se $k \ne -2$, tutte e due le medie hanno limite, e
$$ 2\langle T\rangle = k\langle U\rangle , \qquad \langle T\rangle = \frac{k}{k + 2}E , \qquad \langle U\rangle = \frac{2}{k + 2}E . $$ {#eq:symn-virial-energy}
:::

::: lean prop:symn-virial
:::

Questo è il **teorema del viriale**. La dimostrazione è l'@exr:symn-virial. Si guarda $G = \sum_i m_i\mathbf{x}_i \cdot \mathbf{x}_i'$, la cui derivata è $2T - kU$. La media di una derivata è piccola quando la funzione è limitata.

Per $k = 2$ le medie dell'energia cinetica e dell'energia potenziale sono uguali. Per la gravità, $k = -1$, ottieni $2\langle T\rangle = -\langle U\rangle$ e $\langle T\rangle = -E$.

::: example ex:symn-virial-orbit (Le medie sull'orbita di esempio)
Sull'orbita di esempio $E = -0.28$, quindi $\langle 2T\rangle = \langle -U\rangle = 0.56$. Su un periodo completo tutte e due le medie sono esatte, poiché $G$ torna al suo valore. Tra due tempi di questo tipo differiscono di $\lvert G(\tau) - G(0)\rvert/\tau$. Qui $G = rr'$ vale $0$ all'inizio, e $\lvert G\rvert \le e\sqrt{a} = 0.588$ per la formula $rr' = e\sqrt{a}\sin u$ con l'anomalia eccentrica $u$ della @sec:nwtn-kepler-equation. Dopo venti periodi, $\tau > 299.8$, le medie differiscono meno di $0.002$. La @fig:symn-virial le mostra.
:::

::: figure fig:symn-virial {fig=c8-symn-virial width=0.9}
Le medie mobili di $2T$ e $-U$ sull'orbita kepleriana di esempio, in funzione del numero di periodi. Tutte e due tendono a $-2E = 0.56$ (linea tratteggiata), e a ogni periodo completo hanno esattamente questo valore.
:::

::: pitfall pit:symn-virial-bounded (Verifica che il moto sia limitato)
Su un'iperbole in un campo kepleriano, $T \to E > 0$ e $U \to 0$, quindi le medie tendono a $E$ e $0$, e $2\langle T\rangle = -\langle U\rangle$ è falso. Anche posizioni limitate non bastano. In una caduta verso il centro la velocità non è limitata, e il moto termina dopo un tempo finito.
:::

::: check chk:symn-similarity
1. L'energia potenziale di una particella è $U = \lvert\mathbf{x}\rvert^4$. Un'orbita viene ingrandita di un fattore $4$ in un'orbita simile. Come cambia il periodo?
2. Per $U = \lvert\mathbf{x}\rvert^4$ trova $\langle T\rangle/E$ su un moto limitato.
3. Due orbite kepleriane simili hanno periodi $1$ e $27$. Trova il rapporto fra le loro dimensioni e il rapporto fra le loro energie.
:::
