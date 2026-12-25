---
title: Numeri più grandi
source: content/S4-big-numbers/05-long-multiplication/04-lmul-bigger.md
source_hash: "f979197a"
translator: agent
reviewed_by: ""
---

Il primo numero può avere tre cifre, quattro cifre o anche di più. Nella moltiplicazione in colonna c'è ancora una riga per ogni cifra del secondo numero. Solo che le righe sono più lunghe.

## Tre cifre per due cifre

Una scatola contiene 128 pastelli. Quanti pastelli ci sono in 34 scatole? Dobbiamo calcolare $128 \times 34$. Prima guarda la griglia nella @fig:s4-lmul-grid-six. Dividi 128 in 100, 20 e 8, e dividi 34 in 30 e 4. La griglia ha sei parti.

::: figure fig:s4-lmul-grid-six {fig=s4-lmul-grid-six width=1}
La griglia per $128 \times 34$. Non è in scala. La riga del 30 contiene $3000 + 600 + 240 = 3840$. La riga del 4 contiene $400 + 80 + 32 = 512$. Il prodotto è $3840 + 512 = 4352$.
:::

La riga del 4 è $128 \times 4 = 512$. La riga del 30 è $128 \times 30 = 3840$. Queste sono le due righe della moltiplicazione in colonna.

1. *Moltiplica per le unità.* $8 \times 4 = 32$, quindi scrivi 2 e riporta 3. Poi $2 \times 4 = 8$, e $8 + 3 = 11$, quindi scrivi 1 e riporta 1. Poi $1 \times 4 = 4$, e $4 + 1 = 5$. La prima riga è 512.
2. *Scrivi lo 0* nelle unità della seconda riga.
3. *Moltiplica per le decine.* $128 \times 3 = 384$. La seconda riga è 3840.
4. *Somma le righe.* $512 + 3840 = 4352$.

Quindi 34 scatole contengono 4352 pastelli.

::: proposition prop:lmul-any-length (In alto, quante cifre vuoi)
Moltiplica un numero, lungo quanto vuoi, per un numero con due cifre. La prima riga è il numero per la cifra delle unità. La seconda riga è il numero per la cifra delle decine, con uno 0 nelle unità. Il prodotto è la somma delle due righe.
:::

::: proof (Perché funziona)
Dividi il secondo numero in decine e unità, ma non dividere il primo numero. La griglia ha allora due righe, come nella @fig:s4-lmul-grid-six: una riga per le unità e una per le decine. Ogni riga è il primo numero per una parte del secondo numero. La riga delle decine è fatta di decine, quindi la sua cifra delle unità è 0. Le due righe formano tutta la griglia, quindi la loro somma è il prodotto.
:::

## Quattro cifre per due cifre

I passaggi sono gli stessi con quattro cifre. Ogni riga ha una cifra in più.

::: example ex:lmul-4836x27 (Quattro cifre per due cifre)
Una stampante stampa 4836 pagine ogni giorno. Quante pagine stampa in 27 giorni? Calcola $4836 \times 27$. Guarda la @fig:s4-lmul-4836x27 (a).

- Prima riga: $4836 \times 7$. Unità: $6 \times 7 = 42$, scrivi 2, riporto 4. Decine: $3 \times 7 = 21$, $21 + 4 = 25$, scrivi 5, riporto 2. Centinaia: $8 \times 7 = 56$, $56 + 2 = 58$, scrivi 8, riporto 5. Migliaia: $4 \times 7 = 28$, $28 + 5 = 33$. La prima riga è $33\,852$.
- Seconda riga: scrivi 0. Poi $4836 \times 2 = 9672$. La seconda riga è $96\,720$.
- Somma: $33\,852 + 96\,720 = 130\,572$.

Quindi la stampante stampa $130\,572$ pagine in 27 giorni.
:::

::: figure fig:s4-lmul-4836x27 {fig=s4-lmul-4836x27 width=0.85}
Due moltiplicazioni in colonna. (a) $4836 \times 27$: le righe sono $33\,852$ e $96\,720$, e il prodotto è $130\,572$. (b) $305 \times 42$: le righe sono 610 e $12\,200$, e il prodotto è $12\,810$. Gli zeri che tengono il posto sono segnati.
:::

::: example ex:lmul-305x42 (Uno 0 dentro il numero in alto)
Calcola $305 \times 42$. Guarda la @fig:s4-lmul-4836x27 (b). Prima riga: $305 \times 2 = 610$. Seconda riga: scrivi 0, poi $305 \times 4 = 1220$, quindi la riga è $12\,200$. Somma: $610 + 12\,200 = 12\,810$. Lo 0 di 305 non dà decine: nelle due righe, in quel posto c'è solo l'eventuale riporto.
:::

::: pitfall pit:lmul-lost-zero (Non perdere lo 0 del numero in alto)
Ben trova $305 \times 2 = 61$. Ha saltato lo 0 delle decine di 305. Ma 305 è 3 centinaia e 5 unità, quindi $305 \times 2$ è 6 centinaia e 10 unità, cioè 610. In colonna, le 0 decine danno 0 decine, e tu scrivi lo 0. Un controllo veloce fa trovare questo errore: $305 \times 2$ è più di $300 \times 2 = 600$, quindi 61 è troppo piccolo.
:::

::: check chk:lmul-bigger
1. Calcola $216 \times 34$ con la moltiplicazione in colonna. Disegna anche la griglia con sei parti.
2. Calcola $1205 \times 23$.
3. Una scatola contiene 144 matite. Quante matite ci sono in 36 scatole?
:::
