---
title: Lo spazio iperbolico
source: content/G8-riemannian-geometry/01-riemannian-metrics/06-rmet-hyperbolic.md
source_hash: "552f16e8"
translator: agent
reviewed_by: ""
---

La sfera è l'insieme $x \cdot x = 1$ in $\mathbb{R}^{n+1}$. Ora cambiamo un segno nel prodotto scalare:
$$ \langle x, y \rangle_{\mathrm{L}} = x_1 y_1 + \dots + x_n y_n - x_{n+1} y_{n+1} . $$ {#eq:rmet-lorentz}
Questa è la forma bilineare simmetrica di segnatura $(n, 1)$ (@def:form-signature). L'insieme $\langle x, x \rangle_{\mathrm{L}} = -1$ è un iperboloide a due falde, $x_{n+1} \ge 1$ e $x_{n+1} \le -1$. Scrivi $x = (x', x_{n+1})$ con $x' \in \mathbb{R}^n$.

::: definition def:rmet-hyperbolic-space (Spazio iperbolico)
Lo **spazio iperbolico** $\mathbb{H}^n$ è la falda superiore, l'insieme dei $x$ con $\langle x, x \rangle_{\mathrm{L}} = -1$ e $x_{n+1} > 0$, munito della metrica che è la restrizione di $\langle \cdot, \cdot \rangle_{\mathrm{L}}$ ai suoi spazi tangenti.
:::

La forma @eq:rmet-lorentz non è positiva su $\mathbb{R}^{n+1}$, quindi dobbiamo verificare che lo sia sugli spazi tangenti. La falda è il grafico di $x_{n+1} = \sqrt{1 + |x'|^2}$, una varietà di dimensione $n$. Un vettore tangente $v$ in $x$ soddisfa $\langle x, v \rangle_{\mathrm{L}} = 0$, quindi $x' \cdot v' = x_{n+1} v_{n+1}$. Per la disuguaglianza di Cauchy-Schwarz, $x_{n+1}^2 v_{n+1}^2 \le |x'|^2 |v'|^2 = (x_{n+1}^2 - 1) |v'|^2$. Quindi $v_{n+1}^2 < |v'|^2$ se $v' \ne 0$, e $v_{n+1} = 0$ se $v' = 0$. Quindi $\langle v, v \rangle_{\mathrm{L}} > 0$ per $v \ne 0$.

L'applicazione $(r, \omega) \mapsto (\sinh r \, \omega, \cosh r)$ copre $\mathbb{H}^n$. La sua derivata rispetto a $r$ è $(\cosh r \, \omega, \sinh r)$, con quadrato $\cosh^2 r - \sinh^2 r = 1$. Un vettore tangente a $S^{n-1}$ viene moltiplicato per $\sinh r$. Quindi
$$ g = dr^2 + \sinh^2 r \, ds^2 , $$ {#eq:rmet-hyperbolic-polar}
per $n \ge 2$ è la metrica rotazionale con $f = \mathrm{sn}_{-1}$ della @sec:rmet-warped. Per $n = 1$ la curva $(\sinh r, \cosh r)$ ha velocità $1$. Quindi $r$ è la distanza da $e_{n+1}$.

## La palla e il semispazio

Sia $e = (0, \dots, 0, 1) \in \mathbb{R}^n$. Il modello a palla è la palla unitaria $\{ |b| < 1 \}$ di $\mathbb{R}^n$, e il modello a semispazio è $\{ y \in \mathbb{R}^n : y_n > 0 \}$, con le metriche
$$ g_{\mathrm{ball}} = \frac{4 (db_1^2 + \dots + db_n^2)}{(1 - |b|^2)^2} , \qquad g_{\mathrm{half}} = \frac{dy_1^2 + \dots + dy_n^2}{y_n^2} . $$

::: proposition prop:rmet-hyperbolic-models (Tre modelli)
Le applicazioni $\sigma(x) = \frac{x'}{1 + x_{n+1}}$ da $\mathbb{H}^n$ alla palla e $\kappa(b) = -e + \frac{2(b + e)}{|b + e|^2}$ dalla palla al semispazio sono isometrie.
:::

::: proof
*L'applicazione $\sigma$.* È la proiezione da $(0, -1)$ sull'iperpiano $x_{n+1} = 0$. In coordinate polari, $\sigma(\sinh r \, \omega, \cosh r) = \rho \omega$ con $\rho = \frac{\sinh r}{1 + \cosh r} = \tanh \frac{r}{2}$, e $0 \le \rho < 1$. L'inversa di $\sigma$ è
$$ b \mapsto \Big( \frac{2b}{1 - |b|^2}, \frac{1 + |b|^2}{1 - |b|^2} \Big) , $$ {#eq:rmet-sigma-inverse}
quindi $\sigma$ è un diffeomorfismo. Ora $d\rho = \frac{dr}{2\cosh^2(r/2)} = \frac{1 - \rho^2}{2} dr$ e $\sinh r = \frac{2\rho}{1 - \rho^2}$. Quindi lontano dal centro $dr^2 + \sinh^2 r \, ds^2 = \frac{4}{(1 - \rho^2)^2} ( d\rho^2 + \rho^2 ds^2 )$, e la parentesi quadra è la metrica piatta. Al centro l'uguaglianza vale per continuità.

*L'applicazione $\kappa$.* Sia $\iota(z) = \frac{2z}{|z|^2}$ per $z \ne 0$. La sua derivata è
$$ d\iota_z v = \frac{2}{|z|^2} \Big( v - 2 \frac{z \cdot v}{|z|^2} z \Big) , \qquad |d\iota_z v| = \frac{2|v|}{|z|^2} , $$ {#eq:rmet-inversion}
poiché la parentesi è la riflessione di $v$ rispetto all'iperpiano $z^\perp$. Vale $\kappa(b) = \iota(b + e) - e$, e $\iota \circ \iota = \mathrm{id}$, quindi $\kappa \circ \kappa = \mathrm{id}$ dove tutti e due i membri sono definiti. L'ultima coordinata di $\kappa(b)$ è
$$ \kappa(b)_n = -1 + \frac{2(b_n + 1)}{|b + e|^2} = \frac{1 - |b|^2}{|b + e|^2} . $$ {#eq:rmet-kappa-height}
Quindi $\kappa(b)$ sta nel semispazio esattamente quando $b$ sta nella palla. Poiché $\kappa$ è la propria inversa, è un diffeomorfismo dalla palla al semispazio. Per l'@eq:rmet-inversion e l'@eq:rmet-kappa-height, $\frac{|d\kappa_b v|}{\kappa(b)_n} = \frac{2|v|}{1 - |b|^2}$. Il primo membro è la lunghezza di $d\kappa_b v$ in $g_{\mathrm{half}}$, e il secondo è la lunghezza di $v$ in $g_{\mathrm{ball}}$.
:::

Per $n = 2$ il modello a semispazio è il piano iperbolico della @def:ccs-hyperbolic-plane, con $K = -1$ (@thm:ccs-hyperbolic-curvature). La @fig:rmet-models mostra tre geodetiche (@thm:ccs-hyperbolic-geodesics) in ogni modello.

::: figure fig:rmet-models {fig=g8-rmet-models width=1.0}
Tre geodetiche (continua, tratteggiata, punteggiata) nei tre modelli di $\mathbb{H}^2$. (a) Sull'iperboloide ognuna sta in un piano per $0$. (b) Nel disco sono due diametri e un arco che incontra la circonferenza unitaria ad angolo retto. (c) Nel semipiano sono una retta verticale e due semicirconferenze con centro sull'asse $x$.
:::

::: example ex:rmet-half-plane-distance (Un segmento che non è minimo)
Nel semipiano siano $p = (-1, 1)$ e $q = (1, 1)$. Il segmento orizzontale ha altezza $1$, quindi la sua lunghezza è $2$. I due punti stanno anche sulla semicirconferenza $x = \sqrt2\cos\theta$, $y = \sqrt2\sin\theta$. La sua velocità è $\frac{1}{\sin\theta}$, con primitiva $\ln\tan\frac{\theta}{2}$. Quindi l'arco da $\frac{\pi}{4}$ a $\frac{3\pi}{4}$ ha lunghezza $2\ln(1 + \sqrt2) = 1.76275$. Questa è la distanza, per l'@eq:rmet-half-space-distance nella sezione successiva.
:::

::: check chk:rmet-hyperbolic
1. A quale punto della palla $\sigma$ manda $(\sinh 1, 0, \dots, 0, \cosh 1)$?
2. Dove $\kappa$ manda il centro della palla?
3. Qual è la lunghezza del segmento verticale da $(0, 1)$ a $(0, 5)$ nel semipiano?
:::
