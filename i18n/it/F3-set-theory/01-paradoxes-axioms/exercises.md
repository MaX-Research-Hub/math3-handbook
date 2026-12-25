---
title: Esercizi
source: content/F3-set-theory/01-paradoxes-axioms/exercises.md
source_hash: "aac1b5a3"
translator: agent
reviewed_by: ""
---

::: exercise exr:zfc-union-power {level=1}
Sia $A = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$ e $B = \{\{\emptyset\}, \{\{\emptyset\}\}\}$. Calcola ogni insieme e indica gli assiomi che lo fanno esistere come insieme.

1. $\bigcup A$, $\bigcup B$ e $\bigcup \bigcup B$.
2. $A \cap B$, $A \cup B$ e $A \setminus B$.
3. $\mathcal{P}(B)$ e $\mathcal{P}(\bigcup B)$.
:::

::: exercise exr:zfc-which-sets {level=1}
Quali di queste classi sono insiemi? Per ogni insieme, indica gli assiomi che lo garantiscono. Per ogni classe propria, dai un motivo, con il @thm:zfc-no-universal-set o il ragionamento della sua dimostrazione.

1. $\{x : x \subseteq \omega\}$.
2. $\{x : x = x\}$.
3. $\{x \in \omega : x \notin x\}$.
4. $\{x : \emptyset \in x\}$.
5. $\{x : x \in a \text{ oppure } x \in b\}$, per insiemi $a$ e $b$.
:::

::: exercise exr:zfc-formulas {level=1}
Scrivi ogni enunciato come formula in $\in$ e $=$ soltanto, come nell'@ex:zfc-abbreviations.

1. $x \subseteq y$.
2. $z = \{x, y\}$.
3. $z = \bigcup x$.
4. $z = \mathcal{P}(x)$.
:::

::: exercise exr:zfc-codes-small {level=1}
Usa il @thm:zfc-ackermann.

1. Trova i codici di $\{\{\emptyset\}, \{\{\emptyset\}\}\}$, di $\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$ e di $\{\{\emptyset, \{\emptyset\}\}\}$.
2. Scrivi $d(20)$ e $d(100)$ come insiemi, usando solo $\emptyset$ e graffe.
3. Quali degli insiemi $d(0), \dots, d(15)$ hanno esattamente due elementi?
:::

::: exercise exr:zfc-no-universal {level=2}
Sia $A$ un insieme e sia $r_A = \{x \in A : x \notin x\}$.

1. Dimostra che $r_A \notin A$, con il ragionamento della contraddizione di Russell.
2. Deduci che $\mathcal{P}(A) \not\subseteq A$ per ogni insieme $A$, senza usare il teorema di Cantor.
3. Deduci di nuovo il @thm:zfc-no-universal-set dal punto 2.
:::

::: exercise exr:zfc-separation-replacement {level=2}
Questo esercizio esamina la dimostrazione della @prop:zfc-replacement-separation.

1. Sia $A = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$ e $\varphi(x) = (x \ne \emptyset)$. Scegli $a$, scrivi la formula $\psi(x, y)$ della dimostrazione e calcola $F(x)$ per ogni $x \in A$ e l'immagine $F[A]$.
2. La dimostrazione sceglie un valore $a$ che soddisfa $\varphi$. Perché non si può usare lo stesso insieme fisso, come $\emptyset$, per ogni formula $\varphi$?
3. Usa lo stesso metodo per dimostrare che $A \setminus B$ è un insieme quando $A \setminus B \ne \emptyset$, con il rimpiazzamento al posto della separazione.
:::

::: exercise exr:zfc-pairing-replacement {level=2}
Questo esercizio segue la @prop:zfc-pairing-from-replacement.

1. Dimostra che $\mathcal{P}(\emptyset) = \{\emptyset\}$ e $\mathcal{P}(\{\emptyset\}) = \{\emptyset, \{\emptyset\}\}$, con l'assioma di estensionalità.
2. Usa il rimpiazzamento su $\{\emptyset\}$ per dimostrare che $\{a\}$ è un insieme per ogni insieme $a$, senza l'assioma della coppia.
3. Nella dimostrazione della proposizione, qual è l'immagine quando $a = b$?
4. Quale assioma garantisce l'esistenza di $\emptyset$ in questa dimostrazione? Sai indicare un secondo assioma che farebbe lo stesso lavoro?
:::

::: exercise exr:zfc-no-loops {level=2}
Usa l'assioma di fondazione.

1. Dimostra che non esistono insiemi $a, b, c$ con $a \in b$, $b \in c$ e $c \in a$.
2. Dimostra che non esistono insiemi $a_1, \dots, a_n$ con $a_1 \in a_2 \in \dots \in a_n \in a_1$, per ogni $n \ge 1$.
3. Dimostra che $x \ne \{x\}$ e $x \ne \{\{x\}\}$ per ogni insieme $x$.
:::

::: exercise exr:zfc-intersection {level=2}
Questo esercizio segue la @prop:zfc-intersection-set.

1. Dimostra che $\bigcap \{A, B\} = A \cap B$.
2. Dimostra che $\bigcap \mathcal{F} \subseteq X$ per ogni $X \in \mathcal{F}$, e che $\bigcap \mathcal{F} \subseteq \bigcup \mathcal{F}$ per ogni $\mathcal{F}$ non vuoto.
3. La formula che definisce $\bigcap \mathcal{F}$ è $\forall y \, (y \in \mathcal{F} \to x \in y)$. Quale classe definisce quando $\mathcal{F} = \emptyset$? È un insieme?
:::

::: exercise exr:zfc-hf-power-code {level=2}
Sia $x \in \mathrm{HF}$ con codice $n = c(x)$. Chiama $m$ una *sottomaschera* di $n$ se ogni bit a 1 di $m$ è un bit a 1 di $n$.

1. Dimostra che $y \subseteq x$ esattamente quando $c(y)$ è una sottomaschera di $n$.
2. Deduci che $c(\mathcal{P}(x)) = \sum 2^m$, dove la somma è estesa alle sottomaschere $m$ di $n$.
3. Calcola i codici di $\mathcal{P}(d(3))$ e $\mathcal{P}(d(5))$, e verifica il primo con l'@ex:zfc-codes.
:::

::: exercise exr:zfc-rank-codes {level=2 compute=true}
Gli insiemi di $H_5$ hanno codici da $0$ a $65535$, per il @thm:zfc-ackermann. Il Capitolo 10 mostra che sono gli insiemi di rango al più 4. Un insieme $x$ è *transitivo* se ogni elemento di $x$ è un sottoinsieme di $x$.

1. Dimostra che $d(n)$ è transitivo esattamente quando, per ogni bit a 1 $i$ di $n$, ogni bit a 1 di $i$ è un bit a 1 di $n$.
2. Con il pacchetto `examples/F3/hfset`, oppure con un tuo programma, elenca i codici minori di 64 degli insiemi transitivi.
3. Conta gli insiemi transitivi in $H_4$ e in $H_5$.
:::

::: exercise exr:zfc-singletons-proper {level=3}
Sia $\mathbf{S} = \{x : \exists y \; x = \{y\}\}$ la classe di tutti i singoletti.

1. Dimostra che se $\mathbf{S}$ fosse un insieme, allora $\bigcup \mathbf{S}$ sarebbe un insieme che contiene ogni insieme.
2. Deduci che $\mathbf{S}$ è una classe propria.
3. Dimostra allo stesso modo che la classe di tutti gli insiemi con esattamente due elementi è propria.
:::

::: exercise exr:zfc-successors-differ {level=3}
Sia $s_0 = \emptyset$ e $s_{n+1} = S(s_n) = s_n \cup \{s_n\}$. Non usare l'assioma di fondazione.

1. Dimostra per induzione forte su $n$ che $s_n = \{s_0, \dots, s_{n-1}\}$ e che $s_n$ ha esattamente $n$ elementi.
2. Deduci che $s_m \ne s_n$ per $m \ne n$.
3. Deduci che ogni insieme induttivo è infinito.
:::

::: exercise exr:zfc-hf-finite {level=3}
Chiama un insieme $x$ *ereditariamente finito nel secondo senso* se ogni insieme $y$ su una catena finita $x = y_0 \ni y_1 \ni \dots \ni y_k = y$ è finito. Puoi usare un fatto del Capitolo 2: gli insiemi su tali catene formano un insieme $T(x)$, e $T(x)$ contiene ogni elemento di ciascuno dei suoi elementi.

1. Dimostra che ogni $x \in \mathrm{HF}$ è ereditariamente finito nel secondo senso.
2. Usa l'assioma di fondazione sull'insieme $\{y \in T(x) : y \notin \mathrm{HF}\}$ per dimostrare il viceversa.
3. Dove il punto 2 usa la fondazione? Sai indicare un insieme, in una teoria senza fondazione, per cui il viceversa non vale?
:::

::: exercise exr:zfc-hf-arith {level=3}
Siano $x, y \in \mathrm{HF}$ con codici $m = c(x)$ e $n = c(y)$. Scrivi $\mathbin{|}$, $\mathbin{\&}$ per l'or e l'and tra bit.

1. Dimostra che $c(x \cup y) = m \mathbin{|} n$ e $c(x \cap y) = m \mathbin{\&} n$.
2. Dimostra che $c(\{x, y\}) = 2^m \mathbin{|} 2^n$, e che $c(\bigcup x)$ è l'or tra bit dei codici degli elementi di $x$.
3. Dimostra che $c(S(x)) = m + 2^m$. Quale fatto su $x$ viene usato?
4. Calcola i codici di $S(d(3))$ e di $\bigcup d(11)$.
:::

::: exercise exr:zfc-hf-foundation {level=3}
Questo esercizio dà una seconda dimostrazione che la fondazione vale in $\mathrm{HF}$, usando gli stadi $H_n$ al posto dei codici.

1. Sia $x \in \mathrm{HF}$ non vuoto e sia $n$ il numero minimo tale che $x \cap H_n \ne \emptyset$. Prendi $y \in x \cap H_n$. Dimostra che $y \cap x = \emptyset$.
2. Dimostra che la dimostrazione non usa l'assioma di fondazione per tutti gli insiemi. Quindi $\mathrm{HF}$ soddisfa la fondazione anche in una teoria in cui qualche insieme è elemento di sé stesso.
3. Dimostra che non esiste una successione infinita $x_0 \ni x_1 \ni x_2 \ni \dots$ con $x_0 \in \mathrm{HF}$.
:::

::: exercise exr:zfc-fraenkel {level=4 source=fraenkel1922}
Fraenkel osservò nel 1922 che gli assiomi di Zermelo del 1908 danno ciascuno degli insiemi $\omega, \mathcal{P}(\omega), \mathcal{P}(\mathcal{P}(\omega)), \dots$ ma nessun insieme che li contenga tutti. Sia $W_0 = \omega$, $W_{n+1} = W_n \cup \mathcal{P}(W_n)$ e sia $\mathbf{M}$ la classe degli insiemi in qualche $W_n$. Lavora in ZFC.

1. Dimostra che ogni $W_n$ è transitivo: ogni elemento di $W_n$ è un sottoinsieme di $W_n$.
2. Dimostra che $\mathbf{M}$ contiene $\omega$, e che contiene $\{a, b\}$, $\bigcup x$, $\mathcal{P}(x)$ e ogni sottoinsieme di $x$ quando contiene $a$, $b$ e $x$. Quindi separazione, coppia, unione, insieme delle parti e infinito valgono in $\mathbf{M}$. Estensionalità, fondazione e scelta valgono anch'esse lì, e puoi prenderle per buone.
3. Dimostra per induzione che $\mathcal{P}^n(\omega) \notin W_n$.
4. Deduci che l'insieme $\{\mathcal{P}^n(\omega) : n \in \omega\}$ non è in $\mathbf{M}$, quindi il rimpiazzamento non vale in $\mathbf{M}$.
:::

::: exercise exr:zfc-mirimanoff {level=4 source=mirimanoff1917}
Mirimanoff chiamava un insieme *ordinario* se ogni catena discendente $x = x_0 \ni x_1 \ni x_2 \ni \dots$ è finita, e *straordinario* se qualche catena di questo tipo è infinita.

1. Dimostra che ogni elemento di un insieme ordinario è ordinario, e che un insieme i cui elementi sono tutti ordinari è ordinario.
2. Supponiamo che gli insiemi ordinari formino un insieme $\Omega$. Dimostra che $\Omega$ è ordinario e ricava una contraddizione da $\Omega \in \Omega$. Questa è la contraddizione di Mirimanoff.
3. Dimostra che sotto la fondazione ogni insieme è ordinario, quindi $\Omega$ sarebbe la classe $\mathbf{V}$. Quale teorema di questo capitolo dimostra allora di nuovo il punto 2?
:::
