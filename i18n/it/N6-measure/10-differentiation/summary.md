---
title: Riepilogo
source: content/N6-measure/10-differentiation/summary.md
source_hash: "632288ad"
translator: agent
reviewed_by: ""
---

- Una funzione è localmente integrabile quando il suo integrale su ogni insieme compatto è finito (@def:ldiff-locally-integrable). Le sue medie $A_r f(x)$ sulle palle sono continue in $x$, e per una funzione continua $f$ tendono a $f(x)$ in ogni punto (@prop:ldiff-continuous-averages).
- Da un numero finito di palle la scelta golosa secondo il raggio seleziona palle disgiunte i cui tripli ricoprono l'unione, quindi l'unione ha misura al più $3^n$ volte la loro somma totale (@thm:ldiff-vitali-lemma, @alg:ldiff-vitali). Per una famiglia infinita con raggi limitati, una sottofamiglia disgiunta numerabile funziona con il fattore $5$.
- La funzione massimale $Mf(x)$ è la media più grande di $|f|$ sulle palle attorno a $x$ (@def:ldiff-maximal). È semicontinua inferiormente, e non è integrabile a meno che $f = 0$ quasi ovunque (@prop:ldiff-maximal-not-integrable).
- La disuguaglianza massimale $m\{ Mf > \alpha \} \le \frac{3^n}{\alpha} \lVert f \rVert_1$ è di tipo debole (@thm:ldiff-maximal-inequality). Per $p > 1$ dà $\lVert Mf \rVert_p \le C_p \lVert f \rVert_p$ (@prop:ldiff-maximal-lp). Per una successione di lunghezza $N$, le somme parziali danno la funzione massimale in $O(N^2)$ passi (@alg:ldiff-maximal).
- Per $f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$, quasi ogni punto è un punto di Lebesgue, quindi $A_r f(x) \to f(x)$ quasi ovunque (@thm:ldiff-lebesgue-differentiation, @def:ldiff-lebesgue-point). La dimostrazione spezza $f$ in una parte continua e in una parte piccola in $L^1$, e controlla la seconda con la disuguaglianza massimale.
- Quasi ogni punto di un insieme misurabile è un punto di densità, e quasi ogni punto esterno all'insieme ha densità $0$ (@def:ldiff-density-point, @thm:ldiff-density).
- Le medie convergono inoltre nei punti di Lebesgue su insiemi che si restringono bene, come intervalli unilaterali e diadici (@def:ldiff-shrink-nicely, @prop:ldiff-nicely). Così i rapporti diadici del Capitolo 9 tendono alla densità quasi ovunque. Anche le convoluzioni con un mollificatore convergono nei punti di Lebesgue (@prop:ldiff-approximate-identity).
- L'integrale di $f \in L^1[a, b]$ ha derivata $f$ quasi ovunque. Una funzione è l'integrale della sua derivata esattamente quando è assolutamente continua (@def:ldiff-absolutely-continuous, @thm:ldiff-ftc). La funzione di Cantor è continua e crescente ma non assolutamente continua (@prop:ldiff-cantor). Una derivata limitata, come quella della funzione di Volterra, soddisfa $\int_a^b F' = F(b) - F(a)$ (@cor:ldiff-bounded-derivative).
- Per una misura $\nu = g \cdot m + \lambda$ su $\mathbb{R}$ con $\lambda \perp m$, i rapporti $\nu(E_k) / m(E_k)$ tendono a $g$ quasi ovunque, e $\lambda$ non aggiunge nulla (@prop:ldiff-measure-derivative). Così una funzione crescente è derivabile quasi ovunque con $\int_a^b F' \le F(b) - F(a)$, e così anche una funzione a variazione limitata (@thm:ldiff-monotone).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $L^1_{\mathrm{loc}}(\mathbb{R}^n)$ | lo spazio delle funzioni localmente integrabili su $\mathbb{R}^n$ | @sec:ldiff-averages |
| $A_r f$ | la media di $f$ sulla palla $B(x, r)$, come funzione di $x$ | @sec:ldiff-averages |
| $Mf$ | la funzione massimale di Hardy-Littlewood di $f$ | @sec:ldiff-maximal |
