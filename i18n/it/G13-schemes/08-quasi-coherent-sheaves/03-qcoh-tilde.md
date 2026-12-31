---
title: Dai moduli ai fasci
source: content/G13-schemes/08-quasi-coherent-sheaves/03-qcoh-tilde.md
source_hash: "99359347"
translator: agent
reviewed_by: ""
---

## Il fascio di un modulo

Sia $A$ un anello, $X = \operatorname{Spec} A$ e $M$ un $A$-modulo. Vogliamo un fascio le cui sezioni su $D(f)$ siano gli elementi di $M_f$. La parte difficile è stata fatta nel Capitolo 2, dove abbiamo dimostrato il @thm:aff-exact per ogni modulo.

::: theorem thm:qcoh-tilde (Il fascio di un modulo)
Sia $M$ un modulo su un anello $A$ e sia $X = \operatorname{Spec} A$.

1. Esiste un $\mathcal{O}_X$-modulo $\widetilde{M}$ con $\widetilde{M}(D(f)) = M_f$ per ogni $f \in A$. Per $D(g) \subseteq D(f)$ la restrizione è l'applicazione canonica $M_f \to M_g$.
2. Esiste unico a meno di un unico isomorfismo di $\mathcal{O}_X$-moduli che è l'identità sugli insiemi $D(f)$.
3. $\Gamma(X, \widetilde{M}) = M$, e la spiga in un punto $\mathfrak{p}$ è $M_{\mathfrak{p}}$.
:::

::: proof
*Un fascio sulla base.* Gli insiemi $D(f)$ formano una base di $X$ chiusa per intersezioni finite. Se $D(g) \subseteq D(f)$, allora $f$ è invertibile in $A_g$ (@lem:aff-basic-inclusion), quindi esiste un'unica applicazione canonica $M_f \to M_g$ di $A$-moduli. Per $D(f) = D(g)$ è un isomorfismo, e possiamo porre $\widetilde{M}(D(f)) = M_f$. (Con @eq:aff-values il valore è definito senza una scelta di $f$.) Sia $D(f)$ l'unione di $D(f_1), \dots, D(f_n)$. Le immagini degli $f_i$ generano l'ideale unitale di $A_f$. Quindi il @thm:aff-exact per l'anello $A_f$ e il modulo $M_f$ è la condizione di fascio per questo ricoprimento. Ogni $D(f)$ è quasicompatto. Per la @prop:lrs-finite-covers i ricoprimenti finiti bastano, quindi abbiamo un fascio sulla base.

*Estensione.* Per il @thm:lrs-basis si estende a un fascio su $X$, unico a meno di un unico isomorfismo, con spiga $\varinjlim_{f \notin \mathfrak{p}} M_f = M_{\mathfrak{p}}$. Per un aperto $U$ una sezione su $U$ è una famiglia di elementi $m_f \in M_f$ per i $D(f) \subseteq U$ compatibile con le restrizioni. Una funzione $a \in \mathcal{O}_X(U)$ la moltiplica per $a|_{D(f)} \in A_f$. Questo rende $\widetilde{M}$ un $\mathcal{O}_X$-modulo. L'isomorfismo della parte 2 è lineare, perché lo è sugli insiemi $D(f)$. Con $f = 1$ ottieni $\Gamma(X, \widetilde{M}) = M$.
:::

::: lean thm:qcoh-tilde
:::

Chiamiamo $\widetilde{M}$ il **fascio associato a un modulo** $M$. Per $M = A$ è $\mathcal{O}_X$.

La @fig:qcoh-tilde mostra un esempio.

::: figure fig:qcoh-tilde {fig=g13-qcoh-tilde width=0.95}
Il fascio del modulo $M = k[t] \oplus k[t]/(t^2(t - 1))$ su quattro aperti principali della retta. La linea lunga è il addendo $k[t]$. I segni sopra di essa mostrano il secondo addendo, un modulo di lunghezza $2$ in $t = 0$ e di lunghezza $1$ in $t = 1$. Un cerchio aperto è un punto che non appartiene all'aperto. Il valore del fascio è indicato a destra.
:::

::: example ex:qcoh-z12 (Il fascio di $\mathbb{Z}/12$)
Sia $\mathcal{F}$ il fascio su $\operatorname{Spec}\mathbb{Z}$ associato a $\mathbb{Z}/12$. Allora
$$ \mathcal{F}(D(2)) = (\mathbb{Z}/12)[1/2] = \mathbb{Z}/3, \qquad \mathcal{F}(D(3)) = \mathbb{Z}/4, \qquad \mathcal{F}(D(6)) = 0 . $$
Le spighe sono $\mathbb{Z}/4$ in $(2)$, $\mathbb{Z}/3$ in $(3)$ e $0$ in tutti gli altri punti. Dopo il prodotto con il campo residuo si ottengono $\mathbb{F}_2$ e $\mathbb{F}_3$. Quindi la dimensione della fibra è $1$ in $(2)$ e in $(3)$. Non si accorge che la spiga in $(2)$ ha lunghezza $2$ (@fig:qcoh-z12).
:::

::: figure fig:qcoh-z12 {fig=g13-qcoh-z12 width=0.9}
Il fascio di $\mathbb{Z}/12$ su $\operatorname{Spec}\mathbb{Z}$. Il numero di caselle sopra un primo è la lunghezza della spiga. La casella scura è la fibra, uno spazio vettoriale sul campo residuo. La riga sottostante ne dà la dimensione. Il cerchio aperto è il punto generico.
:::

::: example ex:qcoh-skyscraper (Fasci a grattacielo)
Sia $x$ un punto chiuso di $\operatorname{Spec} A$ con ideale massimale $\mathfrak{m}$. Il fascio di $A/\mathfrak{m}$ ha spiga $(A/\mathfrak{m})_{\mathfrak{m}} = \kappa(x)$ in $x$. In un altro punto $\mathfrak{p}$ qualche $f \in \mathfrak{m}$ non sta in $\mathfrak{p}$, quindi la spiga è $0$. Su $D(f)$ le sezioni sono $\kappa(x)$ se $x \in D(f)$, e $0$ altrimenti. Quindi $\widetilde{A/\mathfrak{m}}$ è il fascio a grattacielo in $x$ con valore $\kappa(x)$ (@ex:lrs-skyscraper).
:::

## Il funtore

::: proposition prop:qcoh-tilde-functor (Morfismi dal fascio di un modulo)
Sia $X = \operatorname{Spec} A$, sia $M$ un $A$-modulo e $\mathcal{F}$ un $\mathcal{O}_X$-modulo. L'applicazione
$$ \operatorname{Hom}_{\mathcal{O}_X}(\widetilde{M}, \mathcal{F}) \to \operatorname{Hom}_A(M, \Gamma(X, \mathcal{F})), \qquad \varphi \mapsto \varphi_X , $$ {#eq:qcoh-tilde-hom}
è biiettiva. In particolare $\operatorname{Hom}_{\mathcal{O}_X}(\widetilde{M}, \widetilde{N}) = \operatorname{Hom}_A(M, N)$ per $A$-moduli $M$ e $N$.
:::

::: proof
Sia $u : M \to \Gamma(X, \mathcal{F})$ lineare. Su $\mathcal{F}(D(f))$ la funzione $f$ agisce come una biezione. Quindi $u$ dà esattamente un'applicazione $A_f$-lineare $M_f \to \mathcal{F}(D(f))$ con $m/f^n \mapsto f^{-n}\, u(m)|_{D(f)}$. Queste applicazioni commutano con le restrizioni. Per la parte 3 del @thm:lrs-basis derivano esattamente da un unico morfismo $\widetilde{M} \to \mathcal{F}$, ed è lineare perché lo è sugli insiemi $D(f)$.
:::

::: lean prop:qcoh-tilde-functor
:::

::: proposition prop:qcoh-tilde-rules (Regole per il fascio di un modulo) {lean="none: the proof is long and is left to a later pass"}
Sia $X = \operatorname{Spec} A$.

1. Una successione $M \to N \to P$ di $A$-moduli è esatta esattamente per $\widetilde{M} \to \widetilde{N} \to \widetilde{P}$ è esatta.
2. Il fascio di $\bigoplus_i M_i$ è $\bigoplus_i \widetilde{M_i}$, e il fascio di $M \otimes_A N$ è $\widetilde{M} \otimes_{\mathcal{O}_X} \widetilde{N}$.
3. Sia $A \to B$ un omomorfismo di anelli e $f : \operatorname{Spec} B \to X$ il morfismo ad esso associato. Per un $B$-modulo $N$ il fascio $f_\ast\widetilde{N}$ è il fascio di $N$ come $A$-modulo. Per un $A$-modulo $M$ il fascio $f^\ast\widetilde{M}$ è il fascio di $B \otimes_A M$.
:::

::: proof
1. La successione di fasci è esatta quando tutte le successioni $M_{\mathfrak{p}} \to N_{\mathfrak{p}} \to P_{\mathfrak{p}}$ sono esatte (@prop:qcoh-abelian). Se sono esatte per tutti gli ideali massimali, allora la successione di moduli è esatta, e allora lo sono tutte (@prop:lclz-exact-local, @prop:injf-localization-exact).
2. Per l'@eq:qcoh-tilde-hom un morfismo dal fascio di $\bigoplus_i M_i$ a $\mathcal{F}$ è una famiglia di morfismi $\widetilde{M_i} \to \mathcal{F}$. Questa è la proprietà universale della somma diretta. Per il prodotto tensoriale, $m \otimes n \mapsto m \otimes n$ è un'applicazione lineare da $M \otimes_A N$ a $\Gamma(X, \widetilde{M} \otimes \widetilde{N})$, quindi dà un morfismo di fasci. Sulle spighe è l'applicazione $(M \otimes_A N)_{\mathfrak{p}} \to M_{\mathfrak{p}} \otimes_{A_{\mathfrak{p}}} N_{\mathfrak{p}}$. È biiettiva: per il @thm:injf-localization-tensor entrambi i membri sono $A_{\mathfrak{p}} \otimes_A M \otimes_A N$.
3. Sia $a \in A$ con immagine $b \in B$. Allora $f^{-1}(D(a)) = D(b)$, e $\Gamma(D(b), \widetilde{N}) = N_b = N_a$. Questa è la prima affermazione. Per ogni $\mathcal{F}$ su $\operatorname{Spec} B$ abbiamo
   $$ \operatorname{Hom}(f^\ast\widetilde{M}, \mathcal{F}) = \operatorname{Hom}(\widetilde{M}, f_\ast\mathcal{F}) = \operatorname{Hom}_A(M, \Gamma(\operatorname{Spec} B, \mathcal{F})) = \operatorname{Hom}_B(B \otimes_A M, \Gamma(\operatorname{Spec} B, \mathcal{F})) , $$
   per l'@eq:qcoh-adjunction e l'@eq:qcoh-tilde-hom. L'ultimo insieme è $\operatorname{Hom}(\mathcal{F}', \mathcal{F})$ per il fascio $\mathcal{F}'$ di $B \otimes_A M$. La biezione è naturale in $\mathcal{F}$, quindi $f^\ast\widetilde{M} \cong \mathcal{F}'$.
:::

La parte 3 contiene la restrizione a un aperto principale: $\widetilde{M}|_{D(f)}$ è il fascio dell'$A_f$-modulo $M_f$.

::: proposition prop:qcoh-free-modules (Moduli localmente liberi) {lean="none: the statement uses locally free sheaves, which this library has not stated yet"}
Sia $M$ un $A$-modulo di presentazione finita. Il fascio $\widetilde{M}$ è localmente libero esattamente quando $M$ è localmente libero nel senso di A7, cioè quando $M_{\mathfrak{p}}$ è un $A_{\mathfrak{p}}$-modulo libero per ogni primo $\mathfrak{p}$.
:::

::: proof
Se $\widetilde{M}$ è localmente libero, allora i sue spighe sono liberi. Viceversa, sia $M_{\mathfrak{p}}$ libero. È finitamente generato, quindi ha una base finita, e la possiamo scegliere dall'immagine di $M$. Questo dà $u : A^r \to M$ con $u_{\mathfrak{p}}$ biiettiva. Il modulo $M$ ha un numero finito di generatori e relazioni. Quindi l'inversa di $u_{\mathfrak{p}}$ richiede solo un numero finito di denominatori, e deriva da un'applicazione lineare $v : M_f \to A_f^r$ per un $f \notin \mathfrak{p}$. Le equazioni $u_f v = 1$ e $v u_f = 1$ valgono su $A_{\mathfrak{p}}$. Sono equazioni tra immagini di un numero finito di generatori, quindi valgono dopo aver invertito un altro elemento $g \notin \mathfrak{p}$. Quindi $\widetilde{M}$ è libero su $D(fg)$.
:::

::: check chk:qcoh-tilde
1. Sia $M = k[t]/(t^3)$ sulla retta. Trova le sezioni di $\widetilde{M}$ su $D(t)$ e su $D(t - 1)$, e le spighe.
2. Sia $K$ il campo delle frazioni di un dominio $A$. Trova le sezioni di $\widetilde{K}$ su ogni $D(f)$ non vuoto e tutte le spighe. $\widetilde{K}$ è un fascio costante?
3. Sia $U$ il piano privato dell'origine in $X = \mathbb{A}^2_k$, e $M = k[x, y]$. Calcola $\Gamma(U, \widetilde{M})$. Perché il @thm:qcoh-tilde non dice $\Gamma(U, \widetilde{M}) = M_f$ per qualche $f$?
4. Calcola $f_\ast \mathcal{O}$ e $f^\ast$ del fascio di $\mathbb{Z}/6$ per $f : \operatorname{Spec}\mathbb{Z}[1/2] \to \operatorname{Spec}\mathbb{Z}$.
:::
