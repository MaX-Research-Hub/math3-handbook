---
title: Diretta o inversa?
source: content/S9-ratio-and-rate/11-inverse-proportion/04-direct-or-inverse.md
source_hash: "c6d021af"
translator: agent
reviewed_by: ""
---

In una panetteria dieci pagnotte costano 30, e venti pagnotte costano 60. In palestra 30 alunni si dividono in squadre. Dieci squadre hanno 3 alunni ciascuna, e 15 squadre ne hanno 2 ciascuna. Nelle due storie una quantità passa da 10 a un numero più grande. Nella prima anche l'altra quantità cresce, nella seconda diminuisce. Come fai a decidere di che tipo è una storia? Costruisci una tabella e controlla che cosa resta uguale.

## Due verifiche

Dal Capitolo 9 conosci la verifica per la [[proportion|proporzionalità]] diretta: il [[ratio|rapporto]] $y \div x$ è lo stesso per tutte le coppie. Dalla @sec:constant-product conosci la verifica per la proporzionalità inversa: il prodotto $x \times y$ è lo stesso per tutte le coppie. La @fig:ivp-tests mostra le due verifiche su tre tabelle.

::: figure fig:ivp-tests {fig=s9-ivp-tests width=1}
Due verifiche su tre tabelle. (a) $y \div x$ vale 3 per ogni coppia: le quantità sono proporzionali. (b) $x \times y$ vale 36 per ogni coppia: le quantità sono in proporzionalità inversa. (c) $x \times y$ vale 9, 14 e 12, e anche $y \div x$ cambia: tra le quantità non c'è nessuna delle due proporzionalità.
:::

::: example ex:ivp-test-steps (Verificare una tabella)
Decidi se tra $x$ e $y$ c'è una proporzionalità diretta, una proporzionalità inversa o nessuna delle due.

| $x$ | 3 | 5 | 6 | 10 |
| --- | --- | --- | --- | --- |
| $y$ | 20 | 12 | 10 | 6 |

Passo 1. Guarda la direzione. Al crescere di $x$, $y$ diminuisce. Quindi le quantità non possono essere in proporzionalità diretta.

Passo 2. Calcola il prodotto per ogni colonna: $3 \times 20 = 60$, $5 \times 12 = 60$, $6 \times 10 = 60$ e $10 \times 6 = 60$.

Passo 3. Tutti i prodotti valgono 60. Quindi $x$ e $y$ sono in proporzionalità inversa con prodotto costante 60.
:::

Il Passo 1 è una prima occhiata veloce. Può escludere un tipo, ma non dimostra l'altro. Il Passo 2 è la verifica che decide.

::: proposition prop:ivp-not-both (Mai entrambe)
Due quantità i cui valori cambiano non possono essere contemporaneamente in proporzionalità diretta e in proporzionalità inversa.
:::

::: proof
Prendiamo due coppie di valori, $(x, y)$ e $(x', y')$, con $x'$ più grande di $x$. Se le quantità sono in proporzionalità diretta, $x' = n \times x$ per un numero $n$ maggiore di 1, e allora $y' = n \times y$, quindi $y'$ è più grande di $y$. Se sono in proporzionalità inversa, allora per la @prop:ivp-double-half $y' = y \div n$, quindi $y'$ è più piccolo di $y$. Un numero non può essere contemporaneamente più grande e più piccolo di $y$. Quindi i due tipi non possono valere insieme.
:::

## Velocità e tempo

Per un viaggio di lunghezza fissata, la velocità e il tempo sono in proporzionalità inversa. La distanza è il prodotto: distanza = velocità × tempo. È la [[speed|velocità]] del Capitolo 4, letta in un modo nuovo.

Se invece è fisso il tempo, la storia cambia. Un'auto viaggia per 2 ore. A 50 km/h percorre 100 km, e a 80 km/h ne percorre 160. Ora la velocità e la distanza sono in proporzionalità diretta, con rapporto 2, il tempo. Le stesse tre quantità danno una proporzionalità inversa o una diretta. Dipende da quale quantità resta uguale.

::: example ex:ivp-speed-fixed (Quale quantità è fissa?)
1. Un corridore percorre 10 km. La sua velocità e il suo tempo sono in proporzionalità inversa, perché la distanza è fissa.
2. Un corridore corre per 1 ora. La sua velocità e la distanza sono in proporzionalità diretta, perché il tempo è fisso.
3. Un corridore corre a 12 km/h. Il tempo e la distanza sono in proporzionalità diretta, perché la velocità è fissa.
:::

## Numero delle parti e grandezza di una parte

Un premio di 600 si divide in parti uguali. Il numero di vincitori e la parte di ciascuno sono in proporzionalità inversa con prodotto costante 600. Due vincitori ricevono 300 ciascuno, 3 vincitori ricevono 200 ciascuno e 5 vincitori ricevono 120 ciascuno.

Se invece ogni vincitore riceve una somma fissa, per esempio 50, la proporzionalità è diretta. Il numero di vincitori e il denaro totale pagato sono in proporzionalità diretta: 2 vincitori costano 100, 3 vincitori costano 150. Anche qui, chiediti che cosa è fisso: il totale o la parte di ciascuno.

## Né l'una né l'altra

In molte storie non c'è né proporzionalità diretta né inversa. Ecco tre esempi.

::: example ex:ivp-neither (Né diretta né inversa)
1. Un taxi costa 30 di quota fissa e 10 per ogni chilometro. Il costo di 1 km è 40 e il costo di 2 km è 50. I rapporti $40 \div 1$ e $50 \div 2$ sono diversi, e anche i prodotti $1 \times 40$ e $2 \times 50$ sono diversi.
2. L'età di un bambino e la sua altezza: crescono insieme, ma l'altezza non raddoppia quando l'età raddoppia.
3. L'acqua rimasta nel serbatoio della @fig:ivp-tank: diminuisce al crescere del tempo, ma il prodotto non è lo stesso.
:::

::: pitfall pit:ivp-direction-only (Guardare solo se cresce o diminuisce)
Ravi vede la tabella $x = 1, 2, 4$ e $y = 9, 7, 3$. Dice: «Al crescere di $x$, $y$ diminuisce, quindi sono in proporzionalità inversa.» Ma $1 \times 9 = 9$, $2 \times 7 = 14$ e $4 \times 3 = 12$. I prodotti non sono uguali. «Più significa meno» è un indizio, non una verifica. Calcola sempre i prodotti.
:::

::: check chk:ivp-direct-inverse
Per ogni tabella, decidi se tra $x$ e $y$ c'è una proporzionalità diretta, una proporzionalità inversa o nessuna delle due. Indica la costante se c'è.

1. $x$: 2, 4, 5; $y$: 10, 5, 4.
2. $x$: 2, 4, 5; $y$: 6, 12, 15.
3. $x$: 2, 4, 5; $y$: 12, 8, 6.
4. Una piscina si riempie con tubi tutti uguali. Tra il numero di tubi e il tempo per riempire la piscina c'è una proporzionalità diretta, una proporzionalità inversa o nessuna delle due? Quale ipotesi fai?
:::
