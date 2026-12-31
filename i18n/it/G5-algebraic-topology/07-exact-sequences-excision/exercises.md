---
title: Esercizi
source: content/G5-algebraic-topology/07-exact-sequences-excision/exercises.md
source_hash: "3f7916e3"
translator: agent
reviewed_by: ""
---

::: exercise exr:exc-disc-pair {level=1}
Sia $n \ge 1$. Scrivi la successione esatta lunga ridotta della coppia $(D^n, S^{n-1})$ e usala per determinare $H_k(D^n, S^{n-1})$ per ogni $k$. Verifica il risultato con la @prop:exc-good-pair-quotient e $D^n / S^{n-1} \cong S^n$.
:::

::: exercise exr:exc-wedge-mv {level=1}
Sia $X = S^1 \vee S^1$ con punto di incollamento $x_0$. Sia $U$ la prima circonferenza insieme a un arco aperto della seconda circonferenza contenente $x_0$, e sia $V$ la seconda circonferenza con un arco aperto della prima. Determina i tipi omotopici di $U$, $V$ e $U \cap V$, e calcola $H_n(X)$ con il @thm:exc-mayer-vietoris. Confronta con l'@eq:exc-wedge.
:::

::: exercise exr:exc-euler-sphere {level=1}
Calcola la caratteristica di Eulero $\sum_k (-1)^k b_k(S^n)$ a partire dal @thm:exc-spheres. Il bordo dell'$(n + 1)$-simplesso è un complesso simpliciale il cui spazio è omeomorfo a $S^n$. Conta i suoi simplessi di ogni dimensione e verifica che la somma alternata dei conteggi dia lo stesso numero.
:::

::: exercise exr:exc-pair-point {level=1}
Sia $A = \{ 1, -1 \} \subseteq S^1$. Usa la successione della coppia per calcolare $H_n(S^1, A)$ per ogni $n$. Poi determina i gruppi di nuovo dal quoziente $S^1 / A$ e dalla @prop:exc-good-pair-quotient.
:::

::: exercise exr:exc-lean-exact {level=1 lean=true}
Dimostra in Lean che la successione $\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2$, moltiplicazione per $2$ e poi riduzione modulo $2$, è esatta nel termine centrale. In Mathlib, `Function.Exact f g` afferma che l'immagine di `f` è il nucleo di `g`, nella forma `∀ y, g y = 0 ↔ y ∈ Set.range f`.

```lean
import Mathlib.Algebra.Exact.Basic
import Mathlib.Data.ZMod.Basic

example : Function.Exact (fun n : ℤ => 2 * n) (fun n : ℤ => (n : ZMod 2)) := by
  sorry
```

Il lemma `ZMod.intCast_zmod_eq_zero_iff_dvd` trasforma la riduzione modulo $2$ in divisibilità.
:::

::: exercise exr:exc-punctured-space {level=2}
Sia $n \ge 2$ e sia $X$ l'insieme $\mathbb{R}^n$ privato di $k \ge 1$ punti. Dimostra che $\tilde{H}_{n-1}(X) \cong \mathbb{Z}^k$ e che gli altri gruppi ridotti sono $0$. (Usa l'induzione su $k$, con un semispazio aperto che contiene uno dei punti.) Che cosa cambia per $n = 1$?
:::

::: exercise exr:exc-knot-complement {level=2}
Sia $C \subseteq S^3$ l'immagine di un embedding di $S^1$. Usa la @prop:exc-complements per determinare l'omologia di $S^3 \setminus C$. Il complementare del nodo banale e il complementare del nodo trifoglio hanno quindi la stessa omologia. Dimostra con la @prop:svk-trefoil che i loro gruppi fondamentali non sono isomorfi, e verifica che tutti e due i gruppi hanno abelianizzazione $\mathbb{Z}$, come richiede il @thm:shom-hurewicz.
:::

::: exercise exr:exc-four-lemma {level=2}
Prendi il diagramma dell'@eq:exc-five-rows con righe esatte.

1. Supponi che $f_2$ e $f_4$ siano suriettive e $f_5$ iniettiva. Dimostra che $f_3$ è suriettiva.
2. Supponi che $f_2$ e $f_4$ siano iniettive e $f_1$ suriettiva. Dimostra che $f_3$ è iniettiva.
3. Le righe $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ e $0 \to \mathbb{Z} \to \mathbb{Z} \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ hanno termini estremi isomorfi, ma i loro termini centrali non lo sono. Perché la @prop:exc-five-lemma non si applica?
:::

::: exercise exr:exc-disc-local {level=2}
Calcola i gruppi di omologia locale $H_k(D^n, D^n - x)$ del disco chiuso per un punto $x$ con $|x| < 1$ e per un punto con $|x| = 1$. Concludi che un omeomorfismo di $D^n$ in sé manda $S^{n-1}$ su $S^{n-1}$, e che $D^n$ non è omeomorfo a $\mathbb{R}^n$.
:::

::: exercise exr:exc-rp2-mv {level=2}
Scrivi $\mathbb{R}P^2$ come unione di un nastro di Möbius aperto $U$ e di un disco aperto $V$, con $U \cap V$ una corona circolare aperta. Calcola $H_n(\mathbb{R}P^2)$ con il @thm:exc-mayer-vietoris e confronta con l'@eq:exc-two-cell.
:::

::: exercise exr:exc-subdivide-compute {level=2 compute=true}
Usa le funzioni `Subdivide` e `Betti` del pacchetto Go `mayervietoris`. Suddividi due volte la superficie di un tetraedro, il toro con $7$ vertici e il piano proiettivo con $6$ vertici. Elenca il numero di simplessi di ogni dimensione e i numeri di Betti a ogni livello. Verifica i conteggi delle facce dell'@alg:exc-subdivide e la caratteristica di Eulero.
:::

::: exercise exr:exc-mv-compute {level=2 compute=true}
Usa la funzione `Sequence` del pacchetto Go `mayervietoris`. Dividi il piano proiettivo con $6$ vertici nella stella di un vertice e nell'insieme chiuso dei triangoli che non contengono quel vertice. Riporta i numeri $b_n$ dei tre pezzi e i ranghi $\varphi_n$, e verifica l'@eq:exc-mv-ranks. Spiega perché i numeri di Betti razionali non possono vedere $H_1(\mathbb{R}P^2) \cong \mathbb{Z}/2$.
:::

::: exercise exr:exc-natural {level=3}
Dimostra la parte 2 del @thm:exc-long-exact. Prima mostra che $\beta_*$ e $\gamma_*$ commutano con $i_*$ e $j_*$. Poi segui un elemento nella costruzione dell'@eq:exc-connecting in tutte e due le righe, e mostra che le scelte fatte nella seconda riga non cambiano la classe.
:::

::: exercise exr:exc-mv-from-excision {level=3}
Siano $A, B \subseteq X$ con interni che ricoprono $X$. Dimostra la parte 1 del @thm:exc-mayer-vietoris con l'escissione, senza catene piccole. Usa l'applicazione dalla successione della coppia $(B, A \cap B)$ alla successione della coppia $(X, A)$. Per il @thm:exc-excision ogni terza applicazione è un isomorfismo. Dimostra che un'applicazione di questo tipo tra successioni esatte lunghe produce una successione esatta lunga della forma del @thm:exc-mayer-vietoris.
:::

::: exercise exr:exc-brouwer-variant {level=3}
1. Sia $Y \subseteq \mathbb{R}^n$ compatto, convesso e con un punto interno. Dimostra che ogni applicazione $Y \to Y$ ha un punto fisso.
2. Sia $g \colon D^n \to \mathbb{R}^n$ continua con $g(x) = x$ per $x \in S^{n-1}$. Dimostra che $g(x) = 0$ per qualche $x$.
3. Dimostra che 2 vale quando $g(x) = x$ è sostituito da $g(x) \cdot x > 0$ per $x \in S^{n-1}$.
:::

::: exercise exr:exc-boundary-maps {level=3}
Sia $M$ un'$n$-varietà con bordo, con insieme dei punti di bordo $\partial M$.

1. Dimostra che $\partial M$ è chiuso in $M$ e che è un'$(n-1)$-varietà senza punti di bordo.
2. Sia $f \colon M \to N$ un omeomorfismo tra varietà con bordo. Dimostra che $f$ si restringe a un omeomorfismo $\partial M \to \partial N$.
3. Dimostra che la corona circolare chiusa $S^1 \times [0, 1]$ e il nastro di Möbius chiuso non sono omeomorfi. Confronta i loro bordi.
:::

::: exercise exr:exc-brouwer-domain {level=4 source=brouwer1912}
Brouwer enunciò l'invarianza del dominio per le varietà. Siano $M$ e $N$ $n$-varietà senza punti di bordo, e sia $f \colon M \to N$ continua e iniettiva.

1. Dimostra che $f$ è un'applicazione aperta, quindi è un omeomorfismo su un sottoinsieme aperto di $N$.
2. Sia $M$ compatto e non vuoto, e sia $N$ connesso. Dimostra che $f$ è suriettiva.
3. Concludi che non c'è un embedding di $S^n$ in $\mathbb{R}^n$, né di un'$n$-varietà in un'$m$-varietà per $m < n$.
:::

::: exercise exr:exc-eilenberg-steenrod {level=4 source=eilenbergsteenrod1952}
Una teoria di omologia nel senso di Eilenberg e Steenrod assegna gruppi $h_n(X, A)$ a ogni coppia e omomorfismi $f_*$ a ogni applicazione di coppie, in modo funtoriale, con un'applicazione naturale $\partial \colon h_n(X, A) \to h_{n-1}(A, \varnothing)$. Gli assiomi sono: le applicazioni omotope di coppie inducono le stesse applicazioni; la successione di ogni coppia è esatta; l'escissione vale come nel @thm:exc-excision; e $h_n(\text{punto}) = 0$ per $n \ne 0$.

1. Usando solo gli assiomi, calcola $h_n(D^k, S^{k-1})$ e $h_n(S^k)$ in termini di $G = h_0(\text{punto})$.
2. Dimostra che gli assiomi danno una successione di Mayer-Vietoris per una sfera coperta da due calotte aperte. (Usa @exr:exc-mv-from-excision.)
3. Sia $X$ un complesso Delta finito. Dimostra che $h_n(X^k, X^{k-1})$ è la somma diretta di copie di $h_n(D^k, S^{k-1})$, una per ogni $k$-simplesso. Segui il primo passo della dimostrazione del @thm:shom-simplicial-singular e verifica che usa solo gli assiomi.
:::
