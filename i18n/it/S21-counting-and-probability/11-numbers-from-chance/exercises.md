---
title: Esercizi
source: content/S21-counting-and-probability/11-numbers-from-chance/exercises.md
source_hash: "1d96b78f"
translator: agent
reviewed_by: ""
---

::: exercise exr:rvr-diff {level=1}
Si lanciano due dadi e sia $D$ il numero maggiore meno il numero minore, con $D = 0$ se esce un doppio. Costruisci la tabella della distribuzione di $D$ e trova $E(D)$.
:::

::: exercise exr:rvr-missing {level=1}
Una variabile aleatoria $X$ assume i valori 0, 1, 2 e 3 con probabilità 0.1, 0.3, $p$ e 0.2. Trova $p$, $P(X \ge 2)$, $E(X)$, $\operatorname{Var}(X)$ e la deviazione standard di $X$.
:::

::: exercise exr:rvr-spinner {level=1}
Una ruota della fortuna ha tre parti. Si ferma sulla parte 1 con probabilità $\frac{1}{2}$ e paga 1, sulla parte 2 con probabilità $\frac{1}{3}$ e paga 3, e sulla parte 3 con probabilità $\frac{1}{6}$ e paga 12. Trova la vincita attesa. Un gioco costa 4. Trova il guadagno atteso di un giocatore per partita.
:::

::: exercise exr:rvr-scale {level=1}
Una variabile aleatoria $X$ ha $E(X) = 4$ e $\operatorname{Var}(X) = 9$. Trova $E(3X - 2)$, $\operatorname{Var}(3X - 2)$, la deviazione standard di $3X - 2$ ed $E(X^2)$.
:::

::: exercise exr:rvr-four-faces {level=1}
Un dado con quattro facce mostra 1, 2, 3 o 4, ciascuno con probabilità $\frac{1}{4}$. Trova la media, la varianza e la deviazione standard del numero che mostra.
:::

::: exercise exr:rvr-red {level=1}
Un sacchetto contiene 3 palline rosse e 2 blu. Si estraggono due palline senza reinserimento, e sia $X$ il numero di palline rosse estratte. Costruisci la tabella della distribuzione di $X$ e trova $E(X)$. Poi trova di nuovo $E(X)$ usando due variabili indicatrici.
:::

::: exercise exr:rvr-max-var {level=2}
Trova la varianza e la deviazione standard del numero maggiore $M$ di due dadi. Usa l'@ex:rvr-max e l'@ex:rvr-max-mean.
:::

::: exercise exr:rvr-insurance {level=2}
Una compagnia vende una polizza a 50. Con probabilità 0.02 paga 2000 al cliente, e altrimenti non paga niente. Trova la media e la deviazione standard del profitto della compagnia per una polizza. La compagnia vende 1000 polizze di questo tipo e i pagamenti sono indipendenti. Trova la media e la deviazione standard del profitto totale.
:::

::: exercise exr:rvr-same-mean {level=2}
Il gioco A paga 10 con probabilità $\frac{1}{2}$. Il gioco B paga 100 con probabilità $\frac{1}{20}$. Negli altri casi nessuno dei due giochi paga niente. Dimostra che i due giochi hanno la stessa vincita attesa e confronta le loro deviazioni standard.
:::

::: exercise exr:rvr-heads-pairs {level=2}
Si lancia una moneta 10 volte. Trova il numero atteso di posizioni in cui una testa segue una testa. Per esempio, TTTCT ne ha due.
:::

::: exercise exr:rvr-birthday {level=2}
Una classe ha 23 alunni e ogni compleanno è uno dei 365 giorni equiprobabili, indipendentemente dagli altri. Trova il numero atteso di coppie di alunni che hanno lo stesso compleanno. Confronta la risposta con il @thm:eql-birthday.
:::

::: exercise exr:rvr-bridge {level=2}
Si distribuisce una mano di 13 carte da un mazzo di 52. Trova il numero atteso di assi, di cuori e di figure (fanti, donne e re) nella mano.
:::

::: exercise exr:rvr-boxes {level=2}
Si lanciano cinque palline in 5 scatole; ogni pallina finisce in una scatola a caso, indipendentemente dalle altre. Trova il numero atteso di scatole vuote.
:::

::: exercise exr:rvr-own-var {level=3}
Nell'@ex:rvr-own-cards, dimostra che $\operatorname{Var}(X) = 1$ per ogni $n \ge 2$. Verifica la risposta per $n = 5$ con i numeri 44, 45, 20, 10, 0 e 1.
:::

::: exercise exr:rvr-best-guess {level=3}
Sia $X$ una variabile aleatoria e $c$ un numero. Dimostra che
$$ E\big((X - c)^2\big) = \operatorname{Var}(X) + \big(E(X) - c\big)^2. $$
Quale numero $c$ rende minima la distanza quadratica media di $X$ da $c$?
:::

::: exercise exr:rvr-two-indicators {level=3}
Siano $A$ e $B$ eventi con $P(A) = p$ e $P(B) = q$. Dimostra che
$$ \operatorname{Var}(I_A + I_B) = p(1 - p) + q(1 - q) + 2\big(P(A \cap B) - pq\big). $$
Verifica la regola per una moneta, con $A$ l'evento «testa» e $B$ l'evento «croce».
:::

::: exercise exr:rvr-records {level=4}
I numeri $1, 2, \dots, n$ sono disposti in fila in ordine casuale. Un numero è un record se è maggiore di tutti i numeri che lo precedono nella fila. Il primo numero è sempre un record. Dimostra che il numero atteso di record è $1 + \frac{1}{2} + \frac{1}{3} + \dots + \frac{1}{n}$. Verifica la regola per $n = 3$ elencando i 6 ordini possibili.
:::

::: exercise exr:rvr-chebyshev {level=4}
(a) Sia $X$ una variabile aleatoria senza valori negativi e sia $a > 0$. Dimostra che $P(X \ge a) \le \frac{E(X)}{a}$.

(b) Sia $X$ una variabile aleatoria con deviazione standard $\sigma > 0$ e sia $k > 0$. Usa la (a) per la variabile aleatoria $\big(X - E(X)\big)^2$ per dimostrare che
$$ P\big(|X - E(X)| \ge k\sigma\big) \le \frac{1}{k^2}. $$

(c) Per la somma $S$ di due dadi, confronta i due membri della (b) per $k = 2$.
:::

## Parliamone

1. Perché il nome «variabile aleatoria» è strano? Trova un nome migliore e spiega la tua scelta.
2. Il numero atteso di alunni che ricevono la propria carta è 1 per ogni dimensione della classe. La probabilità che esattamente un alunno riceva la propria carta è minore di $\frac{1}{2}$. Come possono essere vere tutte e due le affermazioni?
3. Due investimenti hanno lo stesso guadagno atteso, ma uno ha una deviazione standard molto maggiore. Quale sceglieresti per del denaro di cui hai bisogno l'anno prossimo? Per del denaro di cui hai bisogno tra 40 anni?
4. Progetto. Numera 10 carte da 1 a 10. Mescolale, distribuiscile in fila e conta le carte nella loro posizione. Ripeti l'operazione 50 volte, oppure dividi il lavoro in classe. Trova la media e la deviazione standard dei tuoi 50 conteggi e confrontale con i valori 1 e 1 dell'@ex:rvr-own-cards e dell'@exr:rvr-own-var.
