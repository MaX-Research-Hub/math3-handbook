---
title: Esercizi
source: content/F3-set-theory/03-well-orders-ordinals/exercises.md
source_hash: "762b63b9"
translator: agent
reviewed_by: ""
---

::: exercise exr:wo-which-orders {level=1}
Quali di questi sono buoni ordinamenti? Per ciascuno che non lo è, indica un sottoinsieme non vuoto privo di elemento minimo.

1. L'insieme $\{n^2 : n \in \mathbb{N}\}$ con l'ordine usuale.
2. L'insieme $\{-\tfrac{1}{n} : n \ge 1\}$ con l'ordine usuale di $\mathbb{Q}$.
3. L'insieme $\mathbb{N}$, ordinato in modo che vengano prima i numeri pari, nel loro ordine usuale, e poi i numeri dispari, nel loro ordine usuale.
4. L'insieme $\mathbb{N} \times \mathbb{N}$ con $(m, n) < (m', n')$ quando $m + n < m' + n'$, oppure $m + n = m' + n'$ e $m < m'$.
5. L'insieme $\mathbb{Z}$, ordinato come $0, -1, 1, -2, 2, -3, 3, \dots$
6. L'insieme delle stringhe finite di lettere a e b in ordine lessicografico, dove una stringa viene prima di ogni stringa più lunga che inizia con essa.
:::

::: exercise exr:wo-finite-types {level=1}
1. Indica il tipo d'ordine di ciascun buon ordinamento finito: $\{3, 7, 11\}$ con l'ordine usuale; l'insieme dei sottoinsiemi di $\{1, 2\}$ ordinato per numero di elementi e poi in ordine lessicografico; l'ordine vuoto.
2. Dimostra che $\mathbb{N}$ con l'ordine $1 < 2 < 3 < \dots < 0$ ha tipo $\omega + 1$. Dai l'isomorfismo con $\omega + 1 = \omega \cup \{\omega\}$.
3. Dimostra che l'ordine del punto 2 non è isomorfo a $\mathbb{N}$ con l'ordine usuale, benché i due insiemi siano gli stessi.
:::

::: exercise exr:wo-successor-limit {level=1}
Per ogni ordinale, di' se è $0$, un successore o un limite. Per ogni successore $\beta + 1$, indica $\beta$.

1. $5$
2. $\omega$
3. $\omega + 1$
4. $\omega \cdot 2$, il tipo di $\{0, 1\} \times \mathbb{N}$
5. il tipo di $\{0, 1\} \times \mathbb{N}$ con un punto in più dopo tutti gli elementi
6. $\omega^2$, il tipo di $\mathbb{N} \times \mathbb{N}$ in ordine lessicografico
7. $\sup \{2, 4, 6\}$ e $\sup \{2n : n \in \omega\}$
:::

::: exercise exr:wo-segments-small {level=1}
1. Elenca i segmenti iniziali di $\omega + 1$. Quali di essi sono propri e quali sono della forma $(\omega + 1)_a$?
2. In $\{0, 1\} \times \mathbb{N}$, dimostra che l'insieme $\{0\} \times \mathbb{N}$ è un segmento iniziale, e scrivilo come segmento determinato da un punto.
3. Dimostra che un'unione di segmenti iniziali di un ordine lineare è un segmento iniziale, e così pure un'intersezione.
:::

::: exercise exr:wo-increasing {level=2}
Dimostra il @lem:wo-increasing in un secondo modo. Supponiamo che $f : W \to W$ sia crescente e che $f(x) < x$ per un certo $x$. Dimostra che $x > f(x) > f(f(x)) > \dots$, e ricava una contraddizione dal punto 4 della @prop:wo-basic-facts. Poi mostra con un esempio che il lemma non vale per i razionali in $[0, 1]$, un ordine con un elemento minimo.
:::

::: exercise exr:wo-iso-unique {level=2}
Dimostra la @prop:wo-iso-unique senza usare il @lem:wo-increasing. Siano $f, g : A \to B$ isomorfismi, e supponi che differiscano. Sia $a$ l'elemento minimo di $A$ tale che $f(a) \ne g(a)$, e supponi $f(a) < g(a)$. Dimostra che $f(a)$ non è nell'immagine di $g$, e concludi.
:::

::: exercise exr:wo-lex-not-iso {level=2}
Sia $2 = \{0, 1\}$ con $0 < 1$. Considera gli ordini lessicografici su $\omega \times 2$ e $2 \times \omega$.

1. Dimostra che $\omega \times 2$ è isomorfo a $\omega$, e dai l'isomorfismo.
2. Dimostra che $2 \times \omega$ non è isomorfo a $\omega$.
3. Disegna entrambi gli ordini come file di punti, come nella @fig:wo-opening.
:::

::: exercise exr:wo-transitive-ordinals {level=2}
1. Quali di questi insiemi sono insiemi transitivi di ordinali, e quindi ordinali per la @prop:wo-sup: $\{0, 1, 2, \omega\}$, $\omega \cup \{\omega, \omega + 1\}$, $\{\alpha \in \omega + 1 : \alpha \ne 3\}$?
2. Dimostra che $\alpha \cap \beta$ è un ordinale per ordinali $\alpha$ e $\beta$, e che $\alpha \cup \beta$ lo è pure.
3. Dai un esempio di insiemi transitivo che non è un ordinale.
:::

::: exercise exr:wo-descending {level=2}
Sia $(L, <)$ un ordine lineare privo di successioni infinite decrescenti $x_0 > x_1 > x_2 > \dots$. Dimostra che $L$ è un buon ordinamento. Usa questa forma di scelta: se $S \subseteq L$ è non vuoto e ogni elemento di $S$ ha un elemento di $S$ minore di sé, allora esiste una funzione $g : S \to S$ con $g(x) < x$ per ogni $x \in S$. Il Capitolo 7 enuncia questo principio, la scelta dipendente, e mostra come segue dall'assioma della scelta.
:::

::: exercise exr:wo-compute-type {level=2 compute=true}
Usa il pacchetto `examples/F3/wellorder` o il tuo programma.

1. Esegui l'@alg:wo-check sulla relazione su $\{0, 1, 2, 3, 4\}$ in cui $x \mathrel{R} y$ quando $(3x \bmod 5) < (3y \bmod 5)$. Dai l'elenco che restituisce e il tipo d'ordine di ciascun segmento.
2. Fai fallire la relazione del punto 1 aggiungendo la coppia $(4, 0)$. Quale turno dell'algoritmo non trova un elemento minimo?
3. Confronta, con l'@alg:wo-compare, l'ordine del punto 1 con l'ordine $2 < 0 < 1$ su $\{0, 1, 2\}$. Quale caso si verifica, e qual è l'accoppiamento?
:::

::: exercise exr:wo-comparison {level=3}
Questo esercizio dà una seconda dimostrazione del @thm:wo-comparison, passando per gli ordinali.

1. Dimostra direttamente la @prop:wo-ordinal-trichotomy. Dimostra che $\gamma = \alpha \cap \beta$ è un ordinale. Se $\gamma \ne \alpha$, dimostra che $\gamma$ è l'elemento minimo di $\alpha \setminus \gamma$, quindi $\gamma \in \alpha$. Concludi che $\gamma = \alpha$ oppure $\gamma = \beta$, altrimenti $\gamma \in \alpha \cap \beta = \gamma$.
2. Verifica che le dimostrazioni della @prop:wo-ordinal-elements, della @prop:wo-sup e del @thm:wo-ordinal-type usano il @thm:wo-comparison solo attraverso la @prop:wo-ordinal-trichotomy.
3. Deduci il @thm:wo-comparison dal @thm:wo-ordinal-type e dal punto 1.
:::

::: exercise exr:wo-embed-in-q {level=3}
Un ordine lineare è *denso* se tra due elementi ce n'è un terzo, ed è *senza estremi* se non ha né elemento minimo né elemento massimo. Siano $A$ e $B$ ordini lineari densi numerabili non vuoti senza estremi. Dimostra che $A \cong B$. Elenca $A$ come $a_0, a_1, \dots$ e $B$ come $b_0, b_1, \dots$, e costruisci un isomorfismo per passi, come nella dimostrazione del @thm:wo-countable-in-q. Nei passi pari assegna al primo $a_i$ non ancora accoppiato un partner in $B$; nei passi dispari assegna al primo $b_j$ non ancora accoppiato un partner in $A$. Concludi che $\mathbb{Q} \cong \mathbb{Q} \cap (0, 1)$.
:::

::: exercise exr:wo-bounded {level=3}
1. Sia $S$ un insieme di ordinali. Dimostra che esiste un ordinale minimo che non appartiene a $S$.
2. Dimostra che un insieme $S$ di ordinali chiuso verso il basso, nel senso che $\beta < \alpha \in S$ implica $\beta \in S$, è un ordinale.
3. Dimostra che la classe di tutti gli ordinali limite non è un insieme. Suggerimento: per ogni ordinale $\alpha$, l'ordine $\alpha + 1$ seguito da una copia di $\mathbb{N}$ ha un tipo d'ordine per il @thm:wo-ordinal-type. Dimostra che questo tipo è un ordinale limite maggiore di $\alpha$.
4. Dimostra che la classe di tutti gli ordinali successore non è un insieme.
:::

::: exercise exr:wo-real-countable {level=3}
Sia $W \subseteq \mathbb{R}$ ben ordinato dall'ordine usuale di $\mathbb{R}$. Per ogni $x \in W$ che non è l'elemento massimo, sia $x'$ il suo successore immediato in $W$ (@prop:wo-basic-facts). Scegli un razionale $q_x$ con $x < q_x < x'$, con una regola che non richieda alcuna scelta. Dimostra che l'applicazione $x \mapsto q_x$ è iniettiva, e concludi che $W$ è numerabile. Deduci che $\omega_1$ non è il tipo d'ordine di alcun sottoinsieme di $\mathbb{R}$.
:::

::: exercise exr:wo-order-preserving-type {level=3}
Siano $A$ e $B$ ben ordinati, e sia $f : A \to B$ crescente, non necessariamente suriettiva su un segmento iniziale. Dimostra che $\operatorname{type}(A) \le \operatorname{type}(B)$. Suggerimento: se non fosse così, allora $B \cong A_a$ per un certo $a$, e si avrebbe un'applicazione crescente di $A$ in $A_a$. Concludi che ogni sottoinsieme di un ordinale $\alpha$ ha tipo d'ordine al più $\alpha$.
:::

::: exercise exr:wo-burali-forti-paper {level=4 source=buraliforti1897}
Leggi l'articolo di Burali-Forti del 1897 nella traduzione inglese della raccolta di van Heijenoort [@vanheijenoort1967], con la sua introduzione. Quale ordine chiamò Burali-Forti una classe perfettamente ordinata, e in che cosa differisce dal buon ordinamento di Cantor? Che cosa concluse dal suo ragionamento? Confronta la sua conclusione con il @thm:wo-burali-forti, e usa l'articolo di Moore e Garciadiego [@moore1981] per dire come il ragionamento divenne noto come paradosso.
:::

::: exercise exr:wo-von-neumann-paper {level=4 source=vonneumann1923}
Leggi l'articolo di von Neumann del 1923 sui numeri transfiniti, in tedesco o nella traduzione inglese della raccolta di van Heijenoort [@vanheijenoort1967]. Enuncia la sua definizione di ordinale, e confrontala con la @def:wo-ordinal e con il punto 1 della @prop:wo-ordinal-elements. Quale teorema di questo capitolo afferma che ogni insieme ben ordinato ha un ordinale associato, e perché la sua dimostrazione richiede l'assioma di rimpiazzamento?
:::
