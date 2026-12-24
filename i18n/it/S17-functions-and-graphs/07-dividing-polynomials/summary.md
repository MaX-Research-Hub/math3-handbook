---
title: Riepilogo
source: content/S17-functions-and-graphs/07-dividing-polynomials/summary.md
source_hash: "093c039e"
translator: agent
reviewed_by: ""
---

1. La divisione tra polinomi ripete un solo passo: dividi il termine di grado massimo del resto parziale per il termine di grado massimo del divisore, moltiplica il divisore per il risultato e sottrai. Si ferma quando il resto parziale è 0 o ha grado minore del divisore.
2. Ogni passo mantiene vera l'uguaglianza $p = d\,q + r$ e abbassa il grado di $r$, quindi la divisione tra polinomi termina.
3. Il teorema della divisione: per polinomi $p$ e $d \ne 0$ esiste esattamente una coppia $q$, $r$ con $p = d\,q + r$ e $r = 0$ oppure con grado di $r$ minore del grado di $d$. Sono il quoziente e il resto.
4. Se il grado $k$ di $p$ è maggiore o uguale al grado $n$ di $d$, il quoziente ha grado $k - n$.
5. Un polinomio monico ha coefficiente direttore 1. Se $p$ e $d$ hanno coefficienti interi e $d$ è monico, il quoziente e il resto hanno coefficienti interi.
6. La regola di Ruffini per $x - a$ conserva solo i coefficienti: $b_{n-1} = a_n$, $b_{k-1} = a_k + a\,b_k$, $r = a_0 + a\,b_0$. Questi sono i passi dello schema di Horner, e l'ultimo numero è il resto.
7. Una frazione algebrica propria $\frac{r}{d}$ ha $r = 0$ oppure grado di $r$ minore del grado di $d$. Vale sempre $\frac{p}{d} = q + \frac{r}{d}$, dove $d(x) \ne 0$.
8. Una frazione algebrica propria diventa piccola per $|x|$ grande: il suo valore assoluto è al più $\frac{C}{|x|}$ per $|x| \ge M$. Quindi per $|x|$ grande il grafico di $\frac{p}{d}$ si avvicina al grafico del quoziente.
9. L'algoritmo di Euclide divide $p$ per $s$, poi $s$ per il resto, e così via. L'ultimo resto diverso da 0, reso monico, è il massimo comun divisore.
10. Le radici comuni di due polinomi sono le radici del loro massimo comun divisore.
