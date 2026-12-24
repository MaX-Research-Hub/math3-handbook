---
title: "Il fattoriale"
source: content/S21-counting-and-probability/02-lining-up/02-pmn-factorial.md
source_hash: "7cb4258f"
translator: agent
reviewed_by: ""
---

I prodotti $n \cdot (n - 1) \cdots 2 \cdot 1$ compaiono in quasi tutti i conteggi di questo libro. Hanno un nome breve e un simbolo.

::: definition def:pmn-factorial (Fattoriale)
Per un numero intero $n \ge 1$, il numero $n!$ è il prodotto
$$ n! = n \cdot (n - 1) \cdot (n - 2) \cdots 2 \cdot 1. $$
Inoltre $0! = 1$. Si legge $n!$ come «$n$ fattoriale».
:::

Il numero $n!$ è il **fattoriale** di $n$. Con questo simbolo, il @thm:pmn-orders dice che un insieme di $n$ oggetti ha $n!$ permutazioni. I primi fattoriali sono nella tabella.

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $n!$ | 1 | 1 | 2 | 6 | 24 | 120 | 720 | 5040 | 40 320 | 362 880 | 3 628 800 |

## Una regola per il fattoriale successivo

Ogni fattoriale è il fattoriale precedente moltiplicato per un fattore in più. Questa regola è il modo più veloce per compilare la tabella.

::: proposition prop:pmn-step (Da un fattoriale al successivo)
Per ogni numero intero $n \ge 1$,
$$ n! = n \cdot (n - 1)!. $$
:::

::: proof
Per $n \ge 2$, il prodotto $(n - 1)!$ è $(n - 1) \cdots 2 \cdot 1$, e $n!$ è lo stesso prodotto con un fattore in più davanti, $n$. Per $n = 1$, i due membri valgono 1, perché $0! = 1$.
:::

Perché $0! = 1$ è una buona scelta? Ci sono due motivi. Primo, la @prop:pmn-step per $n = 1$ dice $1! = 1 \cdot 0!$, e questo vale solo se $0! = 1$. Secondo, un insieme senza oggetti ha esattamente una permutazione: l'elenco vuoto. Quindi l'enunciato «$n$ oggetti hanno $n!$ permutazioni» resta vero per $n = 0$.

## Numeri grandi

::: example ex:pmn-guests (Dieci ospiti in fila)
All'inizio del capitolo, dieci ospiti si siedono su dieci sedie in fila. Per il @thm:pmn-orders ci sono $10! = 3\,628\,800$ ordini. Se gli ospiti si incontrano ogni sera e ogni volta usano un ordine nuovo, servono 3 628 800 sere, cioè più di 9900 anni.
:::

I fattoriali crescono più in fretta delle potenze di un numero fissato. Per esempio, $10! > 10^6$, e $20!$ è circa $2.4 \cdot 10^{18}$. Un mazzo di 52 carte da gioco ha $52!$ ordini, e $52!$ è circa $8.07 \cdot 10^{67}$, un numero con 68 cifre.

Per calcolare un quoziente di fattoriali, non calcolare i fattoriali. Semplifica prima i fattori comuni.

::: example ex:pmn-cancel (Quozienti di fattoriali)
$$ \frac{10!}{8!} = \frac{10 \cdot 9 \cdot 8!}{8!} = 10 \cdot 9 = 90, \qquad \frac{100!}{98!} = 100 \cdot 99 = 9900. $$
 Allo stesso modo, $\frac{(n + 1)!}{n!} = n + 1$ per ogni numero intero $n \ge 0$.
:::

## Oggetti che stanno insieme

::: example ex:pmn-together (Due amici vicini)
Sei amici si siedono in fila su 6 sedie. Anna e Ben vogliono sedersi vicini. In quanti ordini possono sedersi gli amici?

Metti Anna e Ben insieme in un unico blocco. Allora ci sono 5 unità da disporre: il blocco e gli altri 4 amici. Ci sono $5! = 120$ ordini. Per ciascuno di questi ordini, il blocco può essere «Anna, Ben» oppure «Ben, Anna». Quindi ci sono $2 \cdot 120 = 240$ ordini con Anna accanto a Ben.

Tutti gli ordini sono $6! = 720$. Quindi in $720 - 240 = 480$ ordini Anna e Ben non sono vicini.
:::

::: pitfall pit:pmn-factorial-algebra (I fattoriali non obbediscono alle regole dei prodotti)
Il fattoriale di un prodotto o di una somma non si ottiene dai fattoriali delle parti. Per esempio, $(2 \cdot 3)! = 720$, ma $2 \cdot 3! = 12$. Inoltre $(2 + 3)! = 120$, ma $2! + 3! = 8$. E $\frac{6!}{3!} = 120$, non $2!$. Scrivi i prodotti quando non sei sicuro.
:::

::: check chk:pmn-factorial
1. Calcola $7!$ e $\frac{8!}{6!}$.
2. Scrivi $\frac{(n + 2)!}{n!}$ come prodotto di due fattori.
3. In quanti ordini 7 persone possono sedersi in fila se Kim deve sedersi a uno dei due estremi?
4. Spiega con parole tue perché $0! = 1$.
:::
