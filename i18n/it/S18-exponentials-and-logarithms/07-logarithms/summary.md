---
title: Riepilogo
source: content/S18-exponentials-and-logarithms/07-logarithms/summary.md
source_hash: "fe6b83c2"
translator: agent
reviewed_by: ""
---

1. Per $b > 0$ con $b \ne 1$, l'equazione $b^x = y$ ha esattamente una soluzione reale quando $y > 0$, e nessuna quando $y \le 0$. Una ricerca cifra per cifra trova la soluzione, e ogni passo della ricerca confronta due potenze intere: $b^{p/q} < y$ se e solo se $b^p < y^q$.
2. Il logaritmo $\log_b y$ è l'esponente $x$ tale che $b^x = y$. Esiste solo per $y > 0$. Un logaritmo è un esponente: $\log_2 8 = 3$ perché $2^3 = 8$.
3. La potenza e il logaritmo si annullano a vicenda: $b^{\log_b y} = y$ per $y > 0$, e $\log_b b^x = x$ per ogni numero reale $x$. In particolare $\log_b 1 = 0$ e $\log_b b = 1$.
4. Il logaritmo decimale è $\log y = \log_{10} y$, e $\log 10^k = k$. Un numero intero $n$ ha $k + 1$ cifre, dove $k$ è la parte intera di $\log n$. Quindi $2^{100}$, con $\log 2^{100} = 30.10\ldots$, ha 31 cifre.
5. Il logaritmo naturale è $\ln y = \log_e y$. Poiché $b^h = e^{h \ln b}$, la pendenza di $y = b^x$ in $(0, 1)$ è $\ln b$: circa $0.693$ per la base 2.
6. La funzione logaritmica $x \mapsto \log_b x$ è l'inversa di $x \mapsto b^x$. Il suo dominio è formato da tutti gli $x > 0$, e la sua immagine da tutti i numeri reali. Il suo grafico è l'immagine simmetrica del grafico di $b^x$ rispetto alla retta $y = x$, e passa per $(1, 0)$ e $(b, 1)$.
7. Per $b > 1$ il logaritmo è crescente, scende indefinitamente vicino all'asintoto verticale $x = 0$, e cresce indefinitamente, ma lentamente. Poiché $\log_{1/b} x = -\log_b x$, una base compresa tra 0 e 1 dà un logaritmo decrescente.
8. I confronti tra potenze intere stringono un logaritmo tra due frazioni: $3^2 > 2^3$ e $3^5 < 2^8$ danno $\frac{3}{2} < \log_2 3 < \frac{8}{5}$.
9. Il numero $\log_2 3$ non è una frazione, poiché $2^p = 3^q$ renderebbe un numero pari uguale a uno dispari. Perciò nessuna catena di quinte musicali si chiude in un numero intero di ottave.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\log_b y$ | il logaritmo di $y$ in base $b$: l'esponente $x$ tale che $b^x = y$ | @sec:logd-definition |
| $\log y$ | il logaritmo decimale, $\log_{10} y$ | @sec:logd-common-natural |
| $\ln y$ | il logaritmo naturale, $\log_e y$ | @sec:logd-common-natural |
