---
title: Riepilogo
source: content/C1-numerical-analysis/11-multistep-methods/summary.md
source_hash: "45e4065e"
translator: agent
reviewed_by: ""
---

- *Metodi di Adams.* Integrano un interpolante dei valori passati di $f$ sull'ultimo passo. Il metodo esplicito di Adams-Bashforth a $k$ passi ha ordine $k$, mentre il metodo implicito di Adams-Moulton con gli stessi valori passati ha ordine $k + 1$ e una costante d'errore minore (@prop:lmm-adams-coefficients). Una coppia predittore-correttore costa due valutazioni per passo e stima il proprio errore con il criterio di Milne @eq:lmm-milne.
- *Forma generale.* Un metodo lineare a $k$ passi è determinato dai suoi polinomi caratteristici $\rho$ e $\sigma$ (@def:lmm-method, @def:lmm-characteristic). Ha ordine $p$ quando le costanti $C_0, \dots, C_p$ si annullano (@thm:lmm-order-conditions) e la sua costante d'errore è $C_{p + 1}/\sigma(1)$ (@def:lmm-error-constant). Le formule di differenziazione all'indietro interpolano $y$ al posto di $f$ e hanno ordine $k$.
- *Consistenza.* Il metodo è consistente quando $\rho(1) = 0$ e $\rho'(1) = \sigma(1)$, cioè quando ha ordine almeno 1 (@prop:lmm-consistency). Allora l'errore locale è $o(h)$.
- *Zero-stabilità.* Il metodo applicato a $y' = 0$ dà un'equazione alle differenze lineare, le cui soluzioni si costruiscono con $n^{l} \zeta^{n}$ per le radici $\zeta$ di $\rho$ (@thm:lmm-difference-equation). La condizione sulle radici richiede che tutte le radici stiano nel disco unitario chiuso e che quelle sulla circonferenza siano semplici (@def:lmm-root-condition). Vale se e solo se le potenze della matrice compagna sono limitate (@lem:lmm-companion-norm).
- *Teorema di equivalenza di Dahlquist.* Un metodo converge se e solo se è consistente e zero-stabile (@thm:lmm-equivalence). Un metodo zero-stabile di ordine $p$ con errori iniziali $O(h^{p})$ ha errore globale $O(h^{p})$ (@thm:lmm-order-convergence).
- *Prima barriera.* Un metodo a $k$ passi zero-stabile ha ordine al più $k + 2$ per $k$ pari, $k + 1$ per $k$ dispari e $k$ se è esplicito (@thm:lmm-first-barrier). I metodi sulla barriera, come Milne-Simpson, sono debolmente instabili. BDF$k$ è zero-stabile solo per $k \le 6$ (@prop:lmm-bdf-zero-stable).
- *Pratica.* I metodi a più passi hanno bisogno di valori iniziali, e cambiare passo o ordine richiede attenzione. Convengono quando le valutazioni di $f$ sono costose e il problema è regolare. Nel problema di Keplero con una piccola eccentricità una coppia PECE di ordine 6 batte una coppia di Runge-Kutta adattiva, mentre con una eccentricità maggiore vince la coppia adattiva.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\rho(\zeta)$ | il primo polinomio caratteristico di un metodo lineare a più passi | @sec:lmm-general |
| $\sigma(\zeta)$ | il secondo polinomio caratteristico di un metodo lineare a più passi | @sec:lmm-general |
| $C_q$ | la $q$-esima costante di un metodo lineare a più passi, il coefficiente di $h^q y^{(q)}(t)$ nel suo errore locale | @sec:lmm-general |
| $\tau_{n + k}$ | l'errore di troncamento locale di un metodo lineare a più passi al passo $n$ | @sec:lmm-general |
