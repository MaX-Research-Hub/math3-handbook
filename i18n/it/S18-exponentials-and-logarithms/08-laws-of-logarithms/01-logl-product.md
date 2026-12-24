---
title: Il logaritmo di un prodotto
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/01-logl-product.md
source_hash: "639ee54d"
translator: agent
reviewed_by: ""
---

Nell'introduzione abbiamo moltiplicato 512 per 4096 sommando gli esponenti. Nel linguaggio dei logaritmi, $\log_2 512 = 9$ e $\log_2 4096 = 12$, e il logaritmo del prodotto è $21 = 9 + 12$. Quindi il logaritmo del prodotto è la somma dei logaritmi. In questa sezione dimostriamo che è sempre così.

## Due mondi

Pensa a due mondi affiancati. Nel mondo dei numeri moltiplichiamo. Nel mondo degli esponenti sommiamo. La funzione $y \mapsto b^y$ ci porta dagli esponenti ai numeri, e il logaritmo $x \mapsto \log_b x$ ci riporta indietro. La proprietà $b^m \cdot b^n = b^{m+n}$ dice che una somma nel mondo degli esponenti diventa un prodotto nel mondo dei numeri. La @fig:logl-bridge mostra i due mondi per la base 2.

::: figure fig:logl-bridge {fig=s18-logl-bridge width=0.9}
Due mondi per la base 2. In basso, gli esponenti 3 e 5 e la loro somma 8. In alto, i numeri $2^3 = 8$ e $2^5 = 32$ e il loro prodotto $256 = 2^8$. Le frecce verso l'alto sono le potenze di 2, e le frecce verso il basso sono i logaritmi in base 2. Sommare in basso corrisponde a moltiplicare in alto.
:::

Il logaritmo va nella direzione opposta, quindi deve trasformare i prodotti in somme. Ecco l'enunciato preciso.

::: theorem thm:logl-product (La proprietà del prodotto)
Sia $b > 0$ con $b \ne 1$, e siano $x > 0$ e $y > 0$. Allora
$$ \log_b (xy) = \log_b x + \log_b y. $$
:::

::: proof
Poniamo $m = \log_b x$ e $n = \log_b y$. Per la definizione di logaritmo, $b^m = x$ e $b^n = y$. Per la proprietà del prodotto per esponenti reali (@thm:rexp-laws),
$$ xy = b^m \cdot b^n = b^{m + n}. $$
Quindi $m + n$ è l'esponente che dà $xy$ dalla base $b$. Per la definizione di logaritmo, $\log_b (xy) = m + n = \log_b x + \log_b y$.
:::

La dimostrazione usa solo due fatti: la definizione di logaritmo e una proprietà delle potenze. È lo schema di tutte le dimostrazioni di questo capitolo. Ogni proprietà dei logaritmi è una proprietà delle potenze vista dall'altro mondo.

::: example ex:logl-product-check (Una verifica con i numeri)
Verifica la proprietà del prodotto per $\log_3 (9 \cdot 27)$.

A sinistra, $9 \cdot 27 = 243 = 3^5$, quindi $\log_3 243 = 5$. A destra, $\log_3 9 = 2$ e $\log_3 27 = 3$, e $2 + 3 = 5$. Entrambi i membri valgono 5.
:::

## La proprietà con tre o più fattori

La proprietà del prodotto vale per più di due fattori. Per tre fattori positivi,
$$ \log_b (xyz) = \log_b (xy) + \log_b z = \log_b x + \log_b y + \log_b z. $$
Abbiamo usato la proprietà due volte, prima per i fattori $xy$ e $z$, poi per $x$ e $y$. Allo stesso modo, il logaritmo di un prodotto di $k$ fattori positivi è la somma dei loro $k$ logaritmi.

::: example ex:logl-split (Scomporre un numero)
Sapendo che $\log 2 \approx 0.3010$ e $\log 3 \approx 0.4771$, trova $\log 6$, $\log 18$ e $\log 600$ senza calcolatrice.

Scomponiamo ogni numero in fattori con logaritmi noti. Poiché $6 = 2 \cdot 3$, $\log 6 \approx 0.3010 + 0.4771 = 0.7781$. Poiché $18 = 2 \cdot 3 \cdot 3$, $\log 18 \approx 0.3010 + 2 \cdot 0.4771 = 1.2552$. Poiché $600 = 6 \cdot 100$ e $\log 100 = 2$, $\log 600 \approx 2.7781$.
:::

L'ultimo esempio mostra una proprietà del logaritmo decimale. Moltiplicare un numero per 10 aggiunge 1 al suo logaritmo, perché $\log 10 = 1$. Quindi i numeri 6, 60, 600 e 6000 hanno logaritmi $0.7781$, $1.7781$, $2.7781$ e $3.7781$. Cambia solo la parte intera. La @sec:logl-tables usa questa proprietà per le tavole dei logaritmi.

## Un righello che moltiplica

La @fig:logl-ruler mostra un righello su cui ogni numero $x$ si trova alla distanza $\log x$ dall'estremità sinistra, con 10 cm per un logaritmo di 1. Il numero 1 si trova a 0, perché $\log 1 = 0$. Il numero 2 si trova a 3.01 cm, e il numero 3 a 4.77 cm. Per la proprietà del prodotto, la distanza di 6 è la somma di queste due distanze. Quindi su questo righello moltiplichiamo due numeri mettendo due lunghezze una dopo l'altra.

::: figure fig:logl-ruler {fig=s18-logl-ruler width=1}
Un righello con una scala logaritmica da 1 a 10. Ogni numero $x$ si trova alla distanza $10 \log x$ cm dal segno 1. La lunghezza da 1 a 2 e la lunghezza da 1 a 3, messe insieme, danno la lunghezza da 1 a 6, poiché $\log 2 + \log 3 = \log 6$.
:::

I segni su questo righello non sono equidistanti. Lo spazio da 1 a 2 è più ampio dello spazio da 9 a 10. Ma rapporti uguali hanno spazi uguali: lo spazio da 1 a 2, da 2 a 4 e da 4 a 8 è lo stesso, 3.01 cm, perché ogni passo moltiplica per 2. Il Capitolo 11 usa scale di questo tipo per il suono e per i terremoti.

## Il logaritmo di 1 e di un reciproco

Due casi speciali derivano dalla proprietà del prodotto. Poiché $b^0 = 1$, si ha $\log_b 1 = 0$. Ora poniamo $y = \frac{1}{x}$ nella proprietà del prodotto:
$$ \log_b x + \log_b \frac{1}{x} = \log_b \left(x \cdot \frac{1}{x}\right) = \log_b 1 = 0. $$

::: proposition prop:logl-reciprocal (Il logaritmo di un reciproco)
Sia $b > 0$ con $b \ne 1$, e sia $x > 0$. Allora $\log_b \dfrac{1}{x} = -\log_b x$.
:::

::: proof
Il calcolo qui sopra dà $\log_b x + \log_b \frac{1}{x} = 0$. Sottraiamo $\log_b x$ da entrambi i membri.
:::

Quindi $\log_2 \frac{1}{8} = -3$ e $\log 0.01 = -2$. Un numero tra 0 e 1 ha logaritmo negativo quando la base è maggiore di 1, perché il suo reciproco è maggiore di 1 e ha logaritmo positivo.

::: check chk:logl-product
1. Verifica la proprietà del prodotto per $\log_2 (16 \cdot 32)$.
2. Sapendo che $\log 2 \approx 0.3010$ e $\log 3 \approx 0.4771$, trova $\log 12$ e $\log 0.5$.
3. Scrivi $\log_5 4 + \log_5 6.25$ come numero intero.
4. Sul righello della @fig:logl-ruler, a che distanza dal segno 1 si trova il segno 4? Perché è il doppio della distanza del segno 2?
:::
