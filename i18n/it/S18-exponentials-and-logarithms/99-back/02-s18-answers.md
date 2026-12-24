---
title: Soluzioni della verifica di tappa
source: content/S18-exponentials-and-logarithms/99-back/02-s18-answers.md
source_hash: "6c57a13e"
translator: agent
reviewed_by: ""
---

Queste sono le risposte alla @sec:s18-milestone-check. Le risposte alla @sec:s18-are-you-ready sono nella stessa pagina delle domande. Dopo ogni risposta, tra parentesi ci sono le sezioni di questo libro da rileggere.

1. Dopo 5 ore ci sono $500 \cdot 2^5 = 16\,000$ cellule. Poiché $125 = 500 \cdot 2^{-2}$, alle 10 del mattino c'erano 125 cellule. (@sec:dbl-growth-factor e @sec:dbl-back-in-time.)
2. $\sqrt[3]{-27} = -3$, poiché $(-3)^3 = -27$. Inoltre, $16^{3/4} = \left(\sqrt[4]{16}\right)^3 = 2^3 = 8$ e $\left(\frac{1}{8}\right)^{-2/3} = 8^{2/3} = 4$. Infine, $\sqrt[3]{54} - \sqrt[3]{16} = 3\sqrt[3]{2} - 2\sqrt[3]{2} = \sqrt[3]{2}$. (@sec:rtx-nth-roots, @sec:rtx-root-rules e @sec:rtx-rational.)
3. $\sqrt{3} < 1.8$, perché $1.8^2 = 3.24 > 3$. Con base $2 > 1$ un esponente maggiore dà una potenza maggiore, quindi $2^{1.8}$ è maggiore. Con base $\frac{1}{2} < 1$ l'ordine si inverte, quindi $\left(\frac{1}{2}\right)^{\sqrt{3}}$ è maggiore. (@sec:rexp-order e @sec:rexp-bases.)
4. Il grafico di $y = 3^x$ cresce passando per $(0, 1)$, con immagine $y > 0$ e asintoto $y = 0$ a sinistra. Il grafico di $y = 3^{-x} + 1$ è il suo simmetrico rispetto all'asse $y$, traslato di 1 verso l'alto. Decresce passando per $(0, 2)$, con immagine $y > 1$ e asintoto $y = 1$ a destra. (@sec:expf-properties e @sec:expf-moving.)
5. $ab = 6$ e $ab^3 = 54$. Dividendo: $b^2 = 9$, e poiché $b > 0$, si ha $b = 3$ e $a = 2$. (@sec:expf-two-points.)
6. $A(t) = 2000\left(1 + \frac{0.06}{12}\right)^{12t} = 2000 \cdot 1.005^{12t}$. Con gli interessi in modo continuo, $A(t) = 2000\, e^{0.06t}$. (@sec:cmpd-periods e @sec:enum-continuous.)
7. Si avvicinano al numero $e = 2.718\ldots$, che è minore di 3. (@sec:enum-limit.)
8. $\log_2 32 = 5$, $\log_3 \frac{1}{9} = -2$, $\log_{10} 0.001 = -3$ e $\log_5 1 = 0$. Poiché $2^6 = 64 < 100 < 128 = 2^7$, il numero $\log_2 100$ è compreso tra 6 e 7. (@sec:logd-definition e @sec:logd-estimate.)
9. $3\log x + \frac{1}{2}\log y - \log z$. Inoltre, $2\log_3 6 - \log_3 4 = \log_3 \frac{36}{4} = \log_3 9 = 2$. (@sec:logl-quotient-power.)
10. Per il cambiamento di base, $\log_4 9 = \frac{\log_2 9}{\log_2 4} = \frac{2\log_2 3}{2} = \log_2 3$. (@sec:logl-change-base.)
11. $2^{2x + 2} = 2^{3x}$, quindi $2x + 2 = 3x$ e $x = 2$. Per la seconda equazione, poniamo $u = 2^x$: allora $u^2 - 6u + 8 = (u - 2)(u - 4) = 0$, quindi $2^x = 2$ oppure $2^x = 4$, e $x = 1$ oppure $x = 2$. (@sec:xeq-same-base e @sec:xeq-quadratic.)
12. L'equazione richiede $x > 2$. Si ottiene $x(x - 2) = 8$, cioè $x^2 - 2x - 8 = (x - 4)(x + 2) = 0$. Il numero $-2$ non è ammesso, quindi l'unica soluzione è $x = 4$. Verifica: $\log_2 4 + \log_2 2 = 2 + 1 = 3$. (@sec:xeq-log-equations.)
13. $2^x = \frac{50}{3}$, quindi $x = \log_2 \frac{50}{3} = \frac{\log 50 - \log 3}{\log 2} \approx 4.059$. (@sec:xeq-take-logs.)
14. $A(t) = 400 \left(\frac{1}{2}\right)^{t/6}$. Poiché $50 = 400 \cdot \left(\frac{1}{2}\right)^3$, restano 50 mg dopo 3 tempi di dimezzamento, cioè per $t = 18$. Per 30 mg, $\left(\frac{1}{2}\right)^{t/6} = 0.075$ dà $t = \frac{6 \log 0.075}{\log 0.5} \approx 22.4$ ore. (@sec:hlf-half-life.)
15. Un fattore 1000 corrisponde a 30 dB, quindi il secondo suono ha 50 dB. Un passo di magnitudo moltiplica l'ampiezza per 10, quindi il terremoto di magnitudo 7.5 ha un'ampiezza 10 volte maggiore. (@sec:lsc-decibels e @sec:lsc-earthquakes.)
