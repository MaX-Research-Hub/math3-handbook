---
title: Esercizi
source: content/T1-elementary-number-theory/09-diophantine/exercises.md
source_hash: "1391e313"
translator: agent
reviewed_by: ""
---

::: exercise exr:dio-factor {level=1}
Trova tutte le soluzioni di $x^2 - y^2 = 45$ in interi positivi. Poi trova tutte le soluzioni di $xy = 2x + 3y$ in interi positivi.
:::

::: exercise exr:dio-leg {level=1}
Trova tutte le terne pitagoriche con un cateto uguale a 12. Poi trova tutte le terne primitive con un cateto uguale a 15.
:::

::: exercise exr:dio-4n3 {level=1}
Dimostra che $x^2 + y^2 = 4n + 3$ non ha soluzioni in interi. Poi dimostra che $x^2 + y^2 + z^2 = 8n + 7$ non ha soluzioni in interi.
:::

::: exercise exr:dio-cubes-mod-9 {level=1}
Dimostra che $x^3 + y^3 + z^3 = 9n \pm 4$ non ha soluzioni in interi.
:::

::: exercise exr:dio-hyp-leg {level=2}
Trova tutte le terne primitive $(a, b, c)$, con $b$ pari, in cui $c - b = 1$. Poi trova tutte le terne pitagoriche in cui $c - a = 2$, e stabilisci quali di esse sono primitive.
:::

::: exercise exr:dio-sum-cube {level=2}
Dimostra che $x^2 + y^2 = z^3$ ha infinite soluzioni in interi positivi con $\gcd(x, y) = 1$. Suggerimento: sviluppa $(a + bi)^3$.
:::

::: exercise exr:dio-ellipse-points {level=2}
Trova tutti i punti razionali dell'ellisse $x^2 + 3y^2 = 1$ con il metodo della @prop:dio-conic-line. Quale punto corrisponde a $t = 1$?
:::

::: exercise exr:dio-congruent {level=2}
Verifica che i triangoli della @fig:dio-right-triangle hanno le ipotenuse e le aree indicate. Dimostra che $n$ e $nk^2$ sono tutti e due congruenti o tutti e due non congruenti. Poi spiega perché 1, 4 e 9 non sono numeri congruenti.
:::

::: exercise exr:dio-legendre-apply {level=2}
Usa il @thm:dio-legendre per stabilire quali tra $x^2 + y^2 = 13z^2$, $x^2 + y^2 = 7z^2$ e $x^2 + 2y^2 = 11z^2$ hanno una soluzione non nulla. Trova una soluzione dove esiste.
:::

::: exercise exr:dio-rational-slope {level=2}
Usa le rette per $(-1, 0)$ per trovare tutti i punti razionali di $x^2 - 2y^2 = 1$. Dimostra che $t = p/q$ con $q^2 - 2p^2 = \pm 1$ dà un punto intero, e trova i punti per $t = 2/3$ e $t = 5/7$.
:::

::: exercise exr:dio-three-z {level=3}
Dimostra per discesa, senza il @thm:dio-legendre, che $x^2 + y^2 = 3z^2$ non ha soluzioni in interi diverse da $(0, 0, 0)$.
:::

::: exercise exr:dio-cube-plus-one {level=3}
Usa la fattorizzazione unica di $\mathbb{Z}[i]$ (@sec:sqs-gaussian) per dimostrare che $y^2 = x^3 - 1$ ha l'unica soluzione intera $(1, 0)$. Questo è il caso $m = 3$ del teorema di Lebesgue.
:::

::: exercise exr:dio-berggren {level=3}
Sia $(a, b, c)$ una terna primitiva con $a$ dispari, diversa da $(3, 4, 5)$. Poni $a' = a + 2b - 2c$, $b' = 2a + b - 2c$ e $c' = 3c - 2a - 2b$.

1. Dimostra che $A(a, b, c) = B(a, -b, c)$ e $C(a, b, c) = B(-a, b, c)$, e che $B(a', b', c') = (a, b, c)$.
2. Dimostra che $a'^2 + b'^2 = c'^2$ e $0 < c' < c$.
3. Dimostra che $a'$ è dispari, che $b' \neq 0$, e che $a'$ e $b'$ non sono tutti e due negativi.
4. Concludi che ogni terna primitiva con $a$ dispari compare nell'albero esattamente una volta.
:::

::: exercise exr:dio-sqrt-minus-two {level=3}
Dimostra la divisione con resto in $\mathbb{Z}[\sqrt{-2}]$ con $N(\rho) \leq \frac34 N(\beta)$. Poi dimostra il lemma di Euclide e la fattorizzazione unica in $\mathbb{Z}[\sqrt{-2}]$, e che un prodotto di due elementi coprimi è un cubo solo se ognuno lo è a meno di segno.
:::

::: exercise exr:dio-catalan {level=4 source=mihailescu2004}
Enuncia la congettura di Catalan nella forma dimostrata da Mihăilescu. Spiega come il caso in cui un esponente è 2 si riduce a equazioni come quelle della @sec:dio-cubic, e descrivi lo strumento principale della dimostrazione di Mihăilescu.
:::

::: exercise exr:dio-wiles {level=4 source=wiles1995}
Enuncia il teorema principale dell'articolo di Wiles sulle curve ellittiche semistabili. Spiega come implica l'ultimo teorema di Fermat attraverso la curva di Frey, e che cosa aggiunge l'articolo di Taylor e Wiles.
:::

::: exercise exr:dio-mordell-table {level=2 compute=true}
Usa `Search` per elencare i punti interi di $y^2 = x^3 + k$ per $0 < |k| \leq 50$ e $|x| \leq 10^4$. Per quanti valori di $k$ l'elenco è vuoto? Quale $k$ ha il maggior numero di punti, e quale ha il punto con la $x$ più grande?
:::
