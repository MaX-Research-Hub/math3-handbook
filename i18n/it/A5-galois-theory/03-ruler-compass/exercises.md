---
title: Esercizi
source: content/A5-galois-theory/03-ruler-compass/exercises.md
source_hash: "465e4a34"
translator: agent
reviewed_by: ""
---

::: exercise exr:rcc-sqrt-2-sqrt-3 {level=1}
Dimostra che $\sqrt{2 + \sqrt 3} = \frac{\sqrt 6 + \sqrt 2}{2}$. Descrivi una costruzione di un segmento di lunghezza $\sqrt{2 + \sqrt 3}$ a partire da un segmento unitario e dai una torre di estensioni quadratiche che la contiene.
:::

::: exercise exr:rcc-which-polygons {level=1}
Quali tra i poligoni regolari di $n$ lati con $n = 6, 9, 10, 15$ e $18$ sono costruibili? Per ciascuno di quelli costruibili, spiega come ottenerlo a partire dal triangolo e dal pentagono.
:::

::: exercise exr:rcc-cos-22 {level=1}
Dimostra che $\cos 22{,}5^\circ = \frac12\sqrt{2 + \sqrt 2}$ e che l'angolo di $22{,}5^\circ$ è costruibile. Qual è il grado di $\cos 22{,}5^\circ$ su $\mathbb{Q}$?
:::

::: exercise exr:rcc-golden {level=1}
La diagonale di un pentagono regolare di lato 1 è la sezione aurea $\phi = \frac{1 + \sqrt 5}{2}$. Dimostra che $\phi = 1 + 2\cos 72^\circ$ e che $\phi^2 = \phi + 1$. Trova la torre di estensioni quadratiche di lunghezza 1 che contiene $\phi$.
:::

::: exercise exr:rcc-first-step {level=1}
Parti dai punti 0 e 1. Traccia la retta che li unisce, la circonferenza di centro 0 passante per 1 e la circonferenza di centro 1 passante per 0. Trova tutti i punti in cui due di queste tre linee si incontrano e dimostra che stanno sopra $\mathbb{Q}(\sqrt 3)$. Quale campo prevede la @prop:rcc-new-point-degree?
:::

::: exercise exr:rcc-trisect-some {level=2}
Dimostra che gli angoli di $90^\circ$, $45^\circ$ e $3\theta$, per ogni angolo costruibile $\theta$, possono essere trisecati. Poi usa l'@eq:rcc-triple per dimostrare che l'angolo $\varphi$ con $\cos\varphi = \frac{11}{16}$ può essere trisecato. (Suggerimento: cerca una radice $c = \frac{a}{4}$ di $4c^3 - 3c = \frac{11}{16}$ con $a$ intero.)
:::

::: exercise exr:rcc-nine-gon {level=2}
Dimostra che $2\cos 40^\circ$ è una radice di $x^3 - 3x + 1$ e che questo polinomio è irriducibile su $\mathbb{Q}$. Concludi che il poligono regolare di 9 lati non è costruibile. Verifica la tua risposta confrontandola con il @lem:rcc-prime-power.
:::

::: exercise exr:rcc-fourth-root {level=2}
Dimostra che $\sqrt[4]{2}$ è costruibile e che $\sqrt[3]{2}$ non lo è. $\sqrt[4]{2} + \sqrt[3]{2}$ è costruibile? E $\sqrt[3]{2}\cdot\sqrt[3]{4}$?
:::

::: exercise exr:rcc-cos-2pi-9 {level=2}
Trova il grado di $\cos(2\pi/9)$ su $\mathbb{Q}$ e quello di $e^{2\pi i/9}$. Spiega perché il secondo è il doppio del primo.
:::

::: exercise exr:rcc-quartic-tower {level=2}
Sia $\beta$ una radice di $x^4 - 10x^2 + 1$. Dimostra che $\beta$ è costruibile risolvendo rispetto a $\beta^2$ e dai una torre di estensioni quadratiche con $\beta$ in cima. Confronta con $\sqrt 2 + \sqrt 3$.
:::

::: exercise exr:rcc-polygon-list {level=2 compute=true}
Usa `Phi` e `Constructible` del pacchetto `examples/A5/construct` per elencare, per $n \leq 300$, i valori di $n$ per cui $\varphi(n)$ è una potenza di 2. Verifica che sono gli stessi $n$ che superano il test dell'@alg:rcc-polygon-test, e conta quanti sono. Qual è il più piccolo $n > 100$ dispari nell'elenco?
:::

::: exercise exr:rcc-lean-power-of-two {level=2 lean=true}
Il @thm:rcc-cube si basa sul fatto che 3 non divide nessuna potenza di 2. Dimostralo in Lean. Il lemma `Nat.Prime.dvd_of_dvd_pow` afferma che un primo che divide $m^n$ divide $m$, e la tattica `omega` chiude un obiettivo sulla divisibilità tra numeri fissati.

```lean
example (n : ℕ) : ¬ (3 ∣ 2 ^ n) := by
  sorry
```
:::

::: lean exr:rcc-lean-power-of-two
:::

::: exercise exr:rcc-phi-power-two {level=3}
Sia $n \geq 3$. Dimostra che $\varphi(n)$ è una potenza di 2 esattamente quando $n = 2^k p_1 \cdots p_r$ con $p_1, \dots, p_r$ primi di Fermat distinti. (Usa $\varphi(n) = \prod p^{a-1}(p - 1)$, dove il prodotto è sulle potenze di primi $p^a$ che dividono esattamente $n$.)
:::

::: exercise exr:rcc-trisect-criterion {level=3}
Sia un angolo $\varphi$ dato dai punti 0, 1 ed $e^{i\varphi}$, e sia $F = \mathbb{Q}(\cos\varphi, \sin\varphi)$, che contiene le coordinate dei punti dati.

1. Dimostra che il @thm:rcc-tower vale con $F$ al posto di $\mathbb{Q}$: un punto è costruibile a partire da 0, 1 ed $e^{i\varphi}$ esattamente quando si trova in cima a una torre di estensioni quadratiche di $F(i)$.
2. Dimostra che $\varphi$ può essere trisecato esattamente quando $4x^3 - 3x - \cos\varphi$ ha una radice in $F$. (Suggerimento: un polinomio di terzo grado su un campo senza radici in esso è irriducibile, e una radice di grado 3 non può appartenere a una torre di grado $2^n$.)
:::

::: exercise exr:rcc-fermat-form {level=3}
1. Dimostra che se $2^m + 1$ è primo allora $m$ è una potenza di 2.
2. Dimostra che $641 = 5 \cdot 2^7 + 1 = 5^4 + 2^4$ e deduci che $641$ divide $2^{32} + 1$. (Suggerimento: $5 \cdot 2^7 \equiv -1$ modulo 641, quindi $5^4 \cdot 2^{28} \equiv 1$; poi usa $5^4 \equiv -2^4$.)
3. Dimostra che due numeri distinti della forma $2^{2^j} + 1$ e $2^{2^k} + 1$ sono coprimi.
:::

::: exercise exr:rcc-countable {level=3}
Dimostra che l'insieme dei numeri costruibili è numerabile, elencando le costruzioni. Deduci che esiste un numero reale non costruibile. Poi dimostra che il campo dei numeri costruibili non è un'estensione finita di $\mathbb{Q}$, ma che ogni suo elemento è algebrico.
:::

::: exercise exr:rcc-wantzel {level=4 source=wantzel1837}
L'articolo di Wantzel del 1837 non contiene campi né gradi di estensione. Lavora con equazioni e catene di radici quadrate.

1. Supponi che una radice di un'equazione a coefficienti razionali sia espressa da una catena di radici quadrate di lunghezza $n$, ciascuna di un numero costruito a partire dai precedenti. Dimostra che la catena dà una torre di estensioni quadratiche e che il grado dell'equazione irriducibile della radice divide $2^n$. Questo è il @thm:rcc-wantzel nel suo linguaggio.
2. Applica questo risultato a $x^3 - 2 = 0$ e a $4x^3 - 3x - a = 0$, dove $a = \cos 3\theta$. Dimostra che il polinomio di terzo grado non ha radici razionali per $a = \pm\frac12, \pm\frac14, \pm\frac34$, e ne ha una per $a = \pm\frac{11}{16}$. Confronta con l'@exr:rcc-trisect-some.
3. Deduci dal @lem:rcc-prime-power che il poligono regolare di $p$ lati con $p$ primo richiede che $p - 1$ sia una potenza di 2, e che il poligono regolare di $p^2$ lati con $p$ dispari non è mai costruibile.
:::

::: exercise exr:rcc-gauss {level=4 source=gauss1801}
Nell'ultima sezione delle *Disquisitiones Arithmeticae*, Gauss afferma che il poligono regolare di $n$ lati è costruibile quando $n$ è una potenza di 2 moltiplicata per primi distinti della forma $2^m + 1$. Afferma inoltre che nessun altro valore di $n$ funziona, senza pubblicare una dimostrazione.

1. Verifica il suo elenco dei $n \leq 300$ con il programma dell'@exr:rcc-polygon-list.
2. Dimostra l'affermazione di cui non diede la dimostrazione: il @thm:rcc-polygon-necessary.
3. Sia $\zeta = e^{2\pi i/17}$ e sia $S = \{1, 2, 4, 8, 9, 13, 15, 16\}$ l'insieme dei quadrati non nulli modulo 17. Dimostra che $\sum_{k \in S}\zeta^k$ e la somma di $\zeta^k$ sugli altri otto residui non nulli sono le radici di $x^2 + x - 4$. Questo è il primo passo della costruzione del poligono di 17 lati di Gauss.
:::
