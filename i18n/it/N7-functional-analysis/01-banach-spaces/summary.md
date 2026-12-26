---
title: Riepilogo
source: content/N7-functional-analysis/01-banach-spaces/summary.md
source_hash: "239c7566"
translator: agent
reviewed_by: ""
---

- I primi spazi sono $C[0, 1]$ con la norma del sup, gli spazi di successioni $\ell^p$ per $1 \le p \le \infty$ e i sottospazi $c$, $c_0$ e $c_{00}$ di $\ell^\infty$ (@sec:bsp-examples). Per $p < q$ si ha $\ell^p \subseteq \ell^q$, e ogni inclusione è propria (@ex:bsp-inclusions). La norma in $\ell^p$ di una successione finita si calcola dopo aver diviso per il suo termine di modulo massimo (@alg:bsp-pnorm).
- Uno spazio normato è completo esattamente quando ogni serie assolutamente convergente converge. Con questo criterio, $\ell^p$ è completo, e $c_0$ e $c$ sono chiusi in $\ell^\infty$ (@thm:bsp-ellp-complete). Ogni spazio normato ha un completamento, unico a meno di isomorfismo isometrico (@thm:bsp-completion). Il completamento dei polinomi con la norma del sup è $C[0, 1]$.
- In dimensione finita tutte le norme sono equivalenti e ogni applicazione lineare è limitata. In dimensione infinita la palla unitaria non è compatta, per il lemma di Riesz, e uno spazio di Banach non ha base di Hamel numerabile (@sec:bsp-finite-dim).
- La norma quoziente di $x + M$ è la distanza da $x$ al sottospazio chiuso $M$ (@def:bsp-quotient-norm). Se $X$ è uno spazio di Banach, anche $X/M$ lo è (@thm:bsp-quotient-banach). Un sottospazio chiuso di codimensione finita è complementato (@def:bsp-complemented, @prop:bsp-finite-codim). L'@alg:bsp-quotient calcola la norma quoziente modulo una retta in $\mathbb{R}^n$.
- In uno spazio strettamente convesso la sfera unitaria non contiene segmenti, e in uno spazio uniformemente convesso i punti medi di punti distanti stanno ben dentro la palla (@def:bsp-uniformly-convex). $\ell^1$, $\ell^\infty$, $c_0$, $C[0, 1]$ e $L^1[0, 1]$ non sono strettamente convessi (@prop:bsp-not-strictly-convex). Per le disuguaglianze di Clarkson, $L^p$ è uniformemente convesso per $1 < p < \infty$ (@prop:bsp-clarkson). In uno spazio di Banach uniformemente convesso ogni punto ha uno e un solo punto più vicino in un insieme chiuso e convesso (@thm:bsp-nearest-point).
- $\ell^p$ per $p < \infty$, $c_0$ e $C[0, 1]$ sono separabili, mentre $\ell^\infty$ e $L^\infty[0, 1]$ non lo sono (@prop:bsp-ellinfty-nonseparable). I cappelli del sistema di Faber-Schauder formano una base di Schauder di $C[0, 1]$, con coefficienti dati dai valori nei punti diadici (@thm:bsp-faber-schauder, @alg:bsp-faber). Uno spazio con una base di Schauder è separabile (@thm:bsp-basis-separable). Lo spazio di Enflo mostra che il viceversa non vale.
- Un isomorfismo di spazi normati è una biiezione lineare, limitata nei due versi (@def:bsp-isomorphism). Gli spazi $c$ e $c_0$ sono isomorfi ma non isometrici: la palla unitaria di $c$ ha un punto estremo, quella di $c_0$ non ne ha (@prop:bsp-c-c0).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $c$ | lo spazio delle successioni reali convergenti, con la norma del sup | @sec:bsp-examples |
| $c_0$ | lo spazio delle successioni reali che tendono a 0, con la norma del sup | @sec:bsp-examples |
| $c_{00}$ | lo spazio delle successioni reali con solo un numero finito di termini diversi da 0 | @sec:bsp-examples |
| $X/M$ | il quoziente di uno spazio normato $X$ per un sottospazio chiuso $M$, con la norma quoziente | @sec:bsp-quotient |
| $L_n f$ | la poligonale per i punti $(m/2^n, f(m/2^n))$, l'interpolante di Faber-Schauder di livello $n$ di $f$ | @sec:bsp-bases |
