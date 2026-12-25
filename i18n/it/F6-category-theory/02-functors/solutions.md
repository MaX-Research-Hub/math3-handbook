---
title: Soluzioni
source: content/F6-category-theory/02-functors/solutions.md
source_hash: "757b7f68"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fnt-functors
1. Il gruppo $\{\pm 1\}$ è abeliano, quindi è la sua stessa abelianizzazione. Il sottogruppo dei commutatori di $S_3$ è $A_3$, quindi il funtore dà l'applicazione $S_3/A_3 \to \{\pm 1\}$ che manda la classe laterale delle trasposizioni in $-1$. È un isomorfismo.
2. L'applicazione $n \mapsto 3n$ è un omomorfismo di $(\mathbb{Z}, +)$, quindi manda l'identità $0$ in $0$ e una somma $m + n$ in $3m + 3n$. È un funtore. L'applicazione $n \mapsto n + 1$ manda l'identità $0$ in $1$, che non è l'identità, quindi non è un funtore.
3. La circonferenza e la figura a otto sono connesse per cammini, quindi $\pi_0$ le manda ciascuna in un insieme con $1$ elemento. Due circonferenze disgiunte hanno $2$ componenti connesse per cammini. Gli insiemi con $1$ e $2$ elementi non sono isomorfi, quindi per la @prop:fnt-preserves-iso gli spazi non sono omeomorfi.
:::

::: answer chk:fnt-contravariant
1. La matrice di $T$ è la matrice con righe $(0, -1)$ e $(1, 0)$. La matrice di $T'$ nella base duale è la sua trasposta, con righe $(0, 1)$ e $(-1, 0)$. Quindi $T'$ è la rotazione di un angolo retto nel verso opposto.
2. $f^{-1}(3\mathbb{Z}) = \{n : 2n \in 3\mathbb{Z}\} = 3\mathbb{Z}$, poiché $3$ divide $2n$ esattamente quando $3$ divide $n$. L'immagine diretta è $f(3\mathbb{Z}) = 6\mathbb{Z}$.
3. Un'applicazione $h \colon \{0, 1\} \to Y$ è la coppia $(h(0), h(1))$, quindi $\operatorname{Hom}(\{0, 1\}, Y)$ è in biiezione con $Y \times Y$. L'applicazione $h \mapsto g \circ h$ diventa $(y_0, y_1) \mapsto (g(y_0), g(y_1))$.
:::

::: answer chk:fnt-full-faithful
1. È fedele: due omomorfismi di anelli con la stessa applicazione additiva sottostante sono uguali. Non è pieno: $n \mapsto 2n$ è un omomorfismo $\mathbb{Z} \to \mathbb{Z}$ di gruppi abeliani, ma non è un omomorfismo di anelli, poiché manda $1$ in $2$.
2. Nella categoria di un preordine c'è al massimo un morfismo tra due oggetti. Un'applicazione da un insieme con al massimo un elemento è sempre iniettiva.
3. No. L'abelianizzazione di $S_3$ è $S_3/A_3$. L'identità di $S_3$ e la coniugazione per $(1\,2)$ sono omomorfismi diversi $S_3 \to S_3$, ed entrambi inducono l'applicazione identità di $S_3/A_3$, poiché un coniugato di $g$ è congruente a $g$ modulo il sottogruppo dei commutatori.
:::

::: answer chk:fnt-actions
1. Entrambi i funtori mandano l'unico oggetto nell'insieme $G$. Per la moltiplicazione a sinistra, l'elemento $g$ va nell'applicazione $x \mapsto gx$. Per la coniugazione, va nell'applicazione $x \mapsto g x g^{-1}$.
2. Un insieme $X$ con un'applicazione $s \colon X \to X$ tale che $s \circ s = 1_X$, cioè un insieme con un'involuzione.
3. L'inclusione $\{0, 1, 2\} \to \{0, 1, 2, 3, 4, 5\}$.
:::

::: answer chk:fnt-natural
1. Il cammino superiore è $\mathcal{P}(f)(\eta_{\{1, 2\}}(1)) = f(\{1\}) = \{a\}$. Il cammino inferiore è $\eta_{\{a\}}(f(1)) = \{a\}$. I due cammini coincidono.
2. Sì per entrambi. Le applicazioni identità danno $f \circ 1_X = 1_Y \circ f$. Per le applicazioni $t_X \colon X \to \{\ast\}$, il funtore costante manda $f$ nell'identità di $\{\ast\}$, e $t_Y \circ f = t_X$, poiché entrambe sono applicazioni in un insieme con un elemento.
3. Il determinante della matrice è $2 - 1 = 1$, e $f(1) = 1$. Ridurre prima gli elementi dà la stessa matrice su $\mathbb{Z}/5$, con determinante $2 \cdot 1 - 1 \cdot 1 = 1$. Entrambi i cammini danno $1 \in (\mathbb{Z}/5)^{\times}$.
:::

::: answer chk:fnt-functor-categories
1. Un oggetto è un insieme $X$ con un'involuzione $s$, come nel @chk:fnt-actions. Un morfismo da $(X, s)$ a $(Y, t)$ è un'applicazione $a \colon X \to Y$ con $a \circ s = t \circ a$.
2. Esattamente quando $a_0$ e $a_1$ sono entrambi biiettive, per il @thm:fnt-componentwise-iso.
3. $(H\alpha)_X = H(\alpha_X) \colon HF(X) \to HG(X)$. Per $f \colon X \to Y$, applica $H$ al quadrato di $\alpha$: $HG(f) \circ H(\alpha_X) = H(G(f) \circ \alpha_X) = H(\alpha_Y \circ F(f)) = H(\alpha_Y) \circ HF(f)$.
:::

::: answer chk:fnt-cat
1. Un funtore $\mathsf{2} \to \mathsf{2}$ è un'applicazione monotona di $\{0 \le 1\}$, per l'@exr:fnt-monotone. Sono $3$: le due applicazioni costanti e l'identità. L'applicazione che scambia $0$ e $1$ non è monotona. Solo l'identità è un isomorfismo di $\mathsf{Cat}$.
2. $\operatorname{Hom}(f, g)(h) = 1_{\mathbb{N}} \circ h \circ f$, l'applicazione $\{0\} \to \mathbb{N}$ con $0 \mapsto h(1) = 6$.
3. Sì. Una coppia di applicazioni $f \colon X \to X'$ e $g \colon Y \to Y'$ va in $f \times g \colon X \times Y \to X' \times Y'$, $(x, y) \mapsto (f(x), g(y))$. Le leggi valgono poiché l'applicazione agisce su ciascuna coordinata.
:::

## Esercizi

::: solution exr:fnt-forget-faithful
Due omomorfismi con la stessa applicazione sottostante sono uguali, quindi $U$ è fedele. Non è pieno: l'applicazione di $\mathbb{Z}/2$ che scambia $0$ e $1$ non è un omomorfismo, poiché non fissa $0$. Due gruppi diversi possono avere lo stesso insieme sottostante: $\mathbb{Z}/4$ e $\mathbb{Z}/2 \times \mathbb{Z}/2$ si possono entrambi realizzare sull'insieme $\{0, 1, 2, 3\}$. Quindi $U$ non è iniettivo sugli oggetti.
:::

::: solution exr:fnt-monotone
Un funtore $F \colon P \to Q$ è un'applicazione sugli elementi, e per $x \le y$ dà un morfismo $F(x) \to F(y)$, cioè $F(x) \le F(y)$. Quindi $F$ è monotona. Viceversa, un'applicazione monotona manda ogni morfismo $x \le y$ nell'unico morfismo $F(x) \le F(y)$. Le leggi valgono, poiché $Q$ ha al massimo un morfismo tra due oggetti. Il funtore è pieno esattamente quando $F(x) \le F(y)$ implica $x \le y$.
:::

::: solution exr:fnt-mod-two
Un omomorfismo $f \colon A \to B$ manda $2a$ in $2f(a)$, quindi $f(2A) \subseteq 2B$, e $f$ induce $\bar f \colon A/2A \to B/2B$, $a + 2A \mapsto f(a) + 2B$. L'identità induce l'identità, e $\overline{g \circ f} = \bar g \circ \bar f$, poiché entrambe mandano $a + 2A$ in $g(f(a)) + 2C$. Il funtore manda $\mathbb{Z}$ in $\mathbb{Z}/2$. In $\mathbb{Z}/6$, $2A = \{0, 2, 4\}$, quindi il quoziente è $\mathbb{Z}/2$. In $\mathbb{Z}/2 \times \mathbb{Z}/4$, $2A = \{0\} \times \{0, 2\}$, quindi il quoziente è $\mathbb{Z}/2 \times \mathbb{Z}/2$.
:::

::: solution exr:fnt-identity-constant
Il funtore identità manda $1_X$ in $1_X$ e $g \circ f$ in $g \circ f$. Il funtore costante manda ogni oggetto in $D$ e ogni morfismo in $1_D$. Allora $1_X \mapsto 1_D$, e $g \circ f \mapsto 1_D = 1_D \circ 1_D$. È fedele esattamente quando ogni $\operatorname{Hom}(X, Y)$ di $\mathcal{C}$ ha al massimo un elemento, poiché tutto $\operatorname{Hom}(X, Y)$ va in $1_D$. Quindi è fedele esattamente quando $\mathcal{C}$ è un preordine.
:::

::: solution exr:fnt-split-mono
Se $r \circ m = 1$, allora $F(r) \circ F(m) = F(1) = 1$, quindi $F(m)$ è un monomorfismo scisso. Ora sia $F$ pieno e fedele, e sia $F(f) \colon F(X) \to F(Y)$ con un inverso $h$. Poiché $F$ è pieno, $h = F(g)$ per un certo $g \colon Y \to X$. Allora $F(g \circ f) = h \circ F(f) = 1 = F(1_X)$, e poiché $F$ è fedele, $g \circ f = 1_X$. Allo stesso modo $f \circ g = 1_Y$. Quindi $f$ è un isomorfismo.
:::

::: solution exr:fnt-pi0
Scrivi $[x]$ per la componente connessa per cammini di $x$. Se $[x] = [x']$, c'è un cammino $p$ da $x$ a $x'$, e $f \circ p$ è un cammino da $f(x)$ a $f(x')$. Quindi $\pi_0(f)([x]) = [f(x)]$ è ben definita. Inoltre $\pi_0(1_X)[x] = [x]$ e $\pi_0(g \circ f)[x] = [g(f(x))] = \pi_0(g)(\pi_0(f)[x])$.

Il piano è connesso per cammini, quindi $\pi_0(\mathbb{R}^2)$ ha $1$ elemento. Sia $L = \{\ell = 0\}$ con $\ell(x, y) = ax + by + c$ e $(a, b) \neq (0, 0)$. I due semipiani $\{\ell > 0\}$ e $\{\ell < 0\}$ sono convessi, quindi connessi per cammini. Un cammino da uno all'altro darebbe un'applicazione continua $\ell \circ p$ che cambia segno senza annullarsi, in contraddizione con il teorema dei valori intermedi. Quindi $\pi_0(\mathbb{R}^2 \setminus L)$ ha $2$ elementi, e gli spazi non sono omeomorfi, per la @prop:fnt-preserves-iso.
:::

::: solution exr:fnt-discrete
Gli unici morfismi di $\mathcal{I}$ sono le identità, e il quadrato per $1_i$ è $\alpha_i \circ 1 = 1 \circ \alpha_i$. Quindi ogni famiglia è naturale. Nell'esempio ci sono $3^2 = 9$ applicazioni $\{0, 1\} \to \{0, 1, 2\}$ e $2^1 = 2$ applicazioni $\{0\} \to \{0, 1\}$, quindi $9 \cdot 2 = 18$ trasformazioni naturali.
:::

::: solution exr:fnt-singleton
Per $f \colon X \to Y$ e $x \in X$, $\mathcal{P}(f)(\eta_X(x)) = f(\{x\}) = \{f(x)\} = \eta_Y(f(x))$. Una trasformazione naturale $\mathcal{P} \Rightarrow 1_{\mathsf{Set}}$ avrebbe una componente $\mathcal{P}(\varnothing) \to \varnothing$. Ma $\mathcal{P}(\varnothing) = \{\varnothing\}$ ha un elemento, e non c'è un'applicazione da un insieme con un elemento all'insieme vuoto. Quindi non esiste nemmeno una famiglia di applicazioni, naturale o meno.
:::

::: solution exr:fnt-ab-full
Un omomorfismo tra gruppi abeliani è la stessa cosa in $\mathsf{Ab}$ e in $\mathsf{Grp}$, quindi l'inclusione è una biiezione su ogni insieme Hom: è piena e fedele. Per lo stesso motivo $\mathsf{CRing} \to \mathsf{Ring}$ è pieno e fedele. Il funtore dimenticante $\mathsf{Ring} \to \mathsf{Ab}$ è fedele e non pieno, vedi il @chk:fnt-full-faithful.
:::

::: solution exr:fnt-count-nats
1. Qui $G(u)$ è l'identità, quindi la condizione è $a_0 = a_1 \circ u$. Ciascuna delle $4$ applicazioni $a_1 \colon \{0, 1\} \to \{0, 1\}$ dà esattamente un $a_0$. Con i valori elencati in ordine: $a_1 = (0, 1)$ dà $a_0 = (0, 0, 1)$; $a_1 = (1, 0)$ dà $a_0 = (1, 1, 0)$; $a_1 = (0, 0)$ dà $a_0 = (0, 0, 0)$; $a_1 = (1, 1)$ dà $a_0 = (1, 1, 1)$. Quindi ce ne sono $4$.
2. La condizione è $u(a_0(x)) = a_1(u(x))$ per $x = 0, 1, 2$. Quindi $a_0(x)$ deve stare in $u^{-1}(a_1(u(x)))$, e $u^{-1}(0) = \{0, 1\}$ ha $2$ elementi mentre $u^{-1}(1) = \{2\}$ ne ha $1$. Per $a_1 = (0, 1)$: $2 \cdot 2 \cdot 1 = 4$ scelte di $a_0$. Per $a_1 = (0, 0)$: $2 \cdot 2 \cdot 2 = 8$. Per $a_1 = (1, 1)$: $1$. Per $a_1 = (1, 0)$: $1 \cdot 1 \cdot 2 = 2$. Il totale è $4 + 8 + 1 + 2 = 15$.
3. Il test `TestSetNats` del pacchetto costruisce entrambi i funtori come valori di tipo `SetFunctor` e verifica che `SetNats(F, F)` sia $15$ e `SetNats(F, G)` sia $4$.
:::

::: solution exr:fnt-lean-iso
Riscrivi il membro di sinistra come immagine di un unico composto, semplifica il composto e usa la legge dell'identità del funtore:

```lean
import Mathlib.CategoryTheory.Iso
open CategoryTheory

example {C D : Type*} [Category C] [Category D] (F : C ⥤ D) {X Y : C} (f : X ⟶ Y) [IsIso f] :
    F.map f ≫ F.map (inv f) = 𝟙 (F.obj X) := by
  rw [← F.map_comp, IsIso.hom_inv_id, F.map_id]

example {C D : Type*} [Category C] [Category D] (F : C ⥤ D) {X Y : C} (f : X ⟶ Y) [IsIso f] :
    F.map (inv f) ≫ F.map f = 𝟙 (F.obj Y) := by
  rw [← F.map_comp, IsIso.inv_hom_id, F.map_id]
```

Nella notazione del libro, il primo enunciato è $F(f^{-1}) \circ F(f) = 1_{F(X)}$. Insieme, i due enunciati dicono che $F(f^{-1})$ è un inverso di $F(f)$, il che è la @prop:fnt-preserves-iso.
:::

::: solution exr:fnt-no-dual-fields
Il polinomio $x^2 - 1$ ha al massimo le $2$ radici $1$ e $-1$ in $K$. Quindi al massimo $3$ elementi di $K$ sono $0$ o hanno quadrato $1$, e un campo con più di $3$ elementi ha un elemento $c$ con $c \neq 0$ e $c^2 \neq 1$. Prendi $V = W = K$ e $T(x) = cx$, un isomorfismo. Allora $T'(\psi) = c\psi$, e la naturalità dà $\theta_V(v) = T'(\theta_V(Tv)) = c^2 \theta_V(v)$. Quindi $(c^2 - 1)\theta_V(v) = 0$, e $\theta_V = 0$, una contraddizione. La cardinalità di $K$ serve per trovare $c$. In $\mathbb{F}_2$ e $\mathbb{F}_3$ ogni $c$ non nullo ha $c^2 = 1$, e questo ragionamento non funziona.
:::

::: solution exr:fnt-mono-components
Siano $\beta, \gamma \colon H \Rightarrow F$ con $\alpha \circ \beta = \alpha \circ \gamma$. La composizione verticale si calcola componente per componente, quindi $\alpha_X \circ \beta_X = \alpha_X \circ \gamma_X$ per ogni $X$. Poiché $\alpha_X$ è un monomorfismo, $\beta_X = \gamma_X$, quindi $\beta = \gamma$. Dualmente, se ogni $\alpha_X$ è un epimorfismo, allora $\beta \circ \alpha = \gamma \circ \alpha$ dà $\beta_X \circ \alpha_X = \gamma_X \circ \alpha_X$, quindi $\beta_X = \gamma_X$, e $\alpha$ è un epimorfismo di $[\mathcal{C}, \mathcal{D}]$.
:::

::: solution exr:fnt-whiskering
1. $(K\alpha \circ \beta F)_X = K(\alpha_X) \circ \beta_{F(X)} = (\beta \ast \alpha)_X$. Il quadrato di naturalità di $\beta$ per il morfismo $\alpha_X \colon F(X) \to G(X)$ di $\mathcal{D}$ dice $K(\alpha_X) \circ \beta_{F(X)} = \beta_{G(X)} \circ H(\alpha_X)$, che è $(\beta G \circ H\alpha)_X$.
2. $K\alpha$ è naturale per il @chk:fnt-functor-categories. $\beta F$ è naturale, poiché il suo quadrato per $f$ è il quadrato di $\beta$ per $F(f)$. Un composto verticale di trasformazioni naturali è naturale, quindi $\beta \ast \alpha$ è naturale.
3. Usa la notazione del @thm:fnt-interchange. Per il punto 1, e poiché $K(\beta_X \circ \alpha_X) = K(\beta_X) \circ K(\alpha_X)$, il membro di sinistra è $K\beta \circ K\alpha \circ \delta F \circ \gamma F$. Ancora per il punto 1, il membro di destra è $(K\beta \circ \delta G) \circ (J\alpha \circ \gamma F)$. Il punto 1 per $\delta$ e $\alpha$ dà $K\alpha \circ \delta F = \delta G \circ J\alpha$, poiché entrambi sono $\delta \ast \alpha$. Quindi i due membri coincidono.
:::

::: solution exr:fnt-transpose-inverse
1. Per $A$ con righe $(a, b)$ e $(c, d)$, $\det A = ad - bc$. Un omomorfismo di anelli $f$ dà $f(ad - bc) = f(a) f(d) - f(b) f(c) = \det f(A)$.
2. Scrivi $\sigma_R(A) = (A^{\mathsf T})^{-1}$. Allora $\sigma_R(AB) = (B^{\mathsf T} A^{\mathsf T})^{-1} = (A^{\mathsf T})^{-1} (B^{\mathsf T})^{-1} = \sigma_R(A) \sigma_R(B)$, quindi $\sigma_R$ è un omomorfismo, e $\sigma_R \circ \sigma_R$ è l'identità, quindi è un isomorfismo. Un omomorfismo di anelli $f$ applicato agli elementi commuta con la trasposizione, e $f(A) f(A^{-1}) = f(A A^{-1}) = 1$, quindi commuta con l'inversa. Quindi $f(\sigma_R(A)) = \sigma_S(f(A))$, che è la naturalità.
3. Sia $A$ con righe $(1, 1)$ e $(0, 1)$, e $B$ con righe $(1, 0)$ e $(1, 1)$, completate con la matrice identità quando $n > 2$. Allora $AB$ ha righe $(2, 1)$ e $(1, 1)$, e $BA$ ha righe $(1, 1)$ e $(1, 2)$. Poiché $1 \neq 0$ in $R$, $AB \neq BA$, e inoltre $A^{\mathsf T} B^{\mathsf T} = (BA)^{\mathsf T} \neq (AB)^{\mathsf T}$. Quindi $A \mapsto A^{\mathsf T}$ non rispetta i prodotti.
:::

::: solution exr:fnt-identity-nats
1. Ciascuna applicazione $a \mapsto na$ è un omomorfismo di gruppi abeliani, e $f(na) = n f(a)$ per ogni omomorfismo $f$.
2. Sia $n = \alpha_{\mathbb{Z}}(1)$. Per $a \in A$, sia $h_a \colon \mathbb{Z} \to A$ l'omomorfismo con $h_a(1) = a$. La naturalità per $h_a$ dà $\alpha_A(a) = \alpha_A(h_a(1)) = h_a(\alpha_{\mathbb{Z}}(1)) = h_a(n) = na$.
3. Lo stesso ragionamento, con $h_g \colon \mathbb{Z} \to G$, $1 \mapsto g$, dà $\alpha_G(g) = g^n$. Per $n \ge 2$, $(ab)^n = ab\,ab \cdots ab$ e $a^n b^n$ sono parole ridotte diverse del gruppo libero su $a$ e $b$. Per $n \le -1$, la parola ridotta $(ab)^n = (b^{-1} a^{-1})^{-n}$ inizia con $b^{-1}$ mentre $a^n b^n$ inizia con $a^{-1}$. Quindi solo $n = 0$ e $n = 1$ danno un omomorfismo di ogni gruppo, ed entrambi danno trasformazioni naturali. In $S_3$ ogni elemento ha ordine $1$, $2$ o $3$, quindi $g^n$ dipende solo da $n$ modulo $6$. L'applicazione è un omomorfismo di $S_3$ esattamente per $n \equiv 0$ e $n \equiv 1$ modulo $6$. Per esempio, per $n = 2$ due trasposizioni $s$, $t$ con $st$ di ordine $3$ danno $(st)^2 \neq 1 = s^2 t^2$.
:::

::: solution exr:fnt-character-dual
1. Un omomorfismo $\varphi \colon A \to B$ dà $\widehat{\varphi} \colon \widehat{B} \to \widehat{A}$, $\chi \mapsto \chi \circ \varphi$. Questo è un omomorfismo rispetto alla somma puntuale, $\widehat{1_A}$ è l'identità, e $\widehat{\psi \circ \varphi} = \widehat{\varphi} \circ \widehat{\psi}$, come per lo spazio duale. Il gruppo $\widehat{A}$ è finito: un carattere è determinato dai suoi valori su un insieme finito di generatori, e ogni valore appartiene al gruppo finito $\frac{1}{|A|}\mathbb{Z}/\mathbb{Z}$.
2. Scrivi $\kappa_A(a)(\chi) = \chi(a)$. Ciascun $\kappa_A$ è un omomorfismo. Per $\varphi \colon A \to B$, il doppio cappuccio manda $\Phi$ in $\Phi \circ \widehat{\varphi}$, e $\kappa_A(a) \circ \widehat{\varphi}$ manda $\chi$ in $\chi(\varphi(a)) = \kappa_B(\varphi(a))(\chi)$. Questa è la naturalità. Per $A = \mathbb{Z}/n$, un carattere è determinato da $\chi(1)$, che può essere qualsiasi elemento di $\frac{1}{n}\mathbb{Z}/\mathbb{Z}$, quindi $\widehat{A} \cong \mathbb{Z}/n$. Per A3, Capitolo 8, un gruppo abeliano finito è un prodotto di gruppi ciclici, e il cappuccio di un prodotto finito è il prodotto dei cappucci. Quindi $|\widehat{A}| = |A|$, e $|\widehat{\widehat{A}}| = |A|$. Se $a \neq 0$, un carattere di un fattore ciclico dove $a$ ha una coordinata non nulla dà un $\chi$ con $\chi(a) \neq 0$. Quindi $\kappa_A$ è iniettiva, e quindi biiettiva.
3. Supponiamo che $\theta_A \colon A \to \widehat{A}$ siano isomorfismi con $\widehat{\varphi} \circ \theta_B \circ \varphi = \theta_A$ per ogni isomorfismo $\varphi$. Prendi $A = B = \mathbb{Z}/5$ e $\varphi(x) = 2x$. Allora $\widehat{\varphi}(\chi) = 2\chi$, e $\theta_A(x) = 2\,\theta_A(2x) = 4\,\theta_A(x)$. Quindi $3\,\theta_A(x) = 0$. Ogni elemento di $\widehat{\mathbb{Z}/5}$ ha ordine $1$ o $5$, quindi $\theta_A(x) = 0$, una contraddizione.
:::

::: solution exr:fnt-center-category
1. La trasformazione identità appartiene al centro, e una composizione verticale di due elementi è ancora un elemento del centro, quindi il centro è un monoide. Siano $\alpha$ e $\beta$ nel centro, e scrivi $1$ per la trasformazione identità di $1_{\mathcal{C}}$. Le componenti della @def:fnt-horizontal danno $\alpha \ast 1 = \alpha = 1 \ast \alpha$. Ora prendi tutti i funtori nel @thm:fnt-interchange uguali a $1_{\mathcal{C}}$. Allora $\alpha \circ \beta = (\alpha \circ 1) \ast (1 \circ \beta) = (\alpha \ast 1) \circ (1 \ast \beta) = \alpha \ast \beta$, e allo stesso modo $\beta \circ \alpha = (1 \circ \alpha) \ast (\beta \circ 1) = (1 \ast \beta) \circ (\alpha \ast 1) = \alpha \ast \beta$. Quindi $\alpha \circ \beta = \beta \circ \alpha$.
2. Una trasformazione naturale dall'identità di $\mathsf{B}G$ a sé stessa è un elemento $c$ con $g c = c g$ per ogni $g \in G$, per l'@ex:fnt-horizontal. Questi sono gli elementi del centro di $G$, e la composizione è il prodotto.
3. Per $r \in R$, la moltiplicazione per $r$ è $R$-lineare su ogni modulo, poiché $R$ è commutativa, e commuta con ogni applicazione $R$-lineare. Quindi appartiene al centro. Viceversa, sia $\alpha$ nel centro e sia $r = \alpha_R(1)$. Per $m \in M$, l'applicazione $h_m \colon R \to M$, $s \mapsto sm$, è $R$-lineare, e la naturalità dà $\alpha_M(m) = h_m(\alpha_R(1)) = rm$. Elementi $r$ diversi danno applicazioni diverse su $R$. Quindi il centro è in biiezione con $R$.
:::
