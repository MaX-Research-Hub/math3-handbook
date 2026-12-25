---
title: Esercizi
source: content/F6-category-theory/02-functors/exercises.md
source_hash: "ad3fba72"
translator: agent
reviewed_by: ""
---

::: exercise exr:fnt-forget-faithful {level=1}
Dimostra che il funtore dimenticante $U \colon \mathsf{Grp} \to \mathsf{Set}$ è fedele e non pieno. È iniettivo sugli oggetti, cioè possono due gruppi diversi avere lo stesso insieme sottostante?
:::

::: exercise exr:fnt-monotone {level=1}
Siano $P$ e $Q$ insiemi parzialmente ordinati, visti come categorie. Dimostra che un funtore $P \to Q$ è la stessa cosa di un'applicazione monotona $P \to Q$. Quali applicazioni monotone sono funtori pieni?
:::

::: exercise exr:fnt-mod-two {level=1}
Per un gruppo abeliano $A$, sia $2A = \{2a : a \in A\}$. Dimostra che $A \mapsto A/2A$ è un funtore $\mathsf{Ab} \to \mathsf{Ab}$: di' che cosa fa a un omomorfismo e verifica le leggi. Che cosa fa a $\mathbb{Z}$, $\mathbb{Z}/6$ e $\mathbb{Z}/2 \times \mathbb{Z}/4$?
:::

::: exercise exr:fnt-identity-constant {level=1}
Siano $\mathcal{C}$ e $\mathcal{D}$ categorie e $D$ un oggetto di $\mathcal{D}$. Verifica le leggi di un funtore per il funtore identità $1_{\mathcal{C}}$ e per il funtore costante di valore $D$. Quando il funtore costante è fedele?
:::

::: exercise exr:fnt-split-mono {level=2}
Sia $F \colon \mathcal{C} \to \mathcal{D}$ un funtore e $m$ un monomorfismo scisso di $\mathcal{C}$ (@def:cat-split). Dimostra che $F(m)$ è un monomorfismo scisso. Poi dimostra che un funtore pieno e fedele riflette gli isomorfismi: se $F(f)$ è un isomorfismo, allora $f$ lo è.
:::

::: exercise exr:fnt-pi0 {level=2}
Dimostra in dettaglio che $\pi_0 \colon \mathsf{Top} \to \mathsf{Set}$ è un funtore: verifica che $\pi_0(f)$ è ben definito e verifica le due leggi. Poi usa $\pi_0$ per dimostrare che $\mathbb{R}^2$ e $\mathbb{R}^2 \setminus L$, per una retta $L$, non sono omeomorfi.
:::

::: exercise exr:fnt-discrete {level=2}
Sia $\mathcal{I}$ una categoria discreta e $F, G \colon \mathcal{I} \to \mathcal{D}$ due funtori. Dimostra che ogni famiglia di morfismi $\alpha_i \colon F(i) \to G(i)$ è una trasformazione naturale. Poi sia $\mathcal{I}$ una categoria con due oggetti e $\mathcal{D} = \mathsf{Set}$, e conta le trasformazioni naturali da $F$ a $G$ quando $F$ assume i valori $\{0, 1\}$, $\{0\}$ e $G$ i valori $\{0, 1, 2\}$, $\{0, 1\}$.
:::

::: exercise exr:fnt-singleton {level=2}
Dimostra che le applicazioni singoletto $\eta_X \colon X \to \mathcal{P}(X)$ sono naturali da $1_{\mathsf{Set}}$ al funtore delle parti covariante. Poi dimostra che non esiste una trasformazione naturale in direzione opposta, da $\mathcal{P}$ a $1_{\mathsf{Set}}$. (Guarda l'insieme vuoto.)
:::

::: exercise exr:fnt-ab-full {level=2}
Dimostra che l'inclusione $\mathsf{Ab} \to \mathsf{Grp}$ è piena e fedele. Il funtore dimenticante $\mathsf{CRing} \to \mathsf{Ring}$ è pieno? Il funtore dimenticante $\mathsf{Ring} \to \mathsf{Ab}$ è pieno?
:::

::: exercise exr:fnt-count-nats {level=2 compute=true}
Sia $F \colon \mathsf{2} \to \mathsf{FinSet}$ che manda $0$ in $\{0, 1, 2\}$, $1$ in $\{0, 1\}$ e la freccia $0 \to 1$ nell'applicazione $u$ con $u(0) = u(1) = 0$ e $u(2) = 1$. Sia $G$ che manda $0$ e $1$ in $\{0, 1\}$ e la freccia nell'identità.

1. Elenca le trasformazioni naturali da $F$ a $G$. Una trasformazione naturale è una coppia di applicazioni $a_0$, $a_1$ con $G(u) \circ a_0 = a_1 \circ u$.
2. Conta a mano le trasformazioni naturali da $F$ a $F$, ordinandole per $a_1$.
3. Verifica entrambe le risposte con la funzione `SetNats` del pacchetto `functors`.
:::

::: exercise exr:fnt-lean-iso {level=2 lean=true}
In Mathlib un funtore `F : C ⥤ D` agisce su un morfismo `f` come `F.map f`, e le leggi sono `F.map_id` e `F.map_comp`. Dimostra una metà della @prop:fnt-preserves-iso:

```lean
import Mathlib.CategoryTheory.Iso
open CategoryTheory

example {C D : Type*} [Category C] [Category D] (F : C ⥤ D) {X Y : C} (f : X ⟶ Y) [IsIso f] :
    F.map f ≫ F.map (inv f) = 𝟙 (F.obj X) := by
  sorry
```

Poi enuncia e dimostra l'altra metà, con `F.map (inv f) ≫ F.map f`. Mathlib ha l'intera proposizione come `Functor.map_isIso`.
:::

::: lean exr:fnt-lean-iso
:::

::: exercise exr:fnt-no-dual-fields {level=3}
Sia $K$ un campo con più di $3$ elementi. Dimostra il @thm:fnt-no-natural-dual su $K$ al posto di $\mathbb{Q}$: dimostra che esiste $c \in K$ con $c \neq 0$ e $c^2 \neq 1$, e usa l'applicazione $x \mapsto cx$ di $K$. Dove nella dimostrazione si usa la cardinalità di $K$?
:::

::: exercise exr:fnt-mono-components {level=3}
Sia $\alpha \colon F \Rightarrow G$ un morfismo di $[\mathcal{C}, \mathcal{D}]$ tale che ogni componente $\alpha_X$ sia un monomorfismo di $\mathcal{D}$. Dimostra che $\alpha$ è un monomorfismo di $[\mathcal{C}, \mathcal{D}]$. Poi enuncia e dimostra l'enunciato duale per gli epimorfismi.
:::

::: exercise exr:fnt-whiskering {level=3}
Sia $\alpha \colon F \Rightarrow G$ con $F, G \colon \mathcal{C} \to \mathcal{D}$, e $\beta \colon H \Rightarrow K$ con $H, K \colon \mathcal{D} \to \mathcal{E}$.

1. Dimostra che $\beta \ast \alpha = K\alpha \circ \beta F = \beta G \circ H\alpha$.
2. Dimostra che $\beta \ast \alpha$ è naturale.
3. Deduci il @thm:fnt-interchange dal punto 1 e dalla naturalità di $\delta$, scrivendo entrambi i membri con i whiskering.
:::

::: exercise exr:fnt-transpose-inverse {level=3}
Sia $n \ge 1$ e considera il funtore $\mathrm{GL}_n \colon \mathsf{CRing} \to \mathsf{Grp}$.

1. Dimostra la @prop:fnt-determinant per $n = 2$ calcolando con gli elementi.
2. Dimostra che le applicazioni $A \mapsto (A^{\mathsf T})^{-1}$ formano un isomorfismo naturale da $\mathrm{GL}_n$ a sé stesso.
3. Dimostra che le applicazioni $A \mapsto A^{\mathsf T}$ non sono omomorfismi di gruppi quando $n \ge 2$ e $R \neq 0$, quindi non sono le componenti di una trasformazione naturale da $\mathrm{GL}_n$ a sé stesso.
:::

::: exercise exr:fnt-identity-nats {level=3}
1. Sia $n \in \mathbb{Z}$. Dimostra che le applicazioni $a \mapsto na$ formano una trasformazione naturale dal funtore identità di $\mathsf{Ab}$ a sé stesso.
2. Dimostra che ogni trasformazione naturale $\alpha$ dal funtore identità di $\mathsf{Ab}$ a sé stesso è di questa forma, con $n = \alpha_{\mathbb{Z}}(1)$. (Usa l'omomorfismo $\mathbb{Z} \to A$ che manda $1$ in $a$.)
3. Dimostra che in $\mathsf{Grp}$ lo stesso ragionamento lascia solo le applicazioni $g \mapsto g^n$. Dimostra che $g \mapsto g^n$ è un omomorfismo di ogni gruppo solo per $n = 0$ e $n = 1$. (Confronta $(ab)^n$ e $a^n b^n$ nel gruppo libero su $a$ e $b$.) Per quali $n$ è un omomorfismo di $S_3$?
:::

::: exercise exr:fnt-character-dual {level=4 source=eilenbergmaclane1945}
Tra i primi esempi di isomorfismi naturali di Eilenberg e Mac Lane ce ne sono per i gruppi, con il gruppo dei caratteri al posto dello spazio duale [@eilenbergmaclane1945]. Per un gruppo abeliano finito $A$, sia $\widehat{A} = \operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z})$, un gruppo abeliano rispetto alla somma puntuale.

1. Dimostra che $A \mapsto \widehat{A}$ è un funtore contravariante dai gruppi abeliani finiti a sé stessi.
2. Dimostra che le applicazioni $A \to \widehat{\widehat{A}}$, $a \mapsto (\chi \mapsto \chi(a))$, formano una trasformazione naturale dal funtore identità. Dimostra che ciascuna è un isomorfismo, calcolando $\widehat{A}$ per un gruppo ciclico e usando A3, Capitolo 8.
3. Dimostra, come nel @thm:fnt-no-natural-dual, che nessuna famiglia di isomorfismi $A \to \widehat{A}$ è naturale rispetto agli isomorfismi dei gruppi abeliani finiti. (Usa $\mathbb{Z}/5$ e $x \mapsto 2x$.)
:::

::: exercise exr:fnt-center-category {level=4 source=maclane1998}
Il centro di una categoria $\mathcal{C}$ è la classe delle trasformazioni naturali da $1_{\mathcal{C}}$ a $1_{\mathcal{C}}$ [@maclane1998].

1. Dimostra che il centro è un monoide rispetto alla composizione verticale e che è commutativo. (Usa il @thm:fnt-interchange con tutti e quattro i funtori uguali a $1_{\mathcal{C}}$.)
2. Dimostra che il centro di $\mathsf{B}G$ è il centro del gruppo $G$.
3. Sia $R$ un anello commutativo. Dimostra che il centro di $\mathsf{Mod}_R$ è in biiezione con $R$, tramite la moltiplicazione per un elemento di $R$, come nell'@exr:fnt-identity-nats.
:::

## Parliamone

- Eilenberg e Mac Lane dissero di aver definito le categorie per definire i funtori, e i funtori per definire le trasformazioni naturali. Discuti con un amico se l'esempio del biduale del @thm:fnt-double-dual basterebbe a giustificare l'intera teoria.
- A2 ha detto che l'isomorfismo $V \to V^{*}$ «dipende dalla base». Il @thm:fnt-no-natural-dual dice che non è naturale. È lo stesso enunciato? Trova un caso in cui un'applicazione dipende da una scelta ma è pur sempre naturale.
- Insegna il funtore $\pi_0$ a qualcuno che conosce le componenti connesse per cammini ma non le categorie. Chiedi prima di dimostrare che la circonferenza e la retta non sono omeomorfe. Poi mostra come la @prop:fnt-preserves-iso, applicato a $\pi_0$ dei due spazi con un punto rimosso, faccia lo stesso lavoro.
- Un'azione di gruppo è un funtore $\mathsf{B}G \to \mathsf{Set}$. Discuti quali nozioni di A3, Capitolo 4, come orbite, stabilizzatori e punti fissi, si possono enunciare solo con funtori e trasformazioni naturali.
- Un piccolo progetto: costruisci i gruppi di ordine al massimo $8$ con il pacchetto `functors`. Per ogni gruppo $G$, conta le trasformazioni naturali dal funtore identità di $\mathsf{B}G$ a sé stesso e confronta con l'ordine del centro.
