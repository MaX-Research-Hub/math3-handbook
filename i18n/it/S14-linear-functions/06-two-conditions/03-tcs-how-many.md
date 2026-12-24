---
title: Una soluzione, nessuna o infinite
source: content/S14-linear-functions/06-two-conditions/03-tcs-how-many.md
source_hash: "92ed5bab"
translator: agent
reviewed_by: ""
---

Tuan ha 20 e mette da parte 5 ogni settimana. Lan ha 12 e mette da parte anche lei 5 ogni settimana. Dopo $x$ settimane, Tuan ha $y = 5x + 20$ e Lan ha $y = 5x + 12$. Quando hanno la stessa somma? Mai: Tuan è sempre avanti di 8. Il sistema $y = 5x + 20$, $y = 5x + 12$ non ha soluzioni, e le sue due rette sono parallele. In questa sezione dimostriamo che un sistema di due equazioni lineari ha esattamente una soluzione, nessuna soluzione o infinite soluzioni, e spieghiamo come distinguere i tre casi dalle equazioni.

## I tre casi

La @fig:tcs-three-cases mostra i tre modi in cui due rette possono stare nel piano. Possono incrociarsi in un punto. Possono essere parallele, senza alcun punto in comune. Oppure le due equazioni possono dare la stessa retta, e allora tutti i suoi punti sono in comune.

::: figure fig:tcs-three-cases {fig=s14-tcs-three-cases width=0.95}
Tre sistemi. A sinistra: $y = x + 1$ e $y = -x + 3$ si incrociano in $(1, 2)$, una soluzione. Al centro: $y = \tfrac{1}{2}x + 2$ e $y = \tfrac{1}{2}x - 1$ sono parallele, nessuna soluzione. A destra: $x + 2y = 2$ e $2x + 4y = 4$ danno la stessa retta, infinite soluzioni.
:::

::: theorem thm:tcs-how-many (Il numero di soluzioni)
Considera il sistema $y = m_1 x + b_1$, $y = m_2 x + b_2$.

1. Se $m_1 \neq m_2$, il sistema ha esattamente una soluzione. La prima coordinata è $x = \frac{b_2 - b_1}{m_1 - m_2}$.
2. Se $m_1 = m_2$ e $b_1 \neq b_2$, il sistema non ha soluzioni.
3. Se $m_1 = m_2$ e $b_1 = b_2$, ogni punto della retta $y = m_1 x + b_1$ è una soluzione, quindi il sistema ha infinite soluzioni.
:::

::: proof
Una coppia $(x, y)$ è una soluzione esattamente quando $y = m_1 x + b_1$ e $m_1 x + b_1 = m_2 x + b_2$. La seconda condizione è
$$(m_1 - m_2)x = b_2 - b_1.$$

Caso 1. Se $m_1 \neq m_2$, questa equazione ha esattamente una soluzione, $x = \frac{b_2 - b_1}{m_1 - m_2}$. La prima condizione dà allora esattamente un $y$. Quindi il sistema ha esattamente una soluzione.

Caso 2. Se $m_1 = m_2$ e $b_1 \neq b_2$, l'equazione diventa $0 \times x = b_2 - b_1$. Il membro di sinistra è 0 per ogni $x$, mentre quello di destra non è 0. Quindi nessun $x$ funziona, e il sistema non ha soluzioni.

Caso 3. Se $m_1 = m_2$ e $b_1 = b_2$, le due equazioni sono identiche, e l'equazione diventa $0 \times x = 0$, che è vera per ogni $x$. Ogni numero $x$ dà la soluzione $(x, m_1 x + b_1)$, e numeri $x$ diversi danno coppie diverse. Quindi ci sono infinite soluzioni.
:::

Le rette verticali si adattano allo stesso schema. Una retta verticale $x = k$ e una retta $y = mx + b$ si incontrano in esattamente un punto, $(k, mk + b)$. Due rette verticali $x = k_1$ e $x = k_2$ non hanno alcun punto in comune quando $k_1 \neq k_2$, e sono la stessa retta quando $k_1 = k_2$.

## Mai esattamente due

Il teorema non lascia spazio a un sistema di due equazioni lineari con esattamente due soluzioni, o con esattamente tre. Lo vediamo anche direttamente dal Capitolo 4.

::: proposition prop:tcs-two-solutions (Due soluzioni ne danno infinite)
Supponi che un sistema di due equazioni lineari in $x$ e $y$ abbia due soluzioni diverse. Allora entrambe le equazioni hanno come grafico la stessa retta, e il sistema ha infinite soluzioni.
:::

::: proof
Siano $A$ e $B$ le due soluzioni diverse, come punti. Per la @prop:tcs-meet, entrambi i punti stanno sulla prima retta e sulla seconda retta. Per il Capitolo 4, per due punti diversi passa esattamente una retta. Quindi le due rette sono la stessa retta. Ancora per la @prop:tcs-meet, ogni punto di questa retta è una soluzione, e una retta ha infiniti punti.
:::

In S15 una retta interseca una parabola, e quel sistema può avere esattamente due soluzioni. La proposizione dice che questo non succede mai per due rette.

## Contare le soluzioni

Per contare le soluzioni di un sistema, scrivi entrambe le equazioni in forma esplicita, poi confronta le pendenze e le intercette.

::: example ex:tcs-count (Quante soluzioni?)
Conta le soluzioni del sistema $2x + y = 3$ con ciascuna delle equazioni $4x + 2y = 6$, $4x + 2y = 10$ e $x - y = 3$.

Passo 1. Scrivi $2x + y = 3$ come $y = -2x + 3$.

Passo 2. L'equazione $4x + 2y = 6$ dà $2y = -4x + 6$, quindi $y = -2x + 3$. La pendenza e l'intercetta sono le stesse, quindi il sistema ha infinite soluzioni, una per ogni punto della retta.

Passo 3. L'equazione $4x + 2y = 10$ dà $y = -2x + 5$. La pendenza è la stessa, $-2$, ma le intercette 3 e 5 sono diverse. Le rette sono parallele, e il sistema non ha soluzioni.

Passo 4. L'equazione $x - y = 3$ dà $y = x - 3$. Le pendenze $-2$ e 1 sono diverse, quindi il sistema ha esattamente una soluzione. Da $-2x + 3 = x - 3$ si ottiene $3x = 6$, quindi $x = 2$ e $y = -1$. Verifica: $2 \times 2 + (-1) = 3$ e $2 - (-1) = 3$.
:::

Nel Passo 2, l'equazione $4x + 2y = 6$ è $2x + y = 3$ con entrambi i membri raddoppiati. Una seconda equazione ottenuta così dà la stessa retta, e non aggiunge nulla di nuovo. Nel Passo 3 i membri di sinistra sono raddoppiati ma quelli di destra no, quindi le due condizioni sono in contraddizione.

::: example ex:tcs-not-none (Un controesempio: non ogni coppia di regole è in contraddizione)
Le equazioni $y = 2x + 1$ e $y = 2x + 1$ hanno la stessa pendenza, ma questo sistema non è privo di soluzioni. Anche le intercette sono uguali, quindi le due equazioni danno una sola retta, e ogni suo punto è una soluzione. Pendenze uguali ci dicono solo che le rette non si incrociano in un punto.
:::

::: pitfall pit:tcs-same-slope (Stessa pendenza, quindi nessuna soluzione?)
Mai vede la pendenza $-\tfrac{1}{2}$ in entrambe le equazioni del sistema $x + 2y = 2$, $2x + 4y = 4$, e scrive «nessuna soluzione». Ma entrambe le equazioni danno $y = -\tfrac{1}{2}x + 1$, con la stessa intercetta. Il sistema ha infinite soluzioni. Dopo aver confrontato le pendenze, confronta sempre anche le intercette.
:::

::: check chk:tcs-how-many
1. Quante soluzioni ha il sistema $y = 3x + 1$, $y = 3x - 2$?
2. Quante soluzioni ha il sistema $x - 2y = 4$, $-2x + 4y = -8$?
3. Quante soluzioni ha il sistema $y = 4x$, $y = -x + 5$? Trovale.
4. Per quale valore di $b$ il sistema $y = 2x + b$, $6x - 3y = 9$ ha infinite soluzioni? Quante soluzioni ha per gli altri valori di $b$?
:::
