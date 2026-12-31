---
title: Soluzioni
source: content/G13-schemes/09-line-bundles-and-divisors/solutions.md
source_hash: "9b3dde84"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lbd-opening
1. Abbiamo $w\bar{w} = 6$. Su $D(3)$ il numero $3$ è un'unità, quindi genera l'ideale, che lì è tutto l'anello. Su $D(2)$ abbiamo $3 = w\bar{w}/2$, quindi $w$ lo genera. I due generatori soddisfano $w = (w/3) \cdot 3$. Su $D(6)$ l'elemento $w/3$ è un'unità, perché $w$ divide $6$.
2. Su $D(s)$ abbiamo $a = (sa)/s \in (b)$, quindi $I_s = (b)$. Questo è libero, perché $b \neq 0$ e $A$ è un dominio. Allo stesso modo $I_t = (a)$ su $D(t)$. Gli insiemi $D(s)$ e $D(t)$ ricoprono $\operatorname{Spec} A$, poiché $s + t = 1$.
3. Gli insiemi $D(x)$ e $D(y)$ non ricoprono il piano. Manca l'origine, e lì l'ideale richiede due generatori.
4. Su $D(3)$ la sezione $w$ è una base, quindi non ha zeri lì. Su $D(2)$ la base è $2$, e $w = (w/2) \cdot 2$. Quindi $w$ non genera $\widetilde{P}$ esattamente nei primi di $D(2)$ che contengono $w$. Poiché $A/(w) = \mathbb{Z}/6$, due primi contengono $w$, cioè $(2, w)$ e $(3, w)$. Solo $(3, w)$ appartiene a $D(2)$.
:::

::: answer chk:lbd-picard
1. Il morfismo $\mathcal{O}_X \to \mathcal{L}$, $a \mapsto as$, è suriettivo sulle spighe. Un generatore di un modulo libero di rango $1$ è una base. Quindi il morfismo è biiettivo sulle spighe.
2. Il segno è un'unità su $U_1$, e possiamo cambiare la base $e_1$ per esso. Quindi il fascio è $\mathcal{O}(2)$. Con $s_0 = -t^2s_1$ e $s_1 \in \mathbb{Q}[t^{-1}]$ le sezioni sono le coppie con un polinomio $s_0$ in $t$ di grado al più $2$. Formano uno spazio di dimensione $3$.
3. Entrambi i gruppi sono $0$. Lo spazio $\operatorname{Spec}\mathbb{Z}/12$ consta di due punti aperti, e un fascio invertibile è libero in prossimità di ciascuno di essi. Ciò fornisce una base sull'intero spazio. Il secondo anello è locale.
4. Le sezioni $x_0^3, x_1^3$ di $\mathcal{O}(3)$ sono le inversioni di immagine di $x_0, x_1$, e la funzione di transizione $t$ diventa $t^3$. Quindi $f^\ast\mathcal{O}(1) = \mathcal{O}(3)$, e $f^\ast$ è la moltiplicazione per $3$.
:::

::: answer chk:lbd-height-one
1. Abbiamo $\mathbb{Z} = \bigcap_p \mathbb{Z}_{(p)}$, perché una frazione ridotta appartiene a tutti questi anelli solo se nessun primo divide il suo denominatore. Il numero $1/5$ appartiene a tutti tranne che a $\mathbb{Z}_{(5)}$.
2. L'anello $\mathbb{Z}[x]$ è normale, e il primo $(5, x)$ ha altezza $2$. Quindi l'anello è $\mathbb{Z}[x]$.
3. Un punto chiuso della retta affine ha codimensione uno. La funzione $1/t$ è regolare fuori da $t = 0$ e non si estende.
4. La classe di $xy$ in $A/yA$ non è $0$, poiché $x \notin A$. I prodotti di $xy$ con $x^2$, $x^3$, $y$ e $xy$ sono $x^3 \cdot y$, $x^4 \cdot y$, $xy \cdot y$ e $x^2y \cdot y$. Tutti appartengono a $yA$. Quindi l'annullatore di questa classe è l'ideale massimale $(x^2, x^3, y, xy)$.
:::

::: answer chk:lbd-weil
1. È $2V_+(y) - V_+(x) - V_+(x - z)$, e $2 - 1 - 1 = 0$.
2. È $V(x - 2) + V(x + 2) - V(2) - V(3)$. I quattro elementi sono elementi primi di $\mathbb{Z}[x]$.
3. Una retta ha codimensione $2$, quindi $\operatorname{Cl}(U) = \mathbb{Z}$. Nel secondo caso le classi delle componenti sono $1$ e $2$, e $\operatorname{Cl}(U) = \mathbb{Z}/(1, 2) = 0$.
4. La funzione $\ell^2/F$. Il suo divisore su $\mathbb{P}^2_k$ è $2V_+(\ell) - V_+(F)$.
:::

::: answer chk:lbd-cartier
1. Sia $t = x_1/x_0$ e $s = 1/t$. Le equazioni sono $t - 1$ su $U_0$ e $s - 1$ su $U_1$. Sull'intersezione $(t - 1)/(s - 1) = -t$, un'unità. Il fascio è $\mathcal{O}(1)$.
2. È $t^{-n}k[t]$.
3. Solo $x + y$. Gli elementi $x$ e $y$ sono divisorii di zero, poiché $xy = 0$. Se $(x + y)g = 0$, allora $g$ è $0$ su entrambe le rette e l'anello è ridotto, quindi $g = 0$.
4. $Z(x_0)$ è una retta. $Z(x_0x_1^2)$ è l'unione di questa retta e della retta doppia $x_1^2 = 0$. Non è ridotto in ogni punto con $x_1 = 0$. Questo include il punto comune delle due rette: con coordinate affini $a, b$ lì l'anello è $k[a, b]/(ab^2)$ e $ab$ è nilpotente e non $0$.
:::

::: answer chk:lbd-factorial
1. Con $M = V(v, w)$ si ha $\operatorname{div} v = 2M$ per simmetria, e $\operatorname{div} w = L + M$. Quindi entrambi i membri sono $2L + 2M$.
2. Il punto è il vertice. Negli altri punti $L$ è dato da una sola equazione. La fibra del prodotto tensoriale nel vertice ha dimensione $2 \cdot 2 = 4$. Quindi non è invertibile, benché $2L$ sia un divisore di Cartier. L'ideale di $2L$ è $(u)$. L'immagine del prodotto tensoriale nell'anello delle coordinate è $(u, w)^2 = u \cdot (u, v, w)$, e nel vertice questa è più piccola di $(u)$.
3. $\operatorname{Pic}(\mathbb{A}^n_k)$ è un sottogruppo di $\operatorname{Cl}(\mathbb{A}^n_k) = 0$. Il vertice ha codimensione $2$, quindi $\operatorname{Cl}(X \setminus \{\text{vertice}\}) = \operatorname{Cl}(X) = \mathbb{Z}/2$. Fuori dal vertice gli anelli locali sono regolari, quindi fattoriali. Quindi $\operatorname{Pic}$ e $\operatorname{Cl}$ coincidono lì. Si può vedere direttamente anche questo, poiché $A_u = k[u, u^{-1}, w]$ e $A_v = k[v, v^{-1}, w]$ hanno fattorizzazione unica.
4. L'ideale massimale $\mathfrak{m} = (t^2, t^3)$ ha $\mathfrak{m}/\mathfrak{m}^2$ di dimensione $2$, quindi non è principale. L'anello $A$ è un dominio, quindi $t^2$ e $t^3$ non sono divisori di zero. L'anello $A/t^2A$ ha base $1, t^3$, e $A/t^3A$ ha base $1, t^2, t^4$. Quindi le dimensioni sono $2$ e $3$.
:::

::: answer chk:lbd-maps
1. È $(x_0 : x_1) \mapsto (x_0^2 : x_0x_1 : x_1^2)$, un'immersione chiusa sulla conica $y_0y_2 = y_1^2$. Il pullback di $y_0 - y_2$ è $x_0^2 - x_1^2 = (x_0 - x_1)(x_0 + x_1)$. Quindi il divisore è $(1 : 1) + (1 : -1)$. In caratteristica $2$ è $2(1 : 1)$.
2. Per l'identità prendi $(\mathcal{O}(1); x_0, \dots, x_n)$. Per il morfismo costante prendi $(\mathcal{O}_X; 1, 0, \dots, 0)$.
3. La condizione è $\gcd(f, g) = 1$. I morfismi coincidono esattamente quando $(f', g') = \pm(f, g)$, perché $\pm 1$ sono gli automorfismi di $\mathcal{O}$.
4. Una base è $x_0x_1, x_0x_2, x_1x_2$. Si annullano contemporaneamente dove almeno due coordinate sono $0$. Quindi i punti base sono i tre punti dati.
:::

::: answer chk:lbd-ample
1. Su uno schema affine ogni fascio quasicoerente è globalmente generato. Quindi $\mathcal{O}_X$ è ampio. È anche molto ampio: esiste un'immersione chiusa $X \to \mathbb{A}^N_k = U_0 \subset \mathbb{P}^N_k$, e $\mathcal{O}(1)$ è banale su $U_0$.
2. La prima affermazione è la definizione per il fascio coerente $\mathcal{M}$. Per $\mathcal{F} = \mathcal{O}_X$ i fasci $\mathcal{L}^n$ sono globalmente generati per $n$ sufficientemente grande. Prendi un $n$ per entrambi. Allora $\mathcal{M} \cong (\mathcal{L}^n \otimes \mathcal{M}) \otimes (\mathcal{L}^n)^{-1}$.
3. Ciò garantisce che $X$ sia noetheriano e che ogni $B_i$ abbia un numero finito di generatori su $A$. Senza quest'ipotesi servirebbero infinite sezioni $t_{ij}$.
4. Per ogni $d$. Lo schema è un punto, quindi $\mathcal{O}(d) \cong \mathcal{O}$.
:::

::: answer chk:lbd-blow-up
1. Il primo ideale è $(p, pq) = (p)$ e il terzo è $(pq)$. Questi due morfismi passano per lo scoppiamento. Il secondo ideale $(p, q^2)$ non è principale nell'origine, poiché $p$ e $q^2$ sono linearmente indipendenti in $(p, q^2)/(p, q)(p, q^2)$.
2. L'ideale $(x)$ è nilpotente, quindi lo scoppiamento è vuoto.
3. La dimostrazione usa $T \setminus f^{-1}(Z)$, che in tal caso è vuoto. Per $T = \operatorname{Spec} k$ e l'origine del piano, ogni punto razionale di $E$ dà un morfismo $g$ con $b \circ g = f$.
4. L'ideale è $(t, t(t + 1)) = (t)$, quindi $s = t + 1$. Il sollevamento è $t \mapsto (x, s) = (t, t + 1)$. Per $t = 0$ si ottiene il punto $s = 1$ di $E$, la direzione della tangente $y = x$.
:::

::: answer chk:lbd-computing
1. La forma è irriducibile su $\mathbb{F}_2$, quindi il grado è $2$. La funzione $(x_0^2 + x_0x_1 + x_1^2)/x_0^2$ ha questo punto come zero di ordine $1$ e polo di ordine $2$ in $(0 : 1)$.
2. Sia $P_{\pm} = (\pm 1, 0)$. Allora $\operatorname{div} y = P + P_+ + P_- - 3Q$. Per $x$, $\operatorname{div}(x - 1) = 2P_+ - 2Q$, quindi il secondo divisore è $2P_+ - 2P$.
3. L'anello di $U$ è $k[t_1, t_1^{-1}, \dots, t_n, t_n^{-1}]$ con $t_i = x_i/x_0$, e le sue unità sono le costanti moltiplicate per i monomi. Le righe sono $\epsilon_i - \epsilon_0$ per $i = 1, \dots, n$, dove $\epsilon_0, \dots, \epsilon_n$ è la base standard di $\mathbb{Z}^{n + 1}$. Il quoziente è $\mathbb{Z}$, con la somma delle coordinate.
4. Il massimo comune divisore degli elementi è $2$ e il determinante è $-8$. Quindi il gruppo è $\mathbb{Z}/2 \oplus \mathbb{Z}/4$.
:::

## Esercizi

::: solution exr:lbd-number
Il divisore è $2(2) + (3) - (5) - (7)$. Il divisore è $0$ esattamente per $\pm 1$, le unità di $\mathbb{Z}$.
:::

::: solution exr:lbd-line-function
Il divisore è $(0 : 1) + (1 : 0) - 2(1 : -1)$. I tre punti sono distinti in ogni caratteristica. Il grado è $1 + 1 - 2 = 0$.
:::

::: solution exr:lbd-cubic
La classe è $3$ rispetto a $\deg : \operatorname{Cl}(\mathbb{P}^2_k) \cong \mathbb{Z}$. Se $\ell_i$ è l'equazione di $L_i$, allora $\operatorname{div}(F/(\ell_1\ell_2\ell_3)) = C - L_1 - L_2 - L_3$.
:::

::: solution exr:lbd-two-lines
La classe di una retta è $1$, e per la @prop:lbd-open il gruppo delle classi è $\mathbb{Z}/(1, 1) = 0$. Un'unità $f$ ha un divisore $aL_1 + bL_2$ su $\mathbb{P}^2_k$ con $a + b = 0$. Quindi $f$ e $(\ell_1/\ell_2)^a$ hanno lo stesso divisore, e il loro rapporto è una costante. Le unità sono $c(\ell_1/\ell_2)^a$ con $c \in k^\times$ e $a \in \mathbb{Z}$.
:::

::: solution exr:lbd-square
1. Abbiamo $P^2 = (4, 2w, w^2)$ e $w^2 = -4 + 2\sqrt{-5} = 2(-2 + \sqrt{-5})$. Quindi $P^2 = 2 \cdot (2, w, -2 + \sqrt{-5})$. Il secondo ideale contiene $w - (-2 + \sqrt{-5}) = 3$ e $2$, quindi contiene $1$. Quindi $P^2 = (2)$.
2. Abbiamo $g^2 = w^2/4 = (-2 + \sqrt{-5})/2$. Il numero $v_2 = 2$ è un'unità su $D(2)$. L'elemento $v_3 = -2 + \sqrt{-5}$ è un'unità su $D(3)$, perché $v_3 \cdot (-2 - \sqrt{-5}) = 9$. Per la @prop:lbd-transition questo significa di nuovo che $\widetilde{P} \otimes \widetilde{P}$ è banale.
:::

::: solution exr:lbd-quadric-class
Sia $X$ il prodotto, $F_1 = \{\infty\} \times \mathbb{P}^1_k$ e $F_2 = \mathbb{P}^1_k \times \{\infty\}$. Lo schema $X$ è ricoperto da quattro piani ed è integro. Il complementare di $F_1 \cup F_2$ è il piano $\operatorname{Spec} k[s, t]$. Il suo gruppo di classi è $0$ e le sue unità sono le costanti. Per la @prop:lbd-class-open si ha $\operatorname{Cl}(X) = \mathbb{Z}F_1 \oplus \mathbb{Z}F_2$.

La diagonale $\Delta$ è $s = t$ nel piano. La funzione $s - t$ ha un polo di ordine $1$ lungo $F_1$: con $s' = 1/s$ essa è $(1 - s't)/s'$, e $1 - s't$ non si annulla su tutto $F_1$. Lo stesso vale per $F_2$. Quindi $\operatorname{div}(s - t) = \Delta - F_1 - F_2$, e la classe di $\Delta$ è $(1, 1)$.
:::

::: solution exr:lbd-open-affine-space
Per la @prop:lbd-open l'applicazione $\operatorname{Cl}(\mathbb{A}^n_k) = 0 \to \operatorname{Cl}(U)$ è suriettiva. Per il @thm:lbd-factorial $\operatorname{Pic}(U)$ è un sottogruppo di $\operatorname{Cl}(U)$. Per gli schemi chiusi l'enunciato è falso. Il cono quadrico in $\mathbb{A}^3_k$ ha gruppo delle classi $\mathbb{Z}/2$.

Il gruppo di Picard può essere diverso anche da $0$. Sia $\operatorname{char} k \neq 2$ e $g = x^3 - x$. L'anello $A = k[x, y]/(y^2 - g)$ è un dominio normale (@exr:mph-normal-double-cover) di dimensione $1$, quindi è un dominio di Dedekind. L'ideale massimale $(x, y)$ è invertibile. Supponi che $a + by$ con $a, b \in k[x]$ lo generi. Allora $A/(a + by)$ ha dimensione $1$ su $k$. Questa dimensione è il grado del determinante $a^2 - b^2g$ della moltiplicazione per $a + by$. Ma $a^2$ ha grado pari, mentre $b^2g$ ha grado dispari almeno $3$, oppure è $0$. Quindi il grado è pari o almeno $3$, una contraddizione.
:::

::: solution exr:lbd-two-sections
Le sezioni $x_0^2$ e $x_1^2$ generano $\mathcal{O}(2)$, poiché sono basi su $U_0$ e $U_1$. Il morfismo è $(x_0 : x_1) \mapsto (x_0^2 : x_1^2)$, su $U_0$ l'applicazione $t \mapsto t^2$. L'anello $k[t]$ è intero su $k[t^2]$, quindi $U_0 \to U_0$ è suriettiva. Lo stesso vale per $U_1$. L'immagine è $\mathbb{P}^1_k$.

Le sezioni $x_0^2$ e $x_0x_1$ si annullano insieme in $(0 : 1)$ e non generano. Al di fuori di questo punto base danno luogo a $(x_0^2 : x_0x_1) = (x_0 : x_1)$. Questa è l'inclusione di $U_0$, con immagine $U_0$. Si estende all'identità di $\mathbb{P}^1_k$, che appartiene a un'altra famiglia, $(\mathcal{O}(1); x_0, x_1)$. Per $x_0x_1$ e $x_1^2$ si scambiano le coordinate.
:::

::: solution exr:lbd-segre
Sia $\mathcal{O}(1, 1) = p^\ast\mathcal{O}(1) \otimes q^\ast\mathcal{O}(1)$ sul prodotto. Le sue sezioni $x_iy_j$ la generano, poiché $x_iy_j$ è una base su $U_i \times U_j$. L'embedding di Segre è dato lì dai quozienti $(x_ky_l)/(x_iy_j)$. Per il @thm:lbd-maps è il morfismo di questo fascio, e il pullback di $\mathcal{O}(1)$ è $\mathcal{O}(1, 1)$. Allo stesso modo l'embedding di Veronese è il morfismo di $\mathcal{O}(d)$ con tutti i monomi di grado $d$. Quindi il pullback di $\mathcal{O}(1)$ è $\mathcal{O}(d)$.

La controimmagine dell'iperpiano $\sum_e c_ez_e = 0$ è lo schema zero della forma $\sum_e c_ex^e$. Questa forma non è $0$, poiché i monomi sono linearmente indipendenti. Ogni forma $F \neq 0$ di grado $d$ compare. Quindi i controimmagini sono tutti divisori effettivi della classe $d$.
:::

::: solution exr:lbd-random-functions
1. La funzione `Zeros` in `examples/G13/divisors` divide un polinomio per tutti i polinomi monici nell'ordine del loro grado. Così ogni divisore che trova è irriducibile. L'ordine in $\infty$ è $\deg g - \deg f$. Il test `TestLine` somma gli ordini moltiplicati per i gradi dei punti e trova $0$ per tutte le coppie.
2. Su $\mathbb{F}_2$ sia $f/g = 1/(t^2 + t + 1)$. Gli ordini sono $-1$ in un punto di grado $2$ e $2$ in $\infty$. La loro somma è $1$.
3. Fissato $a \in \mathbb{F}_p$, l'applicazione $f \mapsto f(a)$ dallo spazio di questi polinomi a $\mathbb{F}_p$ è lineare e suriettiva. Quindi la frazione $1/p$ di tutti gli $f$ si annulla in $a$. La somma sugli $p$ elementi $a$ è $1$. Nel test, senza il polinomio $0$, le medie erano $0.970$, $0.965$ e $0.995$ per $p = 2, 3, 5$.
:::

::: solution exr:lbd-lean
In Mathlib l'ordine è `IsDiscreteValuationRing.addVal R`, una valutazione additiva con valori in `ℕ∞`. La prima dimostrazione è il lemma della biblioteca.

```lean
import Mathlib.RingTheory.DiscreteValuationRing.Basic

open IsDiscreteValuationRing

example {R : Type*} [CommRing R] [IsDomain R] [IsDiscreteValuationRing R]
    (a b : R) : addVal R (a * b) = addVal R a + addVal R b :=
  addVal_mul

example {R : Type*} [CommRing R] [IsDomain R] [IsDiscreteValuationRing R]
    {a b ϖ : R} (hϖ : Irreducible ϖ) (ha : a ≠ 0) (hb : b ≠ 0) :
    addVal R (a * b) = addVal R a + addVal R b := by
  obtain ⟨m, u, rfl⟩ := eq_unit_mul_pow_irreducible ha hϖ
  obtain ⟨n, v, rfl⟩ := eq_unit_mul_pow_irreducible hb hϖ
  have h : (u : R) * ϖ ^ m * (v * ϖ ^ n) = ((u * v : Rˣ) : R) * ϖ ^ (m + n) := by
    push_cast; ring
  rw [h, addVal_def' (u * v) hϖ, addVal_def' u hϖ, addVal_def' v hϖ]
  push_cast; rfl
```
```

La seconda dimostrazione è quella su carta: $a = u\varpi^m$ e $b = v\varpi^n$ danno $ab = uv\varpi^{m + n}$. Se $a$ o $b$ è $0$, entrambi i membri sono $\infty$.
:::

::: solution exr:lbd-cone-n
1. In $A$ possiamo sostituire $uv$ con $w^n$. Quindi gli elementi $u^iw^c$ e $v^iw^c$ con $i, c \geq 0$ generano $A$. Scrivi ogni $w^c$ con $c \geq n$ come $(uv)^qw^r$, così gli elementi $u^av^bw^r$ con $0 \leq r < n$ generano $A$. Le loro immagini sono $s^{na + r}t^{nb + r}$. Questi monomi sono distinti per $(a, b, r)$ diversi, perché $r$ è il resto dell'esponente di $s$ modulo $n$, e allora $a$ e $b$ sono determinati. Quindi l'applicazione è iniettiva. L'immagine consiste nelle combinazioni dei monomi $s^at^b$ con $a \equiv b \pmod n$.
2. Assegna a $s^at^b$ il grado $a - b$ in $\mathbb{Z}/n$. Questo rende $k[s, t]$ un anello graduato, e $A$ è la sua componente di grado $0$. Sia $f$ un elemento del campo delle frazioni di $A$ intero su $A$. Allora $f$ è intero su $k[s, t]$, quindi $f \in k[s, t]$. Scrivi $f = g/h$ con $g, h \in A$, $h \neq 0$. Per le componenti $f_i$ di $f$, l'equazione $hf = g$ dà $hf_i = 0$ per $i \neq 0$. Quindi $f_i = 0$ per $i \ne 0$, e $f \in A$. La caratteristica non gioca alcun ruolo.
3. L'anello $A/(u, w)$ è $k[v]$, quindi $\mathfrak{p} = (u, w)$ è primo. È minimale su $(u)$, poiché $w^n = uv$. Quindi $L = V(\mathfrak{p})$ è un divisore primo, ed è l'unico in $V(u)$. In $A_{\mathfrak{p}}$ l'elemento $v$ è un'unità e $u = w^n/v$. Quindi $w$ genera l'ideale massimale, $v_L(w) = 1$ e $v_L(u) = n$. Perciò $\operatorname{div} u = nL$, e per simmetria $\operatorname{div} v = nM$. Da $n\operatorname{div} w = \operatorname{div} u + \operatorname{div} v$ ottieni $\operatorname{div} w = L + M$.

Su $D(w)$ l'elemento $u$ è invertibile, poiché divide $w^n$, e $v = w^n/u$. Quindi $A_w = k[u, u^{-1}, w, w^{-1}]$ è un dominio a fattorizzazione unica con invertibili $cu^aw^b$. Per la @prop:lbd-class-open $\operatorname{Cl}(\operatorname{Spec} A)$ è $\mathbb{Z}L \oplus \mathbb{Z}M$ modulo $nL$ e $L + M$. L'omomorfismo $aL + bM \mapsto a - b$ verso $\mathbb{Z}/n$ è suriettivo. Il suo nucleo è generato da $nL$ e $L + M$, perché $aL + bM = (a - b)L + b(L + M)$. Quindi il gruppo è $\mathbb{Z}/n$.
:::

::: solution exr:lbd-ample-quadric
Sia $a, b \geq 0$. I prodotti di $x_0^a, x_1^a$ con $y_0^b, y_1^b$ generano $\mathcal{O}(a, b)$. Viceversa, supponi che $\mathcal{O}(a, b)$ sia globalmente generato. La sua restrizione al sottoschema chiuso $\{x\} \times \mathbb{P}^1_k$ per un punto razionale $x$ è $\mathcal{O}(b)$, ed è globalmente generato. Quindi $b \geq 0$ e per simmetria $a \geq 0$.

Sia $a, b > 0$. Gli embedding di Veronese $\mathbb{P}^1_k \to \mathbb{P}^a_k$ e $\mathbb{P}^1_k \to \mathbb{P}^b_k$ danno un'immersione chiusa dei prodotti. Segui con l'embedding di Segre. Per l'@exr:lbd-segre il contr-immagine di $\mathcal{O}(1)$ con la composizione è $\mathcal{O}(a, b)$. Quindi $\mathcal{O}(a, b)$ è molto ampio rispetto a $k$, ed ampio per il @thm:lbd-ample.

Sia $\mathcal{O}(a, b)$ ampio. Per il @lem:lbd-ample-rules la restrizione $\mathcal{O}(b)$ a $\{x\} \times \mathbb{P}^1_k$ è ampio. Quindi $b > 0$ per l'@ex:lbd-ample-pn, e per simmetria $a > 0$.
:::

::: hint exr:lbd-cusp
Un omeomorfismo tra due sottofasci del fascio costante $k(t)$ è la moltiplicazione per una funzione $f$. Che cosa deve soddisfare nei punti di $\mathbb{P}^1_k$ diversi da $t = 0$, e che cosa deve soddisfare in $c$? Per la parte 3 immergi $\mathcal{L}$ in $\nu_\ast\nu^\ast\mathcal{L}$ e usa l'omomorfismo $g \mapsto g'(0)/g(0)$ sulle unità.
:::

::: solution exr:lbd-cusp
1. Su $D_+(z)$ l'anello di $C$ è $k[x, y]/(y^2 - x^3) \cong k[t^2, t^3]$. Su $D_+(y)$ la curva è $z = x^3$, una retta con coordinata $x = 1/t$. I punti di $C$ con $y = 0$ hanno $x = 0$, quindi $D_+(y) \cap C = C \setminus \{c\}$, e $\nu$ è un isomorfismo sopra di esso. L'anello $\mathcal{O}_{C, c}$ è formato dagli $f/h$ con $f, h \in k[t^2, t^3]$ e $h(0) \neq 0$. Allora $f'(0) = h'(0) = 0$, quindi $(f/h)'(0) = 0$. Viceversa, sia $g = f/h$ con $f, h \in k[t]$, $h(0) = 1$ e $g'(0) = 0$. Moltiplica $f$ e $h$ per $1 - h'(0)t$. Il nuovo $h$ non ha termine lineare, e nemmeno il nuovo $f = gh$. Quindi entrambi appartengono a $k[t^2, t^3]$.
2. Lo schema $C$ è integro, ed è regolare in $P_a$. Quindi $P_a$ è un divisore di Cartier effettivo, e $\nu^\ast\mathcal{O}_C(P_a) \cong \mathcal{O}_{\mathbb{P}^1}([a])$, dove $[a]$ è il divisore del punto $t = a$. Un isomorfismo $\mathcal{O}_C(P_a) \to \mathcal{O}_C(P_b)$ è la moltiplicazione per un qualche $f \in k(t)^\times$. Nei punti diversi da $c$ questo mostra che il divisore di $f$ su $\mathbb{P}^1_k$ è il punto $a$ meno il punto $b$, a meno di un multiplo del punto $0$. In $c$ entrambi i fasci sono $\mathcal{O}_{C, c}$, quindi $f$ è un'unità di $\mathcal{O}_{C, c}$, e $0$ non compare. Quindi per $a \neq b$ si ha $f = \lambda(t - a)/(t - b)$, dove un fattore con $\infty$ è omesso. Allora $f'(0)/f(0) = -1/a + 1/b$, con $1/\infty = 0$. Questo non è $0$ per $a \ne b$, il che contraddice $f \in \mathcal{O}_{C, c}$.

I fasci $\mathcal{O}_C(P_a)$ hanno grado $1$. Quindi il grado è un omomorfismo da $\operatorname{Pic}(C)$ su $\mathbb{Z}$. La classe di $\mathcal{O}_C(P_1) \otimes \mathcal{O}_C(P_\infty)^\vee$ sta nel suo nucleo e non è $0$. Un omomorfismo da $\mathbb{Z}$ su $\mathbb{Z}$ è iniettivo. Quindi $\operatorname{Pic}(C) \not\cong \mathbb{Z}$. Questo vale anche per $k = \mathbb{F}_2$.
3. Sia $\mathcal{L}$ di grado $0$ e fissa un isomorfismo $\nu^\ast\mathcal{L} \cong \mathcal{O}_{\mathbb{P}^1}$. Il prodotto tensoriale dell'applicazione iniettiva $\mathcal{O}_C \to \nu_\ast\mathcal{O}_{\mathbb{P}^1}$ con $\mathcal{L}$ immerge $\mathcal{L}$ in $\nu_\ast\nu^\ast\mathcal{L} \cong \nu_\ast\mathcal{O}_{\mathbb{P}^1}$. Fuori da $c$ l'immagine è tutto lo spazio. In $c$ l'immagine è $g\mathcal{O}_{C, c}$, e $g$ genera il modulo $R = k[t]_{(t)}$ su $R$. Quindi $g$ è un'unità di $R$, unica a meno di unità di $\mathcal{O}_{C, c}$. Un altro isomorfismo $\nu^\ast\mathcal{L} \cong \mathcal{O}$ cambia $g$ per una costante. Viceversa, ogni unità $g$ di $R$ dà un tale fascio. Il prodotto delle unità appartiene al prodotto tensoriale. Quindi il nucleo del grado è $R^\times/\mathcal{O}_{C, c}^\times$. L'applicazione $g \mapsto g'(0)/g(0)$ è un omomorfismo $R^\times \to k$ per la regola della derivata di un prodotto. È suriettiva, con $g = 1 + \beta t$, e il suo nucleo è $\mathcal{O}_{C, c}^\times$ per la parte 1.
:::

::: solution exr:lbd-point-ideal
1. Sia $\mathfrak{m}$ un ideale massimale di $k[x, y]$. La sua altezza è $2$. Se $\mathfrak{m}$ fosse invertibile, allora $\mathfrak{m}$ genererebbe un ideale principale nella localizzazione in $\mathfrak{m}$. Per il @thm:kpit-principal la sua altezza sarebbe al più $1$.
2. Lo schema $\widetilde{X}$ è ricoperto da due piani. Quindi è integro e localmente fattoriale, e $\operatorname{Pic} = \operatorname{Cl}$. Il divisore $E$ è $\mathbb{P}^1_k$, che è integro. Il complementare di $E$ è il piano privato dell'origine. Il suo gruppo delle classi è $0$ e le sue unità sono le costanti. Per la @prop:lbd-class-open il gruppo è $\mathbb{Z}E$ senza relazioni.
3. Sia $C$ dato da $f = f_m + f_{m + 1} + \cdots$ con forme $f_i$ di grado $i$ e $f_m \neq 0$, $m \geq 1$. Sul pezzo con $y = sx$ il pullback è $x^m(f_m(1, s) + xf_{m + 1}(1, s) + \cdots)$, e $f_m(1, s) \neq 0$. Quindi $b^{-1}(C) = mE + C'$, e $C'$ non contiene $E$. La condizione è $m = 1$: la parte lineare di $f$ non è $0$. Queste sono le curve che sono regolari nell'origine.
:::

::: hint exr:lbd-constant-maps (Suggerimento)
Quali fasci $\mathcal{O}(d)$ sono possibili per $\varphi^\ast\mathcal{O}(1)$? Quante equazioni servono per descrivere l'insieme vuoto in $\mathbb{P}^n_k$?
:::

::: solution exr:lbd-constant-maps
Abbiamo $\varphi^\ast\mathcal{O}(1) \cong \mathcal{O}(d)$ per qualche $d \in \mathbb{Z}$ (@cor:lbd-pic-pn). I pullback delle coordinate sono forme $F_0, \dots, F_m$ di grado $d$ in $S = k[x_0, \dots, x_n]$, e generano $\mathcal{O}(d)$. Quindi $d \geq 0$.

Supponi che $d > 0$. Nessun punto di $\mathbb{P}^n_k$ è zero comune degli $F_i$. Per il @lem:prj-radical una potenza di ogni $x_j$ appartiene a $I = (F_0, \dots, F_m)$. Poiché $I \subseteq S_+ = (x_0, \dots, x_n)$, il primo $S_+$ è minimale su $I$. Per il @thm:kpit-height la sua altezza è al più $m + 1 \leq n$. Ma la sua altezza è $n + 1$, una contraddizione.

Quindi $d = 0$ e le $F_i$ sono costanti $c_i$, non tutte nulle. Per il @thm:lbd-maps $\varphi$ è la composizione di $\mathbb{P}^n_k \to \operatorname{Spec} k$ con il punto razionale $(c_0 : \dots : c_m)$.
:::

::: solution exr:lbd-two-origins
1. Sia $X = U_1 \cup U_2$ con $U_i \cong \operatorname{Spec} k[t]$ e $U_1 \cap U_2 = \operatorname{Spec} k[t, t^{-1}]$, incollati mediante l'identità. Un fascio invertibile è libero su ogni $U_i$, poiché $k[t]$ è un anello a ideali principali. È quindi determinato da un'unità $g_{12} = \lambda t^d$. Le unità su $U_1$ e $U_2$ sono le costanti. Per la @prop:lbd-transition la classe di isomorfismo è determinata da $d$, ogni $d$ si realizza, e il prodotto tensoriale somma i valori di $d$. Quindi $\operatorname{Pic}(X) \cong \mathbb{Z}$.
2. Il fascio $\mathcal{O}_X(o_1)$ ha le basi $e_1 = t^{-1}$ su $U_1$ e $e_2 = 1$ su $U_2$. Quindi $e_2 = te_1$ e $d = 1$. Allo stesso modo $\mathcal{O}_X(o_2)$ ha $d = -1$. Questo è coerente con $\operatorname{div} t = o_1 + o_2$.
3. Le sezioni del fascio con numero $d$ sono le coppie $(s_1, s_2)$ di polinomi con $s_1 = t^ds_2$. Per $d > 0$ ogni $s_1$ si annulla in $o_1$, e per $d < 0$ ogni $s_2$ si annulla in $o_2$. Quindi solo $\mathcal{O}_X$ è globalmente generato. Nessun fascio $\mathcal{L}$ è ampio: sia $\mathcal{L}$ il numero $d$ e $\mathcal{F}$ il numero $e$. Allora $\mathcal{F} \otimes \mathcal{L}^n$ ha numero $e + nd$. Per $e = 1$ e $d = 0$ questo non è mai $0$, e per $d \ne 0$ è $0$ per al più un valore di $n$.
:::

::: hint exr:lbd-claborn
Per la parte 1 e $\mathfrak{p} \in T$ prendi $x \in \mathfrak{p}^{-1}$ con $x \notin A$. Allora $x\mathfrak{p}$ è un ideale di $A$. Perché non è contenuto in $\mathfrak{p}$? Per la parte 2 e $y \in J$ considera l'ideale di tutti gli $a \in A$ tali che $ay \in A$.
:::

::: solution exr:lbd-claborn
Le parti da 1 a 3 usano solo A7. L'enunciato all'inizio della parte 4 è preso dalla fonte e non lo dimostriamo.

1. Sia $\mathfrak{p} \notin T$. Allora $B \subseteq A_{\mathfrak{p}}$, quindi $\mathfrak{p}B \subseteq \mathfrak{p}A_{\mathfrak{p}}$ non contiene $1$. Sia $\mathfrak{p} \in T$. Poiché $\mathfrak{p}^{-1} \neq A$, esiste un $x \in \mathfrak{p}^{-1}$ con $x \notin A$. Per la fattorizzazione unica $v_{\mathfrak{q}}(x) \geq 0$ per ogni $\mathfrak{q} \neq \mathfrak{p}$. Quindi $x \in B$ e $v_{\mathfrak{p}}(x) = -1$. L'ideale $x\mathfrak{p}$ di $A$ non è contenuto in $\mathfrak{p}$, perché contiene un elemento con $v_{\mathfrak{p}} = 0$. Quindi $x\mathfrak{p} + \mathfrak{p} = A$, e $1 = xa + a'$ con $a, a' \in \mathfrak{p}$. Questo è un elemento di $\mathfrak{p}B$.
2. Sia $y \in J$ e $\mathfrak{a} = \{a \in A : ay \in A\}$. Questo ideale è il prodotto delle potenze $\mathfrak{p}^{-v_{\mathfrak{p}}(y)}$ sugli $\mathfrak{p}$ con $v_{\mathfrak{p}}(y) < 0$, e tutti questi sono in $T$. Per la parte 1, $\mathfrak{a}B = B$. Quindi $1 = \sum a_ib_i$ con $a_i \in \mathfrak{a}$ e $b_i \in B$, e $y = \sum (a_iy)b_i$ con $a_iy \in J \cap A$. Quindi $J = (J \cap A)B$.

Così ogni ideale di $B$ è generato da un ideale finitamente generato di $A$, e $B$ è noetheriano. È integralmente chiuso in $K$, poiché è un'intersezione di anelli di valutazione discreta. Sia $Q$ un primo non nullo di $B$ e $\mathfrak{p} = Q \cap A$. Allora $Q = \mathfrak{p}B$. Quindi $\mathfrak{p} \neq 0$ e $\mathfrak{p}$ è massimale in $A$. Per la parte 1, $\mathfrak{p} \notin T$. Viceversa, sia $\mathfrak{p} \notin T$. L'ideale $\mathfrak{p}B$ è contenuto in un ideale massimale $Q = \mathfrak{q}B$ con $\mathfrak{q} = Q \cap A \supseteq \mathfrak{p}$. Quindi $\mathfrak{q} = \mathfrak{p}$ e $\mathfrak{p}B$ è massimale. Perciò tutti i primi non nulli sono massimali. Poiché $T$ non contiene tutti gli ideali massimali, $B \neq K$. Quindi $B$ è un dominio di Dedekind.
3. La corrispondenza $I \mapsto IB$ è un omomorfismo dagli ideali frazionari di $A$ a quelli di $B$. È suriettivo per la parte 2 e per la fattorizzazione unica, e trasforma ideali principali in ideali principali. Quindi $\operatorname{Cl}(A) \to \operatorname{Cl}(B)$ è definito e suriettivo. Le classi di $\mathfrak{p} \in T$ vanno in $0$. Sia $IB = xB$ con $x \in K^\times$, e $x^{-1}I = \prod \mathfrak{p}^{n_{\mathfrak{p}}}$. Allora $\prod_{\mathfrak{p} \notin T}(\mathfrak{p}B)^{n_{\mathfrak{p}}} = B$, quindi $n_{\mathfrak{p}} = 0$ per $\mathfrak{p} \notin T$. Perciò $[I]$ appartiene al sottogruppo generato dai $[\mathfrak{p}]$ con $\mathfrak{p} \in T$.
4. Sia $G$ un gruppo abeliano. Per $G = 0$ prendi $\mathbb{Z}$. Per $G \ne 0$ scrivi $G \cong F/H$ con un gruppo abeliano libero $F$ e un sottogruppo $H \neq F$. Prendi $A$ con $\operatorname{Cl}(A) \cong F$ dalla fonte. Sia $T$ l'insieme degli ideali massimali la cui classe appartiene a $H \setminus \{0\}$. Le loro classi sono tutti gli elementi di $H$ tranne $0$, quindi generano $H$. Una classe fuori da $H$ contiene un ideale massimale, quindi $T$ non è l'insieme di tutti gli ideali massimali. Per la parte 3, $\operatorname{Cl}(B) \cong F/H \cong G$.

In [@claborn1966] il dominio $A$ proviene da un anello polinomiale in infinite variabili su un dominio di Krull con gruppo delle classi libero. Lì si inverte un insieme di elementi primi, cosicché tutti i primi non nulli rimanenti sono massimali e il gruppo delle classi non cambia. Il passaggio da $F$ a $F/H$ compare anch'esso nella fonte, per i domini di Krull.
:::
