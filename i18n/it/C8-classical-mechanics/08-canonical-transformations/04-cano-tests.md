---
title: Test per le applicazioni canoniche
source: content/C8-classical-mechanics/08-canonical-transformations/04-cano-tests.md
source_hash: "c24cc753"
translator: agent
reviewed_by: ""
---

Ora abbiamo tre linguaggi per una stessa proprietà: forme, parentesi e matrici. Questa sezione mostra che coincidono e poi trova due grandi famiglie di applicazioni canoniche.

## Tre test

::: theorem thm:cano-characterization (Test per le applicazioni canoniche)
Sia $\Phi \colon N \to \bar{N}$ un'applicazione liscia tra varietà simplettiche della stessa dimensione $2n$. Allora $\Phi$ è canonica se e solo se conserva tutte le parentesi,
$$ \{f \circ \Phi, g \circ \Phi\} = \{f, g\} \circ \Phi \qquad \text{per tutte le funzioni lisce } f, g \text{ su } \bar{N} . $$ {#eq:cano-keeps-brackets}
Siano $N$ e $\bar{N}$ coperte da coordinate canoniche, come avviene per i fibrati cotangenti. Indica con $D$ la matrice delle derivate parziali di $\Phi$ in queste coordinate e con $(Q^1, \dots, Q^n, P_1, \dots, P_n)$ le componenti di $\Phi$. Allora ognuna delle condizioni seguenti, in tutti i punti e rispetto alle coordinate di una copertura, è equivalente:

1. $D^{\mathsf T}JD = J$;
2. $DJD^{\mathsf T} = J$;
3. $\{Q^i, Q^j\} = 0$, $\{P_i, P_j\} = 0$ e $\{Q^i, P_j\} = \delta^i_j$ per ogni $i, j$.
:::

Lo dimostri nell'@exr:cano-characterization. Il terzo test è quello utile per i calcoli a mano. Per $n = 1$ è la singola equazione $\{Q, P\} = 1$. Per esempio, $Q = \sqrt{2p}\,\sin q$ e $P = \sqrt{2p}\,\cos q$ con $p > 0$ danno
$$ \{Q, P\} = \sqrt{2p}\cos q \cdot \frac{\cos q}{\sqrt{2p}} + \frac{\sin q}{\sqrt{2p}} \cdot \sqrt{2p}\sin q = 1 . $$
Questa è l'applicazione dell'@ex:cano-polar con altre lettere.

Il teorema non dice che una tale applicazione sia iniettiva, e l'@ex:cano-polar è di nuovo l'esempio. Dice che $D$ è invertibile, quindi l'inversa esiste intorno a ogni punto ed è anch'essa canonica.

## Flussi hamiltoniani

Per il @thm:dfm-hamiltonian-flow il flusso $\theta_t$ di $X_H$ soddisfa $\theta_t^*\omega = \omega$. Quindi ogni $\theta_t$ è un diffeomorfismo canonico dall'aperto dei punti la cui soluzione esiste fino al tempo $t$ sulla sua immagine. Se $X_H$ è completo, questo insieme è tutto $N$. In caso contrario può essere più piccolo, o vuoto per qualche $t$.

Il moto stesso è quindi una famiglia di applicazioni canoniche. Le applicazioni di taglio dell'@ex:cano-shears sono i flussi di $U(q)$ e $T(p)$, valutati al tempo $a$. Il flusso di $M_3$ è la rotazione di $\mathbf{q}$ e $\mathbf{p}$ insieme attorno al terzo asse, poiché per l'@eq:cano-angular i tassi sono $\{q^1, M_3\} = -q^2$, $\{q^2, M_3\} = q^1$, $\{q^3, M_3\} = 0$, e lo stesso vale per $\mathbf{p}$.

Non ogni applicazione canonica è un flusso. L'applicazione $z \mapsto Pz$ con $P = \operatorname{diag}(-2, -\frac12)$ è canonica. Supponi che sia $\theta_1$ per il flusso di qualche $H$ sul piano. Allora $\theta_1$ commuta con tutti i $\theta_t$, quindi $\theta_t(0)$ è un punto fisso di $\theta_1$. L'unico è $0$, quindi $0$ è un punto di equilibrio. Allora $P = e^B$ con $B$ matrice del campo linearizzato, per il @thm:dep-differentiable. Quindi $P$ è il quadrato della matrice reale $e^{B/2}$, che commuta con $P$ ed è diagonale per questa ragione. Ma $-2$ non è il quadrato di un numero reale.

## Sollevamenti di applicazioni dello spazio delle configurazioni

Un cambiamento delle coordinate $q$ cambia anche i momenti. La regola per i covettori dell'@eq:tgt-covector-change dice come.

::: definition def:cano-cotangent-lift (Sollevamento cotangente)
Sia $h \colon Q \to \bar{Q}$ un diffeomorfismo. Il suo **sollevamento cotangente** è l'applicazione $\hat{h} \colon T^*Q \to T^*\bar{Q}$ data da
$$ \hat{h}(q, p) = \bigl( h(q), \; p \circ (dh_q)^{-1} \bigr) . $$ {#eq:cano-lift}
:::

In coordinate il nuovo momento è $\bigl( Dh(q)^{-1} \bigr)^{\mathsf T}p$. L'inversa è necessaria, poiché un covettore in $q$ deve agire su vettori in $h(q)$. Quindi $h$ deve almeno essere un diffeomorfismo locale.

::: proposition prop:cano-cotangent-lift (I sollevamenti sono canonici)
Il sollevamento cotangente $\hat{h}$ è un diffeomorfismo. Conserva la forma tautologica, $\hat{h}^*\bar\lambda = \lambda$, e quindi è canonico. Inoltre $\widehat{h_1 \circ h_2} = \hat{h}_1 \circ \hat{h}_2$.
:::

::: proof
La formula in coordinate mostra che $\hat{h}$ è liscia. La regola per le composizioni segue dalla regola di derivazione della funzione composta, e mostra che il sollevamento di $h^{-1}$ è l'inversa di $\hat{h}$. Siano $\pi$ e $\bar\pi$ le proiezioni. Allora $\bar\pi \circ \hat{h} = h \circ \pi$. Per $\xi = (q, p) \in T^*Q$ e $v \in T_\xi(T^*Q)$, la @def:dfm-tautological-form dà
$$ (\hat{h}^*\bar\lambda)_\xi(v) = \bar\lambda_{\hat{h}(\xi)}(d\hat{h}\,v) = p\bigl( (dh_q)^{-1}\,d\bar\pi\,d\hat{h}\,v \bigr) = p\bigl( (dh_q)^{-1}\,dh_q\,d\pi\,v \bigr) = p(d\pi\,v) = \lambda_\xi(v) . $$
Con $\omega = -d\lambda$ e il @thm:dfm-pullback-d ottieni $\hat{h}^*\bar\omega = \omega$.
:::

La @fig:cano-cotangent-lift mostra il sollevamento dell'applicazione della circonferenza $h(q) = q + \frac12\sin q$, cioè $\hat{h}(q, p) = \bigl( h(q), p/(1 + \frac12\cos q) \bigr)$. Dove $h$ allunga la circonferenza, i momenti si fanno più piccoli, e le aree restano invariate.

::: figure fig:cano-cotangent-lift {fig=c8-cano-cotangent-lift width=1.0}
Un'applicazione della circonferenza e il suo sollevamento al cilindro $T^*S^1$, tagliato in $q = \pm\pi$. (a) Il grafico di $h(q) = q + \frac12\sin q$. (b) Una striscia $0 \le p \le 1$ con dodici celle della stessa larghezza. (c) L'immagine della striscia. È più bassa dove $h$ allunga e più alta dove $h$ preme i punti insieme. Ogni cella conserva la sua area $\pi/6$.
:::

Un colpo $(q, p) \mapsto (q, p - U'(q))$ con $U'$ non identicamente nullo è canonico ma non è un sollevamento, poiché un sollevamento sopra l'identità è l'identità.

## Simmetrie e le loro funzioni

Il gruppo di Lie $G$ agisca in modo liscio a sinistra su $Q$ e sia $\mathfrak{g}$ la sua algebra di Lie. Per $\xi \in \mathfrak{g}$ sia $\xi_Q$ il generatore su $Q$ dato dall'@eq:lgp-generator. I sollevamenti delle applicazioni $q \mapsto g \cdot q$ formano un'azione di $G$ su $T^*Q$.

::: proposition prop:cano-momentum-map (L'applicazione momento)
Per $\xi \in \mathfrak{g}$ sia
$$ M_\xi(q, p) = \langle p, \xi_Q(q) \rangle . $$ {#eq:cano-momentum-map}
Allora:

1. il generatore dell'azione sollevata è il campo hamiltoniano $X_{M_\xi}$;
2. $\{M_\xi, M_\eta\} = M_{[\xi, \eta]}$ per $\xi, \eta \in \mathfrak{g}$;
3. se una funzione $H$ su $T^*Q$ è invariante per l'azione sollevata, allora ogni $M_\xi$ è un primo integrale di $X_H$.
:::

::: proof
1. Sia $Y$ il generatore dell'azione sollevata per $\xi$. Il suo flusso è composto da sollevamenti, quindi conserva $\lambda$, e $\mathcal{L}_Y\lambda = 0$. Per il @thm:dfm-cartan, $0 = d(\lambda(Y)) + i_Yd\lambda$, quindi $i_Y\omega = d(\lambda(Y))$. Poiché $d\pi(Y) = \xi_Q$, si ha $\lambda(Y) = \langle p, \xi_Q(q) \rangle = M_\xi$.

2. Per un campo $X$ su $Q$ scrivi $\langle p, X \rangle = \sum p_iX^i(q)$. Per l'@eq:cano-bracket-coordinates
$$ \{\langle p, X \rangle, \langle p, Y \rangle\} = \sum_{i, j}p_i\Bigl( \frac{\partial X^i}{\partial q^j}Y^j - \frac{\partial Y^i}{\partial q^j}X^j \Bigr) = -\langle p, [X, Y] \rangle . $$ {#eq:cano-linear-functions}
Per $q$ fissato, l'applicazione $g \mapsto g \cdot q$ trasforma il campo invariante a destra di $\xi$ in $\xi_Q$, poiché $\exp(t\xi)g \cdot q = \exp(t\xi) \cdot (g \cdot q)$. Per l'@exr:lgp-right-invariant e la parte 4 del @thm:vff-bracket-jacobi, $[\xi_Q, \eta_Q] = -[\xi, \eta]_Q$. I due segni si cancellano.

3. $H$ è costante lungo il flusso di $X_{M_\xi}$. Quindi $\{H, M_\xi\} = 0$ e si applica la @prop:cano-first-integral.
:::

Le funzioni $M_\xi$ insieme costituiscono l'applicazione momento della @def:symn-momentum-map, ora su $T^*Q$: lì $p$ è $\partial L/\partial v$. La parte 3 è il @thm:symn-noether nel linguaggio delle parentesi. Per $G = SO(3)$ su $\mathbb{R}^3$ e il vettore $\mathbf{a}$ di una rotazione, il generatore è $\mathbf{a} \times \mathbf{q}$. Quindi $M_{\mathbf{a}} = \mathbf{p} \cdot (\mathbf{a} \times \mathbf{q}) = \mathbf{a} \cdot \mathbf{M}$, e la parte 2 con la @prop:lgp-so3-cross diventa
$$ \{\mathbf{a} \cdot \mathbf{M}, \mathbf{b} \cdot \mathbf{M}\} = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{M} . $$ {#eq:cano-rotation-brackets}
Questa è di nuovo la @prop:cano-angular-brackets.

::: check chk:cano-tests
1. È canonica l'applicazione $(q, p) \mapsto (q + p^2, p)$? È canonica l'applicazione $(q, p) \mapsto (qp, p)$ con $p > 0$?
2. Trova il sollevamento cotangente di $h(q) = q^3$ con $q > 0$. Perché non esiste un sollevamento di $h$ su tutto $\mathbb{R}$?
3. Trova $M_\xi$ per le traslazioni $\mathbf{q} \mapsto \mathbf{q} + s\mathbf{a}$ di $\mathbb{R}^3$ e per le dilatazioni $\mathbf{q} \mapsto e^s\mathbf{q}$.
:::
