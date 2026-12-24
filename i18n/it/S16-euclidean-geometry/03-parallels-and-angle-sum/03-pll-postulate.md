---
title: L'assioma delle parallele
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/03-pll-postulate.md
source_hash: "0bd6d9c7"
translator: agent
reviewed_by: ""
---

Per il @cor:pll-parallel-exists, per un punto $P$ che non sta su una retta $\ell$ passa almeno una parallela a $\ell$. Ce n'è una sola? Disegna, e la risposta sembra chiara: qualsiasi altra retta per $P$ è inclinata e incontra $\ell$ da qualche parte, forse molto lontano (@fig:pll-playfair). Ma «molto lontano» va oltre ogni disegno. Nel XIX secolo i matematici dimostrarono che gli Assiomi da 1 a 5 non bastano per rispondere. Esiste una geometria in cui tutti gli Assiomi da 1 a 5 sono veri, e in cui molte rette per $P$ non incontrano $\ell$. Le note del capitolo raccontano questa storia. Dobbiamo quindi decidere con un nuovo assioma.

::: figure fig:pll-playfair {fig=s16-pll-playfair width=0.6}
Una retta $\ell$ e un punto $P$ fuori dalla retta. La retta $m$ per $P$ è parallela a $\ell$. L'Assioma 6 dice che ogni altra retta per $P$, come le due rette grigie, incontra $\ell$.
:::

::: definition def:pll-axiom-parallel (Assioma 6: l'assioma delle parallele)
Sia $\ell$ una retta e $P$ un punto non su $\ell$. Passa per $P$ al massimo una retta parallela a $\ell$.
:::

L'Assioma 6 è il **postulato delle parallele** nella forma che gli diede John Playfair nel 1795. Euclide lo enunciò in un'altra forma, che noi dimostriamo come @thm:pll-euclid-fifth più avanti. Insieme al @cor:pll-parallel-exists, l'Assioma 6 dice che per $P$ passa esattamente una parallela a $\ell$.

D'ora in poi, un teorema che usa l'Assioma 6 lo dice nella sua dimostrazione. Il primo è l'inverso del @thm:pll-alternate-parallel.

::: theorem thm:pll-parallel-alternate (Due rette parallele formano angoli alterni interni uguali)
Se una trasversale interseca due rette parallele, allora ogni coppia di angoli alterni è uguale, ogni coppia di angoli corrispondenti è uguale e ogni coppia di angoli coniugati interni ha somma $180^\circ$.
:::

::: proof
Le rette $\ell$ e $m$ sono parallele, e $t$ incontra $\ell$ in $P$ e $m$ in $Q$. Sia $\alpha$ uno degli angoli alterni in $P$, tra $\ell$ e $m$. Per il @lem:pll-angle-pairs basta mostrare che il suo angolo alterno in $Q$ è uguale ad $\alpha$.

| Enunciato | Motivo |
| --- | --- |
| 1. Esiste una retta $m'$ per $Q$ il cui angolo alterno con $\alpha$ è uguale ad $\alpha$ | copia l'angolo $\alpha$ in $Q$ dall'altra parte di $t$, @def:prf-axiom-protractor |
| 2. $m'$ è parallela a $\ell$ | 1 e @thm:pll-alternate-parallel |
| 3. $m$ è parallela a $\ell$, e $Q$ sta su $m$ e su $m'$ | ipotesi, e 1 |
| 4. $m' = m$ | 2, 3 e Assioma 6, @def:pll-axiom-parallel |
| 5. L'angolo in $Q$ alterno ad $\alpha$ è uguale ad $\alpha$ | 1 e 4 |

Quindi gli angoli alterni sono uguali, e il @lem:pll-angle-pairs completa la dimostrazione.
:::

La dimostrazione è breve perché il lavoro difficile sta nel @thm:pll-alternate-parallel e nell'assioma. È un procedimento che incontriamo spesso: per dimostrare un inverso, si costruisce un oggetto che ha la proprietà, e poi si mostra che coincide con l'oggetto di partenza.

::: corollary cor:pll-transitive (Due parallele a una stessa retta)
Siano $\ell$ e $m$ due rette distinte, entrambe parallele a una retta $n$. Allora $\ell$ e $m$ sono parallele.
:::

::: proof
Supponi che $\ell$ e $m$ si incontrino in un punto $P$. Il punto $P$ non sta su $n$, perché $\ell$ non incontra $n$. Allora $\ell$ e $m$ sono due rette distinte per $P$, entrambe parallele a $n$. Questo contraddice l'Assioma 6. Quindi $\ell$ e $m$ non si incontrano.
:::

::: corollary cor:pll-perp-to-parallel (Perpendicolare a una, perpendicolare a entrambe)
Siano $\ell$ e $m$ rette parallele, e sia $t$ una retta perpendicolare a $\ell$. Allora $t$ incontra $m$, e $t$ è perpendicolare a $m$.
:::

::: proof
La retta $t$ incontra $\ell$ in $P$. Se $t$ non incontrasse $m$, allora $t$ e $\ell$ sarebbero due rette per $P$, entrambe parallele a $m$. Per l'Assioma 6 sarebbero la stessa retta, il che è falso, perché $t$ è perpendicolare a $\ell$. Quindi $t$ incontra $m$ in un punto $Q$, e $t$ è una trasversale di $\ell$ e $m$. Per il @thm:pll-parallel-alternate gli angoli corrispondenti in $P$ e $Q$ sono uguali, e quello in $P$ è $90^\circ$.
:::

Euclide non enunciò l'Assioma 6. Il suo quinto postulato dice quando due rette si incontrano e da quale parte [@heath1908]. Nel nostro libro è un teorema.

::: theorem thm:pll-euclid-fifth (Il quinto postulato di Euclide)
Se una trasversale di due rette forma da una parte due angoli interni la cui somma è minore di $180^\circ$, allora le due rette si incontrano da quella parte della trasversale.
:::

::: proof
La trasversale $t$ incontra $\ell$ in $P$ e $m$ in $Q$, e gli angoli interni $\angle 1$ in $P$ e $\angle 2$ in $Q$, da una parte di $t$, sono tali che $\angle 1 + \angle 2 < 180^\circ$. Se $\ell$ e $m$ fossero parallele, allora $\angle 1 + \angle 2 = 180^\circ$ per il @thm:pll-parallel-alternate. Quindi si incontrano in un punto $R$. Supponi che $R$ stia dall'altra parte di $t$. Gli angoli interni da quella parte sono $180^\circ - \angle 1$ e $180^\circ - \angle 2$, e sono due angoli del triangolo $PQR$. La loro somma è $360^\circ - (\angle 1 + \angle 2) > 180^\circ$, il che contraddice il @cor:pll-two-angles. Quindi $R$ sta dalla parte giusta.
:::

Conviene mettere i due versi uno accanto all'altro.

| Enunciato | Enunciato inverso | Serve l'Assioma 6? |
| --- | --- | --- |
| Angoli alterni uguali, quindi le rette sono parallele (@thm:pll-alternate-parallel) | Rette parallele, quindi gli angoli alterni sono uguali (@thm:pll-parallel-alternate) | per l'enunciato no; per l'inverso sì |
| Due rette perpendicolari a una stessa retta sono parallele (@cor:pll-corresponding-parallel) | Una retta perpendicolare a una di due parallele è perpendicolare all'altra (@cor:pll-perp-to-parallel) | per l'enunciato no; per l'inverso sì |

::: example ex:pll-find-angles
Le rette $\ell$ e $m$ sono parallele, e una trasversale $t$ incontra $\ell$ in $P$ formando un angolo di $58^\circ$. Trova i quattro angoli nel punto $Q$ dove $t$ incontra $m$. Per il @thm:pll-parallel-alternate, l'angolo corrispondente su $m$ è $58^\circ$. L'angolo adiacente su $m$ è $180^\circ - 58^\circ = 122^\circ$, e gli angoli opposti al vertice danno gli altri due: $58^\circ$ e $122^\circ$. Ogni passo ha un motivo, e solo il primo richiede che $\ell$ e $m$ siano parallele.
:::

::: pitfall pit:pll-not-parallel (Angoli uguali solo con rette parallele)
In una figura con molte rette, è facile scrivere «angoli alterni, quindi sono uguali» per due rette che sembrano soltanto parallele. Il @thm:pll-parallel-alternate richiede che le rette siano parallele, per ipotesi o per dimostrazione. Se non si sa che sono parallele, gli angoli alterni possono essere diversi, come nella @fig:pll-angle-names. Prima di usare il teorema, nomina le due rette parallele e la trasversale.
:::

::: check chk:pll-postulate
1. Enuncia l'Assioma 6 con parole tue. Che cosa aggiunge il @cor:pll-parallel-exists?
2. Le rette $\ell$ e $m$ sono parallele, e una trasversale forma con $\ell$ un angolo di $73^\circ$. Trova l'angolo coniugato interno su $m$.
3. Due angoli interni di una trasversale misurano $85^\circ$ e $92^\circ$. Le rette si incontrano? Da quale parte?
:::
