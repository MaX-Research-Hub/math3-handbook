---
title: Funzioni aritmetiche
source: content/T1-elementary-number-theory/05-arithmetic-functions/index.md
source_hash: "62b5c330"
translator: agent
reviewed_by: ""
---

Quanti divisori ha un numero? Il primo 97 ne ha due, 96 ne ha dodici, e anche 60 ne ha dodici. La @fig:arf-opening mostra il conteggio $\tau(n)$ per $n \leq 100$. Le barre saltano senza una regola visibile. Eppure il conteggio è facile da calcolare dalla scomposizione di $n$, e la sua media su $n \leq x$ cresce come $\log x$.

::: figure fig:arf-opening {fig=t1-arf-opening width=0.9}
Il numero di divisori $\tau(n)$ per $n \leq 100$. I primi hanno $\tau(n) = 2$. Le barre arancioni sono i record, cioè i valori di $n$ con più divisori di ogni numero più piccolo: $1, 2, 4, 6, 12, 24, 36, 48, 60$.
:::

Funzioni come $\tau(n)$, la somma dei divisori $\sigma(n)$ e la funzione $\varphi(n)$ di Eulero sono funzioni aritmetiche. La maggior parte di quelle utili è moltiplicativa: i valori sulle potenze di un primo le determinano. Questo capitolo studia queste funzioni con un solo strumento, la convoluzione di Dirichlet. Trasforma le somme sui divisori in un prodotto di funzioni, e l'inverso della funzione costante 1 è la funzione di Möbius $\mu$. Con essa dimostriamo la formula di Euclide ed Eulero per i numeri perfetti pari, contiamo i polinomi irriducibili di ogni grado modulo $p$ e stimiamo le somme di $\tau(n)$ e di $\varphi(n)$ per $n \leq x$.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare $\tau$, $\sigma$, $\varphi$, $\mu$, $\omega$, $\Omega$, $\lambda$ e $\Lambda$ dalla scomposizione di $n$;
- stabilire se una funzione è moltiplicativa o completamente moltiplicativa, e usare i valori sulle potenze di un primo;
- dimostrare che i numeri perfetti pari sono esattamente i numeri $2^{p-1}(2^p - 1)$ con $2^p - 1$ primo;
- calcolare prodotti e inversi di Dirichlet, e invertire una somma sui divisori con la funzione di Möbius;
- contare le collane senza simmetria rotazionale, e i polinomi irriducibili di grado $n$ modulo $p$;
- stimare le somme di $\tau(n)$ e di $\varphi(n)$ per $n \leq x$ con costanti esplicite, e spiegare perché due interi scelti a caso sono coprimi con probabilità $6/\pi^2$.

## Prerequisiti

Da F1 ti servono [[divides|divisibilità]], [[prime|numeri primi]], il [[fundamental-theorem-of-arithmetic|teorema fondamentale dell'aritmetica]] con i divisori della @prop:pc-divisors, i numeri [[coprime|coprimi]] e la [[euler-phi|funzione φ di Eulero]] con la @prop:pc-phi-multiplicative. Dal Capitolo 2 ti serve la somma $\sum_{d \mid n} \varphi(d) = n$ (@thm:ord-sum-phi). La @sec:arf-averages usa l'integrale di $1/t$, la serie $\sum 1/n^2 = \pi^2/6$ e prodotti di serie assolutamente convergenti. Sono fatti della scuola e di N1; ognuno è enunciato nel punto in cui serve.
