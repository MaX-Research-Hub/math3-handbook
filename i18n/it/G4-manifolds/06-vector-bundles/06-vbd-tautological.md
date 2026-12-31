---
title: Il fibrato tautologico
source: content/G4-manifolds/06-vector-bundles/06-vbd-tautological.md
source_hash: "f2ef30aa"
translator: agent
reviewed_by: ""
---

Un punto di $\mathbb{R}P^n$ è una retta per l'origine di $\mathbb{R}^{n+1}$. Quindi ogni punto di $\mathbb{R}P^n$ porta con sé una retta, il punto stesso visto come sottospazio. Queste rette formano un fibrato in rette su $\mathbb{R}P^n$, e il nastro di Möbius ne è il primo caso.

::: definition def:vbd-tautological (Fibrato tautologico)
Il **fibrato tautologico** su $\mathbb{R}P^n$ è
$$ \gamma^1_n = \{ ([\mathbf{x}], \mathbf{v}) \in \mathbb{R}P^n \times \mathbb{R}^{n+1} : \mathbf{v} \in \mathbb{R}\mathbf{x} \} , \qquad ([\mathbf{x}], \mathbf{v}) \mapsto [\mathbf{x}] . $$ {#eq:vbd-tautological}
La fibra sopra $[\mathbf{x}]$ è la retta $\mathbb{R}\mathbf{x}$ stessa. Più in generale, il fibrato tautologico $\gamma^k(\mathbb{R}^n)$ sulla grassmanniana $\mathrm{Gr}(k, \mathbb{R}^n)$ della @def:smf-grassmannian ha la fibra $S$ sopra il punto $S$.
:::

::: lean def:vbd-tautological
:::

Il fibrato $\gamma^1_n$ è un sottofibrato in rette del prodotto $\mathbb{R}P^n \times \mathbb{R}^{n+1}$. Sulla carta affine $U_i = \{ x^i \ne 0 \}$ dell'@eq:smf-affine-chart, la sezione
$$ s_i[\mathbf{x}] = \Big( [\mathbf{x}], \ \frac{\mathbf{x}}{x^i} \Big) $$
non dipende dalla scelta di $\mathbf{x}$ sulla retta, e genera la fibra. Nella carta, $\mathbf{x}/x^i$ è il vettore $\mathbf{v}$ del @thm:smf-projective, con l'elemento $1$ al posto $i$ e le coordinate della carta negli altri posti, quindi $s_i$ è liscia. Per il @thm:vbd-frame-trivial questo dà la banalizzazione locale $\Phi_i([\mathbf{x}], \mathbf{v}) = ([\mathbf{x}], v^i)$ sopra $U_i$, poiché $\mathbf{v} = v^i \, \mathbf{x}/x^i$. Le funzioni di transizione ne seguono: se $\mathbf{v} = c\,\mathbf{x}/x^j$, allora $v^i = c\,x^i/x^j$. Quindi
$$ g_{ij}[\mathbf{x}] = \frac{x^i}{x^j} , \qquad [\mathbf{x}] \in U_i \cap U_j . $$ {#eq:vbd-tautological-transition}
Questo quoziente non dipende dalla scelta di $\mathbf{x}$, e non è mai $0$ su $U_i \cap U_j$. La condizione di cociclo è $(x^i/x^j)(x^j/x^l) = x^i/x^l$.

## Il caso n = 1

Lo spazio $\mathbb{R}P^1$ è una circonferenza. L'applicazione $h(\cos t, \sin t) = [\cos\tfrac{t}{2} : \sin\tfrac{t}{2}]$ è un diffeomorfismo $S^1 \to \mathbb{R}P^1$: una variazione di $t$ di $2\pi$ manda il vettore $(\cos\tfrac{t}{2}, \sin\tfrac{t}{2})$ nel suo opposto, che è la stessa retta. Quando il punto compie un giro completo su $S^1$, la retta compie mezzo giro. La fibra di $\gamma^1_1$ ruota con lei, quindi torna indietro capovolta, come nel nastro di Möbius.

::: proposition prop:vbd-tautological-mobius (Il fibrato tautologico sulla retta proiettiva) {lean="none: the statement uses the smooth structure of the projective line, which this library has not defined yet"}
L'applicazione
$$ [t, v] \mapsto \Big( \big[ \cos\tfrac{t}{2} : \sin\tfrac{t}{2} \big], \ v \big( \cos\tfrac{t}{2}, \sin\tfrac{t}{2} \big) \Big) $$ {#eq:vbd-tautological-mobius}
è un isomorfismo di fibrati dal nastro di Möbius $E_1$ a $\gamma^1_1$ sopra il diffeomorfismo $h$. Quindi $\gamma^1_1$ è un nastro di Möbius.
:::

::: proof
L'applicazione è ben definita: l'altra rappresentazione $[t + 2\pi, -v]$ del punto va alla retta di $-(\cos\tfrac{t}{2}, \sin\tfrac{t}{2})$, la stessa retta, e al vettore $-v \cdot (-(\cos\tfrac{t}{2}, \sin\tfrac{t}{2}))$, lo stesso vettore. Scrivi $F$ per l'applicazione. È lineare su ogni fibra, e sulla fibra sopra $(\cos t, \sin t)$ è $v \mapsto v\,\mathbf{x}$ con $\mathbf{x} = (\cos\tfrac{t}{2}, \sin\tfrac{t}{2}) \ne \mathbf{0}$, un isomorfismo lineare di $\mathbb{R}$ sulla retta $\mathbb{R}\mathbf{x}$. Poiché $h$ è biiettiva, $F$ è biiettiva. Vicino a un punto con $\cos\tfrac{t}{2} \ne 0$, usa la banalizzazione @eq:vbd-mobius-chart di $E_1$ e la banalizzazione $\Phi_1$ di $\gamma^1_1$. In queste, $F$ si scrive $(t, v) \mapsto (h(t), \, v\cos\tfrac{t}{2})$, con $h$ espressa in una carta. Questa è liscia, e la sua matrice jacobiana è triangolare con elementi diagonali $h'(t) \ne 0$ e $\cos\tfrac{t}{2} \ne 0$. Vicino a un punto con $\sin\tfrac{t}{2} \ne 0$, usa $\Phi_2$ nello stesso modo. Quindi $F$ è un diffeomorfismo locale biiettivo per il @thm:tgt-inverse-function, e la sua inversa è liscia.
:::

L'@exr:vbd-tautological-rp1 verifica lo stesso fatto con la funzione di transizione @eq:vbd-tautological-transition. La @fig:vbd-tautological disegna le rette di $\gamma^1_1$ e il nastro che formano.

::: figure fig:vbd-tautological {fig=g4-vbd-tautological width=1.0}
(a) Rette per l'origine di $\mathbb{R}^2$ agli angoli $\tfrac{t}{2}$ per $t = 0, \tfrac{\pi}{6}, \dots, \tfrac{11\pi}{6}$, le fibre di $\gamma^1_1$. (b) Le stesse rette, di lunghezza $2$, messe sopra i punti $(2\cos t, 2\sin t)$ di una circonferenza, con la retta all'angolo $\tfrac{t}{2}$ nel piano del raggio e della verticale. Insieme formano un nastro di Möbius.
:::

## Nessuna sezione senza zeri

::: proposition prop:vbd-tautological-nontrivial (Il fibrato tautologico non è banale) {lean="none: this library has not stated it yet"}
Per $n \ge 1$, ogni sezione continua di $\gamma^1_n$ ha uno zero. Quindi $\gamma^1_n$ non è banale.
:::

::: proof
Sia $s$ una sezione continua, e scrivi $s[\mathbf{x}] = ([\mathbf{x}], \lambda(\mathbf{x})\,\mathbf{x})$ per $\mathbf{x} \in S^n$. Allora $\lambda(\mathbf{x}) = \langle s[\mathbf{x}], \mathbf{x} \rangle$, con la seconda componente di $s$, quindi $\lambda$ è una funzione continua su $S^n$. I punti $\mathbf{x}$ e $-\mathbf{x}$ danno la stessa retta, quindi $\lambda(-\mathbf{x})(-\mathbf{x}) = \lambda(\mathbf{x})\,\mathbf{x}$, e $\lambda(-\mathbf{x}) = -\lambda(\mathbf{x})$. Unisci $\mathbf{x}$ a $-\mathbf{x}$ con un cammino in $S^n$, che è connesso per $n \ge 1$. Lungo il cammino $\lambda$ passa da $\lambda(\mathbf{x})$ a $-\lambda(\mathbf{x})$, quindi è $0$ in qualche punto, per il teorema dei valori intermedi. In quel punto $s$ è zero. Per il @thm:vbd-frame-trivial, un fibrato in rette banale ha una sezione senza zeri.
:::

## La grassmanniana

Il fibrato $\gamma^k(\mathbb{R}^n)$ su $\mathrm{Gr}(k, \mathbb{R}^n)$ è un sottofibrato di $\mathrm{Gr}(k, \mathbb{R}^n) \times \mathbb{R}^n$ di rango $k$. Nella carta $U_Q$ di una decomposizione $\mathbb{R}^n = P \oplus Q$, un sottospazio $S$ è il grafico di un'applicazione lineare $A \colon P \to Q$, per l'@eq:smf-grassmann-graph. Per una base $\mathbf{e}_1, \dots, \mathbf{e}_k$ di $P$, i vettori $s_i(S) = \mathbf{e}_i + A\mathbf{e}_i$ formano una base di $S$ e dipendono in modo liscio da $S$, poiché le componenti di $A$ sono le coordinate della carta. Quindi $s_1, \dots, s_k$ è un riferimento locale di $\gamma^k(\mathbb{R}^n)$ su $U_Q$. I complementari ortogonali $S^\perp$ formano un secondo sottofibrato, di rango $n - k$, e $\gamma^k(\mathbb{R}^n) \oplus (\gamma^k(\mathbb{R}^n))^\perp$ è il fibrato banale $\mathrm{Gr}(k, \mathbb{R}^n) \times \mathbb{R}^n$, come per $TM$ e $NM$ nella @prop:vbd-normal-subbundle.

I fibrati tautologici sono universali nel senso seguente. Sia $M \subseteq \mathbb{R}^n$ una sottovarietà regolare di dimensione $k$. L'applicazione di Gauss $G \colon M \to \mathrm{Gr}(k, \mathbb{R}^n)$, $G(p) = T_pM$, è liscia, e $G^*\gamma^k(\mathbb{R}^n) \cong TM$, poiché tutti e due hanno la fibra $T_pM$ in $p$. Allo stesso modo $G^*(\gamma^k(\mathbb{R}^n))^\perp \cong NM$. Ogni fibrato vettoriale su una varietà compatta è il pullback di qualche $\gamma^k(\mathbb{R}^n)$, per $n$ sufficientemente grande, mediante un'applicazione unica a meno di omotopia quando $n$ è abbastanza grande. Questo è l'inizio della teoria delle classi caratteristiche, in [@milnorstasheff1974].

::: check chk:vbd-tautological
1. Scrivi la funzione di transizione $g_{12}$ di $\gamma^1_2$, come nell'@eq:vbd-tautological-transition, nel punto $[1 : -2 : 3]$.
2. La sezione $[\mathbf{x}] \mapsto ([\mathbf{x}], \, x^1 \mathbf{x} / \lvert \mathbf{x} \rvert^2)$ di $\gamma^1_n$ è ben definita? Dove è zero?
3. Qual è il rango di $\gamma^2(\mathbb{R}^4)$, e la dimensione della base?
:::
