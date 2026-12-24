---
title: Soluzioni
source: content/S21-counting-and-probability/08-given-information/solutions.md
source_hash: "3daa0452"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cnd-restrict
1. Il nuovo spazio campionario è $\{3, 4, 5, 6\}$, e 4 e 6 sono pari: $\frac{2}{4} = \frac{1}{2}$.
2. La notizia lascia TT, TC e CT, quindi la probabilità è $\frac{1}{3}$.
3. Dei 120 studenti promossi, 72 hanno seguito il corso: $\frac{72}{120} = 0.6$.
4. Il dado blu deve mostrare 4, 5 o 6: $\frac{3}{6} = \frac{1}{2}$.
:::

::: answer chk:cnd-definition
1. $P(A \mid B) = \frac{0.2}{0.5} = 0.4$ e $P(B \mid A) = \frac{0.2}{0.6} = \frac{1}{3}$.
2. $P(\text{bocciato} \mid \text{nessun corso}) = \frac{72}{120} = 0.6$ e $P(\text{nessun corso} \mid \text{bocciato}) = \frac{72}{80} = 0.9$.
3. $P(\text{dispari}) = 0.5 + 0.2 = 0.7$, quindi $P(1 \mid \text{dispari}) = \frac{0.5}{0.7} = \frac{5}{7}$.
4. La definizione divide per $P(B)$, e non si può dividere per 0. Inoltre non si può venire a sapere che un evento di probabilità 0 si sia verificato.
:::

::: answer chk:cnd-product
1. $\frac{26}{52} \cdot \frac{25}{51} = \frac{25}{102} \approx 0.25$.
2. $P(\mathrm{RR}) + P(\mathrm{BB}) = \frac{20}{56} + \frac{6}{56} = \frac{13}{28}$.
3. $\frac{8}{10} \cdot \frac{7}{9} \cdot \frac{6}{8} = \frac{7}{15}$.
4. $0.4 \cdot 0.25 = 0.1$.
:::

::: answer chk:cnd-total
1. $0.6 \cdot 0.1 + 0.4 \cdot 0.3 = 0.06 + 0.12 = 0.18$.
2. $\frac{1}{2} \cdot \frac{1}{6} + \frac{1}{2} \cdot \frac{11}{36} = \frac{6 + 11}{72} = \frac{17}{72}$.
3. Il sacchetto 1 ora ha probabilità $\frac{1}{2}$: $\frac{1}{2} \cdot \frac{3}{4} + \frac{1}{2} \cdot \frac{1}{3} = \frac{13}{24}$.
4. $0.4 \cdot 0.75 + 0.6 \cdot 0.5 = 0.6$, quindi il 60% della classe.
:::

::: answer chk:cnd-reverse
1. $P(\text{ragazzo} \mid \text{calcio}) = \frac{8}{12} = \frac{2}{3}$ e $P(\text{calcio} \mid \text{ragazzo}) = \frac{8}{15}$.
2. $P(B \mid A) = \frac{0.3 \cdot 0.5}{0.2} = 0.75$.
3. $\frac{0.010}{0.029} \approx 0.34$.
4. Quasi tutti i cani hanno quattro zampe, quindi il primo numero è vicino a 1. Molti animali con quattro zampe non sono cani, quindi il secondo è piccolo. I due numeri dividono la stessa intersezione rispettivamente per i cani e per gli animali con quattro zampe.
:::

## Esercizi

::: solution exr:cnd-die
Il nuovo spazio campionario è $\{4, 5, 6\}$. (a) $\frac{2}{3}$. (b) $\frac{1}{3}$. I numeri pari sono 2, 4 e 6, e due di essi sono maggiori di 3, quindi anche l'ultima risposta è $\frac{2}{3}$.
:::

::: solution exr:cnd-cards
(a) $\frac{13}{26} = \frac{1}{2}$. (b) 1. (c) Ci sono 40 carte che non sono figure, e 4 di esse sono assi: $\frac{1}{10}$. (d) Ci sono 48 carte che non sono assi, e 12 di esse sono figure: $\frac{1}{4}$.
:::

::: solution exr:cnd-numbers
$P(A \mid B) = \frac{0.3}{0.5} = 0.6$, $P(B \mid A) = \frac{0.3}{0.6} = 0.5$ e $P(A^{c} \mid B) = 1 - 0.6 = 0.4$. Inoltre $P(A \cap B^{c}) = 0.6 - 0.3 = 0.3$ e $P(B^{c}) = 0.5$, quindi $P(A \mid B^{c}) = 0.6$. La notizia di $B$ non cambia la probabilità di $A$. Il Capitolo 9 chiama questi eventi indipendenti.
:::

::: solution exr:cnd-pets
| | Ragazze | Ragazzi | Totale |
|---|---:|---:|---:|
| Animale | 8 | 4 | 12 |
| Nessun animale | 7 | 11 | 18 |
| Totale | 15 | 15 | 30 |

$P(\text{animale} \mid \text{ragazza}) = \frac{8}{15}$, $P(\text{ragazza} \mid \text{animale}) = \frac{8}{12} = \frac{2}{3}$ e $P(\text{animale} \mid \text{ragazzo}) = \frac{4}{15}$.
:::

::: solution exr:cnd-two-cards
(a) $\frac{26}{52} \cdot \frac{25}{51} = \frac{25}{102}$. (b) $\frac{13}{52} \cdot \frac{12}{51} = \frac{1}{17}$. (c) $\frac{26}{52} \cdot \frac{26}{51} = \frac{13}{51}$.
:::

::: solution exr:cnd-sum-ten
Dato un 6 rosso, il dado blu deve mostrare 4: $\frac{1}{6}$. La somma 10 ha gli esiti $(4, 6)$, $(5, 5)$ e $(6, 4)$, e uno di essi ha un 6 rosso: $\frac{1}{3}$.
:::

::: solution exr:cnd-firms
L'albero ha i rami 0.7 e 0.3, e poi «difettoso» con 0.01 e 0.04. Quindi $P(\text{difettoso}) = 0.7 \cdot 0.01 + 0.3 \cdot 0.04 = 0.007 + 0.012 = 0.019$.
:::

::: solution exr:cnd-boys
(a) La notizia lascia MM, MF e FM: $\frac{1}{3}$. (b) Con il figlio maggiore per primo, la notizia lascia MM e FM: $\frac{1}{2}$. (c) La notizia lascia MF, FM e FF, e due di queste famiglie hanno un maschio e una femmina: $\frac{2}{3}$.
:::

::: solution exr:cnd-hearts-again
Con reinserimento, $\left(\frac{1}{4}\right)^3 = \frac{1}{64}$. Senza reinserimento, «nessun cuore» ha probabilità $\frac{39}{52} \cdot \frac{38}{51} \cdot \frac{37}{50} = \frac{703}{1700}$, quindi «almeno un cuore» ha probabilità $\frac{997}{1700} \approx 0.59$.
:::

::: solution exr:cnd-blue
Tutti blu: $\frac{6}{10} \cdot \frac{5}{9} \cdot \frac{4}{8} = \frac{1}{6}$. Per conteggio, $\frac{\binom{6}{3}}{\binom{10}{3}} = \frac{20}{120} = \frac{1}{6}$. Esattamente un rosso è RBB, BRB o BBR. Ciascun cammino ha probabilità $\frac{4 \cdot 6 \cdot 5}{10 \cdot 9 \cdot 8} = \frac{1}{6}$, quindi la risposta è $\frac{1}{2}$. Per conteggio, $\frac{4 \cdot \binom{6}{2}}{120} = \frac{60}{120}$.
:::

::: solution exr:cnd-firm-back
$P(\text{fornitore } 2 \mid \text{difettoso}) = \frac{0.012}{0.019} = \frac{12}{19} \approx 0.63$. Il fornitore 2 vende il 30% delle lampadine ma produce circa il 63% di quelle difettose, perché le sue lampadine si guastano quattro volte più spesso.
:::

::: solution exr:cnd-raise
$P(A \mid B) > P(A)$ significa $\frac{P(A \cap B)}{P(B)} > P(A)$, cioè $P(A \cap B) > P(A) \cdot P(B)$. Dividi per $P(A)$: $\frac{P(A \cap B)}{P(A)} > P(B)$, cioè $P(B \mid A) > P(B)$. A parole: se la notizia di $B$ rende $A$ più probabile, allora la notizia di $A$ rende $B$ più probabile.
:::

::: solution exr:cnd-subset
Se $A \subseteq B$, allora $A \cap B = A$, quindi $P(A \mid B) = \frac{P(A)}{P(B)}$ e $P(B \mid A) = \frac{P(A)}{P(A)} = 1$. Per il dado, $P(6 \mid \text{almeno } 5) = \frac{1/6}{2/6} = \frac{1}{2}$.
:::

::: solution exr:cnd-product-even
Il prodotto è dispari solo con due numeri dispari, in 9 esiti, quindi è pari in 27 esiti. I due numeri sono pari in $3 \cdot 3 = 9$ esiti, e in tutti questi il prodotto è pari. La risposta è $\frac{9}{27} = \frac{1}{3}$.
:::

::: hint exr:cnd-simpson
Scrivi il tasso di promozione complessivo di ogni scuola come media ponderata dei tassi dei suoi due corsi. Osserva i pesi.
:::

::: solution exr:cnd-simpson
La scuola A promuove l'80% e il 50%, la scuola B l'85% e il 60%, quindi B è migliore in ogni corso. Complessivamente, A promuove $\frac{90}{120} = 75\%$ e B promuove $\frac{77}{120} \approx 64\%$. Scegli uno studente a caso da una scuola. Per la formula della probabilità totale, il tasso di promozione è
$$ P(\text{base}) \cdot P(\text{promosso} \mid \text{base}) + P(\text{avanzato}) \cdot P(\text{promosso} \mid \text{avanzato}). $$
Nella scuola A i pesi sono $\frac{100}{120}$ e $\frac{20}{120}$, quindi la maggior parte degli studenti segue il corso facile. Nella scuola B i pesi sono $\frac{20}{120}$ e $\frac{100}{120}$, quindi la maggior parte segue il corso difficile. Il tasso complessivo di B è vicino al suo tasso avanzato, 60%, e quello di A è vicino al suo tasso base, 80%. Un confronto dei tassi complessivi nasconde la diversa distribuzione dei corsi.
:::

::: hint exr:cnd-three-cards
Non contare le carte. Conta i sei lati: ogni lato ha la stessa probabilità di essere rivolto verso l'alto.
:::

::: solution exr:cnd-three-cards
Le tre carte hanno sei lati, e ogni lato ha la stessa probabilità di essere rivolto verso l'alto. Tre lati sono rossi: i due lati della carta rossa e il lato rosso della carta mista. Dato un lato rosso verso l'alto, questi tre sono equiprobabili. Per due di questi, il lato in basso è rosso. Quindi la probabilità è $\frac{2}{3}$, non $\frac{1}{2}$. La carta rossa mostra rosso con probabilità 1, e la carta mista solo con probabilità $\frac{1}{2}$, quindi un lato rosso rende la carta rossa più probabile.
:::

::: hint exr:cnd-urn
Distingui in base al colore del primo gettone estratto e usa la formula della probabilità totale. Se esce un gettone rosso, il sacchetto ha poi $r + c$ gettoni rossi su $r + b + c$.
:::

::: solution exr:cnd-urn
Per la formula della probabilità totale,
$$ P(\text{il secondo è rosso}) = \frac{r}{r + b} \cdot \frac{r + c}{r + b + c} + \frac{b}{r + b} \cdot \frac{r}{r + b + c} = \frac{r(r + c + b)}{(r + b)(r + b + c)} = \frac{r}{r + b}. $$
Per $c = 0$ il gettone torna nel sacchetto, mentre per $c = -1$ resta fuori, cioè si estrae senza reinserimento. Quindi il risultato comprende anche l'@ex:cnd-bag.
:::

::: hint exr:cnd-chain
Per il passo da $n$ a $n + 1$, applica la regola del prodotto ai due eventi $A_1 \cap \dots \cap A_n$ e $A_{n + 1}$.
:::

::: solution exr:cnd-chain
Per $n = 1$ la regola dice $P(A_1) = P(A_1)$. Supponiamo che valga per $n$ eventi, e sia $C = A_1 \cap \dots \cap A_n$ con $P(C) > 0$. Ciascuna intersezione più breve $A_1 \cap \dots \cap A_k$ contiene $C$, quindi la sua probabilità è positiva e tutte le probabilità condizionate sono definite. Per la regola del prodotto, $P(C \cap A_{n+1}) = P(C) \cdot P(A_{n+1} \mid C)$. Per la regola con $n$ eventi, $P(C)$ è il prodotto dei primi $n$ fattori. Quindi la regola vale per $n + 1$ eventi.

Sia $A_i$ l'evento «la carta numero $i$ non è un asso». Allora
$$ P(\text{nessun asso in cinque}) = \frac{48}{52} \cdot \frac{47}{51} \cdot \frac{46}{50} \cdot \frac{45}{49} \cdot \frac{44}{48} = \frac{35\,673}{54\,145} \approx 0.659. $$
Per conteggio, $\frac{\binom{48}{5}}{\binom{52}{5}} = \frac{1\,712\,304}{2\,598\,960}$, lo stesso numero. Il Capitolo 7 ha trovato per il complementare, almeno un asso, circa 0.341.
:::
