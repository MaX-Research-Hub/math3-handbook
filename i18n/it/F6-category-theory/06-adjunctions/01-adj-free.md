---
title: Libero e dimenticante
source: content/F6-category-theory/06-adjunctions/01-adj-free.md
source_hash: "b9dfa4c8"
translator: agent
reviewed_by: ""
---

Un oggetto libero è l'oggetto più generale che un insieme di generatori può dare. Questa sezione scrive la proprietà universale del gruppo libero come biiezione tra insiemi Hom, e verifica che la biiezione sia naturale. Il gruppo abeliano libero, il modulo libero e l'anello dei polinomi seguono lo stesso schema.

## Il gruppo libero

Sia $S$ un insieme. Il gruppo libero $F(S)$ è il gruppo delle parole ridotte nelle lettere $s$ e $s^{-1}$ per $s \in S$ (A3, Capitolo 11). Ogni lettera è una parola di lunghezza uno, quindi esiste un'applicazione
$$ \eta_S \colon S \to U(F(S)), \qquad s \mapsto s , $$
dove $U \colon \mathsf{Grp} \to \mathsf{Set}$ è il funtore dimenticante. Per l'@ex:fnt-free, $F$ è un funtore $\mathsf{Set} \to \mathsf{Grp}$: un'applicazione $u \colon S' \to S$ dà l'omomorfismo $F(u)$ che sostituisce ogni lettera $s'$ con $u(s')$ e riduce.

A3 ha dimostrato la proprietà universale del gruppo libero (@thm:pres-universal): per un gruppo $G$ e un'applicazione $f \colon S \to G$ esiste esattamente un omomorfismo $\bar f \colon F(S) \to G$ tale che $\bar f(s) = f(s)$ per ogni $s \in S$. Ora leggiamo questo enunciato come un'affermazione su due insiemi Hom. L'insieme $\mathsf{Grp}(F(S), G)$ contiene gli omomorfismi $F(S) \to G$, e l'insieme $\mathsf{Set}(S, U(G))$ contiene tutte le applicazioni da $S$ all'insieme sottostante di $G$.

::: proposition prop:adj-free-group (Il gruppo libero come biiezione tra insiemi Hom)
Per ogni insieme $S$ e ogni gruppo $G$, l'applicazione
$$ \varphi_{S, G} \colon \mathsf{Grp}(F(S), G) \to \mathsf{Set}(S, U(G)), \qquad h \mapsto U(h) \circ \eta_S , $$
è una biiezione. È naturale in $S$ e in $G$: per applicazioni $u \colon S' \to S$ e omomorfismi $k \colon G \to G'$,
$$ \varphi_{S', G'}(k \circ h \circ F(u)) = U(k) \circ \varphi_{S, G}(h) \circ u . $$
:::

::: proof
L'applicazione $U(h) \circ \eta_S$ manda $s$ in $h(s)$, quindi è la restrizione di $h$ alle lettere. Per il @thm:pres-universal, ogni applicazione $f \colon S \to U(G)$ è la restrizione di esattamente un omomorfismo $\bar f$. Quindi $\varphi_{S, G}$ è suriettiva, poiché $f = \varphi_{S, G}(\bar f)$, ed è iniettiva, poiché due omomorfismi con la stessa restrizione sono uguali.

Per la naturalità, sia $s' \in S'$. L'omomorfismo $F(u)$ manda la lettera $s'$ nella lettera $u(s')$. Quindi
$$ (k \circ h \circ F(u))(s') = k(h(u(s'))) = \big(U(k) \circ \varphi_{S, G}(h) \circ u\big)(s') , $$
e le due applicazioni $S' \to U(G')$ coincidono.
:::

::: lean prop:adj-free-group
:::

La @fig:adj-free mostra la biiezione per $S = \{a, b\}$ e $G = S_3$. Sia $\varphi(a) = (1\,2)$ e $\varphi(b) = (1\,2\,3)$, e sia $\bar\varphi$ l'omomorfismo definito da questi valori. Componiamo le permutazioni da destra a sinistra, come in A3. Quindi $\bar\varphi(ab) = (1\,2)(1\,2\,3) = (2\,3)$, poiché $1 \mapsto 2 \mapsto 1$, $2 \mapsto 3 \mapsto 3$ e $3 \mapsto 1 \mapsto 2$. Allo stesso modo $\bar\varphi(ba) = (1\,3)$ e $\bar\varphi(b^2) = (1\,3\,2)$. Ogni elemento di $S_3$ è un valore, quindi $\bar\varphi$ è suriettiva.

La biiezione conta gli omomorfismi. Un'applicazione $\{a, b\} \to S_3$ è una coppia di elementi di $S_3$, quindi ci sono $6^2 = 36$ omomorfismi $F(\{a, b\}) \to S_3$. In generale, gli omomorfismi dal gruppo libero su $n$ lettere a un gruppo finito $G$ sono $|G|^n$.

## Perché la naturalità conta

Una biiezione tra i due insiemi Hom di per sé dice poco: due insiemi della stessa grandezza hanno sempre biiezioni tra loro. La biiezione $\varphi$ è utile perché non dipende da scelte. L'equazione della @prop:adj-free-group afferma che possiamo cambiare l'insieme dei generatori o il gruppo di arrivo prima o dopo aver preso $\varphi$, ottenendo lo stesso risultato.

Ecco un uso della naturalità in $G$. Sia $h \colon F(S) \to G$ un omomorfismo e sia $k \colon G \to G'$ un omomorfismo. Allora $k \circ h$ è l'omomorfismo i cui valori sulle lettere sono $k(h(s))$. La naturalità in $S$ dice lo stesso per i generatori. Per l'inclusione $u \colon S' \to S$ di un sottoinsieme, $h \circ F(u)$ è la restrizione di $h$ al sottogruppo generato da $S'$, e i suoi valori sulle lettere sono quelli di $h$.

La naturalità determina anche la biiezione. Per il lemma di Yoneda (@cor:yon-covariant), una biiezione naturale $\mathsf{Grp}(F(S), -) \cong \mathsf{Set}(S, U(-))$ è determinata dall'immagine di $1_{F(S)}$. Questa immagine è $\eta_S$, l'applicazione che manda ogni lettera in sé stessa. La @sec:adj-definition rende questa l'unità dell'aggiunzione.

## Altri tre oggetti liberi

La stessa dimostrazione funziona ogni volta che un oggetto ha una base di qualche tipo. In ogni caso un funtore dimenticante $U$ ha un funtore libero $F$ nella direzione opposta. Un'applicazione da un insieme $S$ a $U(Y)$ si estende in esattamente un modo a un morfismo da $F(S)$ a $Y$.

::: example ex:adj-free-three (Gruppi abeliani liberi, moduli liberi e anelli dei polinomi)
1. *Gruppi abeliani liberi.* Per un insieme $S$, sia $\mathbb{Z}^{(S)}$ il gruppo delle applicazioni $S \to \mathbb{Z}$ nulle fuorché su un insieme finito, con base $e_s$ (@ex:fnt-free). Per $S$ finito è il [[free-abelian-group|gruppo abeliano libero]] con una base di $|S|$ elementi (@def:fab-free-abelian). Per un gruppo abeliano $A$, un omomorfismo $h \colon \mathbb{Z}^{(S)} \to A$ è determinato dai valori $h(e_s)$, e ogni scelta di valori si realizza. Quindi $h \mapsto (s \mapsto h(e_s))$ è una biiezione $\mathsf{Ab}(\mathbb{Z}^{(S)}, A) \cong \mathsf{Set}(S, U(A))$.
2. *Moduli liberi.* Sia $R$ un anello. Il modulo $R^{(S)}$ è un [[free-module|modulo libero]] con base $(e_s)_{s \in S}$. Per il @thm:modh-free-universal, un'applicazione $R$-lineare $R^{(S)} \to N$ è la stessa cosa di una famiglia $(n_s)$ di elementi di $N$. Quindi $\mathsf{Mod}_R(R^{(S)}, N) \cong \mathsf{Set}(S, U(N))$. Il punto 1 è il caso $R = \mathbb{Z}$.
3. *Anelli dei polinomi.* Sia $A$ un anello commutativo. Per la @prop:pring-universal con $R = \mathbb{Z}$, un omomorfismo di anelli $\mathbb{Z}[x] \to A$ è determinato dall'immagine di $x$, e ogni immagine si realizza, poiché l'omomorfismo $\mathbb{Z} \to A$ è unico. Quindi $\mathsf{CRing}(\mathbb{Z}[x], A) \cong \mathsf{Set}(\{x\}, U(A))$. Per induzione su $n$ vale lo stesso per l'[[polynomial-ring|anello dei polinomi]] in $n$ variabili: $\mathsf{CRing}(\mathbb{Z}[x_1, \dots, x_n], A) \cong \mathsf{Set}(\{x_1, \dots, x_n\}, U(A))$. Per ogni insieme $S$, sia $\mathbb{Z}[S]$ l'anello dei polinomi nelle variabili $x_s$ per $s \in S$. Ogni polinomio coinvolge solo un numero finito di variabili, quindi il caso finito dà $\mathsf{CRing}(\mathbb{Z}[S], A) \cong \mathsf{Set}(S, U(A))$.

In ogni caso la biiezione è la restrizione ai generatori, e la naturalità si verifica come nella @prop:adj-free-group.
:::

Un altro caso è il monoide libero. Per un insieme $S$, sia $S^\ast$ l'insieme delle parole finite $s_1 s_2 \cdots s_n$ nelle lettere di $S$, con la parola vuota come identità e la concatenazione come prodotto. Un omomorfismo di monoidi $h \colon S^\ast \to M$ deve mandare $s_1 \cdots s_n$ in $h(s_1) \cdots h(s_n)$, e qualsiasi scelta dei valori $h(s)$ dà un omomorfismo tramite questa formula. Quindi $\mathsf{Mon}(S^\ast, M) \cong \mathsf{Set}(S, U(M))$. Qui non serve alcuna riduzione, poiché non ci sono inversi da cancellare.

## Oggetti senza forma libera

Non ogni funtore dimenticante ha un funtore libero. Un campo generato da un insieme $S$ sarebbe un campo $K(S)$ con un'applicazione $S \to K(S)$, tale che ogni applicazione $S \to L$ in un campo $L$ si estenda a esattamente un omomorfismo di campi $K(S) \to L$. Prendi $S = \varnothing$. Allora $K(\varnothing)$ ha esattamente un omomorfismo in ogni campo. Un omomorfismo di campi è iniettivo e fissa la caratteristica. Quindi $K(\varnothing)$ si manda sia in $\mathbb{F}_2$ sia in $\mathbb{Q}$, che hanno caratteristiche $2$ e $0$ rispettivamente. Questo non è possibile, quindi il funtore dimenticante dai campi agli insiemi non ha un funtore libero. La @sec:adj-preserves dà un criterio generale di questo tipo.

::: check chk:adj-free
1. Quanti omomorfismi ci sono dal gruppo libero su $3$ lettere a $\mathbb{Z}/2$? Dal gruppo abeliano libero $\mathbb{Z}^3$ a $\mathbb{Z}/2$?
2. Sia $\varphi(a) = (1\,2)$ e $\varphi(b) = (1\,2\,3)$, come nella @fig:adj-free. Calcola $\bar\varphi(a b a^{-1})$.
3. Sia $u \colon \{c\} \to \{a, b\}$ che manda $c$ in $b$. Descrivi l'omomorfismo $F(u) \colon F(\{c\}) \to F(\{a, b\})$, e usa la @prop:adj-free-group per calcolare $\varphi(\bar\varphi \circ F(u))$ per il $\bar\varphi$ della @fig:adj-free.
:::
