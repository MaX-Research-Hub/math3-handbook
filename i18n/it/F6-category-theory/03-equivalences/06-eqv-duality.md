---
title: Dualità
source: content/F6-category-theory/03-equivalences/06-eqv-duality.md
source_hash: "c77085ff"
translator: agent
reviewed_by: ""
---

Alcune delle equivalenze più utili invertono le frecce. Uno spazio e il suo duale, un insieme e il suo insieme delle parti, un gruppo e i suoi caratteri: in ogni caso un'applicazione in un verso dà un'applicazione nell'altro verso.

## Equivalenze duali

::: definition def:eqv-dual (Equivalenza duale)
Un'**equivalenza duale** tra $\mathcal{C}$ e $\mathcal{D}$ è un'equivalenza di categorie $\mathcal{C}^{\mathrm{op}} \simeq \mathcal{D}$. Allora $\mathcal{C}$ e $\mathcal{D}$ sono **dualmente equivalenti**.
:::

::: lean def:eqv-dual
:::

Scritta esplicitamente, un'equivalenza duale è una coppia di funtori contravarianti $F \colon \mathcal{C} \to \mathcal{D}$ e $G \colon \mathcal{D} \to \mathcal{C}$ con isomorfismi naturali $1_{\mathcal{C}} \cong G \circ F$ e $1_{\mathcal{D}} \cong F \circ G$. Il composto di due funtori contravarianti è covariante, quindi entrambi i composti sono funtori nel senso usuale. Per il criterio, un funtore contravariante fa parte di un'equivalenza duale esattamente quando ogni applicazione $\mathcal{C}(X, Y) \to \mathcal{D}(F(Y), F(X))$ è una biiezione e ogni oggetto di $\mathcal{D}$ è isomorfo a qualche $F(X)$.

## Spazi di dimensione finita

::: theorem thm:eqv-dual-vect (Lo spazio duale è una dualità)
Il funtore $V \mapsto V^{*}$, $T \mapsto T'$ è un'equivalenza duale di $\mathsf{FinVect}_K$ con sé stessa. Quindi $\mathsf{FinVect}_K^{\mathrm{op}} \simeq \mathsf{FinVect}_K$.
:::

::: proof
Sia $D \colon \mathsf{FinVect}_K^{\mathrm{op}} \to \mathsf{FinVect}_K$ il funtore dello spazio duale, e prendiamo come candidato inverso $D$ stesso, letto come funtore contravariante nell'altro verso. Entrambi i composti mandano $V$ in $V^{**}$ e $T$ in $T''$. Le applicazioni di valutazione $E_V \colon V \to V^{**}$ sono naturali per il @thm:fnt-double-dual, e sono isomorfismi in dimensione finita (@thm:dual-double-dual). Quindi $E$ è un isomorfismo naturale $1 \Rightarrow D \circ D^{\mathrm{op}}$ di funtori su $\mathsf{FinVect}_K$. Letti nella categoria opposta, gli inversi $E_V^{-1}$ danno un isomorfismo naturale $1 \Rightarrow D^{\mathrm{op}} \circ D$ su $\mathsf{FinVect}_K^{\mathrm{op}}$. La @fig:eqv-dual-vect mostra il quadrato di naturalità di $E$.
:::

::: lean thm:eqv-dual-vect
:::

Le due direzioni dell'algebra lineare si incontrano qui. Il Capitolo 2 ha mostrato che su $\mathbb{Q}$ nessuna famiglia di isomorfismi $V \to V^{*}$ è naturale (@thm:fnt-no-natural-dual). Il teorema dice qualcosa di diverso: la categoria è equivalente alla sua opposta, e l'equivalenza è quella duale. Un sottospazio $U \subseteq V$ va in un quoziente $V^{*} \to U^{*}$, un'applicazione iniettiva va in una suriettiva, e il nucleo di $T$ corrisponde al conucleo di $T'$.

::: figure fig:eqv-dual-vect {fig=f6-eqv-dual-vect width=0.8}
Lo spazio duale inverte le frecce. In alto: un'applicazione lineare $T \colon V \to W$. Al centro: il suo duale $T' \colon W^{*} \to V^{*}$. In basso: $T'' \colon V^{**} \to W^{**}$, con le applicazioni di valutazione nel colore d'accento. Il programma lavora sul campo con due elementi, con $V = K^2$ e $W = K^3$. Verifica che $T \mapsto T'$ è una biiezione tra le $64$ applicazioni lineari $V \to W$ e le $64$ applicazioni lineari $W^{*} \to V^{*}$, e che $T'' \circ E_V = E_W \circ T$ per ciascuna di esse.
:::

## Insiemi finiti e algebre di Boole

Un'algebra di Boole è un insieme $B$ con operazioni $\wedge$ e $\vee$, un complemento $b \mapsto b'$ ed elementi $0$ e $1$. Le operazioni $\wedge$ e $\vee$ sono associative e commutative e sono distributive l'una rispetto all'altra, e vale $b \vee 0 = b \wedge 1 = b$, $b \vee b' = 1$ e $b \wedge b' = 0$. L'insieme delle parti $\mathcal{P}(X)$ con $\cap$, $\cup$, il complemento, $\varnothing$ e $X$ è l'esempio principale. Tutte le leggi sui sottoinsiemi di un insieme che usano solo queste operazioni seguono dagli assiomi. L'ordine $b \le c$ significa $b \wedge c = b$. Un omomorfismo di algebre di Boole conserva $\wedge$, $\vee$, il complemento, $0$ e $1$. Sia $\mathsf{FinBool}$ la categoria delle algebre di Boole finite e dei loro omomorfismi.

Un'applicazione $f \colon X \to Y$ dà la controimmagine $f^{-1} \colon \mathcal{P}(Y) \to \mathcal{P}(X)$, e $f^{-1}$ conserva intersezioni, unioni e complementi. Questo è il funtore contravariante delle parti del Capitolo 2, ora con valori in $\mathsf{FinBool}$.

::: theorem thm:eqv-boolean (Insiemi finiti e algebre di Boole finite)
Il funtore contravariante $\mathcal{P} \colon \mathsf{FinSet} \to \mathsf{FinBool}$, $X \mapsto \mathcal{P}(X)$, $f \mapsto f^{-1}$, è un'equivalenza duale. Quindi $\mathsf{FinSet}^{\mathrm{op}} \simeq \mathsf{FinBool}$.
:::

::: proof
*Pienamente fedele.* Siano $X$ e $Y$ insiemi finiti e $h \colon \mathcal{P}(X) \to \mathcal{P}(Y)$ un omomorfismo. Gli insiemi $h(\{x\})$, con $x \in X$, sono a due a due disgiunti, poiché $\{x\} \cap \{x_1\} = \varnothing$ per $x \ne x_1$ e $h(\varnothing) = \varnothing$. La loro unione è $h(X) = Y$, poiché $X$ è l'unione finita dei suoi punti. Quindi ogni $y \in Y$ appartiene a esattamente un insieme $h(\{x\})$, e si pone $f(y) = x$. Allora $h(S)$ è l'unione degli $h(\{x\})$ per $x \in S$, cioè $\{y : f(y) \in S\} = f^{-1}(S)$. Quindi $h = f^{-1}$. L'applicazione $f$ è determinata da $h$, poiché $f^{-1}(\{x\}) = h(\{x\})$. Quindi $f \mapsto f^{-1}$ è una biiezione dalle applicazioni $Y \to X$ agli omomorfismi $\mathcal{P}(X) \to \mathcal{P}(Y)$.

*Ogni algebra di Boole finita è un insieme delle parti.* Sia $B$ finita. Un atomo è un elemento minimale di $B \setminus \{0\}$. Sia $A$ l'insieme degli atomi e $h(b) = \{a \in A : a \le b\}$. Per un atomo $a$ e qualsiasi $b$, l'elemento $a \wedge b$ è $0$ oppure $a$, poiché $a \wedge b \le a$. Se $a \wedge b = 0$, allora $a = a \wedge (b \vee b') = a \wedge b'$. Quindi $a$ sta sotto $b$ oppure sotto $b'$, e non sotto entrambi, poiché $b \wedge b' = 0$. Perciò $h(b') = A \setminus h(b)$. Inoltre $a \le b \wedge c$ esattamente quando $a \le b$ e $a \le c$, quindi $h(b \wedge c) = h(b) \cap h(c)$. Per De Morgan, $h$ conserva anche $\vee$, e $h(0) = \varnothing$, $h(1) = A$. Quindi $h$ è un omomorfismo $B \to \mathcal{P}(A)$.

Ogni elemento $b \ne 0$ ha un atomo sotto di esso, poiché $B$ è finito. Se $b \ne c$, allora $b \wedge c' \ne 0$ oppure $c \wedge b' \ne 0$, altrimenti si avrebbe $b \le c \le b$. Un atomo sotto $b \wedge c'$ sta in $h(b)$ e non in $h(c)$, quindi $h$ è iniettiva. Per $S \subseteq A$, sia $s$ il risultato di $\vee$ applicato a tutti gli elementi di $S$. Un atomo $a \notin S$ interseca ogni $t \in S$ in $0$, poiché $a \wedge t$ è $0$ oppure è uguale sia ad $a$ sia a $t$. Quindi $a \wedge s = 0$ per distributività, e $h(s) = S$. Quindi $h$ è un isomorfismo $B \cong \mathcal{P}(A)$, e $\mathcal{P}$ raggiunge ogni oggetto a meno di isomorfismo.
:::

::: lean thm:eqv-boolean
:::

Quindi un'algebra di Boole finita ha $2^n$ elementi, e un omomorfismo $\mathcal{P}(X) \to \mathcal{P}(Y)$ è la controimmagine di esattamente un'applicazione $Y \to X$. Ce ne sono $|X|^{|Y|}$. La @fig:eqv-boolean ne mostra una.

::: figure fig:eqv-boolean {fig=f6-eqv-boolean width=0.85}
La controimmagine dell'applicazione $f \colon \{1, 2, 3\} \to \{a, b\}$ con $f(1) = f(2) = a$ e $f(3) = b$. A sinistra: l'algebra di Boole $\mathcal{P}(\{a, b\})$ come quadrato. A destra: $\mathcal{P}(\{1, 2, 3\})$ come cubo. Le frecce nel colore d'accento mandano $\{a\}$ in $\{1, 2\}$ e $\{b\}$ in $\{3\}$. Il programma verifica che $f^{-1}$ è un omomorfismo, e conta tutti gli omomorfismi da $\mathcal{P}(\{a, b\})$ a $\mathcal{P}(\{1, 2, 3\})$: ce ne sono $2^3 = 8$, uno per ogni applicazione $\{1, 2, 3\} \to \{a, b\}$.
:::

Con i sottoinsiemi scritti come maschere di bit, la controimmagine è un ciclo breve. Il bit $i$ della maschera di $f^{-1}(S)$ è attivo quando il bit $f(i)$ della maschera di $S$ è attivo.

::: algorithm alg:eqv-boolean (Immagine inversa su maschere di bit)
1. per ogni sottoinsieme $S$ di $\{0, \dots, n - 1\}$, come maschera da $0$ a $2^n - 1$
2. | per ogni $i$ da $0$ a $m - 1$
3. | | se $f(i) \in S$, metti $i$ in $f^{-1}(S)$
:::

::: lean alg:eqv-boolean
:::

```go file=examples/F6/equiv/equiv.go region=boolean
out := make([]int, 1<<n)
for S := range out {
    for i, v := range f {
        if S&(1<<v) != 0 {
            out[S] |= 1 << i // i is in f^{-1}(S) when f(i) is in S
        }
    }
}
```

Il test `TestInverseImageIsABooleanMap` prende $f = (0, 0, 1)$ da tre punti a due. Verifica che la tabella conserva i complementi, le unioni e le intersezioni, e che manda $\varnothing$ in $\varnothing$ e l'insieme totale nell'insieme totale.

## Gruppi abeliani finiti

Per un gruppo abeliano finito $A$, il gruppo dei caratteri è $\widehat{A} = \operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z})$, come nell'@exr:fnt-character-dual.

::: proposition prop:eqv-finite-abelian (I gruppi abeliani finiti sono duali di sé stessi) {lean="none: Mathlib gives the double dual bijection for one finite abelian group but has no category of finite abelian groups, no dual functor and no natural double dual isomorphism, and building these is long"}
Il funtore contravariante $A \mapsto \widehat{A}$ è un'equivalenza duale della categoria dei gruppi abeliani finiti con sé stessa.
:::

::: proof
Per l'@exr:fnt-character-dual, $A \mapsto \widehat{A}$ è un funtore contravariante dai gruppi abeliani finiti a sé stessi, e le applicazioni $A \to \widehat{\widehat{A}}$ formano un isomorfismo naturale dal funtore identità al composto. Questa è la dimostrazione del @thm:eqv-dual-vect con $\mathbb{Q}/\mathbb{Z}$ al posto di $K$.
:::

Come per gli spazi, $A \cong \widehat{A}$ per ogni gruppo abeliano finito, attraverso i suoi fattori invarianti, ma nessun tale isomorfismo è naturale (@exr:fnt-character-dual).

## Tre dualità celebri

Le dualità di questa sezione hanno versioni più ampie, ciascuna un teorema fondamentale del proprio campo. Qui le nominiamo senza dimostrarle.

1. *Stone.* Ogni algebra di Boole è isomorfa all'algebra dei sottoinsiemi chiusi e aperti di uno spazio compatto di Hausdorff con una base di tali insiemi. Le algebre di Boole sono dualmente equivalenti a questi spazi [@stone1936; @stone1937]. Per un'algebra di Boole finita lo spazio è lo spazio finito discreto dei suoi atomi, il che è il @thm:eqv-boolean.
2. *Gelfand.* Le $C^{*}$-algebre commutative con unità sono dualmente equivalenti agli spazi compatti di Hausdorff, tramite $X \mapsto C(X, \mathbb{C})$.
3. *Pontryagin.* I gruppi abeliani localmente compatti sono dualmente equivalenti a sé stessi, tramite i caratteri a valori nella circonferenza. Per un gruppo finito questi sono i caratteri della @prop:eqv-finite-abelian, poiché gli elementi di ordine finito della circonferenza $\mathbb{R}/\mathbb{Z}$ formano $\mathbb{Q}/\mathbb{Z}$, e un carattere di un gruppo finito prende valori tra questi.

In ogni caso uno spazio è descritto da un'algebra di funzioni su di esso, e un'applicazione tra spazi dall'omomorfismo di algebre che induce, che va nel verso opposto.

::: check chk:eqv-duality
1. Nella dualità del @thm:eqv-dual-vect, che cosa diventa un'applicazione lineare iniettiva? Che cosa diventa lo spazio nullo?
2. Quanti omomorfismi di algebre di Boole ci sono da $\mathcal{P}(\{1, 2\})$ a $\mathcal{P}(\{1, 2, 3\})$? Da $\mathcal{P}(\{1, 2, 3\})$ a $\mathcal{P}(\{1, 2\})$?
3. Quale insieme finito corrisponde all'algebra di Boole con $2$ elementi? A quella con $1$ elemento?
:::
