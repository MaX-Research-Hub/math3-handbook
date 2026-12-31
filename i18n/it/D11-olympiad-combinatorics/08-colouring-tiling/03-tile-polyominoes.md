---
title: Poliomini
source: content/D11-olympiad-combinatorics/08-colouring-tiling/03-tile-polyominoes.md
source_hash: "b9a12a68"
translator: agent
reviewed_by: ""
---

I domino e le barre sono i primi membri di una grande famiglia. S. W. Golomb diede un nome alla famiglia nel 1954 e la studiò con le colorazioni [@golomb1954], e il suo libro è ancora il testo di riferimento [@golomb1994].

::: definition def:tile-polyomino (Poliomino)
Un **poliomino** è un insieme finito e non vuoto di caselle che è connesso: due qualsiasi sue caselle sono unite da una successione di sue caselle in cui caselle consecutive hanno un lato in comune. Un poliomino di $k$ caselle è un $k$-mino.
:::

::: lean def:tile-polyomino
:::

Due poliomini contano come la stessa figura quando una traslazione, una rotazione o una riflessione porta l'uno nell'altro. Esiste un solo monomino, la casella singola, e un solo domino. Esistono due tromini, la barra rettilinea di tre caselle e il tromino a L. Esistono cinque tetramini: la barra di quattro, il quadrato $2 \times 2$, la T, la L e la S. Esistono dodici pentomini. Il numero di $k$-mini cresce rapidamente con $k$, e non se ne conosce una formula.

## Tromini a L su una scacchiera con lato potenza di 2

Una scacchiera di $2^n \times 2^n$ caselle ha $4^n$ caselle, e $4^n - 1$ è divisibile per 3. Quindi, tolta una casella, le caselle si possono contare a gruppi di tre. Il teorema seguente dice che i tromini a L ci stanno sempre, qualunque sia la casella tolta.

::: theorem thm:tile-tromino (Golomb)
Per ogni $n \ge 0$, la scacchiera $2^n \times 2^n$ privata di una casella qualsiasi può essere ricoperta da tromini a L.
:::

::: proof
Per [[proof-by-induction|induzione]] su $n$. Per $n = 0$ la scacchiera privata della sua casella è vuota, e l'insieme vuoto di tessere la ricopre. Sia $n \ge 1$ e supponi l'enunciato per $n - 1$. Dividi la scacchiera in quattro quarti di $2^{n-1} \times 2^{n-1}$ caselle, come nel primo riquadro della @fig:tile-tromino. La casella tolta si trova in un quarto. Le quattro caselle al centro della scacchiera, una in ogni quarto, formano un quadrato $2 \times 2$. Tre di esse si trovano negli altri tre quarti, e queste tre formano un tromino a L. Metti questo tromino. Ora a ogni quarto manca esattamente una casella: la casella tolta in un quarto, e una casella del tromino centrale in ogni altro quarto. Per l'ipotesi induttiva ogni quarto privato della sua casella può essere ricoperto da tromini a L. Queste tassellazioni insieme al tromino centrale ricoprono la scacchiera privata della casella tolta.
:::

::: figure fig:tile-tromino {fig=d11-tile-tromino}
L'induzione per i tromini a L, sulla scacchiera $8 \times 8$ privata della casella $(1, 6)$. Primo riquadro: i quattro quarti, e il tromino centrale nei tre quarti che non contengono la casella tolta. Secondo riquadro: la tassellazione delle 63 caselle con 21 tromini a L che l'induzione costruisce, con il tromino centrale ombreggiato.
:::

La dimostrazione è anche un algoritmo. Mette un tromino e richiama sé stesso su quattro scacchiere di lato metà. Il programma che disegna la @fig:tile-tromino la segue, e verifica il risultato per ciascuna delle 64 caselle della scacchiera $8 \times 8$ come casella tolta. Per altre scacchiere la risposta dipende dalla posizione della casella tolta, e le colorazioni mostrano quali posizioni non funzionano (@exr:tile-tromino-five).

## Tetramini a T

Un tetramino a T sulla colorazione a scacchiera copre tre caselle di un colore e una casella dell'altro, come nel primo riquadro della @fig:tile-t-tetromino. Quindi non bilancia i colori, e l'equilibrio della scacchiera dà ora una condizione sul numero di tessere.

::: proposition prop:tile-t-tetromino (I tetramini a T vanno in coppia)
Se la scacchiera $m \times n$ può essere ricoperta da tetramini a T, allora il numero di tessere è pari e $8$ divide $mn$.
:::

::: proof
Ogni tessera copre 4 caselle, quindi $4 \mid mn$, e allora $mn$ è pari. Una scacchiera con $mn$ pari ha tante caselle scure quante caselle chiare: se $n$ è pari, ogni riga ha $n/2$ caselle di ciascun colore, e se $m$ è pari vale lo stesso per ogni colonna. Sia $p$ il numero di tessere che coprono tre caselle scure e $q$ quello di tessere che coprono tre caselle chiare. Le caselle scure sono $3p + q$ e quelle chiare $p + 3q$. Queste sono uguali, quindi $p = q$, e il numero di tessere $p + q = 2p$ è pari. La scacchiera ha $4 \cdot 2p = 8p$ caselle.
:::

::: figure fig:tile-t-tetromino {fig=d11-tile-t-tetromino}
Tetramini a T sulla colorazione a scacchiera. Primo riquadro: le quattro posizioni della T, ciascuna delle quali copre tre caselle di un colore e una dell'altro. Secondo riquadro: una tassellazione della scacchiera $4 \times 4$ con quattro tetramini a T. Il numero nella casella centrale di ogni tessera è il suo numero di caselle scure: due tessere ne hanno 3 e due ne hanno 1.
:::

Quindi la scacchiera $10 \times 10$ non può essere ricoperta da tetramini a T, benché 4 divida 100, e nemmeno la scacchiera $4 \times 6$. La verità è ancora più forte: D. W. Walkup dimostrò nel 1965 che i tetramini a T ricoprono la scacchiera $m \times n$ esattamente quando 4 divide sia $m$ sia $n$ [@walkup1965]. La condizione è sufficiente, poiché la tassellazione $4 \times 4$ della @fig:tile-t-tetromino può essere ripetuta. La dimostrazione che è necessaria è un ragionamento più lungo sui bordi delle tessere, e la @prop:tile-t-tetromino è solo il primo passo.

::: check chk:tile-polyominoes
1. Disegna i cinque tetramini, e scrivi quante caselle scure copre ciascuno quando è appoggiato sulla colorazione a scacchiera.
2. Nella dimostrazione del @thm:tile-tromino per la scacchiera $4 \times 4$ privata della casella $(3, 0)$, quali tre caselle copre il tromino centrale?
3. Quali delle scacchiere $4 \times 6$, $4 \times 8$ e $6 \times 8$ soddisfano la condizione della @prop:tile-t-tetromino? Quali di esse possono essere ricoperte da tetramini a T?
:::
