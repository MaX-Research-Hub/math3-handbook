---
title: Soluzioni della verifica di tappa
source: content/S20-sequences-and-series/99-back/02-s20-answers.md
source_hash: "9c5f17fa"
translator: agent
reviewed_by: ""
---

Qui trovi le risposte alla @sec:s20-milestone-check. Le risposte alla @sec:s20-are-you-ready sono nella stessa pagina delle domande. Dopo ogni risposta, tra parentesi c'è il capitolo e la sezione di questo libro da rileggere.

1. Le differenze sono 4, 6, 8, 10, e le seconde differenze sono tutte 2. L'$n$-esimo termine è $n(n + 1)$, e il 20º termine è $20 \cdot 21 = 420$. (Capitolo 1, @sec:npt-differences.)
2. La ragione è $\frac{39 - 11}{10 - 3} = 4$, e $a_1 = 11 - 2 \cdot 4 = 3$, quindi $a_n = 3 + 4(n - 1) = 4n - 1$. Poi $4n - 1 = 2026$ dà $n = 506.75$, che non è un numero intero, quindi 2026 non è un termine. I termini da 100 a 1000 vanno da $a_{26} = 103$ a $a_{250} = 999$, e ce ne sono $250 - 26 + 1 = 225$. (Capitolo 2, @sec:ari-nth-term.)
3. $\frac{200 \cdot 201}{2} = 20\,100$. La seconda somma ha i termini $4k + 3$ da $k = 1$ a $99$, quindi ha 99 termini, e il suo valore è $\frac{99 \cdot (7 + 399)}{2} = 20\,097$. (Capitolo 3, @sec:gau-arith-series.)
4. La somma dei primi $n$ termini è $\frac{n(n + 1)}{2}$. Per $n = 44$ è 990, e per $n = 45$ è 1035. Quindi servono 45 termini. (Capitolo 3, @sec:gau-backwards.)
5. La ragione è $-2$, quindi $a_n = 3 \cdot (-2)^{n - 1}$ e $a_{10} = 3 \cdot (-2)^9 = -1536$. Per $4, b, 25$ serve $b^2 = 4 \cdot 25 = 100$, quindi $b = 10$. (Capitolo 4, @sec:gsq-nth-term e @sec:gsq-middle.)
6. $\frac{3^{11} - 1}{3 - 1} = \frac{177\,147 - 1}{2} = 88\,573$. (Capitolo 5, @sec:gsm-formula.)
7. $\displaystyle\sum_{k=1}^{20} (3k - 1) = 3 \cdot \frac{20 \cdot 21}{2} - 20 = 610$. Inoltre, $\frac{1}{k(k + 1)} = \frac{1}{k} - \frac{1}{k + 1}$, quindi la somma telescopica dà $1 - \frac{1}{100} = \frac{99}{100}$. (Capitolo 6, @sec:sig-rules e @sec:sig-telescoping.)
8. I termini sono 1, 3, 7, 15, 31, 63, e la congettura è $a_n = 2^n - 1$. I numeri di Fibonacci sono 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144. (Capitolo 7, @sec:rcs-rules e @sec:rcs-rabbits.)
9. Passo base: $a_1 = 1 = 2^1 - 1$. Passo induttivo: supponiamo $a_n = 2^n - 1$ per un certo $n \ge 1$. Allora $a_{n+1} = 2(2^n - 1) + 1 = 2^{n+1} - 1$. (Capitolo 8, @sec:dmn-principle.)
10. Per $n = 1$ i due membri valgono 2. Se la formula vale per $n$, allora aggiungendo $(n + 1)(n + 2)$ si ottiene $\frac{n(n + 1)(n + 2)}{3} + (n + 1)(n + 2) = \frac{(n + 1)(n + 2)(n + 3)}{3}$. Per il secondo enunciato, $5 - 1 = 4$, e $5^{n+1} - 1 = 5(5^n - 1) + 4$, che è divisibile per 4 quando lo è $5^n - 1$. (Capitolo 8, @sec:dmn-sums e @sec:dmn-divisibility.)
11. $\frac{20 \cdot 21 \cdot 41}{6} = 2870$ e $\left(\frac{10 \cdot 11}{2}\right)^2 = 55^2 = 3025$. (Capitolo 9, @sec:sqc-squares-proof e @sec:sqc-cubes.)
12. Raggruppa i termini: $\frac13 + \frac14 > \frac12$, poi $\frac15 + \dots + \frac18 > \frac12$, e così via. Ogni gruppo aggiunge più di $\frac12$, quindi le somme parziali superano ogni numero. Le somme parziali di $1 - 1 + 1 - 1 + \dots$ sono $1, 0, 1, 0, \dots$, e non si stabilizzano, quindi la serie non ha somma. (Capitolo 10, @sec:inf-without-bound e @sec:inf-no-sum.)
13. $200 \cdot \frac{1.005^{60} - 1}{0.005} \approx 13\,954.01$. (Capitolo 5, @sec:gsm-savings.)
14. La rata $P$ soddisfa $10\,000 = P \cdot \frac{1 - 1.01^{-12}}{0.01}$, quindi $P \approx 888.49$. L'interesse totale è $12 \cdot 888.49 - 10\,000 = 661.88$. (Capitolo 5, @sec:gsm-loans.)
15. $\frac{8}{1 - \frac12} = 16$, e $0.\overline{45} = \frac{45}{99} = \frac{5}{11}$. La palla cade per 2 m, poi sale e scende per $2 \cdot \left(1.5 + 1.5 \cdot \frac34 + \dots\right) = 2 \cdot \frac{1.5}{1 - \frac34} = 12$ m, quindi percorre in tutto 14 m. (Capitolo 11, @sec:igs-formula, @sec:igs-decimals e @sec:igs-bounce.)
