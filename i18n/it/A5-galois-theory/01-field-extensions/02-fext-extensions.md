---
title: Estensioni e grado
source: content/A5-galois-theory/01-field-extensions/02-fext-extensions.md
source_hash: "58a1f4fb"
translator: agent
reviewed_by: ""
---

In ogni campo della @sec:fext-examples un campo più piccolo è contenuto in uno più grande, e il più grande è uno spazio vettoriale sul più piccolo. Questa sezione dà un nome alla coppia e ai campi che stanno tra i suoi due estremi.

## Estensioni di campi

::: definition def:fext-extension (Estensione di campi)
Un **sottocampo** di un campo $L$ è un sottoinsieme $K$ che contiene $0$ e $1$ ed è chiuso rispetto a somme, opposti, prodotti e inversi di elementi non nulli. Un'**estensione di campi** $L/K$ è un campo $L$ insieme a un suo sottocampo $K$. Leggiamo $L/K$ come «$L$ sopra $K$» e diciamo che $L$ è un'estensione di $K$.
:::

::: lean def:fext-extension
:::

La barra non è un quoziente. Un sottocampo è un campo con le operazioni di $L$, e ogni sottocampo di $L$ contiene il campo primo di $L$, una copia di $\mathbb{Q}$ o di $\mathbb{F}_p$ (@sec:fld-fields). Quindi ogni campo è un'estensione del proprio campo primo.

::: example ex:fext-extension-examples (Estensioni)
1. $\mathbb{C}/\mathbb{R}$, $\mathbb{R}/\mathbb{Q}$ e $\mathbb{C}/\mathbb{Q}$.
2. $\mathbb{Q}(\sqrt 2)/\mathbb{Q}$, $\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}(\sqrt 2)$ e $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ della @sec:fext-examples.
3. $\mathbb{F}_4/\mathbb{F}_2$, dove $\mathbb{F}_2$ è il sottocampo $\{0, 1\}$ di $\mathbb{F}_4$.
4. Il campo $K(x)$ delle funzioni razionali $f/g$ con $f, g \in K[x]$ e $g \neq 0$, campo delle frazioni di $K[x]$ (@def:idom-field-of-fractions), è un'estensione di $K$, che vi sta dentro come funzioni costanti.
5. Non è un'estensione: $\mathbb{Z} \subset \mathbb{Q}$, poiché $\mathbb{Z}$ non è un campo.
:::

Spesso il campo più piccolo non è un sottoinsieme del più grande, ma vi viene mandato dentro. In $\mathbb{F}_2[x]/(x^2 + x + 1)$ gli elementi di $\mathbb{F}_2$ sono le classi delle costanti, non le costanti stesse. La proposizione seguente mostra che non si perde nulla quando identifichiamo $K$ con la sua immagine.

::: proposition prop:fext-hom-injective (Gli omomorfismi di campi sono iniettivi)
Siano $K$ e $L$ campi. Ogni omomorfismo di anelli $\sigma \colon K \to L$ è iniettivo e la sua immagine $\sigma(K)$ è un sottocampo di $L$ isomorfo a $K$.
:::

::: proof
Il kernel di $\sigma$ è un ideale di $K$. Un campo ha come ideali solo $(0)$ e $K$ (@sec:rng-ideals). Il kernel non è $K$, poiché $\sigma(1) = 1 \neq 0$. Quindi è $(0)$ e $\sigma$ è iniettivo. L'immagine è chiusa rispetto a somme, prodotti e opposti. È chiusa rispetto agli inversi perché $\sigma(a)\sigma(a^{-1}) = \sigma(1) = 1$.
:::

::: lean prop:fext-hom-injective
:::

Quindi un omomorfismo $K \to L$ fa di $L$ un'estensione di una copia di $K$, e noi la trattiamo come un'estensione di $K$. La costruzione del @thm:rquo-adjoin-root, è l'esempio principale: per un $f \in K[x]$ irriducibile, il campo $K[x]/(f)$ è un'estensione di $K$ in cui $f$ ha una radice.

## Il grado

Un'estensione $L/K$ fa di $L$ uno spazio vettoriale su $K$: sommi elementi di $L$ e moltiplicali per elementi di $K$. In A2 abbiamo definito il [[extension-degree|grado dell'estensione]] come la dimensione $[L : K] = \dim_K L$ (@def:fld-extension-degree).

::: definition def:fext-finite (Estensione finita)
Un'estensione $L/K$ è un'**estensione finita** quando $[L : K]$ è finito. Altrimenti scriviamo $[L : K] = \infty$ e l'estensione è infinita.
:::

::: lean def:fext-finite
:::

La parola «finita» si riferisce alla dimensione, non al numero di elementi: $\mathbb{Q}(\sqrt 2)/\mathbb{Q}$ è un'estensione finita di campi infiniti.

::: example ex:fext-degrees (Gradi)
1. $[\mathbb{C} : \mathbb{R}] = 2$, con base $1$, $i$.
2. $[\mathbb{Q}(\sqrt 2) : \mathbb{Q}] = 2$, $[\mathbb{Q}(\sqrt 2, \sqrt 3) : \mathbb{Q}] = 4$ e $[\mathbb{Q}(\sqrt[3]{2}) : \mathbb{Q}] = 3$, con le basi della @sec:fext-examples.
3. $[\mathbb{F}_4 : \mathbb{F}_2] = 2$, con base $1$, $\alpha$.
4. $[\mathbb{R} : \mathbb{Q}] = \infty$. In A2 abbiamo dimostrato di più: ogni base di $\mathbb{R}$ su $\mathbb{Q}$ è non numerabile (@prop:fld-r-over-q).
5. $[K(x) : K] = \infty$, poiché le potenze $1, x, x^2, \dots$ sono linearmente indipendenti su $K$.
:::

::: proposition prop:fext-degree-one (Grado uno)
$[L : K] = 1$ esattamente quando $L = K$.
:::

::: proof
Se $L = K$, allora $\{1\}$ è una base. Se $[L : K] = 1$, allora $\{1\}$ è una base, poiché $1 \neq 0$ e la dimensione è 1. Quindi ogni elemento di $L$ è $c \cdot 1 = c$ con $c \in K$.
:::

::: lean prop:fext-degree-one
:::

In A2 abbiamo usato il grado per contare gli elementi: un campo finito $F$ di caratteristica $p$ ha $p^n$ elementi, dove $n = [F : \mathbb{F}_p]$ (@prop:fld-finite-field-size). Il Capitolo 5 mostra che esiste un campo con $p^n$ elementi per ogni primo $p$ e ogni $n \geq 1$.

## Campi intermedi

::: definition def:fext-intermediate (Campo intermedio)
Sia $L/K$ un'estensione. Un **campo intermedio** di $L/K$ è un sottocampo $E$ di $L$ con $K \subseteq E \subseteq L$. I campi intermedi, ordinati per inclusione, formano il **reticolo dei campi intermedi** di $L/K$.
:::

::: lean def:fext-intermediate
:::

I due estremi $K$ e $L$ sono campi intermedi. L'intersezione di qualsiasi famiglia di campi intermedi è ancora un campo intermedio, poiché ogni condizione della @def:fext-intermediate vale in ciascuno di essi. Quindi due campi intermedi $E$ e $F$ hanno un più grande campo intermedio contenuto in entrambi, $E \cap F$. Hanno anche un più piccolo campo intermedio contenente entrambi, l'intersezione di tutti i sottocampi che contengono $E$ e $F$. La @sec:fext-tower lo chiama composto $EF$. Queste due operazioni fanno dell'insieme dei campi intermedi un reticolo, nel senso del [[subgroup-lattice|reticolo dei sottogruppi]] di A3 (@sec:cos-lattice).

::: example ex:fext-sqrt23-lattice (Cinque campi intermedi)
L'estensione $\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$ ha almeno cinque campi intermedi: $\mathbb{Q}$, $\mathbb{Q}(\sqrt 2)$, $\mathbb{Q}(\sqrt 3)$, $\mathbb{Q}(\sqrt 6)$ e $\mathbb{Q}(\sqrt 2, \sqrt 3)$ (@fig:fext-sqrt2-sqrt3-lattice). I tre in mezzo sono diversi tra loro. Per esempio $\sqrt 3 \notin \mathbb{Q}(\sqrt 2)$ per l'@ex:fld-tower-sqrt2-sqrt3, e $\sqrt 6 \notin \mathbb{Q}(\sqrt 2)$, perché altrimenti $\sqrt 3 = \sqrt 6/\sqrt 2$ vi starebbe. L'@exr:fext-sqrt6-sqrt3 tratta la terza coppia. Ciascuno dei tre ha grado 2 su $\mathbb{Q}$, e la @sec:fext-tower mostra che ogni campo intermedio diverso dai due estremi ha grado 2. Il Capitolo 6 dimostra che non ce ne sono altri.
:::

::: figure fig:fext-sqrt2-sqrt3-lattice {fig=a5-fext-sqrt2-sqrt3-lattice width=0.6}
I cinque campi intermedi di $\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$ come un rombo, con il campo più grande in cima. Ogni spigolo è un'inclusione di grado 2, scritta sullo spigolo stesso. I tre campi della riga centrale si incontrano in $\mathbb{Q}$, e due qualsiasi di essi generano tutto il campo.
:::

Non ogni reticolo dei campi intermedi è così piccolo. L'estensione $\mathbb{R}/\mathbb{Q}$ ha un numero non numerabile di campi intermedi, per esempio i campi $\mathbb{Q}(t)$ per i numeri trascendenti $t$ della @sec:fext-algebraic. Il Capitolo 4 dimostra che un'estensione finita in caratteristica 0 ha solo un numero finito di campi intermedi. La teoria di Galois calcola il reticolo per molte estensioni finite, come immagine speculare di un reticolo di sottogruppi.

::: pitfall pit:fext-quotient-slash (La barra non è un quoziente)
La notazione $L/K$ sembra il quoziente $G/H$ di A3 o $R/I$ di A4, ma è solo un nome per la coppia. Un campo non ha ideali a parte $(0)$ e sé stesso, quindi «$L$ diviso $K$» non ha significato. Il grado $[L : K]$ è una dimensione, e non è il numero di elementi di un quoziente.
:::

::: check chk:fext-extensions
1. $\mathbb{Q}(i)$ è un sottocampo di $\mathbb{R}$? Di $\mathbb{C}$?
2. Quanto vale $[\mathbb{C} : \mathbb{C}]$? Quanto vale $[\mathbb{Q}(\sqrt 2) : \mathbb{Q}(\sqrt 2)]$?
3. Trova un'estensione di campi di grado 2 in cui entrambi i campi sono finiti.
4. Perché $\mathbb{Q}(\sqrt 2) \cap \mathbb{Q}(\sqrt 3) = \mathbb{Q}$?
:::
