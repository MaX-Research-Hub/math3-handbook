---
title: 'Spazi localmente convessi e distribuzioni'
source: content/N7-functional-analysis/12-schwartz-distributions/index.md
source_hash: "4a1d3320"
translator: agent
reviewed_by: ""
---

La funzione $f(x) = \frac12 |x|$ ha un punto angoloso in $0$. La sua derivata è $-\frac12$ a sinistra di $0$ e $\frac12$ a destra, e la sua derivata seconda è $0$ in ogni punto $x \ne 0$. Smussa il punto angoloso, per esempio con $f_\varepsilon(x) = \frac12 \sqrt{x^2 + \varepsilon^2}$. Allora $f_\varepsilon''$ è un picco stretto vicino a $0$, e il suo integrale è $f_\varepsilon'(\infty) - f_\varepsilon'(-\infty) = 1$ per ogni $\varepsilon$. La @fig:lcvx-opening mostra le tre funzioni.

::: figure fig:lcvx-opening {fig=n7-lcvx-opening width=0.95}
A sinistra: $f(x) = \frac12 |x|$ e la sua versione smussata $f_\varepsilon$ per $\varepsilon = 0.3$. Al centro: le derivate, un gradino da $-\frac12$ a $\frac12$ e una rampa liscia. A destra: $f_\varepsilon''$ per $\varepsilon = 0.3$ e $0.1$. Ogni picco ha area $1$, e diventa più stretto e più alto al diminuire di $\varepsilon$.
:::

Per $\varepsilon \to 0$ i picchi non hanno limite come funzioni. Il loro effetto su una funzione liscia $\varphi$ ha invece un limite: $\int f_\varepsilon'' \varphi \, dx \to \varphi(0)$. Quindi la derivata seconda di $f$ dovrebbe essere l'applicazione $\varphi \mapsto \varphi(0)$. Una distribuzione è un funzionale lineare continuo sulle funzioni test lisce, e ogni distribuzione ha derivate di ogni ordine.

Lo spazio delle funzioni test non ha una norma che ne determini la convergenza. Quindi il capitolo studia prima gli spazi la cui topologia viene da una famiglia di seminorme.

## Obiettivi

Dopo questo capitolo potrai:

- stabilire se un'applicazione lineare tra spazi localmente convessi è continua, con una disuguaglianza di seminorme;
- dimostrare che uno spazio con una famiglia numerabile di seminorme è metrico, e riconoscere gli spazi di Fréchet;
- costruire funzioni test e mollificatori, e approssimare funzioni con funzioni lisce a supporto compatto;
- derivare una distribuzione, calcolare derivate di funzioni con salti e punti angolosi, e trovare limiti di distribuzioni;
- calcolare la soluzione fondamentale del laplaciano nel piano e nello spazio, e risolvere $\Delta u = f$;
- spiegare perché lo spazio delle funzioni test non ha una norma che ne determini la convergenza.

## Prerequisiti

Da questo libro ti servono i Capitoli da 1 a 5, soprattutto il teorema di Hahn-Banach con la separazione (@thm:hahn-complex, @lem:hahn-point-open) e il teorema dell'applicazione aperta (@thm:omap-open-mapping). Un esempio usa la topologia debole e quella debole\* del Capitolo 7 (@def:wtop-weak, @def:wtop-weak-star), e un esercizio usa il duale di $L^1$ del Capitolo 6 (@thm:refl-l1-dual). Da N6 ti servono la convergenza dominata (@thm:mct-dominated, @thm:mct-parameter-derivative), i mollificatori (@prop:lsp-mollify) e le misure di Radon (@def:rmk-radon). Da N2 ti servono i multi-indici con la formula di Taylor (@thm:taylor-higher-order-rn), e i teoremi di Green e di Gauss (@thm:green-general, @thm:gauss-general). Da N3 ti serve il teorema di Baire (@thm:baire-category), e da G1 la topologia della convergenza compatta (@def:fsp-compact-convergence). La Sezione 12.8 usa N5.

Gli scalari sono complessi. $\Omega$ è un sottoinsieme aperto non vuoto di $\mathbb{R}^n$, e $|x|$ è la norma euclidea. Per un multi-indice $\alpha = (\alpha_1, \dots, \alpha_n)$, $|\alpha| = \alpha_1 + \dots + \alpha_n$, $\partial^\alpha = \partial_1^{\alpha_1} \cdots \partial_n^{\alpha_n}$, $x^\alpha = x_1^{\alpha_1} \cdots x_n^{\alpha_n}$ e $\alpha! = \alpha_1! \cdots \alpha_n!$, come in N2. Una distribuzione si indica con $u$, una funzione test con $\varphi$, $\chi$ o $\theta$, un operatore differenziale con $L$ e una soluzione fondamentale con $E$.
