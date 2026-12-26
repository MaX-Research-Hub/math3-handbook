---
title: Che cosa vuol dire caos
source: content/N10-dynamical-systems/10-chaos/01-chao-definition.md
source_hash: "c80f3dee"
translator: agent
reviewed_by: ""
---

L'applicazione logistica $L(x) = 4x(1 - x)$ mostra con una sola variabile lo stesso effetto del sistema di Lorenz. La @fig:chao-sensitive segue due orbite che partono a distanza $10^{-10}$. In media la loro distanza raddoppia a ogni passo, così dopo circa $32$ passi è grande quanto l'intervallo. Un calcolatore che conserva $16$ cifre perde una cifra binaria del punto di partenza a ogni passo e dopo $53$ passi non ne ha più nessuna.

::: figure fig:chao-sensitive {fig=n10-chao-sensitive panels=1 width=0.8}
La distanza $|x_n - y_n|$ delle orbite di $x_0 = 0.3$ e $y_0 = 0.3 + 10^{-10}$ rispetto a $L(x) = 4x(1 - x)$, su scala logaritmica, per $0 \le n \le 45$, calcolata con $60$ cifre decimali. La retta tratteggiata è $10^{-10} \cdot 2^n$. La distanza la segue, a volte restando un po' sotto, finché arriva a $0.4$ verso $n = 32$, e poi vaga sotto $1$.
:::

La dipendenza sensibile, da sola, non è caos. L'applicazione $x \mapsto 2x$ della retta reale allontana due orbite qualsiasi, eppure ogni orbita diversa da $0$ tende all'infinito nel modo più ordinato. Il caos richiede che le orbite tornino indietro e si mescolino. La definizione di Devaney chiede due tipi di ritorno. Sia $f \colon X \to X$ un'applicazione continua di uno spazio metrico. L'applicazione ha dipendenza sensibile dalle condizioni iniziali se esiste $\delta > 0$ tale che per ogni $x \in X$ e ogni $\varepsilon > 0$ esistano un punto $y$ con $d(x, y) < \varepsilon$ e un $n \ge 0$ con $d(f^n(x), f^n(y)) \ge \delta$. Questa è la @def:dep-sensitive con il tempo $t$ sostituito dal passo $n$.

::: definition def:chao-devaney (Caos nel senso di Devaney)
Un'applicazione continua $f \colon X \to X$ di uno spazio metrico è **caotica nel senso di Devaney** se

1. $f$ è topologicamente transitiva (@def:symb-transitive),
2. i punti periodici di $f$ sono densi in $X$, e
3. $f$ ha dipendenza sensibile dalle condizioni iniziali.
:::

La prima condizione dice che le orbite passano da ogni regione a ogni altra, così lo spazio non si può spezzare in due pezzi aperti e invarianti. La seconda dà un'impalcatura densa di orbite ordinate. La terza rende impossibile prevedere le orbite a una precisione fissata. La terza, a sorpresa, è una conseguenza delle prime due.

::: theorem thm:chao-banks (Banks, Brooks, Cairns, Davis e Stacey)
Sia $X$ uno spazio metrico infinito e sia $f \colon X \to X$ continua, topologicamente transitiva e con punti periodici densi. Allora $f$ ha dipendenza sensibile dalle condizioni iniziali.
:::

::: proof
Un sottoinsieme finito e denso di $X$ sarebbe chiuso, cioè sarebbe tutto $X$. Quindi $f$ ha infiniti punti periodici, e due di essi, $q_1$ e $q_2$, hanno orbite distinte $O_1$ e $O_2$. Sia $\delta_0 = d(O_1, O_2) > 0$, la minima distanza tra un punto di $O_1$ e un punto di $O_2$. Per ogni $x \in X$ una delle due orbite ha distanza almeno $\delta_0/2$ da $x$, per la disuguaglianza triangolare. Sia $\delta = \delta_0/8$.

Siano $x \in X$ e $0 < \varepsilon < \delta$, e sia $U$ la palla di raggio $\varepsilon$ centrata in $x$. Prendi un punto periodico $p \in U$, di periodo $n$, e un punto periodico $q$ la cui orbita ha distanza almeno $4\delta$ da $x$. L'insieme
$$ V = \bigcap_{i = 0}^{n} f^{-i}\bigl(B(f^i(q), \delta)\bigr) $$
è aperto e contiene $q$. Per la transitività esistono $y \in U$ e un $k \ge 1$ con $f^k(y) \in V$. Scegli $j$ con $0 \le nj - k \le n$ e poni $m = nj$. Allora $f^m(p) = p$, e $f^m(y) = f^{m - k}(f^k(y))$ dista meno di $\delta$ da $f^{m - k}(q)$. Ora $d(p, f^{m - k}(q)) \ge 4\delta - \varepsilon > 3\delta$, quindi
$$ d(f^m(p), f^m(y)) \ge d(p, f^{m - k}(q)) - d(f^{m - k}(q), f^m(y)) > 2\delta . $$
Quindi $f^m(x)$ ha distanza almeno $\delta$ da $f^m(p)$ oppure da $f^m(y)$, e i punti $p$ e $y$ distano tutti e due meno di $\varepsilon$ da $x$.
:::

Il teorema rende semplice verificare la definizione: basta controllare le prime due condizioni.

::: proposition prop:chao-examples (Applicazioni caotiche)
Queste applicazioni sono caotiche nel senso di Devaney: lo shift $\sigma$ su $\Sigma_N$ per $N \ge 2$, l'applicazione a tenda $T$ e l'applicazione logistica $L = f_4$ su $[0, 1]$, e l'applicazione del gatto $f_A$ su $T^2$.
:::

::: proof
Per il @thm:chao-banks ci servono la transitività e i punti periodici densi. Per lo shift, i punti periodici sono densi per il @thm:symb-shift, e c'è un'orbita densa per la @prop:symb-dense-orbit, quindi $\sigma$ è transitiva.

Per l'applicazione a tenda, $T^n$ è lineare con pendenza $\pm 2^n$ su ogni intervallo $I_{n,j} = [j 2^{-n}, (j + 1) 2^{-n}]$ e manda $I_{n,j}$ su $[0, 1]$. Quindi $T^n(x) - x$ cambia segno su $I_{n,j}$, e allora, per il @thm:intermediate-value, $I_{n,j}$ contiene un punto di periodo $n$. Ogni aperto contiene qualche $I_{n,j}$, quindi i punti periodici sono densi, e $T^n$ manda l'aperto su $[0, 1]$, quindi $T$ è transitiva.

La coniugazione $h$ della @prop:orb-tent-logistic è un omeomorfismo con $h \circ T = L \circ h$. Manda punti periodici in punti periodici e aperti in aperti, così le due proprietà passano da $T$ a $L$.

Per l'applicazione del gatto, i punti periodici sono densi per la @prop:sst-cat-periodic. Sia $e_u$ l'autovettore unitario di $A$ relativo a $\lambda = \frac{3 + \sqrt5}{2}$. Per la @prop:sst-cat-dense-lines e per la compattezza di $T^2$, per ogni $r > 0$ esiste una lunghezza $\ell_r$ tale che ogni segmento $\{ z + t e_u : 0 \le t \le \ell_r \}$ incontra ogni palla di raggio $r$. Un aperto $U$ contiene un segmento $\{ z + t e_u : 0 \le t \le \ell \}$, e $f_A^n$ lo manda su un segmento di lunghezza $\lambda^n \ell$ nella stessa direzione. Quando $\lambda^n \ell \ge \ell_r$, questo segmento incontra ogni palla di raggio $r$, quindi $f_A$ è transitiva.
:::

Anche l'applicazione di raddoppio è caotica (@exr:chao-doubling-devaney). Una coniugazione tra spazi compatti conserva la dipendenza sensibile, ma su altri spazi non è detto che la conservi (@exr:chao-banks-finite). La dimostrazione qui sopra evita il problema, perché trasferisce solo le prime due condizioni.

::: pitfall pit:chao-li-yorke
La parola caos ha più di un significato. Li e Yorke l'hanno usata per un'applicazione con un insieme rimescolato (@def:logi-scrambled), e il @thm:logi-li-yorke ne dà uno a partire da un punto di periodo tre. Un'applicazione può essere caotica in quel senso e avere un ciclo attrattivo verso cui quasi ogni orbita tende, come succede all'applicazione logistica per $\mu = 3.835$. La definizione di Devaney riguarda tutto $X$, e quindi esclude questo caso. Altri autori chiedono un'entropia topologica positiva, argomento della sezione seguente.
:::

::: check chk:chao-definition
1. La rotazione $R_\alpha$ con $\alpha$ irrazionale è caotica nel senso di Devaney? Quali condizioni valgono?
2. Dimostra che $T \circ T$ ha esattamente $4$ punti fissi e trovali.
3. Nella dimostrazione del @thm:chao-banks, perché le due orbite periodiche devono essere distinte e non basta che i punti siano diversi?
:::
