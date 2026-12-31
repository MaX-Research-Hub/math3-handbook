---
title: Soluzioni
source: content/G13-schemes/08-quasi-coherent-sheaves/solutions.md
source_hash: "152624a0"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:qcoh-opening
1. Gli elementi $x$ e $y^2$ sono coprimi. Come nel testo, le relazioni sono i multipli di $(y^2, -x)$. Questo vettore è $0$ solo nell'origine. Quindi la dimensione è $2$ nell'origine e $1$ altrove.
2. L'ideale è $(x)$, ed è un modulo libero con un generatore. Quindi la dimensione è $1$ in tutti i punti.
3. Il modulo $\mathbb{Z} \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/2$.
4. È $1$. Sia $K$ il campo delle frazioni. La localizzazione di $\mathfrak{a}$ nel primo $(0)$ è un ideale non nullo di $K$, quindi è $K$.
:::

::: answer chk:qcoh-modules
1. Sia $U$ aperto e non vuoto, e $a \in \mathcal{O}_X(U)$ con $a\,s|_U = 0$. Su uno schema integro l'anello $\mathcal{O}_X(U)$ è un dominio e le applicazioni di restrizione verso aperti non vuoti sono iniettive. Quindi $s|_U \ne 0$, e $a = 0$.
2. È un $A$-modulo $M$, le sezioni sull'intero spazio. Le sezioni su $\varnothing$ sono $0$. Il prodotto tensoriale è $M \otimes_A N$, e $\mathcal{H}om$ è $\operatorname{Hom}_A(M, N)$.
3. Hanno tutti e due rango $rs$. Su un aperto dove tutti e due i fasci sono liberi, $\mathcal{O}^r \otimes \mathcal{O}^s \cong \mathcal{O}^{rs}$, perché il prodotto tensoriale commuta con le somme dirette. Un morfismo $\mathcal{O}^r \to \mathcal{O}^s$ è una matrice di $rs$ funzioni.
4. Il pullback di $\mathcal{O}$ è il fascio strutturale del punto, con sezioni $\mathbb{F}_5$. L'applicazione diventa la moltiplicazione per $5$, che è $0$. Su $\operatorname{Spec}\mathbb{Z}$ è iniettiva. Quindi $i^\ast$ non è esatto.
:::

::: answer chk:qcoh-tilde
1. Su $D(t)$ ottieni $M_t = 0$. Su $M$ l'elemento $t - 1$ agisce come una biiezione, perché $t$ è nilpotente su $M$. Quindi le sezioni su $D(t - 1)$ sono $M$. La spiga è $M$ in $t = 0$ e $0$ in tutti gli altri punti.
2. Si ha $K_f = K$ per $f \ne 0$ e tutte le spighe sono $K$. Sì: tutte le applicazioni di restrizione tra aperti non vuoti sono l'identità di $K$. Su uno spazio irriducibile ogni aperto è connesso, quindi questo è il fascio costante.
3. È $k[x, y]$, poiché $\widetilde{M} = \mathcal{O}_X$ e ogni funzione su $U$ si estende al piano (@prop:aff-punctured). Il teorema riguarda gli insiemi $D(f)$. L'insieme $U$ non è uno di questi, poiché un polinomio non costante si annulla su una curva.
4. Il fascio $f_\ast\mathcal{O}$ è associato al $\mathbb{Z}$-modulo $\mathbb{Z}[1/2]$. Il pullback è associato a $\mathbb{Z}[1/2] \otimes \mathbb{Z}/6 = \mathbb{Z}/3$.
:::

::: answer chk:qcoh-quasi-coherent
1. Il nucleo è $0$. Il conucleo è $(A, 0)$, poiché il fascio dei quozienti è già un fascio. Qui $0$ e $(A, K)$ sono quasicoerenti, mentre $(0, K)$ e $(A, 0)$ non lo sono.
2. È una coppia formata da un $A$-modulo $M$ e un $B$-modulo $N$. Poiché $X = \operatorname{Spec}(A \times B)$, è anche un $(A \times B)$-modulo. Ha la forma $M \times N$, con gli idempotenti $(1, 0)$ e $(0, 1)$.
3. No. Su $D(2)$ il numero $2$ è invertibile in $\mathcal{O}$, ma la moltiplicazione per $2$ su $\mathbb{Z}$ non è biiettiva. Il fascio $\underline{\mathbb{Q}}$ è quasicoerente: è il fascio del modulo $\mathbb{Q}$, per la domanda 2 della sezione precedente.
4. Dove prende il più grande dei numeri $n_i$, degli $n$ degli $m_i$ e degli $r_{ij}$. Infiniti numeri possono non avere un massimo.
:::

::: answer chk:qcoh-operations
1. Sia $R = \Gamma(X, \mathcal{O}_X)$ e sia $g : X \to \operatorname{Spec} R$ il morfismo canonico. È quasicompatto e quasiseparato, perché il codominio è affine. Quindi $g_\ast\mathcal{F}$ è quasicoerente, con $\Gamma(X, \mathcal{F})$ come sezioni globali e $\Gamma(X_f, \mathcal{F})$ su $D(f)$. Seconda dimostrazione: nel @lem:qcoh-extend prendi $\mathcal{L} = \mathcal{O}_X$. La parte 1 dice che l'applicazione è iniettiva, e la parte 2 dice che è suriettiva.
2. Non su $\operatorname{Spec}\mathbb{Z}$, poiché $\mathbb{Q}$ non è un gruppo abeliano finitamente generato. Sì su $\operatorname{Spec}\mathbb{Q}$.
3. Il fascio $f_\ast\mathcal{O}$ è il fascio a grattacielo $k$ nell'origine, il fascio di $k[t]/(t)$. Il fascio di ideali è libero con generatore $t$. Quindi il suo pullback è uno spazio vettoriale di dimensione $1$.
4. Sono i fasci dei sottogruppi finitamente generati di $\mathbb{Q}$, e questi sono i gruppi $\mathbb{Z}q$ con $q \in \mathbb{Q}$. I gruppi $\frac{1}{n!}\mathbb{Z}$ hanno unione $\mathbb{Q}$.
:::

::: answer chk:qcoh-ideals
1. Il punto è dato da $x_0 = 0$. Non appartiene a $U_0$, quindi $\mathcal{I}_x|_{U_0} = \mathcal{O}$. Su $U_1$ è l'ideale $(x_0/x_1)$ di $k[x_0/x_1]$. Entrambi sono liberi di rango $1$.
2. È $0$ solo per $Z = X$, e $\mathcal{O}_X$ solo per $Z = \varnothing$. Questo segue dalla biiezione del @thm:qcoh-closed.
3. È $X \sqcup X$, perché $\operatorname{Spec}(B \times B)$ è $\operatorname{Spec} B \sqcup \operatorname{Spec} B$ su ogni insieme affine $\operatorname{Spec} B$. Per $\mathcal{A} = 0$ è vuoto.
4. Ogni funzione sul piano privato dell'origine si estende (@prop:aff-punctured), e lo stesso vale su ogni $D(f)$, come nella soluzione dell'@exr:qcoh-many-extensions. Quindi $j_\ast\mathcal{O}_U = \mathcal{O}_X$ e il suo spettro relativo è $X$. Il teorema restituisce $U$ solo se $j$ è affine. Non lo è, poiché $U$ non è affine.
:::

::: answer chk:qcoh-fibres
1. Il rango è $3$ in $(2)$, $2$ in $(3)$ e $1$ in tutti gli altri punti, incluso il punto generico. L'aperto è $D(6)$.
2. Il rango è $1$ nei punti con $x = 0$ e $0$ negli altri punti. Quindi non è costante e il teorema non dice nulla.
3. Sì. Gli insiemi con $\operatorname{rk}_x\mathcal{F} = r$ sono aperti e disgiunti, e ricoprono $X$. Poiché $X$ è connesso, solo uno di essi non è vuoto. Ora usa il teorema.
4. Il fascio di $k[x, y]/(x^2, y)$. Il suo annullatore è $(x^2, y)$ e il suo supporto è l'origine.
:::

::: answer chk:qcoh-proj
1. Le sezioni sono le forme quadratiche in $x_0, \dots, x_3$ su $\mathbb{Z}$, un modulo libero di rango $\binom{5}{2} = 10$. Su $U_0$ si ha $x_0x_1 = (x_1/x_0)\,x_0^2$.
2. Su $U_0$ l'elemento $x_0$ è un'unità e annulla $M$, quindi $M_{(x_0)} = 0$. Su $U_1$ si ottiene la parte di grado $0$ di $k[x_1, 1/x_1]$, cioè $k$. Quindi $\widetilde{M}$ è il fascio strutturale del punto $(0 : 1)$.
3. Il fascio $\mathcal{O}(-1)$ è localmente libero, quindi la nuova successione è esatta: $0 \to \mathcal{O}(-2) \to \mathcal{O}(-1) \to i_\ast\mathcal{O}_Z \to 0$. Per l'ultimo termine abbiamo usato che $\mathcal{O}(-1)$ è libero vicino al punto $Z$. Le sezioni di $\mathcal{O}(-1)$ sono $0$, e le sezioni di $i_\ast\mathcal{O}_Z$ sono $k$.
4. Il modulo $S/(x_1) = k[x_0]$. Tutti i twist del fascio di un punto sono isomorfi al fascio stesso, quindi $\Gamma_\ast$ ha dimensione $1$ in ogni grado, anche in quelli negativi. È $k[x_0, 1/x_0]$.
:::

::: answer chk:qcoh-serre
1. Il fascio di ideali è isomorfo a $\mathcal{O}(-2)$, con la moltiplicazione per la forma $x_0x_2 - x_1^2$. Quindi il twist per $m$ è $\mathcal{O}(m - 2)$. È globalmente generato esattamente per $m \ge 2$.
2. Tutti. Intorno a $x$ il fascio $\mathcal{O}(m)$ è libero di rango $1$. Quindi $\kappa(x)(m) \cong \kappa(x)$, e la sezione $1$ lo genera.
3. Siano gli $s_i$ generatori di $\mathcal{F}$ e i $t_j$ generatori di $\mathcal{G}$. I germi di $s_i \otimes t_j$ generano $\mathcal{F}_x \otimes \mathcal{G}_x$, e questa è la spiga del prodotto tensoriale per l'@eq:qcoh-tensor-stalk.
4. Il twist per $m$ ha il quoziente $\mathcal{O}(m - d)$ per ogni $d \ge 1$. Per $d > m$ questo fascio non è $0$ e ha solo la sezione $0$. Un quoziente di un fascio globalmente generato è globalmente generato, quindi il twist per $m$ non lo è. Le somme su $d \le D$ sono coerenti, e il loro twist per $D$ è globalmente generato. La loro unione è tutto il fascio.
:::

::: answer chk:qcoh-computing
1. Il modulo è $k[x, y]/(x) \oplus k[x, y]/(y)$. Il rango è $2$ nell'origine, $1$ sui due assi privati dell'origine, e $0$ altrove. Su $\mathbb{F}_p$ questi sono $1$, $2(p - 1)$ e $(p - 1)^2$ punti.
2. Il rango di $\Phi(x)$ è al più $m$. Quindi il rango del conucleo è almeno $n - m$. È uguale a $n - m$ quando le prime $m$ righe sono la matrice identità.
3. Il modulo ha base $1, x_0$. Quindi la dimensione è $1$ per $d = 0$ e $d = 1$, e $0$ altrimenti. Il fascio è $0$, perché una potenza di ogni $x_i$ annulla $M$.
4. No. Prendi la matrice con l'unico elemento $x^p - x$. Si annulla in tutti i punti di $\mathbb{F}_p^2$, quindi lì il conucleo ha rango $1$. Nel punto generico il rango è $0$. Un fascio localmente libero sul piano ha rango costante, perché il piano è connesso.
:::

## Esercizi

::: solution exr:qcoh-z60
Abbiamo $\mathbb{Z}/60 = \mathbb{Z}/4 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}/5$. Il rango è $1$ in $(2)$, $(3)$ e $(5)$, e $0$ in tutti gli altri punti. Un gruppo di $60$ elementi è la somma di un gruppo di $4$ elementi e $\mathbb{Z}/15$. Il gruppo di $4$ elementi è $\mathbb{Z}/4$ con rango $1$ in $(2)$, oppure $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ con rango $2$. Quindi l'unica risposta è $\mathbb{Z}/2 \oplus \mathbb{Z}/30$. In generale il gruppo non è determinato: $\mathbb{Z}/8 \oplus \mathbb{Z}/2$ e $\mathbb{Z}/4 \oplus \mathbb{Z}/4$ hanno entrambi $16$ elementi e rango $2$ in $(2)$.
:::

::: solution exr:qcoh-cubics
Per il @thm:qcoh-sections i monomi di grado $3$ formano una base: $x_0^3$, $x_0^2x_1$, $x_0^2x_2$, $x_0x_1^2$, $x_0x_1x_2$, $x_0x_2^2$, $x_1^3$, $x_1^2x_2$, $x_1x_2^2$, $x_2^3$. Sono $\binom{5}{2} = 10$. Una forma cubica si annulla in $(1 : 0 : 0)$ esattamente quando il suo coefficiente di $x_0^3$ è $0$. Quindi la dimensione è $9$.
:::

::: solution exr:qcoh-cross-support
I due supporti sono tutti e due l'unione dei due assi. L'annullatore di $M$ è $(xy)$. L'annullatore di $N$ è $(x) \cap (y) = (xy)$. Il rango di $\widetilde{M}$ è $1$ sugli assi e $0$ altrove. Il rango di $\widetilde{N}$ è $2$ nell'origine, $1$ negli altri punti degli assi e $0$ altrove. Quindi i fasci non sono isomorfi, benché i supporti e gli annullatori coincidano.
:::

::: solution exr:qcoh-pullback-z12
Per la parte 3 della @prop:qcoh-tilde-rules calcoliamo $B \otimes_{\mathbb{Z}} \mathbb{Z}/12 = B/12B$. I risultati sono $\mathbb{F}_2$, $\mathbb{Z}/4$, $\mathbb{Z}[1/2]/12 = \mathbb{Z}/3$ e $0$.
:::

::: solution exr:qcoh-zero-fibres
1. Se $\widetilde{M} = 0$, allora tutte le fibre sono $0$. Viceversa, le spighe $M_{\mathfrak{p}}$ sono finitamente generate, e $M_{\mathfrak{p}}/\mathfrak{p}M_{\mathfrak{p}} = 0$. Per il lemma di Nakayama $M_{\mathfrak{p}} = 0$ per ogni $\mathfrak{p}$. Quindi $\widetilde{M} = 0$.
2. Ogni elemento di $\mathbb{Q}/\mathbb{Z}$ è annullato da un intero positivo, quindi $\mathbb{Q}/\mathbb{Z} \otimes \mathbb{Q} = 0$. La moltiplicazione per un primo $p$ su $\mathbb{Q}/\mathbb{Z}$ è suriettiva. Quindi $\mathbb{Q}/\mathbb{Z} \otimes \mathbb{F}_p = (\mathbb{Q}/\mathbb{Z})/p(\mathbb{Q}/\mathbb{Z}) = 0$. Il modulo non è $0$, quindi la parte 1 non vale per i moduli che non sono finitamente generati.
:::

::: solution exr:qcoh-twists
1. Il prodotto fornisce un morfismo $\mathcal{O}(e - d) \otimes \mathcal{O}(d) \to \mathcal{O}(e)$ (@prop:qcoh-twist). Quindi una sezione $s$ di $\mathcal{O}(e - d)$ su un aperto fornisce il morfismo $u \mapsto su$. Su $U_i$ un morfismo $\mathcal{O}(d) \to \mathcal{O}(e)$ manda la base $x_i^d$ in $ax_i^e$ per una funzione $a$. Questa è la moltiplicazione per $ax_i^{e - d}$. Quindi l'applicazione $\mathcal{O}(e - d) \to \mathcal{H}om(\mathcal{O}(d), \mathcal{O}(e))$ è un isomorfismo su ogni $U_i$.
2. Sia $\mathcal{O}(d) \cong \mathcal{O}(e)$ con $d > e$. Fai il prodotto tensoriale con $\mathcal{O}(-d)$: ottieni $\mathcal{O} \cong \mathcal{O}(e - d)$. Il primo membro ha le sezioni $A \ne 0$. Il secondo membro ha solo la sezione $0$, perché $e - d < 0$ e $n \ge 1$. Questa è una contraddizione.
3. Per $d, e \ge 0$ è suriettiva: ogni monomio di grado $d + e$ è un prodotto di un monomio di grado $d$ e uno di grado $e$. Se $d < 0$ oppure $e < 0$, allora il primo membro è $0$. Quindi l'applicazione è suriettiva esattamente quando $\Gamma(\mathcal{O}(d + e)) = 0$, cioè quando $d + e < 0$. In sintesi, è suriettiva quando $d, e \ge 0$ oppure $d + e < 0$.
:::

::: solution exr:qcoh-square-map
1. Il morfismo appartiene a $k[t] \to k[x]$ con $t \mapsto x^2$. Per la parte 3 della @prop:qcoh-tilde-rules $f_\ast\mathcal{O}$ è il fascio del $k[t]$-modulo $k[x]$. Ogni polinomio è $a(x^2) + b(x^2)x$ per un'unica coppia $a, b$. Quindi $1, x$ è una base. Poiché $x \cdot 1 = x$ e $x \cdot x = t$, la matrice è
   $$ \begin{pmatrix} 0 & t \\ 1 & 0 \end{pmatrix} . $$
2. Il fascio a grattacielo in $x = 0$ è il fascio di $k[x]/(x)$. Come $k[t]$-modulo è $k[t]/(t)$, il fascio a grattacielo in $t = 0$. Per $x = 1$ ottieni $k[t]/(t - 1)$, il fascio a grattacielo in $t = 1$.
3. Il fascio $\mathcal{F}$ appartiene a un modulo finitamente generato $N$ su $k[x]$ (@prop:qcoh-finite-type). Le sue localizzazioni sono libere, quindi $N$ non ha torsione. Per il @cor:snf-torsion-free $N \cong k[x]^r$. Quindi $f_\ast\mathcal{F} \cong (f_\ast\mathcal{O})^r$ è libero di rango $2r$.
:::

::: solution exr:qcoh-extension-by-zero
1. Le applicazioni di restrizione di $\mathcal{O}_X$ rispettano gli ideali $\mathcal{J}(V)$, perché $V' \subseteq V \subseteq U$ implica $V' \subseteq U$. Quindi $\mathcal{J}$ è un prefascio di ideali. Sia $V = \bigcup V_i$ con $V_i$ non vuoti e sia $s \in \mathcal{O}_X(V)$ con restrizioni $s_i \in \mathcal{J}(V_i)$. Dobbiamo mostrare che $s \in \mathcal{J}(V)$. Se $V \subseteq U$, questo vale per definizione. Altrimenti qualche $V_i$ non è contenuto in $U$, quindi $s_i = 0$. La retta è integra, quindi $s = 0$. Perciò $\mathcal{J}$ è un sottofascio. La spiga in $x \in U$ è $\mathcal{O}_{X, x}$. Un punto $x \notin U$ non ha intorno contenuto in $U$, quindi la spiga è $0$.
2. Lo spazio $X$ è affine e $\mathcal{J}(X) = 0$ perché $X \not\subseteq U$. Se $\mathcal{J}$ fosse quasicoerente, sarebbe $0$ per il @thm:qcoh-affine. Ma le sue spighe su $U$ non sono $0$.
3. Per $V \subseteq U$ si ha $V \cap Z = \varnothing$, quindi $\mathcal{I}_Z(V) = \mathcal{O}_X(V) = \mathcal{J}(V)$. Per gli altri $V$ si ha $\mathcal{J}(V) = 0$.
:::

::: solution exr:qcoh-onto-iso
1. Questo si può verificare sugli aperti affini $V = \operatorname{Spec} A$ sui quali entrambi i fasci sono liberi. Lì $\varphi$ è una matrice quadrata $P$ su $A$ con $r$ righe. L'applicazione $A^r \to A^r$ è suriettiva (@cor:qcoh-sections-exact). Scegli le controimmagini dei vettori della base. Sono le colonne di una matrice $Q$ con $PQ = 1$. Quindi $\det P \cdot \det Q = 1$, il determinante di $P$ è un elemento invertibile e $P$ è invertibile.
2. La moltiplicazione per $2$ su $\mathcal{O}$ in $\operatorname{Spec}\mathbb{Z}$ è iniettiva ma non suriettiva. Per il rango infinito prendi lo spostamento su $\mathcal{O}^{(\mathbb{N})}$ su uno schema non vuoto, $(a_0, a_1, a_2, \dots) \mapsto (a_1, a_2, \dots)$. È suriettivo e il suo nucleo è $\mathcal{O}$.
:::

::: solution exr:qcoh-lean
Mathlib possiede il funtore `tilde.functor R` dai moduli su $R$ ai fasci di moduli su $\operatorname{Spec} R$, ed è additivo. Un funtore additivo conserva le somme dirette finite, e la riga con `have` dà questo per due oggetti. Poi `Functor.mapBiprod` è l'isomorfismo per la somma diretta `M ⊞ N`.

```lean
import Mathlib.AlgebraicGeometry.Modules.Tilde

open CategoryTheory AlgebraicGeometry Limits

universe u

noncomputable example (R : CommRingCat.{u}) (M N : ModuleCat.{u} R) :
    (tilde.functor R).obj (M ⊞ N) ≅
      (tilde.functor R).obj M ⊞ (tilde.functor R).obj N :=
  have := preservesBinaryBiproducts_of_preservesBiproducts (tilde.functor R)
  (tilde.functor R).mapBiprod M N
```

Su carta: su $D(f)$ le sezioni sono $(M \oplus N)_f = M_f \oplus N_f$, e questo isomorfismo rispetta le applicazioni di restrizione.
:::

::: solution exr:qcoh-random-strata
1. Fissa un punto $v = (x, y)$. L'applicazione $(a, b, c) \mapsto a + bx + cy$ da $\mathbb{F}_p^3$ a $\mathbb{F}_p$ è lineare e suriettiva. Quindi ogni valore è assunto $p^2$ volte. Se $\Phi$ percorre tutte le matrici, allora $\Phi(v)$ percorre tutte le $p^{mn}$ matrici su $\mathbb{F}_p$, ciascuna lo stesso numero di volte. Quindi la frazione delle $\Phi$ di rango $n - r$ in $v$ è $N_{n - r}/p^{mn}$. La somma sui $p^2$ punti dà l'enunciato. I punti non sono indipendenti, ma la media di una somma è la somma delle medie.
2. C'è una sola matrice di rango $0$. Una matrice invertibile ha una prima colonna diversa da $0$ e una seconda colonna che non è multiplo della prima. Quindi $N_2 = (p^2 - 1)(p^2 - p)$ e $N_1 = p^4 - 1 - N_2 = (p^2 - 1)(p + 1)$. Le medie per i ranghi $0, 1, 2$ sono $N_2/p^2$, $N_1/p^2$ e $1/p^2$:

| $p$ | rango $0$ | rango $1$ | rango $2$ |
   | --- | --- | --- | --- |
   | $3$ | $5.333$ | $3.556$ | $0.111$ |
   | $5$ | $19.200$ | $5.760$ | $0.040$ |
   | $7$ | $41.143$ | $7.837$ | $0.020$ |

3. La funzione `TestRandom` in `examples/G13/modules` fa questo con la funzione `Strata`. Un'esecuzione con un seme fisso ha prodotto queste medie:

| $p$ | rango $0$ | rango $1$ | rango $2$ |
| --- | --- | --- | --- |
| $3$ | $5.346$ | $3.534$ | $0.121$ |
| $5$ | $19.241$ | $5.715$ | $0.044$ |
| $7$ | $41.167$ | $7.811$ | $0.022$ |

Sono tutte vicine alle medie della parte 2.
:::

::: solution exr:qcoh-hom
1. L'affermazione è locale. Sia quindi $\mathcal{O}_X^m \to \mathcal{O}_X^n \to \mathcal{F} \to 0$ esatta. Un morfismo da $\mathcal{F}$ a $\mathcal{G}$ su un aperto è un morfismo da $\mathcal{O}^n$ la cui composizione con $\mathcal{O}^m \to \mathcal{O}^n$ è $0$. Un morfismo $\mathcal{O}^n \to \mathcal{G}$ è una famiglia di $n$ sezioni. Quindi
   $$ 0 \to \mathcal{H}om(\mathcal{F}, \mathcal{G}) \to \mathcal{G}^n \to \mathcal{G}^m $$
   è esatta. Il nucleo di un morfismo di fasci quasicoerenti è quasicoerente (@prop:qcoh-operations).
2. Su uno schema localmente noetheriano un fascio coerente è di presentazione finita. Per la parte 1 il fascio è localmente un sottofascio quasicoerente del fascio coerente $\mathcal{G}^n$. Quindi è coerente.
3. Un morfismo $\mathcal{O}^{(\mathbb{N})} \to \mathcal{O}$ su $D(f)$ è una successione di elementi di $\mathbb{Z}[1/f]$. Quindi le sezioni su $X$ sono $P = \prod_{\mathbb{N}}\mathbb{Z}$, e le sezioni su $D(2)$ sono $\prod_{\mathbb{N}}\mathbb{Z}[1/2]$. La successione $(1/2^n)_n$ non sta in $P[1/2]$, perché nessuna potenza di $2$ elimina tutti i denominatori. Per la parte 3 del @thm:qcoh-affine il fascio non è quasicoerente.
:::

::: solution exr:qcoh-projection-formula
1. L'identità di $f_\ast\mathcal{F}$ dà un morfismo $f^\ast f_\ast\mathcal{F} \to \mathcal{F}$ (@prop:qcoh-adjunction). Abbiamo quindi
   $$ f^\ast(f_\ast\mathcal{F} \otimes \mathcal{E}) \cong f^\ast f_\ast\mathcal{F} \otimes f^\ast\mathcal{E} \to \mathcal{F} \otimes f^\ast\mathcal{E} , $$
   e l'aggiunzione fornisce il morfismo. Manda $s \otimes e$ in $s \otimes f^\ast e$. Per vedere che è un isomorfismo possiamo sostituire $Y$ con un aperto su cui $\mathcal{E}$ è libero, e $X$ con la sua controimmagine. Entrambi i membri commutano con somme dirette finite in $\mathcal{E}$. Quindi possiamo prendere $\mathcal{E} = \mathcal{O}_Y$ e allora il morfismo è l'identità di $f_\ast\mathcal{F}$.
2. Sia $\mathcal{F} = \mathcal{O}$. Abbiamo $f_\ast\mathcal{O} = \mathcal{O}$, poiché le funzioni su $\mathbb{P}^n_{A_g}$ sono $A_g$ per ogni $g \in A$ (@prop:schm-projective-functions). Quindi $f_\ast f^\ast\widetilde{P} \cong \widetilde{P}$ e le sezioni sono $P$.
3. Qui $j_\ast\mathcal{O}_U = \mathcal{O}$ (domanda 4 della @sec:qcoh-ideals). Quindi il primo membro è $\kappa(0) \ne 0$. La restrizione di $\kappa(0)$ a $U$ è $0$. Quindi il secondo membro è $0$. Il fascio $\kappa(0)$ non è localmente libero.
:::

::: solution exr:qcoh-infinite-union
1. Su $D(f)$ le sezioni di $f_\ast\mathcal{O}_X$ sono $\prod_n \mathbb{Z}[1/f]$. Come nella soluzione dell'@exr:qcoh-hom, la successione $(1/2^n)_n$ su $D(2)$ non appartiene a $\left(\prod_n \mathbb{Z}\right)[1/2]$. Quindi il fascio non è quasicoerente.
2. Il morfismo non è quasicompatto, poiché la controimmagine $X$ dello schema affine $\operatorname{Spec}\mathbb{Z}$ è un'unione disgiunta infinita di aperti non vuoti. È quasiseparato: per aperti affini $V, W \subseteq X$ ciascuno di $V \cap X_n$ e $W \cap X_n$ è affine, solo un numero finito di essi è non vuoto, e l'intersezione di aperti affini di $\operatorname{Spec}\mathbb{Z}$ è affine.
3. Sì. Le sezioni su $\operatorname{Spec}\mathbb{Z}$ sono $M = \prod_n \mathbb{Z}/2$. Per $f$ pari e $f \neq 0$ le sezioni su $D(f)$ sono $0$, e anche $M_f = 0$. Per $f$ dispari entrambi sono $M$, perché $f$ agisce come identità su $\mathbb{Z}/2$. Per $f = 0$ entrambi sono $0$. Quindi la condizione del @thm:qcoh-affine è soddisfatta per gli insiemi $D(f)$, e il fascio è $\widetilde{M}$. Quindi l'ipotesi del @thm:qcoh-direct-image non è necessaria per ogni singolo fascio.
:::

::: solution exr:qcoh-large-degrees
1. Tutti i gradi in $S$ sono almeno $0$. Quindi $S_cM_d \subseteq M_{c + d} \subseteq M_{\ge e}$ per $d \ge e$. Il funtore verso i fasci è esatto, quindi il fascio di $M_{\ge e}$ è un sottomodulo di $\widetilde{M}$. Su $U_i$ una sezione $m/x_i^d$ con $m \in M_d$ è anche $x_i^rm/x_i^{d + r}$, e $x_i^rm \in M_{\ge e}$ quando $d + r \ge e$. Quindi entrambe hanno le stesse sezioni su $U_i$.
2. Se $M_d = 0$ per $d \ge e$, allora $M_{\ge e} = 0$, e $\widetilde{M} = 0$ per la parte 1. Viceversa, supponi $\widetilde{M} = 0$, quindi $M_{(x_i)} = 0$ per ogni $i$. La componente di grado $d$ di $M_{x_i}$ è $x_i^dM_{(x_i)}$, quindi $M_{x_i} = 0$. Siano $m_1, \dots, m_q$ generatori omogenei di $M$ dei gradi $d_1, \dots, d_q$. Esiste un $r \ge 1$ tale che $x_i^rm_l = 0$ per ogni $i$ e $l$. Ogni elemento di $M_d$ è una combinazione su $A$ di prodotti $x^am_l$ con $|a| = d - d_l$. Se $d - d_l > (n + 1)(r - 1)$, allora qualche esponente in $a$ è almeno $r$, e il prodotto è $0$. Quindi $M_d = 0$ per ogni $d$ sufficientemente grande.
3. Gli ideali $(x_0)$ e $(x_0^2, x_0x_1)$ coincidono in tutti i gradi $d \ge 2$, e differiscono in grado $1$. Entrambi danno il punto $(0 : 1)$. Per la seconda affermazione sia $M = \bigoplus_{e \ge 0} S/(x_0, \dots, x_n)$, dove la somma con numero $e$ è posta in grado $e$. Ogni $x_i$ annulla $M$, quindi $\widetilde{M} = 0$. Ma $M_d = A$ per ogni $d \ge 0$, e questo non è $0$ quando $A \ne 0$.
:::

::: solution exr:qcoh-many-extensions
1. Sia $\mathfrak{m} = (x, y)$. Per ogni $n \ge 0$ il fascio dell'ideale $\mathfrak{m}^n$ è coerente. Su $D(x)$ e su $D(y)$ l'ideale contiene un elemento invertibile, quindi la restrizione a $U$ è $\mathcal{O}_U$. La fibra nell'origine è $\mathfrak{m}^n/\mathfrak{m}^{n + 1}$, con base data dagli $n + 1$ monomi di grado $n$. Quindi i ranghi nell'origine sono diversi, e questi fasci sono a due a due non isomorfi.
2. L'aggiunzione fornisce un morfismo $\mathcal{E} \to j_\ast(\mathcal{E}|_U)$. Che questo sia un isomorfismo è una condizione locale su $X$, quindi possiamo restringerci a un insieme $D(f)$ su cui $\mathcal{E}$ è libero. Per somme dirette finite è sufficiente il caso $\mathcal{E} = \mathcal{O}$. Allora l'affermazione è $\mathcal{O}(D(f) \cap U) = A_f$ con $A = k[x, y]$. L'insieme $D(f) \cap U$ è $D(fx) \cup D(fy)$. Quindi le sezioni sono $A_{fx} \cap A_{fy}$ nel campo $k(x, y)$. Sia $a/x^n = b/y^m$ con $a, b \in A_f$. Allora $y^ma = x^nb$ nell'anello a fattorizzazione unica $A_f$. In esso $x$ è primo o invertibile, e non divide $y$ se è primo. Quindi $x^n$ divide $a$, e l'elemento appartiene ad $A_f$.

Se $\mathcal{E}$ e $\mathcal{E}'$ sono due estensioni di uno stesso fascio $\mathcal{G}$ su $U$, localmente libere di rango finito, allora sono tutte e due isomorfe a $j_\ast\mathcal{G}$.
:::

::: hint exr:qcoh-curve-splitting
Per la parte 3 costruisci un morfismo $\mathcal{F} \to i_{z\ast}T_z$ a partire da un'applicazione lineare tra le spighe in $z$. Gli anelli locali nei punti chiusi sono anelli di valutazione discreta, e lì la parte di torsione si stacca come addendo diretto.
:::

::: solution exr:qcoh-curve-splitting
Un punto chiuso $z$ non è il punto generico $\eta$. Quindi $\mathcal{O}_{X, z}$ è un dominio noetheriano integralmente chiuso, la cui dimensione è $1$. Per il @thm:dede-dvr è un anello di valutazione discreta, e quindi è un dominio a ideali principali.

1. Sia $U = \operatorname{Spec} A$ e $M = \Gamma(U, \mathcal{F})$. Un elemento $m \in M$ è di torsione se $am = 0$ per qualche $a \ne 0$ in $A$. Gli elementi di torsione formano un sottomodulo $M'$. Per $f \ne 0$ si ha $(M_f)' = (M')_f$: se $a/f^i$ annulla $m/f^j$ e $a \ne 0$, allora $f^lam = 0$ per qualche $l$, quindi $m \in M'$. Sia $\mathcal{T}(V)$ l'insieme delle sezioni di $\mathcal{F}$ su $V$ con germe $0$ in $\eta$, per $V$ aperto e non vuoto. Questo è un sottofascio e su un aperto affine $U$ coincide con il sottomodulo di torsione. Quindi $\mathcal{T}$ è quasicoerente per la parte 3 del @thm:qcoh-affine. È coerente, poiché $X$ è noetheriano. Allo stesso modo $\mathcal{T}_x$ è la torsione di $\mathcal{F}_x$ per ogni punto $x$. Quindi le spighe di $\mathcal{F}/\mathcal{T}$ sono finitamente generate e prive di torsione. In $\eta$ la spiga è uno spazio vettoriale, e in $z$ è un modulo sopra un dominio a ideali principali, quindi è libero per il @cor:snf-torsion-free. Per la @prop:qcoh-free-modules $\mathcal{F}/\mathcal{T}$ è localmente libero.
2. Si ha $\mathcal{T}_\eta = 0$. Quindi il supporto di $\mathcal{T}$ è un chiuso che non contiene $\eta$ (@thm:qcoh-semicontinuous). Ha un numero finito di componenti irriducibili e poiché $\dim X = 1$ ciascuna di esse è un punto chiuso. Siano $z_1, \dots, z_q$ questi punti. Le applicazioni che passano ai germi danno un morfismo da $\mathcal{T}$ alla somma diretta degli $i_{z_l\ast}T_{z_l}$. La spiga del fascio a grattacielo in $z_l$ è $T_{z_l}$ in $z_l$ e $0$ altrove, perché $z_l$ è chiuso. Quindi il morfismo è un isomorfismo su tutte le spighe.
3. Per il @cor:snf-torsion-split esiste un'applicazione lineare $r_z : \mathcal{F}_z \to T_z$ che è l'identità su $T_z$. Per ogni aperto $V$ che contiene $z$ l'applicazione $s \mapsto r_z(s_z)$ dà un morfismo $\mathcal{F} \to i_{z\ast}T_z$. La somma su $z_1, \dots, z_q$ è un morfismo $r : \mathcal{F} \to \mathcal{T}$ per la parte 2. È l'identità su $\mathcal{T}$, poiché lo è sulle spighe. Quindi $\mathcal{F} = \mathcal{T} \oplus \ker r$, e $\ker r \cong \mathcal{F}/\mathcal{T}$.
4. Sia $A = k[t^2, t^3]$ e $\mathfrak{m} = (t^2, t^3)$. Il fascio di $\mathfrak{m}$ non ha torsione. Nel punto generico ha rango $1$. La fibra nel punto di $\mathfrak{m}$ è $\mathfrak{m}/\mathfrak{m}^2$, con $\mathfrak{m}^2 = (t^4, t^5, t^6)$. Quindi il rango lì è $2$ e il fascio non è localmente libero.
:::

::: hint exr:qcoh-line-bundles-sum
Nella parte 4 supponi una relazione $\sum c_i s^{d_i}e_i \in sM_1$. Scegli $l$ con $c_l \ne 0$ e $d_l$ il più grande possibile, e sostituisci $e_l$ con $\sum c_i t^{d_l - d_i}e_i$.
:::

::: solution exr:qcoh-line-bundles-sum
1. L'anello $\Gamma(U_0, \mathcal{O}) = k[t]$ è un dominio a ideali principali. Il modulo $M_0$ è finitamente generato (@prop:qcoh-finite-type) e le sue localizzazioni sono libere di rango $r$. Quindi non ha torsione e per il @cor:snf-torsion-free è libero. Lo stesso vale per $M_1$ su $k[s]$. Inoltre $L = M_0[1/t] = M_1[1/s]$ è libero di rango $r$ su $R = k[t, 1/t]$.
2. Poiché $e \in M_1[1/s]$, si ha $s^de \in M_1$ per ogni $d$ sufficientemente grande. Se $s^de \in M_1$, allora anche $s^{d + 1}e \in M_1$. Sia $e$ con coordinate $u_1, \dots, u_r \in R$ in una base di $M_1$. Qualche $u_i$ non è $0$. Se $d$ è negativo e $|d|$ è grande, allora $s^du_i$ non sta in $k[s]$. Quindi esiste un minimo $d$.
3. Siano $g_1, \dots, g_r$ una base di $M_1$. Sia $C$ la matrice su $R$ che esprime $e_1, \dots, e_r$ in tale base. Entrambe le famiglie sono basi di $L$ su $R$. Quindi $\det C$ è un'unità di $R$, cioè $\det C = cs^{N}$ con $c \in k^\times$ e $N \in \mathbb{Z}$. Per un'altra base di $M_0$ il determinante cambia per un'unità di $k[t]$, cioè un elemento di $k^\times$. Quindi $N$ non dipende dalla base. Gli elementi $h_i = s^{d_i}e_i$ stanno in $M_1$ e la loro matrice ha elementi in $k[s]$ e determinante $cs^{N + \sum d_i}$. Quindi $\sum d_i \ge -N$ per ogni base. Un insieme non vuoto di interi limitato inferiormente ha un elemento minimo.
4. Supponi che $\sum c_ih_i \in sM_1$ con $c_i \in k$, non tutti $0$. Scegli $l$ con $c_l \ne 0$ tale che $d_l$ sia il più grande possibile tra i $d_i$ con $c_i \ne 0$. Sia
   $$ e_l' = \sum_{c_i \neq 0} c_i\,t^{d_l - d_i}\,e_i . $$
   Gli esponenti sono almeno $0$, quindi $e_l' \in M_0$. Il coefficiente di $e_l$ è $c_l \ne 0$. Quindi $e_l'$ e gli altri $e_i$ formano una base di $M_0$. Ma $s^{d_l}e_l' = \sum c_is^{d_i}e_i \in sM_1$, quindi $s^{d_l - 1}e_l' \in M_1$ e $\delta(e_l') < d_l$. La nuova base ha una somma minore, una contraddizione. Quindi gli $h_i$ sono indipendenti in $M_1/sM_1$, uno spazio vettoriale di dimensione $r$ su $k$. Quindi la matrice degli $h_i$ è invertibile in $s = 0$. Il suo determinante $cs^{N + \sum d_i}$ non è $0$ in $s = 0$, quindi $N + \sum d_i = 0$ e il determinante è la costante $c \ne 0$. Quindi $h_1, \dots, h_r$ è una base di $M_1$.
5. *Esistenza.* Su $U_0$ il fascio $\mathcal{E}$ ha base $e_i$, e su $U_1$ la base $s^{d_i}e_i = t^{-d_i}e_i$. Quindi è la somma diretta dei sottomoduli $\mathcal{L}_i$ generati da questi elementi. Il fascio $\mathcal{O}(m)$ ha base $x_0^m$ su $U_0$ e $x_1^m = t^mx_0^m$ su $U_1$. Quindi $\mathcal{L}_i \cong \mathcal{O}(-d_i)$ e $m_i = -d_i$.

*Unicità.* Per il @thm:qcoh-sections la dimensione di $\Gamma(\mathbb{P}^1_k, \mathcal{E}(j))$ è $h(j) = \sum_i \max(m_i + j + 1, 0)$. Per $g(u) = \max(u + 1, 0)$ il numero $g(u) - 2g(u - 1) + g(u - 2)$ vale $1$ per $u = 0$ e $0$ per tutti gli altri interi $u$. Quindi $h(j) - 2h(j - 1) + h(j - 2)$ è il numero degli $i$ tali che $m_i = -j$. Il fascio determina $h$, e $h$ determina gli $m_i$ a meno del loro ordine.
:::
