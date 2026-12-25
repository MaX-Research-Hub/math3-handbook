---
title: Oggetti nulli e morfismi nulli
source: content/F6-category-theory/09-abelian-categories/01-abc-zero.md
source_hash: "2f294454"
translator: agent
reviewed_by: ""
---

Questa sezione definisce un oggetto nullo, un oggetto che è sia iniziale sia terminale. Un oggetto nullo fornisce un morfismo nullo tra due oggetti qualsiasi. Gli insiemi puntati, i gruppi e i moduli hanno oggetti nulli, gli insiemi no.

## Oggetti nulli

In $\mathsf{Ab}$ il gruppo banale $0$ ha esattamente un omomorfismo verso ogni gruppo $A$, l'applicazione $0 \mapsto 0$. Ha anche esattamente un omomorfismo da ogni gruppo $A$, l'applicazione che manda ogni elemento in $0$. Quindi $0$ è un [[initial-object|oggetto iniziale]] e un [[terminal-object|oggetto terminale]] (@def:lim-terminal). In $\mathsf{Set}$ questi due ruoli spettano a due oggetti diversi: l'insieme vuoto è iniziale e un insieme con un solo punto è terminale.

::: definition def:abc-zero (Oggetto nullo e morfismo nullo)
Sia $\mathcal{C}$ una categoria. Un **oggetto nullo** di $\mathcal{C}$ è un oggetto $0$ che è sia iniziale sia terminale. Se $\mathcal{C}$ ha un oggetto nullo $0$, allora per oggetti $X$ e $Y$ il **morfismo nullo** $0_{X, Y} \colon X \to Y$ è il composto $X \to 0 \to Y$ del morfismo unico $X \to 0$ e del morfismo unico $0 \to Y$.
:::

::: lean def:abc-zero
:::

Scriviamo $0$ per $0_{X, Y}$ quando $X$ e $Y$ sono chiari. Due oggetti nulli $0$ e $0'$ sono isomorfi tramite un unico isomorfismo $u \colon 0 \to 0'$, poiché entrambi sono iniziali. Il composto $X \to 0' \to Y$ è $X \to 0 \xrightarrow{u} 0' \to Y$, perché i morfismi entranti e uscenti da $0'$ sono unici. Questo è uguale a $X \to 0 \to Y$, quindi il morfismo nullo non dipende dalla scelta dell'oggetto nullo. Per i morfismi $f \colon Y \to Z$ e $g \colon W \to X$,
$$ f \circ 0_{X, Y} = 0_{X, Z} , \qquad 0_{X, Y} \circ g = 0_{W, Y} . $$
Infatti $f \circ 0_{X, Y}$ è $X \to 0 \to Y \to Z$, e $0 \to Y \to Z$ è l'unico morfismo $0 \to Z$. La seconda equazione è duale. Quindi un composto con un morfismo nullo da qualche parte è un morfismo nullo.

Seguono tre esempi.

1. *Insiemi puntati.* Nella categoria $\mathsf{Set}_\ast$ degli insiemi puntati $(X, x_0)$ e delle applicazioni che conservano il punto base, un insieme con un solo punto $\{\ast\}$ è un oggetto nullo. Un'applicazione $\{\ast\} \to (X, x_0)$ deve mandare $\ast$ in $x_0$. Il morfismo nullo $(X, x_0) \to (Y, y_0)$ è l'applicazione costante di valore $y_0$.
2. *Moduli.* In $\mathsf{Ab}$, in $\mathsf{Mod}_R$ e in $\mathsf{Vect}_K$, il modulo nullo $\{0\}$ è un oggetto nullo, e il morfismo nullo è l'applicazione $x \mapsto 0$. Nella categoria $\mathrm{Mat}_K$ delle matrici (@def:cat-matrices), l'oggetto $0$ è un oggetto nullo, e il morfismo nullo $m \to n$ è la matrice nulla $n \times m$.
3. *Gruppi.* In $\mathsf{Grp}$ il gruppo banale $\{e\}$ è un oggetto nullo, e il morfismo nullo $G \to H$ è l'omomorfismo banale $g \mapsto e$. Lo stesso vale nella categoria degli anelli senza unità. Nella categoria degli anelli con unità l'anello nullo è terminale ma non iniziale, poiché $\mathbb{Z}$ è iniziale.

Le categorie $\mathsf{Set}$ e $\mathsf{Top}$ non hanno un oggetto nullo. Un oggetto nullo $Z$ sarebbe iniziale, quindi $Z$ è vuoto, e terminale, quindi $Z$ ha un punto. Gli insiemi parzialmente ordinati forniscono altri esempi: un insieme parzialmente ordinato ha un oggetto nullo esattamente quando ha un elemento minimo che è anche il suo elemento massimo, cioè quando ha un solo elemento.

## Morfismi che si annullano

Un morfismo nullo ci permette di dire che un morfismo «è nullo» senza ricorrere agli elementi. Un omomorfismo $f \colon A \to B$ di gruppi abeliani si annulla su un sottogruppo $K$ esattamente quando $f \circ k = 0$ per l'inclusione $k \colon K \to A$. Il nucleo di $f$ è il più grande sottogruppo con questa proprietà. La @sec:abc-kernels trasforma questo in una definizione di nucleo in qualsiasi categoria con morfismi nulli, e il nucleo di un'applicazione di insiemi puntati è la controimmagine del punto base.

Una categoria può avere morfismi nulli senza un oggetto nullo. Basta scegliere, per ogni $X$ e $Y$, un morfismo $0_{X, Y}$ tale che valgano le due equazioni qui sopra. Mathlib adotta questa come nozione di morfismo nullo. In questo capitolo tutte le categorie con morfismi nulli hanno un oggetto nullo, e i morfismi nulli sono quelli della @def:abc-zero.

::: check chk:abc-zero
1. In $\mathsf{Set}_\ast$, descrivi il morfismo nullo da $(\{a, b\}, a)$ a $(\{c, d\}, d)$.
2. La categoria dei campi ha un oggetto nullo?
3. Sia $0$ un oggetto nullo di $\mathcal{C}$. Dimostra che $1_0$ è il morfismo nullo $0 \to 0$, e che $1_X = 0_{X, X}$ solo se $X$ è un oggetto nullo.
:::
