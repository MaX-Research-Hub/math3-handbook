---
title: Esercizi
source: content/G9-differential-topology/08-cobordism/exercises.md
source_hash: "adf176c5"
translator: agent
reviewed_by: ""
---

::: exercise exr:cobd-three-two {level=1}
Disegna una superficie compatta connessa orientata che sia un cobordismo orientato da tre circonferenze a due circonferenze. Qual è la sua caratteristica di Eulero? Quali numeri sono le caratteristiche di Eulero di tutti i cobordismi orientati connessi da tre circonferenze a due circonferenze?
:::

::: exercise exr:cobd-zero {level=1}
Sia $M$ un insieme di quattro punti con i segni $+, +, +, -$, e sia $M'$ un insieme di due punti con i segni $+, +$.

(a) Trova $[M]$ e $[M']$ in $\Omega_0 = \mathbb{Z}$.

(b) Un cobordismo orientato $W$ da $M$ a $M'$ senza componenti chiuse è unione di intervalli. Quanti di essi hanno tutti e due gli estremi in $M$, quanti vanno da $M$ a $M'$ e quanti hanno tutti e due gli estremi in $M'$?

(c) Ripeti per $M' = M$. Ora ci sono due risposte.
:::

::: exercise exr:cobd-sphere-two {level=1}
Sia $n \geq 1$. Trova due varietà compatte, connesse e orientate non diffeomorfe che abbiano tutte e due bordo $S^n$. Ne esistono infinite?
:::

::: exercise exr:cobd-sphere-signature {level=1}
Mostra in due modi che $\sigma(S^{4k}) = 0$ per $k \geq 1$: dalla definizione e dal @thm:cobd-signature. Ripeti per $S^{2k} \times S^{2k}$.
:::

::: exercise exr:cobd-one {level=2}
(a) Deduci $\mathfrak{N}_1 = 0$ e $\Omega_1 = 0$ dalla classificazione delle 1-varietà compatte.

(b) Trova tutti i cobordismi connessi da $S^1$ a $S^1$ a meno di diffeomorfismo. Usa la classificazione delle superfici chiuse. Quali di essi sono orientabili? Quale ha la caratteristica di Eulero massima?
:::

::: exercise exr:cobd-handlebody {level=2}
Sia $V_g$ la palla $D^3$ con $g$ manici orientabili di indice $1$. Mostra che $\partial V_g$ è connessa e orientabile con $\chi = 2 - 2g$. Concludi che ogni superficie chiusa orientata è bordo di una tale varietà.
:::

::: exercise exr:cobd-rp-odd {level=2}
(a) Sia $M$ una varietà chiusa con un diffeomorfismo $\tau$ senza punti fissi tale che $\tau \circ \tau = \mathrm{id}$. Mostra che $M$ è bordo.

(b) Trova un $\tau$ di questo tipo su $\mathbb{R}P^{2k-1}$. *Suggerimento:* lo spazio $\mathbb{R}^{2k}$ è $\mathbb{C}^k$.
:::

::: exercise exr:cobd-double {level=2}
Dimostra la prima affermazione della @prop:cobd-euler senza usare l'@eq:hndl-euler-boundary. Sia $M = \partial W$, sia $\dim M$ pari e usa il doppio di $W$ (@def:tubn-double).
:::

::: exercise exr:cobd-sum-signature {level=2}
(a) Mostra che $\sigma(M \mathbin{\#} N) = \sigma(M) + \sigma(N)$ per varietà chiuse, connesse e orientate di dimensione $4k$, $k \geq 1$.

(b) Sia $b \geq 0$ e $s$ un intero. Mostra che esiste una 4-varietà chiusa, connessa e orientata con $\dim H^2(M; \mathbb{R}) = b$ e $\sigma(M) = s$ esattamente quando $|s| \leq b$ e $s \equiv b$ modulo $2$.
:::

::: exercise exr:cobd-cp-signature {level=2}
Scrivi le matrici delle forme di $\mathbb{C}P^2 \times \mathbb{C}P^2$ e di $\mathbb{C}P^4$ su $H^4$, e trova tutte e due le segnature dalle matrici. Poi confronta con la parte 3 del @thm:cobd-signature. Quale conclusione su $\mathbb{C}P^2 \times \mathbb{C}P^2 \sqcup (-\mathbb{C}P^4)$ la segnatura permette, e quale non permette?
:::

::: exercise exr:cobd-cube {level=2}
Sia $f \colon S^2 \to S^2$ l'applicazione $z \mapsto z^3$ con $f(\infty) = \infty$.

(a) Trova l'insieme con framing $f^{-1}(1)$ per la base $b = (1, i)$ di $\mathbb{C} = T_1S^2$. Disegnalo.

(b) Ora fai percorrere una volta tutta la circonferenza al valore $w = e^{is}$, con $0 \leq s \leq 2\pi$, usando la base $(1, i)$ in ogni $w$. Questo dà un cobordismo con framing da $f^{-1}(1)$ a $f^{-1}(1)$. Descrivi le sue componenti. Come si muove il riferimento lungo di esse?
:::

::: exercise exr:cobd-sphere-bundle {level=3}
Sia $E \to B$ un fibrato vettoriale liscio di rango $r \geq 1$ su una varietà chiusa, con una lunghezza liscia sulle fibre. Sia $S(E)$ la varietà dei vettori di lunghezza $1$.

(a) Mostra che $S(E)$ è bordo.

(b) Deduci che il fibrato tangente unitario di ogni varietà chiusa è bordo. Quale 3-varietà si ottiene per $S^2$?

(c) Sia $M \to B$ un rivestimento doppio di una varietà chiusa. Trova un fibrato in linea $E$ con $M \cong S(E)$. Confronta la varietà della parte (a) con quella dell'@exr:cobd-rp-odd.
:::

::: exercise exr:cobd-points {level=3 source=milnor1965}
Sia $M$ una varietà chiusa, connessa, di dimensione $n \geq 2$. Considera le sottovarietà con framing di codimensione $n$, cioè insiemi finiti di punti con una base dello spazio tangente in ogni punto.

(a) Siano $x$ e $y$ dei punti e $c$ un cammino da $x$ a $y$. Mostra come una base in $x$ si muove lungo $c$ in una base in $y$, e che questo dà un cobordismo con framing tra i due punti con framing. A meno di cobordismo con framing il risultato dipende solo dall'orientazione della base.

(b) Mostra che due punti in una carta sono insieme un bordo se le loro basi hanno orientazioni opposte nella carta.

(c) Sia $M$ orientata. Deduci che le classi di cobordismo con framing sono $\mathbb{Z}$, con la somma dei segni. Quindi $\pi_n(S^n) = \mathbb{Z}$ con il grado.

(d) Sia $M$ non orientabile. Mostra che ci sono esattamente due classi.
:::

::: exercise exr:cobd-mapping-torus {level=3}
(a) Sia $M$ una varietà chiusa orientata. Mostra che $M \times S^1$ è il bordo orientato di una varietà compatta.

(b) Sia $F$ una varietà chiusa orientata di dimensione $4k - 1$, e sia $\varphi \colon F \to F$ un diffeomorfismo che conserva l'orientazione. Il *toro di applicazione* $T_\varphi$ è $[0, 1] \times F$ con $(1, x)$ incollato a $(0, \varphi(x))$. Mostra che $\sigma(T_\varphi) = 0$. *Suggerimento:* sia $L$ l'immagine dell'applicazione di bordo $\Delta \colon H^{2k-1}(F; \mathbb{R}) \to H^{2k}(T_\varphi; \mathbb{R})$, e usa il @lem:cobd-half.
:::

::: exercise exr:cobd-rp4 {level=3}
Per una varietà chiusa $M$ di dimensione $n$, sia $w_1(M) \in H^1(M; \mathbb{Z}/2)$ la classe il cui valore su un laccio è $1$ esattamente quando il laccio inverte l'orientazione.

(a) Mostra che il numero $\langle w_1(M)^n, [M] \rangle \in \mathbb{Z}/2$ è $0$ se $M$ è bordo. Quindi è un invariante di cobordismo.

(b) Puoi usare che $w_1(M \times N) = w_1(M) \times 1 + 1 \times w_1(N)$. Calcola il numero per $\mathbb{R}P^4$ e per $\mathbb{R}P^2 \times \mathbb{R}P^2$. Concludi che $\mathfrak{N}_4$ ha almeno quattro elementi.
:::

::: exercise exr:cobd-arf {level=4 source=pontryagin1959}
Questo esercizio mostra che $\pi_{n+2}(S^n) \cong \mathbb{Z}/2$ per $n \geq 4$. Sia $(S, v)$ una superficie chiusa con framing in $S^{n+2}$. Per un'unione finita $C$ di circonferenze incorporate e disgiunte in $S$, sia $\nu_C$ un campo normale di $C$ in $S$. Allora $(v, \nu_C)$ è un riferimento di $C$ in $S^{n+2}$. Sia $q(C) \in \mathbb{Z}/2$ il suo numero $\delta$ dell'@eq:cobd-delta.

(a) Mostra che $q(C) = 0$ se $C$ è il bordo di una regione compatta $F$ di $S$.

(b) Siano $C$ e $C'$ in posizione trasversale in $S$. Rendi liscio ogni incrocio in modo che le direzioni delle circonferenze siano compatibili. Mostra che il risultato $C''$ soddisfa $q(C'') = q(C) + q(C') + \#(C \cap C')$. Deduci che $q$ è una funzione su $H_1(S; \mathbb{Z}/2)$ con $q(x + y) = q(x) + q(y) + x \cdot y$.

(c) Sia $S$ connessa, e sia $C \subset S$ una circonferenza che non separa $S$, con $q(C) = 0$. Mostra che $S$ è cobordante con framing alla superficie che si ottiene con una chirurgia lungo $C$. Il suo genere diminuisce di $1$.

(d) Dimostra che ogni superficie con framing è cobordante con framing a $\emptyset$ o a un toro sul quale $q = 1$ per tutte e tre le classi non nulle. Quindi ci sono al più due elementi.

(e) Siano $e_1, f_1, \dots, e_g, f_g$ una base di $H_1(S; \mathbb{Z}/2)$ con $e_i \cdot f_i = 1$ e tutti gli altri prodotti nulli. L'*invariante di Arf* è $\sum_i q(e_i) q(f_i)$ [@arf1941]. Puoi usare che non dipende dalla base. Mostra che non cambia sotto un cobordismo con framing. *Suggerimento:* taglia il cobordismo in livelli.

(f) Prendi due circonferenze i cui riferimenti compiono un giro in più rispetto al riferimento $u_0$ del disco. Mostra che il loro prodotto è un toro con framing con invariante di Arf $1$.
:::

::: exercise exr:cobd-even {level=2 compute=true}
Parti da somme ortogonali di copie di $E_8$, $-E_8$ e $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, con almeno una copia dell'ultima forma. Cambia la base con 100 trasvezioni casuali (sostituisci il vettore di base $i$ con la sua somma o differenza con il vettore di base $j$). Il risultato è una forma con elementi interi, elementi diagonali pari e determinante $\pm 1$.

(a) Calcola la segnatura di 1000 forme di questo tipo dalle matrici con l'@alg:cobd-signature. Quali resti modulo $8$ compaiono?

(b) Ripeti per somme di $(1)$ e $(-1)$. Che cosa cambia?
:::

::: exercise exr:cobd-lean {level=2 lean=true}
Questo è il @lem:cobd-half in Lean. La forma è positiva su $P$ e negativa su $N$, e $V$ è la loro somma diretta. Il sottospazio $L$ è isotropo e ha metà della dimensione. Mostra che $P$ e $N$ hanno la stessa dimensione. Dove viene usata la simmetria della forma?

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.LinearAlgebra.BilinearForm.Basic
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

open Module

theorem half_isotropic {V : Type*} [AddCommGroup V] [Module ℝ V]
    [FiniteDimensional ℝ V] (B : LinearMap.BilinForm ℝ V)
    (L P N : Submodule ℝ V) (hL : ∀ x ∈ L, ∀ y ∈ L, B x y = 0)
    (hdim : 2 * finrank ℝ L = finrank ℝ V)
    (hP : ∀ x ∈ P, x ≠ 0 → 0 < B x x) (hN : ∀ x ∈ N, x ≠ 0 → B x x < 0)
    (h : IsCompl P N) : finrank ℝ P = finrank ℝ N := by
  sorry
```
:::

## Approfondimenti

- Due persone classificano le superfici chiuse. Una usa i diffeomorfismi, l'altra usa il cobordismo. Che cosa apprende ognuna di esse, e quale elenco è più facile da usare?
- L'insieme vuoto è una varietà di ogni dimensione qui. Quali affermazioni del capitolo sarebbero più difficili da enunciare senza di esso?
- La segnatura è definita per una sola varietà, senza alcuna $W$. Perché sa qualcosa su tutte le $W$ compatte con bordo $M$?

*Progetto.* Scegli una circonferenza banale fatta con una striscia lunga di carta o di una cintura, e segna un orlo come curva spostata $U^+$. Dai alla striscia $0$, $1$, $2$ e $4$ mezzi giri prima di chiuderla. Per quali numeri di mezzi giri l'orlo definisce un riferimento? Calcola il numero di allacciamento dei due orli da un diagramma, e confrontalo con la parte 1 del @thm:cobd-hopf-classes. Poi prova con la cintura: fissa un'estremità, fai due giri completi e scioglili facendo muovere l'altra estremità intorno senza ruotarla. Funziona anche con un giro completo? Quale affermazione del capitolo questo mostra?
