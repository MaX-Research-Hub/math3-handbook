---
title: Esercizi
source: content/F6-category-theory/03-equivalences/exercises.md
source_hash: "568e501d"
translator: agent
reviewed_by: ""
---

::: exercise exr:eqv-exponent-two {level=1}
Sia $A$ un gruppo abeliano con $a + a = 0$ per ogni $a \in A$. Dimostra che $A$ è uno spazio vettoriale sul campo $\mathbb{F}_2$ con due elementi in un solo modo. Poi mostra che la sottocategoria piena di $\mathsf{Ab}$ formata da questi gruppi è isomorfa a $\mathsf{Vect}_{\mathbb{F}_2}$.
:::

::: exercise exr:eqv-two-one {level=1}
Sia $\mathsf{1}$ la categoria con un oggetto e un morfismo, e $\mathsf{2}$ l'insieme parzialmente ordinato $0 < 1$. Dimostra che nessun funtore $\mathsf{1} \to \mathsf{2}$ e nessun funtore $\mathsf{2} \to \mathsf{1}$ è un'equivalenza. Quindi $\mathsf{1}$ e $\mathsf{2}$ non sono equivalenti.
:::

::: exercise exr:eqv-preorder-skeleton {level=1}
Ordina gli interi per divisibilità: $a \le b$ quando $a$ divide $b$. Dimostra che si tratta di un preordine e trova le sue classi di oggetti isomorfi. Descrivi uno scheletro. Quale intero è l'elemento massimo dello scheletro?
:::

::: exercise exr:eqv-initial {level=1}
Trova gli oggetti iniziale e terminale di $\mathrm{Mat}_K$ e di $\mathsf{FinVect}_K$. Verifica che il funtore $M$ del @thm:eqv-mat-vect manda gli uni negli altri, come afferma la @prop:eqv-preserves.
:::

::: exercise exr:eqv-group-categories {level=1}
Siano $G$ e $H$ gruppi. Dimostra che $\mathsf{B}G \simeq \mathsf{B}H$ esattamente quando $G \cong H$.
:::

::: exercise exr:eqv-opposite-equivalence {level=2}
1. Dimostra che un'equivalenza $F \colon \mathcal{C} \to \mathcal{D}$ induce un'equivalenza $\mathcal{C}^{\mathrm{op}} \to \mathcal{D}^{\mathrm{op}}$ con la stessa azione sugli oggetti e sui morfismi.
2. Dimostra che l'insieme parzialmente ordinato $(\mathbb{Z}, \le)$ è isomorfo al suo opposto.
3. Dimostra che l'insieme parzialmente ordinato $(\mathbb{N}, \le)$ non è equivalente al suo opposto. (Usa la @prop:eqv-preserves.)
:::

::: exercise exr:eqv-polynomials {level=2}
Sia $K$ un campo e per $n \ge 0$ sia $P_n$ lo spazio dei polinomi su $K$ di grado minore di $n$, con $P_0 = \{0\}$.

1. Dimostra che la sottocategoria piena di $\mathsf{FinVect}_K$ formata dagli spazi $P_n$ è uno scheletro.
2. Con le basi $1, t, \dots, t^{n-1}$, descrivi un'equivalenza di questo scheletro con $\mathrm{Mat}_K$. È un isomorfismo di categorie?
3. Quale matrice rappresenta la derivazione $P_3 \to P_3$?
:::

::: exercise exr:eqv-bijections-skeleton {level=2}
Sia $\mathcal{B}$ il gruppoide degli insiemi finiti e delle biiezioni fra loro. Sia $\mathcal{S}$ la categoria con oggetti $0, 1, 2, \dots$, con $\mathcal{S}(n, n) = S_n$, il gruppo simmetrico su $\{1, \dots, n\}$ con $S_0$ banale, e senza morfismi fra oggetti diversi. Dimostra che $\mathcal{B} \simeq \mathcal{S}$. Qual è la relazione con l'@ex:eqv-bijections?
:::

::: exercise exr:eqv-pointed {level=2}
Un insieme puntato è un insieme $X$ con un elemento scelto $x_0$, e un morfismo $(X, x_0) \to (Y, y_0)$ è una funzione $f$ con $f(x_0) = y_0$. Una funzione parziale $X \rightharpoonup Y$ è una funzione $g \colon D \to Y$ da un sottoinsieme $D \subseteq X$. La composizione di $g \colon X \rightharpoonup Y$ e $h \colon Y \rightharpoonup Z$ è definita in $x$ quando $g$ è definita in $x$ e $h$ è definita in $g(x)$.

1. Dimostra che gli insiemi e le funzioni parziali formano una categoria $\mathsf{Par}$.
2. Dimostra che $(X, x_0) \mapsto X \setminus \{x_0\}$ definisce un funtore dagli insiemi puntati a $\mathsf{Par}$, dove $f$ va alla restrizione di $f$ ai punti $x$ con $f(x) \ne y_0$.
3. Dimostra che questo funtore è un'equivalenza. È un isomorfismo di categorie?
:::

::: exercise exr:eqv-character-compute {level=2}
Usa i caratteri della @prop:eqv-finite-abelian.

1. Elenca i caratteri di $A = \mathbb{Z}/2 \times \mathbb{Z}/4$, mediante i loro valori in $(1, 0)$ e $(0, 1)$. Dimostra che $\widehat{A} \cong A$.
2. Sia $i \colon \mathbb{Z}/2 \to \mathbb{Z}/4$ l'applicazione $x \mapsto 2x$. Calcola $\widehat{i} \colon \widehat{\mathbb{Z}/4} \to \widehat{\mathbb{Z}/2}$. Dimostra che $i$ è iniettiva e $\widehat{i}$ è suriettiva.
:::

::: exercise exr:eqv-skeletons-iso {level=3}
1. Dimostra che un'equivalenza fra due categorie scheletriche è un isomorfismo di categorie.
2. Sia $\mathcal{S}$ uno scheletro di $\mathcal{C}$ e $\mathcal{T}$ uno scheletro di $\mathcal{D}$. Dimostra che $\mathcal{C} \simeq \mathcal{D}$ esattamente quando $\mathcal{S} \cong \mathcal{T}$.
:::

::: exercise exr:eqv-unique-inverse {level=3}
Sia $F \colon \mathcal{C} \to \mathcal{D}$ un funtore e siano $G$ e $G'$ entrambe equivalenze inverse di $F$, con isomorfismi naturali $\eta, \varepsilon$ per $G$ e $\eta', \varepsilon'$ per $G'$. Dimostra che $G \cong G'$, mediante un isomorfismo naturale costruito da $\eta$ e $\varepsilon'$. Deduci che i funtori $G$ della dimostrazione del @thm:eqv-criterion per due scelte diverse sono naturalmente isomorfi.
:::

::: exercise exr:eqv-boolean-atoms {level=3}
1. Sia $B$ l'insieme dei divisori positivi di $30$, con $b \wedge c = \gcd(b, c)$, $b \vee c = \operatorname{lcm}(b, c)$, $b' = 30/b$, $0 = 1$ e $1 = 30$. Dimostra che $B$ è un'algebra di Boole. Trova i suoi atomi e un insieme $X$ tale che $B \cong \mathcal{P}(X)$.
2. Dimostra che un'algebra di Boole finita ha $2^n$ elementi per un certo $n \ge 0$. Deduci che i divisori di $12$ con $\gcd$ e $\operatorname{lcm}$ non formano un'algebra di Boole per nessuna scelta del complemento.
3. Quale applicazione fra insiemi finiti corrisponde, tramite il @thm:eqv-boolean, all'omomorfismo dai divisori di $6$ ai divisori di $30$ che manda $2$ in $2$ e $3$ in $15$?
:::

::: exercise exr:eqv-groupoid-connected {level=3}
Sia $\mathcal{G}$ un gruppoide. Per ogni classe $c$ di oggetti isomorfi, scegli un oggetto $X_c$ in essa e sia $G_c$ il gruppo degli automorfismi di $X_c$.

1. Dimostra che $\mathcal{G}$ è equivalente alla categoria con un oggetto per ogni classe $c$, con gli elementi di $G_c$ come morfismi da $c$ a $c$, e senza morfismi fra oggetti diversi.
2. Deduci che due gruppoidi sono equivalenti esattamente quando esiste una biiezione fra le loro classi che mette in corrispondenza gruppi isomorfi.
:::

::: exercise exr:eqv-stone {level=4 source=stone1936}
Stone dimostrò che le algebre di Boole sono la stessa cosa degli anelli in cui ogni elemento soddisfa $x^2 = x$ [@stone1936]. Chiamiamo un tale anello con $1$ un anello di Boole.

1. Dimostra che in un anello di Boole vale $x + x = 0$ e $xy = yx$. (Sviluppa $(x + x)^2$ e $(x + y)^2$.)
2. In un anello di Boole, poni $x \wedge y = xy$, $x \vee y = x + y + xy$ e $x' = 1 + x$. Dimostra che si ottiene un'algebra di Boole.
3. In un'algebra di Boole, poni $x + y = (x \wedge y') \vee (x' \wedge y)$ e $xy = x \wedge y$. Dimostra che si ottiene un anello di Boole.
4. Dimostra che le due costruzioni sono inverse l'una dell'altra e che una funzione è un omomorfismo di algebre di Boole esattamente quando è un omomorfismo di anelli che conserva $1$. Deduci che la categoria delle algebre di Boole è isomorfa alla categoria degli anelli di Boole. Quanto vale $x + y$ in $\mathcal{P}(X)$?
:::

::: exercise exr:eqv-morita {level=4 source=andersonfuller1992}
Sia $R$ un anello, $n \ge 1$ e $S = M_n(R)$ l'anello delle matrici $n \times n$ su $R$. Indica con $e_{ij}$ la matrice con $1$ in posizione $(i, j)$ e $0$ altrove [@andersonfuller1992].

1. Per un modulo $M$ su $R$, mostra che le colonne $M^n$ formano un modulo su $S$ mediante il prodotto di una matrice per una colonna. Dimostra che $M \mapsto M^n$ è un funtore $\mathsf{Mod}_R \to \mathsf{Mod}_S$.
2. Per un modulo $N$ su $S$, mostra che $e_{11} N$ è un modulo su $R$, con $r$ che agisce come la matrice $r e_{11}$. Dimostra che $N \mapsto e_{11} N$ è un funtore $\mathsf{Mod}_S \to \mathsf{Mod}_R$.
3. Dimostra che $e_{11}(M^n) \cong M$ e $N \cong (e_{11} N)^n$, mediante $u \mapsto (e_{11} u, e_{12} u, \dots, e_{1n} u)$, naturalmente. Deduci che $\mathsf{Mod}_R \simeq \mathsf{Mod}_S$.
4. Sia $R = K$ un campo e $n = 2$. Dimostra che gli anelli $K$ e $M_2(K)$ non sono isomorfi, benché le loro categorie di moduli siano equivalenti.
:::

::: exercise exr:eqv-finset-count {level=2 compute=true}
La funzione `FinSets(k)` del pacchetto `equiv` costruisce la sottocategoria piena di $\mathsf{FinSet}$ formata dagli insiemi $\{0, \dots, n - 1\}$ con $n \le k$.

1. Mostra a mano che `FinSets(4)` ha $499$ morfismi.
2. Quanti di essi sono isomorfismi?
3. Esegui `Classes` e `Skeleton` su `FinSets(4)`. Verifica che ci sono $5$ classi e che lo scheletro ha $499$ morfismi. Perché?
:::

::: exercise exr:eqv-lean-faithful {level=2 lean=true}
In Mathlib un funtore `F : C ⥤ D` è fedele quando c'è un'istanza `F.Faithful`, e allora `F.map_injective` afferma che `F.map` è iniettiva su ogni insieme Hom. Il composto di `F` e `G` è `F ⋙ G`. Dimostra che il composto di due funtori fedeli è fedele:

```lean
import Mathlib.CategoryTheory.Equivalence
open CategoryTheory

example {C D E : Type*} [Category C] [Category D] [Category E] (F : C ⥤ D) (G : D ⥤ E)
    [F.Faithful] [G.Faithful] : (F ⋙ G).Faithful where
  map_injective := sorry
```

Mathlib contiene questo risultato come `Functor.Faithful.comp`. La sua struttura `Equivalence`, scritta `C ≌ D`, contiene i funtori e gli isomorfismi naturali `unitIso` e `counitIso`.
:::

::: lean exr:eqv-lean-faithful
:::

## Parliamone

- Spiega a un amico che conosce l'algebra lineare perché «una matrice è la stessa cosa di un'applicazione lineare» è insieme vero e falso. Quale metà è la @prop:eqv-mat-not-iso e quale metà è il @thm:eqv-mat-vect?
- La definizione di equivalenza richiede $G \circ F \cong 1$, non $G \circ F = 1$. Discuti perché le uguaglianze fra funtori sono troppo forti, usando $\mathsf{FinSet}$ e il suo scheletro come esempio.
- Uno scheletro ha un oggetto per ogni tipo ed è unico a meno di isomorfismo. Perché i matematici preferiscono comunque $\mathsf{FinVect}_K$ a $\mathrm{Mat}_K$, e $\mathsf{FinSet}$ al suo scheletro?
- Discuti l'affermazione «uno spazio è determinato dalle funzioni su di esso». Quali dualità della @sec:eqv-duality la sostengono?
- Un piccolo progetto: con il pacchetto `equiv`, costruisci il gruppoide degli insiemi finiti con al massimo quattro elementi e delle loro biiezioni. Calcola il suo scheletro e confronta i gruppi di automorfismi con l'@exr:eqv-groupoid-connected.
