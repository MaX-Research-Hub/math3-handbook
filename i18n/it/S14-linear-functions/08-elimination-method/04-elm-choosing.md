---
title: "Scegliere un metodo, e problemi"
source: content/S14-linear-functions/08-elimination-method/04-elm-choosing.md
source_hash: "0e2ab866"
translator: agent
reviewed_by: ""
---

Ora abbiamo tre metodi per un sistema di due equazioni lineari: il grafico, la sostituzione e la riduzione. Un grafico mostra il significato, ma a volte dà solo una stima. La sostituzione è breve quando un'equazione già esprime un'incognita, come $y = 3x - 4$. La riduzione è breve quando i coefficienti di un'incognita sono uguali o opposti, o lo diventano con una piccola moltiplicazione. Tutti i metodi esatti danno la stessa risposta, perché ogni passaggio conserva le soluzioni.

## Un sistema con coefficienti scambiati

Alcuni sistemi hanno uno schema che la riduzione sfrutta bene. Nel sistema $2x + 3y = 7$, $3x + 2y = 8$, i coefficienti 2 e 3 si scambiano di posto. Somma le equazioni: $5x + 5y = 15$, quindi $x + y = 3$. Sottrai la prima dalla seconda: $x - y = 1$. Allora $x = 2$ e $y = 1$.

::: proposition prop:elm-swap (Coefficienti scambiati)
Siano $a$, $b$, $c$ e $d$ numeri con $a + b \neq 0$ e $a - b \neq 0$. Scrivi $s = \frac{c + d}{a + b}$ e $t = \frac{c - d}{a - b}$. Il sistema $ax + by = c$, $bx + ay = d$ ha esattamente una soluzione:
$$x = \frac{s + t}{2}, \qquad y = \frac{s - t}{2}.$$
:::

::: proof
Sia $(x, y)$ una soluzione. Somma le equazioni: $(a + b)x + (a + b)y = c + d$, quindi $x + y = s$. Sottrai la seconda dalla prima: $(a - b)x - (a - b)y = c - d$, quindi $x - y = t$. Somma e sottrai queste due equazioni: $2x = s + t$ e $2y = s - t$. Quindi una soluzione può essere solo la coppia della proposizione.

Ora verifica questa coppia. Soddisfa $x + y = s$ e $x - y = t$. Allora
$$ax + by = \frac{(a + b)(x + y) + (a - b)(x - y)}{2} = \frac{(c + d) + (c - d)}{2} = c.$$
 Allo stesso modo, $bx + ay = \frac{(a + b)s - (a - b)t}{2} = \frac{(c + d) - (c - d)}{2} = d$. Quindi la coppia è una soluzione.
:::

## Problemi

::: example ex:elm-shop (Quaderni e penne)
Lan paga 26 per tre quaderni e due penne. Bao paga 32 per due quaderni e cinque penne. Trova il prezzo di un quaderno e di una penna.

Passo 1. Sia $n$ il prezzo di un quaderno e $p$ quello di una penna. Allora $3n + 2p = 26$ e $2n + 5p = 32$. Nessun coefficiente è 1, quindi usiamo la riduzione. Moltiplica la prima equazione per 2 e la seconda per 3: $6n + 4p = 52$ e $6n + 15p = 96$.

Passo 2. Sottrai la prima dalla seconda: $11p = 44$.

Passo 3. Quindi $p = 4$.

Passo 4. Allora $3n + 8 = 26$, quindi $n = 6$.

Verifica: $18 + 8 = 26$ e $12 + 20 = 32$. Un quaderno costa 6 e una penna costa 4.
:::

Una barca su un fiume va più veloce verso valle che verso monte, perché la corrente la trasporta. La @fig:elm-boat mostra le due velocità.

::: figure fig:elm-boat {fig=s14-elm-boat width=0.7}
Una barca, che in acqua ferma va a $b$ km/h, su un fiume la cui corrente ha velocità $c$ km/h. Verso valle la sua velocità è $b + c$, verso monte è $b - c$.
:::

::: example ex:elm-boat (La barca)
Una barca percorre 24 km verso valle in 2 ore, e gli stessi 24 km verso monte in 3 ore. Trova la sua velocità in acqua ferma e la velocità della corrente.

Passo 1. Sia $b$ la velocità della barca in km/h in acqua ferma, e $c$ la velocità della corrente in km/h. Verso valle la velocità è $24 \div 2 = 12$ km/h, verso monte è $24 \div 3 = 8$ km/h. Quindi $b + c = 12$ e $b - c = 8$.

Passo 2. Somma: $2b = 20$.

Passo 3. Quindi $b = 10$.

Passo 4. Allora $10 + c = 12$, quindi $c = 2$.

Verifica: $10 + 2 = 12$ e $10 - 2 = 8$. La barca va a 10 km/h in acqua ferma, e la corrente va a 2 km/h.
:::

::: example ex:elm-same-fact (Un controesempio: un'informazione detta due volte)
Due penne e quattro matite costano 10. Una penna e due matite costano 5. La riduzione dà $0 = 0$: la seconda informazione è la prima divisa per 2. Il problema ha molte soluzioni, per esempio una penna a 3 e una matita a 1, oppure una penna a 1 e una matita a 2. Per avere esattamente una soluzione, un problema ha bisogno di due informazioni diverse.
:::

::: pitfall pit:elm-speed (La distanza non è la velocità)
Nell'@ex:elm-boat, Tuan scrive $b + c = 24$ e $b - c = 24$. Ma 24 è una distanza, non una velocità. Ottiene $c = 0$, quindi il fiume sarebbe fermo, e questo contraddice il problema. Prima trasforma ogni distanza e tempo in una velocità: $24 \div 2 = 12$ e $24 \div 3 = 8$. Controlla che ogni equazione abbia le stesse unità di misura nei due membri.
:::

::: check chk:elm-choosing
1. Scegli un metodo e risolvi il sistema $y = 2x - 1$, $3x + 2y = 12$.
2. Usa la @prop:elm-swap per risolvere il sistema $5x + 4y = 22$, $4x + 5y = 23$.
3. Un aereo percorre 600 km con il vento in 2 ore, e 600 km contro il vento in 3 ore. Trova la sua velocità in aria calma e la velocità del vento.
4. Due mele e tre pere costano 19. Tre mele e due pere costano 21. Trova il prezzo di ogni frutto.
:::
