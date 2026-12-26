---
title: Il gruppo libero
source: content/A3-groups/11-free-groups/02-pres-free-group.md
source_hash: "39c00932"
translator: agent
reviewed_by: ""
---

Le parole ridotte in $a$ e $b$ formano un gruppo: si moltiplicano due parole scrivendole una dopo l'altra e riducendo. Questo gruppo non soddisfa alcuna regola tranne la cancellazione di una lettera con la sua inversa. Quindi qualsiasi regola che vale in esso vale in ogni gruppo, e qualsiasi applicazione di $a$ e $b$ in un gruppo si estende a un omomorfismo.

## La definizione

::: definition def:pres-free-group (Gruppo libero)
Sia $S$ un insieme. Il **gruppo libero** $F(S)$ su $S$ è l'insieme delle parole ridotte in $S$, con prodotto $u \cdot v = \operatorname{red}(u v)$. Quando $S = \{a_1, \dots, a_k\}$ si scrive anche $F_k$, e $k$ è il rango di $F_k$.
:::

::: proposition prop:pres-free-is-group (Il gruppo libero è un gruppo)
$F(S)$ è un gruppo. Il suo elemento neutro è la parola vuota, e l'inverso di $x_1 \cdots x_n$ è $x_n^{-1} \cdots x_1^{-1}$.
:::

::: proof
Per $u, v, w$ ridotte, sia $(u \cdot v) \cdot w = \operatorname{red}(\operatorname{red}(u v) w)$ sia $u \cdot (v \cdot w) = \operatorname{red}(u \operatorname{red}(v w))$ sono forme ridotte della parola $u v w$. Per il @thm:pres-reduced-unique sono uguali. La parola vuota $1$ soddisfa $1 \cdot u = u \cdot 1 = u$. Per $u = x_1 \cdots x_n$, la parola $x_1 \cdots x_n x_n^{-1} \cdots x_1^{-1}$ si riduce a $1$ dal centro verso l'esterno, e lo stesso vale per la parola nell'ordine opposto.
:::

Identifichiamo $s \in S$ con la parola $s$ di lunghezza 1, in modo che $S \subseteq F(S)$. Una parola ridotta $x_1 \cdots x_n$ è allora il prodotto $x_1 \cdot x_2 \cdots x_n$ in $F(S)$, quindi $S$ genera $F(S)$. D'ora in poi omettiamo il punto e scriviamo $uv$ per il prodotto in $F(S)$.

*Una lettera.* Le parole ridotte in una sola lettera $a$ sono $a^n$ per $n \in \mathbb{Z}$, poiché $a$ e $a^{-1}$ non possono comparire entrambi in una parola ridotta. Il prodotto è $a^m a^n = a^{m+n}$. Quindi $F_1 \cong \mathbb{Z}$, tramite $a^n \mapsto n$.

*Due lettere.* In $F_2$ le parole ridotte $ab$ e $ba$ sono diverse, quindi $F_2$ non è abeliano. L'elemento $a$ ha ordine infinito, e così ogni elemento diverso da $1$ (@exr:pres-torsion-free).

## Il grafo di Cayley è un albero

Disegniamo il grafo di Cayley di $F_2$ rispetto ai generatori $a$ e $b$ (@def:cos-cayley-graph). Ogni vertice $w$ ha quattro vicini: $wa$, $wa^{-1}$, $wb$ e $wb^{-1}$. Un cammino da $1$ che non torna mai indietro legge una parola ridotta e termina nell'elemento che questa parola nomina. Due parole ridotte diverse nominano due elementi diversi. Quindi un cammino che non torna indietro non torna mai a un vertice già visitato, e il grafo non ha cicli. È connesso per la @prop:cos-cayley-connected, quindi è un albero, come nella @fig:pres-opening. Lo stesso vale per $F_k$: il suo grafo di Cayley è un albero in cui ogni vertice ha $2k$ vicini.

## La proprietà universale

::: theorem thm:pres-universal (La proprietà universale)
Sia $G$ un gruppo e sia $f : S \to G$ un'applicazione qualsiasi. Esiste un unico omomorfismo $\varphi : F(S) \to G$ tale che $\varphi(s) = f(s)$ per ogni $s \in S$.
:::

::: proof
Estendiamo $f$ alle lettere ponendo $f(s^{-1}) = f(s)^{-1}$. Per ogni parola $w = x_1 \cdots x_n$ poniamo $\Phi(w) = f(x_1) \cdots f(x_n)$ in $G$. Una riduzione elementare elimina qualche $x x^{-1}$, e $f(x) f(x^{-1}) = e$ in $G$, quindi non modifica $\Phi(w)$. Quindi $\Phi(w) = \Phi(\operatorname{red}(w))$. Sia $\varphi$ l'applicazione $\Phi$ sulle parole ridotte. Allora
$$ \varphi(u v) = \Phi(\operatorname{red}(u v)) = \Phi(u v) = \Phi(u) \Phi(v) = \varphi(u) \varphi(v), $$
quindi $\varphi$ è un omomorfismo con $\varphi(s) = f(s)$. Due omomorfismi che coincidono su $S$ coincidono sul gruppo generato da $S$, che è $F(S)$.
:::

Il teorema afferma che $F(S)$ non soddisfa alcuna relazione tra gli elementi di $S$ che non valga in qualche gruppo. Per esempio, $a b a^{-1} b^{-1} \neq 1$ in $F_2$, e viene mandato in $(1\ 2)(1\ 3)(1\ 2)(1\ 3) \neq e$ in $S_3$ quando $a \mapsto (1\ 2)$ e $b \mapsto (1\ 3)$.

::: proposition prop:pres-every-group (Ogni gruppo è un quoziente di un gruppo libero)
Sia $G$ un gruppo generato da un sottoinsieme $T$. Allora $G \cong F(T)/N$ per un sottogruppo normale $N$ di $F(T)$. In particolare, ogni gruppo generato da $k$ elementi è un quoziente di $F_k$.
:::

::: proof
Per il @thm:pres-universal esiste un omomorfismo $\varphi : F(T) \to G$ con $\varphi(t) = t$. La sua immagine è un sottogruppo che contiene $T$, quindi è $G$. Per il primo teorema di isomorfismo (@thm:hom-first-isomorphism), $G \cong F(T)/\ker \varphi$.
:::

## Il rango

$F_2$ è isomorfo a $F_3$? La risposta è no, e contare gli omomorfismi lo dimostra.

::: proposition prop:pres-rank (Il rango è ben definito)
Se $F(S) \cong F(T)$ per insiemi finiti $S$ e $T$, allora $|S| = |T|$.
:::

::: proof
Per il @thm:pres-universal, gli omomorfismi $F(S) \to \mathbb{Z}/2$ corrispondono alle applicazioni $S \to \mathbb{Z}/2$, e ce ne sono $2^{|S|}$. Un isomorfismo $\alpha : F(S) \to F(T)$ induce una biiezione $\psi \mapsto \psi \circ \alpha$ dagli omomorfismi $F(T) \to \mathbb{Z}/2$ a quelli $F(S) \to \mathbb{Z}/2$. Quindi $2^{|S|} = 2^{|T|}$ e $|S| = |T|$.
:::

Una seconda dimostrazione usa l'abelianizzazione. L'abelianizzazione di $F(S)$ è il gruppo abeliano libero $\mathbb{Z}^{|S|}$ (@exr:pres-abelianize-free), e gruppi isomorfi hanno abelianizzazioni isomorfe. Il rango di $\mathbb{Z}^n$ è ben definito per il @thm:fab-rank-invariant. La stessa idea mostra che $F_k$ non è generato da meno di $k$ elementi: un gruppo con $m$ generatori ha al più $2^m$ omomorfismi in $\mathbb{Z}/2$.

::: check chk:pres-free-group
1. Calcola $(a b^{-1})(b a^2)$ e $(a b)^{-1}$ in $F_2$.
2. Sia $\varphi : F_2 \to \mathbb{Z}/6$ l'omomorfismo con $\varphi(a) = 2$ e $\varphi(b) = 3$. Calcola $\varphi(a^3 b a^{-1} b)$. $\varphi$ è suriettivo?
3. Quanti vertici del grafo di Cayley di $F_3$ si trovano a distanza 2 da $1$?
:::
