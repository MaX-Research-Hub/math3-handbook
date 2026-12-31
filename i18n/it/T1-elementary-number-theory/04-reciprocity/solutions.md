---
title: Soluzioni
source: content/T1-elementary-number-theory/04-reciprocity/solutions.md
source_hash: "3e521f12"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rcp-statement
1. $\left(\frac{13}{17}\right) = \left(\frac{17}{13}\right) = \left(\frac{4}{13}\right) = 1$. Sia 7 sia 19 sono $\equiv 3 \pmod 4$, quindi $\left(\frac{7}{19}\right) = -\left(\frac{19}{7}\right) = -\left(\frac{5}{7}\right) = -\left(\frac{2}{5}\right) = 1$. Inoltre $-46 \equiv 5 \pmod{17}$, con $\left(\frac{5}{17}\right) = \left(\frac{2}{5}\right) = -1$.
2. Sì. $\left(\frac{2}{71}\right) = 1$ poiché $71 \equiv 7 \pmod 8$, $\left(\frac{3}{71}\right) = -\left(\frac{2}{3}\right) = 1$, e $\left(\frac{5}{71}\right) = \left(\frac{1}{5}\right) = 1$.
3. Per $p = 2$, per $p = 3$ (dove $-3 \equiv 0$), e per i primi $p \equiv 1 \pmod 3$. Per $p > 3$, $\left(\frac{-3}{p}\right) = \left(\frac{p}{3}\right)$, come mostra l'@exr:rcp-minus-three.
:::

::: answer chk:rcp-eisenstein
1. I valori $\lfloor 3k/11 \rfloor$ per $k = 1, \dots, 5$ sono $0, 0, 0, 1, 1$, quindi $T = 2$ e $\left(\frac{3}{11}\right) = 1$. Infatti $5^2 = 25 \equiv 3$.
2. I valori $\lfloor 11k/7 \rfloor$ per $k = 1, 2, 3$ sono $1, 3, 4$, quindi $T = 8$ e $\left(\frac{11}{7}\right) = 1$. Questi sono gli 8 punti sotto la diagonale nella @fig:rcp-opening.
:::

::: answer chk:rcp-lattice
1. Il rettangolo ha i punti $(1, 1)$, $(1, 2)$, $(1, 3)$. La diagonale $3y = 7x$ ha altezza $7/3$ in $x = 1$, quindi 2 punti stanno sotto e 1 sopra. Il totale 3 è dispari, e infatti $\left(\frac{3}{7}\right) = -1$, $\left(\frac{7}{3}\right) = 1$.
2. $\sum_{k=1}^{5} \lfloor 13k/11 \rfloor = 1 + 2 + 3 + 4 + 5 = 15$ e $\sum_{l=1}^{6} \lfloor 11l/13 \rfloor = 0 + 1 + 2 + 3 + 4 + 5 = 15$. La somma $30 = 5 \cdot 6$ è coerente con la proposizione, e il prodotto dei simboli è $(-1)^{30} = 1$.
:::

::: answer chk:rcp-gauss-sums
1. I quadrati modulo 7 sono 1, 2, 4, quindi $g = \zeta + \zeta^2 - \zeta^3 + \zeta^4 - \zeta^5 - \zeta^6$. Poiché $7 \equiv 3 \pmod 4$, $g^2 = -7$.
2. La somma è $\zeta^2 - \zeta^4 - \zeta^6 + \zeta^8 = \zeta^2 - \zeta^4 - \zeta + \zeta^3 = -g$, e $\left(\frac{2}{5}\right) = -1$.
3. I termini $\left(\frac{a(1 - a)}{5}\right)$ per $a = 0, \dots, 4$ sono $0, 0, -1, 1, -1$, poiché $a(1 - a) \equiv 0, 0, 3, 4, 3$. Quindi $c_1 = -1 = -\varepsilon$.
:::

::: answer chk:rcp-gauss-proof
1. $(1 + x)^3 = 1 + 3x + 3x^2 + x^3 \equiv 1 + x^3 \pmod 3$.
2. $p^* = -3 \equiv 2 \pmod 5$ e $(p^*)^2 = 4 \equiv -1$. La dimostrazione dà $\left(\frac{5}{3}\right) = \left(\frac{-3}{5}\right) = -1$, e infatti $5 \equiv 2$ non è un quadrato modulo 3.
:::

::: answer chk:rcp-jacobi
1. Con le regole: $\left(\frac{21}{55}\right) = \left(\frac{55}{21}\right) = \left(\frac{13}{21}\right) = \left(\frac{21}{13}\right) = \left(\frac{8}{13}\right) = \left(\frac{2}{13}\right)^3 = -1$. Con la definizione: $\left(\frac{21}{5}\right) \left(\frac{21}{11}\right) = \left(\frac{1}{5}\right) \left(\frac{10}{11}\right) = 1 \cdot (-1) = -1$.
2. $21 \equiv 5 \pmod 8$, quindi $\left(\frac{2}{21}\right) = -1$. Quindi 2 non è un quadrato modulo 21; infatti non è un quadrato modulo 3.
3. La definizione moltiplica i simboli di Legendre sui fattori primi di $n$, e questi sono definiti solo per primi dispari. La fattorizzazione richiede $n \geq 1$, e $n = 1$ dà il prodotto vuoto 1.
:::

::: answer chk:rcp-applications
1. 3, 7, 13, 19, 31 e 37: il primo 3 e i primi $\equiv 1 \pmod 3$.
2. $37 = 5^2 + 3 \cdot 2^2$ e $43 = 4^2 + 3 \cdot 3^2$.
3. Per $F_1 = 5$: $3^2 = 9 \equiv -1 \pmod 5$. Per $F_2 = 17$: $3^4 = 81 \equiv -4$, quindi $3^8 \equiv 16 \equiv -1 \pmod{17}$.
:::

## Esercizi

::: solution exr:rcp-compute
$\left(\frac{17}{101}\right) = \left(\frac{101}{17}\right) = \left(\frac{16}{17}\right) = 1$. $\left(\frac{71}{73}\right) = \left(\frac{73}{71}\right) = \left(\frac{2}{71}\right) = 1$, poiché $71 \equiv 7 \pmod 8$. Per il terzo, $\left(\frac{-1}{31}\right) = -1$, $\left(\frac{3}{31}\right) = -\left(\frac{31}{3}\right) = -1$ e $\left(\frac{7}{31}\right) = -\left(\frac{3}{7}\right) = \left(\frac{7}{3}\right) = 1$. Quindi $\left(\frac{-21}{31}\right) = 1$, e infatti $14^2 = 196 \equiv -21 \pmod{31}$.
:::

::: solution exr:rcp-minus-three
$\left(\frac{-3}{p}\right) = \left(\frac{-1}{p}\right) \left(\frac{3}{p}\right) = (-1)^{(p-1)/2} \cdot (-1)^{(p-1)/2} \left(\frac{p}{3}\right) = \left(\frac{p}{3}\right)$. Quindi $-3$ è un quadrato esattamente quando $p \equiv 1 \pmod 3$. Sotto 50 questi primi sono 7, 13, 19, 31, 37 e 43.
:::

::: solution exr:rcp-gauss-five
Poiché $\zeta^4 = \bar\zeta$ e $\zeta^3 = \overline{\zeta^2}$, si ha $\zeta + \zeta^4 = 2\cos 72^\circ$ e $\zeta^2 + \zeta^3 = 2\cos 144^\circ$. Ora $\cos 144^\circ = -\cos 36^\circ = -(\sqrt 5 + 1)/4$. Quindi $g = (\sqrt 5 - 1)/2 + (\sqrt 5 + 1)/2 = \sqrt 5$.
:::

::: solution exr:rcp-eisenstein-compute
Per $(5/11)$ i valori $\lfloor 5k/11 \rfloor$, $k = 1, \dots, 5$, sono $0, 0, 1, 1, 2$. Quindi $T = 4$ e il simbolo è 1; infatti $4^2 = 16 \equiv 5$. Per $(3/13)$ i valori $\lfloor 3k/13 \rfloor$, $k = 1, \dots, 6$, sono $0, 0, 0, 0, 1, 1$. Quindi $T = 2$ e il simbolo è 1; infatti $4^2 = 16 \equiv 3$.
:::

::: solution exr:rcp-seven
Per reciprocità $\left(\frac{7}{p}\right) = (-1)^{(p-1)/2} \left(\frac{p}{7}\right)$, e i quadrati modulo 7 sono 1, 2, 4. Se $p \equiv 1 \pmod 4$, serve $p \equiv 1, 2, 4 \pmod 7$, il che dà $p \equiv 1, 9, 25 \pmod{28}$. Se $p \equiv 3 \pmod 4$, serve $p \equiv 3, 5, 6 \pmod 7$, il che dà $p \equiv 3, 19, 27 \pmod{28}$. Le sei classi sono $\pm 1$, $\pm 3$, $\pm 9$ modulo 28.
:::

::: solution exr:rcp-ten
$\left(\frac{10}{p}\right) = \left(\frac{2}{p}\right) \left(\frac{5}{p}\right)$, con $\left(\frac{2}{p}\right) = 1$ per $p \equiv \pm 1 \pmod 8$ e $\left(\frac{5}{p}\right) = 1$ per $p \equiv \pm 1 \pmod 5$. Il prodotto è 1 quando tutti e due i fattori sono 1, il che dà $p \equiv 1, 9, 31, 39 \pmod{40}$, oppure tutti e due sono $-1$, il che dà $p \equiv 3, 13, 27, 37 \pmod{40}$. Quindi 10 è un quadrato per $p \equiv \pm 1, \pm 3, \pm 9, \pm 13 \pmod{40}$.
:::

::: solution exr:rcp-jacobi-compute
$2024 = 8 \cdot 253$ e $10007 \equiv 7 \pmod 8$, quindi le tre divisioni per due mantengono $t = 1$. Le coppie sono $(253, 10007)$; poi $(140, 253)$ dopo lo scambio, poiché $253 \equiv 1 \pmod 4$; poi $(35, 253)$ dopo due divisioni per due; poi $(8, 35)$ dopo lo scambio. Poiché $35 \equiv 3 \pmod 8$, le tre divisioni per due danno $t = -1$ e la coppia $(1, 35)$. La risposta è $-1$. Poiché 10007 è primo, si tratta di un simbolo di Legendre, e 2024 non è un quadrato modulo 10007.
:::

::: solution exr:rcp-jacobi-21
$\left(\frac{a}{21}\right) = \left(\frac{a}{3}\right) \left(\frac{a}{7}\right)$ è 1 per $a = 1, 4, 5, 16, 17, 20$. I quadrati dei dodici elementi invertibili sono 1, 4 e 16. Gli elementi invertibili 5, 17 e 20 sono solo nel primo elenco: per loro tutti e due i fattori sono $-1$.
:::

::: solution exr:rcp-8k3
$P = p_1 \cdots p_r$ è dispari, quindi $P^2 \equiv 1$ e $N \equiv 3 \pmod 8$. Un primo $q \mid N$ è dispari e ha $P^2 \equiv -2 \pmod q$, quindi $\left(\frac{-2}{q}\right) = \left(\frac{-1}{q}\right) \left(\frac{2}{q}\right) = 1$. I due fattori sono uguali esattamente per $q \equiv 1, 3 \pmod 8$. Se ogni fattore primo fosse $\equiv 1 \pmod 8$, sarebbe $N \equiv 1$. Quindi qualche $q \equiv 3 \pmod 8$ divide $N$, e $q$ non è un $p_i$, altrimenti $q \mid 2$. Comincia con $p_1 = 3$ e ripeti.
:::

::: solution exr:rcp-5k4
$N$ è dispari e $N \equiv -1 \pmod 5$. Un primo $q \mid N$ è dispari, $q \neq 5$, e $q > n$, poiché $q \leq n$ darebbe $q \mid n!$ e $q \mid 1$. Da $5 (n!)^2 \equiv 1 \pmod q$, $\left(\frac{5}{q}\right) = \left(\frac{5 (n!)^2}{q}\right) = 1$. Per reciprocità $\left(\frac{q}{5}\right) = 1$, quindi $q \equiv \pm 1 \pmod 5$. Se tutti i fattori primi fossero $\equiv 1$, sarebbe $N \equiv 1 \pmod 5$. Quindi qualche fattore primo è $\equiv 4 \pmod 5$, e supera $n$. Poiché $n$ è arbitrario, questi primi sono infiniti.
:::

::: solution exr:rcp-test-pairs
Ci sono 167 primi dispari sotto 1000 e $\binom{167}{2} = 13861$ coppie. Dei primi, 87 sono $\equiv 3 \pmod 4$, il che dà $\binom{87}{2} = 3741$ coppie con simboli opposti. Un programma elenca i primi con un crivello, calcola ogni simbolo come $a^{(p-1)/2} \bmod p$ con l'elevamento al quadrato ripetuto, e confronta $\left(\frac{p}{q}\right) \left(\frac{q}{p}\right)$ con $(-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}$. `TestReciprocity` in `jacobi_test.go` fa lo stesso con la funzione `Legendre` del Capitolo 3.
:::

::: solution exr:rcp-gauss-square-direct
1. $g_b g_{-b} = \left(\frac{b}{p}\right) \left(\frac{-b}{p}\right) g^2 = \left(\frac{-1}{p}\right) g^2$, poiché $\left(\frac{b}{p}\right)^2 = 1$.
2. $\sum_b g_b g_{-b} = \sum_{a, c} \left(\frac{ac}{p}\right) \sum_{b=1}^{p-1} \zeta^{b(a-c)}$. La somma interna è $p - 1$ se $a = c$ e $-1$ altrimenti, poiché la somma delle radici $p$-esime dell'unità è 0.
3. I termini con $a = c$ danno $(p - 1)(p - 1)$. I termini con $a \neq c$ danno $-\sum_{a \neq c} \left(\frac{ac}{p}\right) = -\bigl(\sum_a \left(\frac{a}{p}\right)\bigr)^2 + (p - 1) = p - 1$. Il totale è $p(p - 1)$. Con la parte 1, $(p - 1) \left(\frac{-1}{p}\right) g^2 = p(p - 1)$, quindi $g^2 = \left(\frac{-1}{p}\right) p$.
:::

::: solution exr:rcp-squares-count
1. Le rotazioni formano un gruppo ciclico di ordine $q$, quindi ogni orbita di soluzioni ha 1 o $q$ elementi. Le orbite con un solo elemento sono le soluzioni costanti $(x, \dots, x)$ con $q x^2 \equiv 1 \pmod p$. Ce ne sono $1 + \left(\frac{q^{-1}}{p}\right) = 1 + \left(\frac{q}{p}\right)$. Quindi $N \equiv 1 + \left(\frac{q}{p}\right) \pmod q$.
2. Per Fermat $p^{q-1} \equiv 1$, e per il criterio di Eulero $p^{(q-1)/2} \equiv \left(\frac{p}{q}\right) \pmod q$. Inoltre $\left(\frac{(-1)^{(q-1)/2}}{p}\right) = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}$. Quindi $1 + \left(\frac{q}{p}\right) \equiv 1 + \left(\frac{p}{q}\right) (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}} \pmod q$. Tutti e due i membri sono 0 o 2 e $q \geq 3$, quindi sono uguali. Questa è la legge.
:::

::: solution exr:rcp-fermat-divisors
Da $2^{2^m} \equiv -1 \pmod q$, l'ordine di 2 modulo $q$ è $2^{m+1}$, quindi $2^{m+1} \mid q - 1$. Poiché $m \geq 2$, si ha $q \equiv 1 \pmod 8$, quindi 2 è un quadrato e $2^{(q-1)/2} \equiv 1$. Allora l'ordine $2^{m+1}$ divide $(q - 1)/2$, il che dà l'enunciato. Per $F_5$ i fattori sono $\equiv 1 \pmod{128}$, e $641 = 5 \cdot 128 + 1$. Sotto 700 i candidati sono 129, 257, 385, 513 e 641, e solo 257 e 641 sono primi. Quindi Eulero aveva bisogno di due divisioni di prova.
:::

::: solution exr:rcp-composite-test
Scrivi $n = p^k m$ con $k$ dispari e $p \nmid m$. Scegli un non residuo $b$ modulo $p$, e per il teorema cinese dei resti un $a$ con $a \equiv b \pmod p$ e $a \equiv 1 \pmod m$. Allora $a$ è invertibile modulo $n$, e $\left(\frac{a}{n}\right) = \left(\frac{b}{p}\right)^k \left(\frac{1}{m}\right) = (-1)^k = -1$.
:::

::: solution exr:rcp-eisenstein-even
1. Se $r_u$ è pari, $(-1)^{r_u} r_u = r_u$ è pari e compreso tra 2 e $p - 1$. Se $r_u$ è dispari, $-r_u \equiv p - r_u$, che è pari e compreso tra 2 e $p - 1$. Se due di questi numeri coincidono, allora $au \equiv \pm av$ e $p \mid u \mp v$. Ma $u - v$ ha valore assoluto minore di $p$, e $u + v$ è pari, quindi $u + v \neq p$. Quindi $u = v$, e i $(p - 1)/2$ numeri riempiono i numeri pari.
2. Il prodotto degli $r_u$ è $\equiv \prod au = a^{(p-1)/2} \prod u$, e per la parte 1 il prodotto dei $(-1)^{r_u} r_u$ è $\equiv \prod u$. Quindi $a^{(p-1)/2} (-1)^{\sum r_u} \equiv 1$, e il criterio di Eulero dà la prima formula. Poiché $au$ è pari e $p$ è dispari, $r_u \equiv \lfloor au/p \rfloor \pmod 2$, il che dà la seconda.
3. Per $u = 2, 4, 6$ i valori $\lfloor 2u/7 \rfloor$ sono $0, 1, 1$, con somma 2. Quindi $\left(\frac{2}{7}\right) = 1$, e infatti $3^2 \equiv 2 \pmod 7$.
:::

::: solution exr:rcp-rousseau
1. Le prime coordinate danno $((p - 1)!)^{(q-1)/2} \equiv (-1)^{(q-1)/2}$ per il teorema di Wilson. Il teorema di Wilson modulo $q$ dà anche $\bigl(\frac{q-1}{2}\bigr)!^2 \equiv (-1)^{(q+1)/2}$, quindi le seconde coordinate danno $\bigl(\frac{q-1}{2}\bigr)!^{p-1} \equiv (-1)^{\frac{p-1}{2} \cdot \frac{q+1}{2}}$.
2. Modulo $p$, i numeri $1 \leq x \leq (pq - 1)/2$ primi con $p$ formano $(q - 1)/2$ serie complete $1, \dots, p - 1$ e poi $1, \dots, (p - 1)/2$. Il loro prodotto è $\equiv (-1)^{(q-1)/2} \bigl(\frac{p-1}{2}\bigr)!$. I multipli $q, 2q, \dots, \frac{p-1}{2} q$ di $q$ vanno eliminati, con prodotto $q^{(p-1)/2} \bigl(\frac{p-1}{2}\bigr)! \equiv \left(\frac{q}{p}\right) \bigl(\frac{p-1}{2}\bigr)!$. Dividendo si ottiene l'enunciato modulo $p$, e l'enunciato modulo $q$ è analogo con $p$ e $q$ scambiati.
3. Ogni elemento di $S$ è $\pm$ un elemento di $T$, quindi i prodotti differiscono per un segno $\varepsilon = \pm 1$, lo stesso in tutte e due le coordinate. Modulo $p$ questo dà $\left(\frac{q}{p}\right) = \varepsilon$. Modulo $q$ dà $\left(\frac{p}{q}\right) = \varepsilon (-1)^{\frac{p-1}{2} \cdot \frac{q+1}{2} - \frac{p-1}{2}} = \varepsilon (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}$. Moltiplica i due.
:::

::: solution exr:rcp-lemmermeyer
La prima dimostrazione (1801) è un'induzione sui primi. La seconda (1801) usa i generi delle forme quadratiche binarie. La terza (1808) e la quinta (1818) contano con il lemma di Gauss. La quarta (1811) e la sesta (1818) usano le somme di Gauss. La settima e l'ottava furono trovate nei suoi scritti e pubblicate dopo la sua morte; lavorano con polinomi modulo $p$, vicine ai campi finiti. La @sec:rcp-lattice segue la terza dimostrazione nella forma di Eisenstein, e la @sec:rcp-gauss-proof segue la sesta.
:::
