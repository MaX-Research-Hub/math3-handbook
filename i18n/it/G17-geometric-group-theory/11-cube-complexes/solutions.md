---
title: Soluzioni
source: content/G17-geometric-group-theory/11-cube-complexes/solutions.md
source_hash: "1e878fdb"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:spcc-opening
1. No. Manda $b \mapsto x$, $d \mapsto y$ e $a, c \mapsto 1$ nel gruppo libero $F_2$ su $x, y$. Le tre relazioni vanno in $1$, e la parola va in $[x, y] \neq 1$.
2. Le lettere $a, b$ generano $\mathbb{Z}^2$. Commutano, quindi ogni elemento del sottogruppo è $a^ib^j$. L'applicazione $a \mapsto (1, 0)$, $b \mapsto (0, 1)$, $c, d \mapsto 0$ si estende ad $A \to \mathbb{Z}^2$, e manda $a^ib^j$ in $(i, j)$. Le lettere $a, d$ generano un gruppo libero di rango $2$, per l'applicazione in $F_2$ dell'@ex:spcc-two-words.
:::

::: answer chk:spcc-cubes
1. Il link di un vertice ha due vertici e due lati tra loro. Quindi non è un complesso simpliciale. Lo spazio è una sfera, e non è a curvatura non positiva.
2. Il link è un ottaedro. Ha $6$ vertici, uno per ogni lato orientato. Due vertici sono uniti se non sono opposti, e così ci sono $12$ lati. Ci sono $8$ triangoli, uno per ogni cubo.
:::

::: answer chk:spcc-hyperplanes
1. Sono le rette $x = k + \frac12$ e $y = k + \frac12$ con $k \in \mathbb{Z}$. Tre rette del primo tipo e due del secondo tipo separano $(0, 0)$ da $(3, -2)$. Un cammino minimo ha $5$ lati.
2. Il primo e il terzo lato del quadrato sono opposti, e le direzioni lungo il bordo sono contrarie. Quindi $a$ è parallelo a $\bar a$, e l'iperpiano duale ad $a$ non è bilatero. È la circonferenza mediana del nastro. Il secondo e il quarto lato danno un iperpiano bilatero duale a $b$ e $c$, un segmento.
:::

::: answer chk:spcc-raag
1. Il primo e il terzo sono ridotti. In $a\,c\,a^{-1}$ le lettere $a$ e $c$ non sono unite. In $a\,d\,b\,a^{-1}$ la lettera $d$ tra $a$ e $a^{-1}$ non è unita ad $a$. Nella seconda parola $b$ è unita ad $a$ e $c$, quindi è $a\,c$.
2. Le clique hanno $0$, $1$, $2$, $3$ vertici rispettivamente in $1$, $4$, $4$, $1$ casi. Quindi $\chi(S_\Gamma) = 1 - 4 + 4 - 1 = 0$. Il più grande $m$ è $3$.
:::

::: answer chk:spcc-special
1. Sì. È il complesso di Salvetti di due vertici uniti, e $\Gamma$ è questo grafo. Nel toro gli iperpiani di $a$ e $b$ si incrociano.
2. Nessuna. Non ci sono quadrati, quindi ogni lato orientato è parallelo solo a se stesso. Ogni lato ha il suo iperpiano, e non ce ne sono due che si incrociano. Quindi $A_\Gamma$ è un gruppo libero con un generatore per ogni lato.
:::

::: answer chk:spcc-completion
1. $\tau_a = (0\ 1)(4\ 5)$, $\tau_b = (0\ 5)(1\ 4)(2\ 3)$ e $\tau_c = (1\ 2)(3\ 4)$. Vale $\tau_a\tau_b = \tau_b\tau_a = (0\ 4)(1\ 5)(2\ 3)$. Le permutazioni $\tau_a$ e $\tau_c$ non commutano: $\tau_c\tau_a(0) = 2$ e $\tau_a\tau_c(0) = 1$. Le lettere $a$ e $c$ non sono unite.
2. Una circonferenza con due vertici e due lati. È il rivestimento a due fogli della circonferenza $S_\Gamma$.
:::

::: answer chk:spcc-agol
1. I primi due. Kahn e Markovic usano la geometria di $\mathbb{H}^3$, e il secondo passo usa il fatto che una superficie taglia $\mathbb{H}^3$ in due parti. Il terzo e il quarto passo valgono per tutti i gruppi iperbolici del tipo indicato.
2. Per il @thm:spcc-agol un sottogruppo $F$ di indice finito è il gruppo di un complesso cubico speciale compatto. Per il @cor:spcc-separable $F$ è residualmente finito. I sottogruppi di indice finito in $F$ hanno indice finito anche in $G$, e la loro intersezione è $1$.
:::

::: answer chk:spcc-computing
1. Le parole sono $c$, poi $ca$, $cab$, $cb$, $b$, e la parola vuota. La lettera $a^{-1}$ torna indietro su $b$ e trova $a$. La lettera $c^{-1}$ torna indietro su $b$ e trova $c$.
2. Nessuna freccia di $v$ arriva a questo vertice, quindi il programma segue le frecce da lì. Non ce n'è nessuna, quindi l'ultimo vertice è il primo, e la nuova freccia è un laccio.
:::

## Esercizi

::: solution exr:spcc-triangle
Per il triangolo $A_\Gamma = \mathbb{Z}^3$, e $S_\Gamma$ è il toro $(\mathbb{R}/\mathbb{Z})^3$ fatto di un $3$-cubo. Quindi $\chi(S_\Gamma) = 1 - 3 + 3 - 1 = 0$. Per tre vertici senza lati $A_\Gamma = F_3$, e $S_\Gamma$ è formato da tre circonferenze con un punto comune. Quindi $\chi(S_\Gamma) = 1 - 3 = -2$.
:::

::: solution exr:spcc-euler
Ci sono $5$ vertici, $5$ lati e nessun triangolo. Quindi $\chi(S_\Gamma) = 1 - 5 + 5 = 1$. La clique più grande ha due vertici, quindi il più grande $m$ è $2$ per la @prop:spcc-salvetti.
:::

::: solution exr:spcc-reduce
La lettera $b$ è unita ad $a$ e $c$, quindi la prima parola è $a\,c\,a^{-1}c^{-1}$. Questa è ridotta.

Nella seconda parola le lettere $a$ e $a^{-1}$ hanno la lettera $d$ tra loro, che non è unita ad $a$. Le lettere $c$ e $c^{-1}$ hanno la lettera $a$ tra loro. Quindi la parola è ridotta.

Nella terza parola $c\,b\,c^{-1} = b$ e $a\,b\,a^{-1} = b$. Quindi è $d\,b\,d^{-1}$, che è ridotta.

La terza parola è coniugata a $b$. Nell'abelianizzazione $\mathbb{Z}^4$ la prima parola è $0$ e la seconda è $b + d$. Una lettera ha immagine $\pm a$, $\pm b$, $\pm c$ o $\pm d$. Quindi le prime due non sono coniugate a una lettera.
:::

::: solution exr:spcc-corner
Nell'angolo si incontrano tre lati, quindi ogni link ha tre vertici. Nel cubo pieno il link è un triangolo con il suo interno. È flag. Nella superficie ogni coppia di lati sta in un quadrato, quindi il link è un triangolo senza il suo interno. I tre lati sono uniti a due a due, ma non sono i vertici di un $2$-simplesso. Quindi questo link non è flag. L'unione delle tre facce ha in quell'angolo lo stesso link.
:::

::: solution exr:spcc-abelian
Se due vertici qualsiasi sono uniti, i generatori commutano, quindi $A_\Gamma$ è abeliano. Ora siano $u \neq v$ vertici non uniti. La parola $u\,v\,u^{-1}v^{-1}$ è ridotta, poiché nessuno scambio è possibile. Quindi non è $1$ per il @thm:spcc-normal-form, e $A_\Gamma$ non è abeliano.
:::

::: solution exr:spcc-abelianization
Un omomorfismo da $A_\Gamma$ a un gruppo abeliano $B$ è dato da qualsiasi applicazione $V \to B$, poiché le relazioni $[u, v]$ valgono in $B$ (@thm:pres-dyck). Lo stesso vale per gli omomorfismi $\mathbb{Z}^{|V|} \to B$, dati sulla base standard. Prendi l'applicazione $V \to \mathbb{Z}^{|V|}$ verso questa base. Dà una suriezione $\pi$ da $A_\Gamma$ il cui nucleo $N$ contiene il sottogruppo dei commutatori. Viceversa, l'applicazione dalla base ai generatori dell'abelianizzazione dà un'inversa. Quindi l'abelianizzazione è $\mathbb{Z}^{|V|}$.

Il numero $|V|$ è il rango di questo gruppo, quindi dipende solo dal gruppo $A_\Gamma$. Se $A_\Gamma \neq 1$, c'è un vertice $v$. Manda $v$ a $1$ e gli altri a $0$.
:::

::: solution exr:spcc-centre
Un vertice unito a tutti gli altri commuta con tutti i generatori. Quindi questi vertici generano un sottogruppo del centro.

Sia $g \neq 1$ centrale con una parola ridotta $w$ di lunghezza $n$, sia $x$ una lettera di $w$ con il vertice $v$, e sia $u \neq v$ un vertice non unito a $v$. Cerchiamo una contraddizione. Tutte le lettere con vertice $u$ conservano il loro ordine negli scambi, quindi $w$ non può iniziare sia con $u$ sia con $u^{-1}$. Sia $y = u$ se $w$ non inizia con $u^{-1}$, e $y = u^{-1}$ altrimenti. Allora $y^nw$ è ridotta. Altrimenti, prendi le due lettere del @lem:spcc-cancel. Poiché $w$ e $y^n$ sono ridotte, la prima lettera sta in $y^n$ e la seconda è $y^{-1}$ in $w$. La prima è l'ultima lettera di $y^n$, poiché $y$ non è unita a se stessa. Quindi $y^{-1}$ si può spostare all'inizio di $w$, e $w$ inizia con $y^{-1}$. Questo era escluso.

Poiché $g$ è centrale, $w\,y^n$ è una parola dello stesso elemento con la stessa lunghezza $2n$. Quindi è ridotta, e $y^nw \sim w\,y^n$ per il @thm:spcc-normal-form. Nessuno scambio riguarda due lettere con i vertici $u$ e $v$. Quindi la prima lettera con vertice $v$ ha lo stesso numero di lettere con vertice $u$ davanti in tutte e due le parole. In $y^nw$ questo numero è almeno $n$. In $w\,y^n$ è al più $n - 1$, poiché queste lettere stanno in $w$. Questa è una contraddizione. Quindi ogni lettera di $w$ ha un vertice unito a tutti gli altri.
:::

::: solution exr:spcc-tree
Un albero non ha quadrati. Quindi ogni lato è parallelo solo a se stesso, e il suo iperpiano è formato dai mezzi cubi di questo lato. Un mezzo cubo di $[0, 1]$ è il punto $\frac12$.

Ora ogni iperpiano di $X$ sia un punto. Se $X$ avesse un cubo di dimensione $n \geq 2$, avrebbe un quadrato. Un mezzo cubo di un quadrato è un segmento, e i suoi punti sono distinti in $X$, tranne forse i due estremi. Quindi un iperpiano conterrebbe più di un punto. Quindi $X$ ha dimensione al più $1$ ed è un grafo. Un grafo connesso che non è un albero contiene un ciclo, che non è banale nel gruppo fondamentale. Quindi il grafo semplicemente connesso $X$ è un albero.
:::

::: solution exr:spcc-powers
Sia $X$ il grafo formato da una circonferenza con $m$ lati e una circonferenza con $n$ lati, con un vertice comune $x$. Dai ai lati della prima circonferenza la lettera $u$ in un verso, e a quelli della seconda circonferenza la lettera $v$. In ogni vertice i lati orientati hanno lettere diverse: in $x$ sono $u, u^{-1}, v, v^{-1}$, e negli altri vertici solo due di queste. Le uniche lettere sono $u^{\pm1}$ e $v^{\pm1}$, e non sono unite. Quindi la seconda proprietà di un'isometria locale è vuota, e $X \to S_\Gamma$ è un'isometria locale.

Il gruppo $\pi_1(X, x)$ è libero di rango $2$, e i suoi generatori vanno in $u^m$ e $v^n$. L'applicazione è iniettiva per il @cor:spcc-embedding. Quindi $u^m$ e $v^n$ generano un gruppo libero $H$ di rango $2$. È separabile per il @cor:spcc-separable.

Se $m = n = 1$, allora $H = \langle u, v \rangle$. Sia $m \geq 2$. Dopo la prima lettera di $u\,v^k\,u^{-1}$ con $k \neq 0$ il cammino da $x$ si trova in un vertice della prima circonferenza che non è $x$, e lì nessun lato ha lettera $v^{\pm1}$. Quindi la parola ridotta $u\,v^k\,u^{-1}$ non è la parola di un cammino chiuso, e non sta in $H$. Quindi le classi laterali $Huv^k$, $k \in \mathbb{Z}$, sono distinte, e $H$ ha indice infinito in $\langle u, v \rangle$. Per $n \geq 2$ scambia $u$ e $v$. Quindi l'indice è finito solo per $m = n = 1$.
:::

::: solution exr:spcc-free-product
*Un grafo non connesso.* Sia $\Gamma$ l'unione di due grafi $\Gamma_1, \Gamma_2$ non vuoti, senza lati tra loro. La presentazione di $A_\Gamma$ è l'unione delle due presentazioni. Quindi $A_\Gamma = A_{\Gamma_1} * A_{\Gamma_2}$, e tutti e due i fattori sono non banali.

*Un grafo connesso.* Se $\Gamma$ è vuoto o ha un vertice, $A_\Gamma$ è $1$ o $\mathbb{Z}$. È abeliano, quindi non è un prodotto libero di due gruppi non banali. Sia $\Gamma$ connesso con almeno due vertici. Dimostreremo che $A_\Gamma$ ha una sola estremità. Per ora dallo per buono, e sia $A_\Gamma = G_1 * G_2$ con fattori non banali. Ogni fattore è un quoziente di $A_\Gamma$, quindi è finitamente generato. Non ha torsione, quindi il suo ordine non è $2$. Per l'@exr:gend-free-product il gruppo $A_\Gamma$ ha infinite estremità, una contraddizione.

*Una sola estremità.* Sia $C$ il grafo di Cayley di $A_\Gamma$ rispetto ai generatori $V$, e sia $K$ un insieme finito di vertici. Per $g \in A_\Gamma$ e un lato $uv$ di $\Gamma$ sia $P = g\langle u, v \rangle$. Per il @cor:spcc-subgroups i vertici di $P$ e i lati con le lettere $u, v$ tra loro formano una griglia $\mathbb{Z}^2$. Tutti i vertici di $P$ tranne un numero finito stanno in una parte connessa di $P \setminus K$, poiché all'esterno di un quadrato grande la griglia è connessa. Quindi c'è una componente $E(P)$ di $C \setminus K$ che contiene tutti i vertici di $P$ tranne un numero finito.

Siano $uv$ e $vz$ lati di $\Gamma$. Gli insiemi $g\langle u, v \rangle$ e $g\langle v, z \rangle$ hanno in comune l'insieme infinito $g\langle v \rangle$. Quindi le loro componenti coincidono. Il grafo $\Gamma$ è connesso, quindi per $g$ fissato tutti i lati danno la stessa componente $E(g)$. Ogni vertice $u$ sta in un lato $uv$, e $g\langle u, v \rangle = gu\langle u, v \rangle$. Quindi $E(g) = E(gu)$, e quindi $E(g) = E$ è la stessa per ogni $g$.

Sia $D$ una componente infinita di $C \setminus K$, e fissa un lato $uv$. Se qualche $g \in D$ ha $g\langle u, v \rangle \cap K = \emptyset$, allora tutta la griglia $g\langle u, v \rangle$ sta in una componente, quindi $g \in E$ e $D = E$. Altrimenti ogni $g \in D$ sta in uno degli insiemi $k\langle u, v \rangle$ con $k \in K$, che sono in numero finito. Uno di questi contiene infiniti vertici di $D$, e tutti i suoi vertici tranne un numero finito stanno in $E$. Quindi di nuovo $D = E$. Quindi $C \setminus K$ ha esattamente una componente infinita per ogni $K$, e $A_\Gamma$ ha una sola estremità.
:::

::: solution exr:spcc-retract
Sia $g \notin H$. Poiché $\rho(g) \in H$, si ha $\rho(g) \neq g$. Quindi $g^{-1}\rho(g) \neq 1$, ed esiste un omomorfismo $q$ da $G$ a un gruppo finito $Q$ con $q(g) \neq q(\rho(g))$. Sia
$$ \varphi \colon G \to Q \times Q , \qquad \varphi(x) = (q(x), q(\rho(x))) . $$
Per $h \in H$ tutte e due le componenti sono uguali. Per $g$ sono diverse, quindi $\varphi(g) \notin \varphi(H)$. La controimmagine di $\varphi(H)$ è un sottogruppo di indice finito che contiene $H$ e non $g$.

Per un sottografo completo $\Delta$ sia $\rho(v) = v$ per i vertici $v$ di $\Delta$, e $\rho(v) = 1$ per gli altri. Ogni relazione $[u, v]$ va in $1$ o in una relazione di $A_\Delta$, poiché $\Delta$ è completo. Quindi $\rho$ si estende a un omomorfismo $A_\Gamma \to A_\Delta \leq A_\Gamma$ che fissa $A_\Delta$. Il gruppo $A_\Gamma$ è residualmente finito per il @cor:spcc-separable. Quindi $A_\Delta$ è separabile.
:::

::: solution exr:spcc-coxeter
*Il gruppo più grande.* Per $v \in V$ sia $\alpha_v$ l'applicazione $V \to A_\Gamma$ con $\alpha_v(v) = v^{-1}$ e $\alpha_v(u) = u$ per $u \neq v$. Se $v$ e $u$ commutano, commutano anche $v^{-1}$ e $u$. Quindi $\alpha_v$ si estende a un omomorfismo $A_\Gamma \to A_\Gamma$. Vale $\alpha_v^2 = \operatorname{id}$ e $\alpha_u\alpha_v = \alpha_v\alpha_u$, come si verifica sui generatori. Quindi il gruppo $E = (\mathbb{Z}/2)^V$ con i generatori $\varepsilon_v$ agisce su $A_\Gamma$, e abbiamo il prodotto semidiretto $G = A_\Gamma \rtimes E$ con $\varepsilon_vg\varepsilon_v^{-1} = \alpha_v(g)$. Il sottogruppo $A_\Gamma$ ha indice $2^{|V|}$ in $G$. Dimostriamo che $G$ è un gruppo di Coxeter ad angoli retti.

*Il gruppo di Coxeter.* Sia $W$ con i generatori $r_v, s_v$ per $v \in V$, con $r_v^2 = s_v^2 = 1$ e con queste coppie che commutano:

- $r_u$ e $r_v$ per tutti $u \neq v$;
- $r_u$ e $s_v$ per tutti $u \neq v$;
- $s_u$ e $s_v$ se $u$ e $v$ sono uniti.

*Un'applicazione $f \colon W \to G$.* Sia $f(r_v) = \varepsilon_v$ e $f(s_v) = \varepsilon_vv$. Verifichiamo le relazioni. Prima di tutto $(\varepsilon_vv)^2 = \varepsilon_vv\varepsilon_v \cdot v = v^{-1}v = 1$. Per $u \neq v$ l'elemento $\varepsilon_u$ commuta con $\varepsilon_v$ e con $v$, quindi con $\varepsilon_vv$. Se $u$ e $v$ sono uniti, allora $\varepsilon_uu\,\varepsilon_vv = \varepsilon_u\varepsilon_v\,uv = \varepsilon_v\varepsilon_u\,vu = \varepsilon_vv\,\varepsilon_uu$.

*Un'applicazione $h \colon G \to W$.* Sia $h(\varepsilon_v) = r_v$ e $h(v) = r_vs_v$. Gli elementi $r_v$ hanno ordine $2$ e commutano. Se $u$ e $v$ sono uniti, ognuno tra $r_u, s_u$ commuta con ognuno tra $r_v, s_v$, quindi $r_us_u$ e $r_vs_v$ commutano. Anche l'azione è rispettata: $r_v(r_vs_v)r_v = s_vr_v = (r_vs_v)^{-1}$, e $r_u$ commuta con $r_vs_v$ per $u \neq v$. Quindi $h$ è un omomorfismo.

*Sono inverse.* Vale $f(h(\varepsilon_v)) = \varepsilon_v$ e $f(h(v)) = \varepsilon_v\varepsilon_vv = v$. Inoltre $h(f(r_v)) = r_v$ e $h(f(s_v)) = r_vr_vs_v = s_v$. Quindi $G \cong W$, e $A_\Gamma$ è il sottogruppo di $W$ generato dagli elementi $r_vs_v$. Il suo indice è $2^{|V|}$.

Davis e Januszkiewicz usano lo stesso gruppo $W$ e gli stessi elementi $r_vs_v$. Dimostrano l'enunciato con i complessi cubici di tutti e due i gruppi.
:::

::: solution exr:spcc-least-index
Un sottogruppo di indice $n$ è lo stabilizzatore di un punto in un'azione su $n$ punti. Quindi il programma esamina tutte le coppie di permutazioni $\tau_a, \tau_b$ di $n = 2, 3, 4$ punti e cerca una coppia con $\tau_a^2(0) = 0$ e $\tau_b(0) = 0$ per cui $w$ muove $0$. Questa è la funzione `LeastIndex` in `examples/G17/cubes/complete.go`, e `TestLeastIndex` conta i risultati.

Ci sono $4 + 12 + 36 + 108 + 324 = 484$ parole ridotte da $1$ a $5$ lettere, e $78$ di queste stanno in $H$.

| Indice minimo | Numero di parole | Esempi |
|---|---|---|
| $2$ | $238$ | $a$, $ab$, $a^3$ |
| $3$ | $128$ | $aba^{-1}$, $abab$ |
| $4$ | $40$ | $ab^2a$, $ab^2a^{-1}$ |

L'indice è $2$ esattamente per le parole con un numero dispari di lettere $a^{\pm1}$. Infatti un sottogruppo di indice $2$ è normale, quindi è il nucleo di un'applicazione a $\mathbb{Z}/2$ con $b \mapsto 0$, e poi $a \mapsto 1$. Per $ab^2a^{-1}$ con tre punti $0, 1, 2$ e $\tau_b(0) = 0$ il quadrato di $\tau_b$ è l'identità. Quindi $w$ fissa $0$, e servono quattro punti.
:::

::: solution exr:spcc-lean-extend
L'applicazione $f$ dà una biiezione dalla parte alla sua immagine. Le due parti hanno lo stesso numero di elementi, quindi anche i loro complementari, e `Equiv.extendSubtype` sceglie una biiezione tra i complementari.

```lean
import Mathlib

example {α : Type*} [Finite α] (p : α → Prop) (f : {x // p x} → α)
    (hf : Function.Injective f) : ∃ σ : Equiv.Perm α, ∀ x : {x // p x}, σ x = f x := by
  classical
  have := Fintype.ofFinite α
  let e : {x // p x} ≃ {y // y ∈ Set.range f} := Equiv.ofInjective f hf
  exact ⟨e.extendSubtype, fun x => e.extendSubtype_apply_of_mem x x.2⟩
```
:::
