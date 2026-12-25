---
title: Centimetri cubi e metri cubi
source: content/S7-shapes-area-and-volume/10-volume-of-boxes/02-cubv-cubic-units.md
source_hash: "ea9c446d"
translator: agent
reviewed_by: ""
---

I cubi di Ben e i cubi di Lan potrebbero non essere grandi uguali. Allora 24 cubi e 27 cubi non si possono confrontare. Per dire un volume che tutti capiscano, servono unità di volume uguali dappertutto. Queste unità nascono dalle unità di lunghezza.

## Il centimetro cubo

Un **centimetro cubo** è il volume di un cubo con spigoli di 1 cm. Lo scriviamo $\text{cm}^3$ e lo leggiamo «centimetro cubo». Il 3 scritto in alto dice che l'unità è un cubo, con tre lunghezze di 1 cm: lunghezza, larghezza e altezza. Allo stesso modo, il 2 scritto in alto in $\text{cm}^2$ dice che le lunghezze sono due, e $\text{cm}$ senza numero in alto è una sola lunghezza.

Un centimetro cubo è grande più o meno come un piccolo dado, o come una zolletta di zucchero un po' più piccola del solito. In una tazza d'acqua ci sono circa 250 centimetri cubi. Usa i centimetri cubi per le cose che puoi tenere in mano.

::: example ex:cubv-ben-cm (La scatola di Ben in centimetri cubi)
I cubi di Ben hanno spigoli di 1 cm, quindi ogni cubo è $1\ \text{cm}^3$. La sua scatola ne contiene 24, quindi il suo volume è $24\ \text{cm}^3$. I cubi di Lan sono uguali, quindi la sua scatola è $27\ \text{cm}^3$.
:::

## Il metro cubo

Un **metro cubo** è il volume di un cubo con spigoli di 1 m. Lo scriviamo $\text{m}^3$. Puoi costruirlo con 12 aste lunghe un metro: 4 per terra a formare un quadrato, 4 in piedi agli angoli e 4 in alto. Dentro ci possono stare seduti tre bambini. Usa i metri cubi per le stanze, i serbatoi, la sabbia e la terra.

::: example ex:cubv-room (L'aria in una stanza)
Guarda la @fig:cubv-room. Il pavimento di una stanza è lungo 4 m e largo 3 m, quindi $4 \times 3 = 12$ cubi da 1 m ci stanno sopra in un solo strato. La stanza è alta 2.5 m, quindi c'è posto per 2 strati e per la metà di un terzo. Il volume della stanza è $12 + 12 + 6 = 30\ \text{m}^3$. Nella prossima sezione lo trovi con una sola moltiplicazione.
:::

::: figure fig:cubv-room {fig=s7-cubv-room width=0.45}
Una stanza lunga 4 m, larga 3 m e alta 2.5 m. Sul pavimento ci stanno 12 quadrati di 1 m per 1 m.
:::

## Dai metri cubi ai centimetri cubi

Quanti centimetri cubi ci sono in un metro cubo? Costruisci il metro cubo con cubi da 1 cm, un passo alla volta, come nella @fig:cubv-million.

::: figure fig:cubv-million {fig=s7-cubv-million width=1}
(a) Una fila di 100 cubi da 1 cm forma un bastoncino lungo 1 m. (b) 100 bastoncini uno accanto all'altro formano uno strato di 1 m per 1 m e 1 cm di spessore. (c) 100 strati formano un cubo di 1 m. Le linee sono a 10 cm l'una dall'altra, e lo spessore di 1 cm è disegnato più grande per farlo vedere.
:::

::: proposition prop:cubv-cubic-metre (Un metro cubo in centimetri cubi)
$$1\ \mathrm{m}^3 = 100 \times 100 \times 100\ \mathrm{cm}^3 = 1\,000\,000\ \mathrm{cm}^3.$$
:::

::: proof (Perché funziona)
Un metro è 100 cm. Quindi una fila di cubi da 1 cm lungo uno spigolo del metro cubo ha 100 cubi. Uno strato sul pavimento del metro cubo ha 100 file così, quindi ha $100 \times 100 = 10\,000$ cubi. Il metro cubo è alto 100 strati, quindi contiene $100 \times 10\,000 = 1\,000\,000$ cubi da 1 cm.
:::

Le unità di lunghezza, di area e di volume crescono con passi diversi. Guarda la tabella.

| Unità | Una lunghezza | Due lunghezze (area) | Tre lunghezze (volume) |
|:--|--:|--:|--:|
| Metro e centimetro | $1\ \text{m} = 100\ \text{cm}$ | $1\ \text{m}^2 = 10\,000\ \text{cm}^2$ | $1\ \text{m}^3 = 1\,000\,000\ \text{cm}^3$ |
| Centimetro e millimetro | $1\ \text{cm} = 10\ \text{mm}$ | $1\ \text{cm}^2 = 100\ \text{mm}^2$ | $1\ \text{cm}^3 = 1000\ \text{mm}^3$ |

Il passo per il volume è il passo per la lunghezza tre volte: $100 \times 100 \times 100$, oppure $10 \times 10 \times 10$. Per passare da metri cubi a centimetri cubi, moltiplica per 1 000 000. Per passare da centimetri cubi a metri cubi, dividi per 1 000 000.

::: pitfall pit:cubv-hundred (Moltiplicare per 100)
Lan scrive $3\ \text{m}^3 = 300\ \text{cm}^3$, perché 1 m è 100 cm. È sbagliato. Il 100 è il passo per la lunghezza. Un metro cubo ha 100 cm in ognuna delle sue tre direzioni, quindi il passo per il volume è $100 \times 100 \times 100$. La risposta è $3\,000\,000\ \text{cm}^3$.
:::

::: check chk:cubv-units
1. Quale unità useresti per il volume di una scatola di fiammiferi, di un'aula e di una piscina: $\text{cm}^3$ o $\text{m}^3$?
2. Scrivi $4\ \text{m}^3$ in centimetri cubi, e $250\,000\ \text{cm}^3$ in metri cubi.
3. Quanti millimetri cubi ci sono in $2\ \text{cm}^3$?
4. $\text{cm}$, $\text{cm}^2$ o $\text{cm}^3$: quale unità è giusta per la lunghezza di una matita, l'area di un francobollo e lo spazio dentro una tazza?
:::
