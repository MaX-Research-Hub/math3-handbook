---
title: Il coefficiente binomiale centrale
source: content/D1-discrete-mathematics/03-binomial/04-central-binomial.md
source_hash: "ce5a3c6e"
translator: agent
reviewed_by: ""
---

La riga $2n$ del triangolo di Tartaglia ha un numero dispari di elementi, $2n + 1$, e quindi uno centrale. Quell'elemento è il più grande della sua riga e compare in molti conteggi. Conta i cammini reticolari da $(0,0)$ a $(n,n)$, i modi di ottenere esattamente $n$ teste in $2n$ lanci di una moneta, ed è la somma dei quadrati della riga $n$. Questa sezione mostra quanto è grande.

::: definition def:central-binomial (Coefficiente binomiale centrale)
Per $n \ge 0$, il **coefficiente binomiale centrale** è $\binom{2n}{n}$.
:::

::: lean def:central-binomial
:::

I primi valori, per $n = 0, 1, \dots, 8$, sono
$$ 1, \ 2, \ 6, \ 20, \ 70, \ 252, \ 924, \ 3432, \ 12870 . $$
Ciascuno è approssimativamente 4 volte il precedente, e un po' meno. Il resto della sezione rende precisa questa osservazione.

## La forma di una riga

::: proposition prop:bin-unimodal (Gli elementi crescono, poi decrescono)
Sia $n \ge 1$. Per $0 \le k < n$,
$$ \frac{\binom{n}{k+1}}{\binom{n}{k}} = \frac{n - k}{k + 1} . $$
Quindi $\binom{n}{k} < \binom{n}{k+1}$ quando $k < (n-1)/2$, i due sono uguali quando $k = (n-1)/2$, e $\binom{n}{k} > \binom{n}{k+1}$ quando $k > (n-1)/2$.
:::

::: proof
Per l'@eq:bin-factorial-formula,
$$ \frac{\binom{n}{k+1}}{\binom{n}{k}} = \frac{n!}{(k+1)!\,(n-k-1)!} \cdot \frac{k!\,(n-k)!}{n!} = \frac{n-k}{k+1} . $$
Il rapporto è maggiore di 1 esattamente quando $n - k > k + 1$, cioè quando $k < (n-1)/2$, ed è 1 esattamente quando $k = (n-1)/2$.
:::

::: lean prop:bin-unimodal
:::

Quindi ogni riga sale fino al centro e poi scende, come nella @fig:binomial-rows. In una riga pari $2n$ la salita termina a $k = n$, e $\binom{2n}{n}$ è maggiore di ogni altro elemento della riga. In una riga dispari i due elementi centrali sono uguali e massimi. Una successione che cresce e poi decresce si dice unimodale.

## Stime con potenze di 4

::: proposition prop:central-binomial-bounds (Stime per il coefficiente binomiale centrale)
Per ogni $n \ge 0$,
$$ \frac{4^n}{2n + 1} \le \binom{2n}{n} \le 4^n . $$
:::

::: proof
La riga $2n$ ha $2n + 1$ elementi, e per il @cor:bin-row-sum la loro somma è $2^{2n} = 4^n$. Tutti gli elementi sono positivi, quindi l'elemento $\binom{2n}{n}$ è al più la somma $4^n$. Per la @prop:bin-unimodal, $\binom{2n}{n}$ è il massimo dei $2n + 1$ elementi, quindi è almeno la loro media, che è $4^n / (2n + 1)$.
:::

::: lean prop:central-binomial-bounds
:::

La dimostrazione usa solo due fatti, la somma della riga e la posizione del suo massimo. La @fig:central-binomial li mostra nella riga 20: le barre hanno somma $2^{20}$, la loro altezza media è $2^{20}/21$, e la barra centrale si trova sopra la media.

::: figure fig:central-binomial {fig=d1-central-binomial width=0.9}
La riga 20 del triangolo di Tartaglia come istogramma. La barra in $k$ ha altezza $\binom{20}{k}$, e la barra più alta è $\binom{20}{10} = 184\,756$. La linea tratteggiata è l'altezza media $2^{20}/21 \approx 49\,932$, la stima dal basso della @prop:central-binomial-bounds per $n = 10$. La stima dall'alto $4^{10} = 1\,048\,576$ è ben al di sopra della parte alta del grafico.
:::

Le due stime differiscono di un fattore $2n + 1$. Per trovare l'ordine di grandezza giusto, scrivi il coefficiente centrale come prodotto. Poiché $(2n)! = (2 \cdot 4 \cdots 2n) \cdot (1 \cdot 3 \cdots (2n-1)) = 2^n n! \cdot (1 \cdot 3 \cdots (2n-1))$,
$$ \binom{2n}{n} = \frac{(2n)!}{n!\,n!} = \frac{2^n \cdot 1 \cdot 3 \cdots (2n-1)}{n!} = 4^n \prod_{k=1}^{n} \frac{2k-1}{2k} . $$ {#eq:bin-central-product}
Per $n = 3$: $64 \cdot \frac12 \cdot \frac34 \cdot \frac56 = 20$. L'@exr:bin-central-sharp usa l'@eq:bin-central-product per dimostrare
$$ \frac{4^n}{2\sqrt{n}} \le \binom{2n}{n} \le \frac{4^n}{\sqrt{2n+1}} \qquad (n \ge 1) . $$
La formula di Stirling di N1, Capitolo 12 dà il limite: $\binom{2n}{n} \sqrt{\pi n} / 4^n \to 1$. Quindi l'ordine di grandezza giusto è $4^n / \sqrt{\pi n}$, vicino alla media geometrica delle due stime della @prop:central-binomial-bounds.

::: example ex:bin-coin-tosses (Esattamente metà teste)
Lancia una moneta equilibrata $2n$ volte. Tutte le $4^n$ sequenze di teste e croci sono ugualmente probabili, e $\binom{2n}{n}$ di esse hanno esattamente $n$ teste. Quindi la probabilità di esattamente $n$ teste è $\binom{2n}{n}/4^n$. Per 100 lanci, $n = 50$, le stime qui sopra danno una probabilità tra $1/(2\sqrt{50}) \approx 0.071$ e $1/\sqrt{101} \approx 0.0995$. Il valore esatto è $0.0796$, e $1/\sqrt{50\pi} \approx 0.0798$. Il risultato più probabile si verifica meno di una volta su dodici.
:::

## Primi al centro

Il coefficiente centrale porta anche informazioni sui numeri primi. Ogni primo $p$ con $n < p \le 2n$ divide $\binom{2n}{n}$. Infatti $p$ divide il numeratore $(2n)!$, poiché $p$ è uno dei suoi fattori. Ma $p$ non divide $n!\,n!$, poiché tutti i fattori di $n!$ sono minori di $p$, e un primo che divide un prodotto divide un fattore (F1, Capitolo 9). Poiché $\binom{2n}{n}\,n!\,n! = (2n)!$, il primo $p$ divide $\binom{2n}{n}$.

::: example ex:bin-primes-middle (I primi tra 10 e 20)
I primi $p$ con $10 < p \le 20$ sono 11, 13, 17 e 19, con prodotto $46\,189$. E $\binom{20}{10} = 184\,756 = 4 \cdot 46\,189$.
:::

Quando diversi primi distinti dividono un numero, lo fa anche il loro prodotto (F1, Capitolo 9). Quindi il prodotto dei primi nell'intervallo $(n, 2n]$ divide $\binom{2n}{n}$ ed è al più $4^n$. Un prodotto di molti primi maggiori di $n$ non può essere così piccolo, quindi non possono esserci troppi primi tra $n$ e $2n$. L'@exr:bin-primes-product segue questa idea per ottenere una stima del prodotto di tutti i primi fino a $m$. P. Erdős usò lo stesso coefficiente per dimostrare che esiste sempre un primo tra $n$ e $2n$ (vedi le note).

::: check chk:bin-central
1. Verifica la @prop:central-binomial-bounds per $n = 4$.
2. Quali elementi della riga 9 sono i più grandi? Usa la @prop:bin-unimodal.
3. Calcola $\binom{8}{4}$ con l'@eq:bin-central-product.
:::
