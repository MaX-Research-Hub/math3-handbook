---
title: "Rigidità, regioni di stabilità e seconda barriera di Dahlquist"
source: content/C1-numerical-analysis/12-stiffness/index.md
source_hash: "061add67"
translator: agent
reviewed_by: ""
---

Per ogni $\lambda > 0$ l'equazione
$$ y' = -\lambda \, (y - \cos t) - \sin t , \qquad y(0) = 1 , $$ {#eq:stf-opening}
ha la stessa soluzione $y = \cos t$. Risolvila su $[0, 10]$ con la coppia di Dormand-Prince del Capitolo 10 e con il metodo di Radau IIA di ordine 5 di questo capitolo, entrambi con controllo del passo alla tolleranza $10^{-6}$. La @fig:stf-opening conta i passi. Per $\lambda = 1$ la coppia esplicita richiede 36 passi. Per $\lambda = 10^{4}$ ne richiede 30217, benché la soluzione sia la stessa curva liscia. Il metodo implicito richiede tra 8 e 22 passi per tutti e cinque i valori di $\lambda$.

::: figure fig:stf-opening {fig=c1-stf-opening width=0.8}
Il numero di passi accettati su $[0, 10]$ per l'@eq:stf-opening alla tolleranza $10^{-6}$, in funzione di $\lambda$, in scala logaritmica sui due assi. La coppia di Dormand-Prince (in colore) richiede 36, 143, 609, 3258 e 30217 passi, circa $3 \lambda$ per $\lambda$ grandi. Il metodo di Radau IIA di ordine 5 (in nero) richiede 15, 22, 17, 11 e 8 passi. Entrambi terminano entro $2 \cdot 10^{-6}$ da $\cos 10$.
:::

Il metodo esplicito non fa passi piccoli per essere accurato. Li fa perché un passo più grande lo rende instabile. Il termine $-\lambda y$ attira ogni soluzione vicina verso $\cos t$ con velocità $\lambda$, e un metodo esplicito segue questa attrazione correttamente solo quando $h \lambda$ è piccolo. I problemi con componenti così rapidamente decrescenti si dicono rigidi. Provengono dalla cinetica chimica, dai circuiti e dalla discretizzazione nello spazio dell'equazione del calore, e sono comuni nelle applicazioni.

Questo capitolo misura la stabilità di un metodo con un numero per ogni $z = h \lambda$: il fattore per cui un passo moltiplica la soluzione di $y' = \lambda y$. L'insieme dei $z$ per cui il metodo non lascia crescere le soluzioni è la sua regione di stabilità. Calcoliamo le regioni dei metodi di Runge-Kutta del Capitolo 10 e dei metodi a più passi del Capitolo 11. I metodi la cui regione contiene tutto il semipiano sinistro si dicono A-stabili. Possono fare passi di qualsiasi dimensione su problemi lineari rigidi. I metodi espliciti non sono mai A-stabili. Dahlquist dimostrò nel 1963 che un metodo lineare a più passi A-stabile ha ordine al più 2, e noi dimostriamo questa seconda barriera in modo completo. I metodi di Runge-Kutta impliciti superano la barriera: i metodi di Gauss con $s$ stadi hanno ordine $2s$ e i metodi di Radau IIA hanno ordine $2s - 1$, ed entrambi sono A-stabili.

I programmi sono in `examples/C1/stiff/`, e i programmi delle figure in `figs/C1/`. Il pacchetto usa i risolutori espliciti di `examples/C1/ode/`.

## Obiettivi

Dopo questo capitolo potrai:

- riconoscere un problema rigido dagli autovalori della sua matrice jacobiana e dal comportamento di un risolutore esplicito;
- calcolare la funzione di stabilità di un metodo di Runge-Kutta dal suo tableau e disegnare la sua regione di stabilità;
- determinare la regione di stabilità di un metodo lineare a più passi con il luogo di frontiera;
- stabilire se un metodo è A-stabile, L-stabile o A($\alpha$)-stabile;
- dimostrare che i metodi di Runge-Kutta espliciti non sono A-stabili e che i metodi lineari a più passi A-stabili hanno ordine al più 2;
- costruire metodi di collocazione e determinarne funzioni di stabilità e ordini su problemi lineari;
- risolvere un sistema rigido con un metodo di Runge-Kutta implicito con iterazioni di Newton semplificate, e scegliere tra codici di Runge-Kutta impliciti e BDF.

## Prerequisiti

Dal Capitolo 10 ti servono i [[initial-value-problem|problemi di Cauchy]], i [[runge-kutta-method|metodi di Runge-Kutta]] nella forma @eq:osm-runge-kutta con i loro [[butcher-tableau|tableau di Butcher]], il [[classical-runge-kutta-method|metodo di Runge-Kutta classico]], la coppia di Dormand-Prince con [[step-size-control|controllo del passo]] (@sec:osm-step-control), il [[implicit-euler-method|metodo di Eulero implicito]] e il [[trapezoidal-method|metodo dei trapezi]] della @sec:osm-implicit con il metodo di Newton per i passi. Dal Capitolo 11 ti servono i [[linear-multistep-method|metodi lineari a più passi]] @eq:lmm-method con i loro [[characteristic-polynomials-lmm|polinomi caratteristici]] @eq:lmm-rho-sigma, la [[error-constant|costante d'errore]] (@def:lmm-error-constant), la [[root-condition|condizione sulle radici]] (@def:lmm-root-condition), i metodi di Adams e le [[backward-differentiation-formula|formule di differenziazione all'indietro]] @eq:lmm-bdf. Dal Capitolo 6 ti serve la [[gaussian-quadrature|quadratura di Gauss]] (@def:qdr-gauss) con i suoi pesi positivi. Da A1 ti servono gli [[eigenvalue|autovalori]] e le matrici [[diagonalizable|diagonalizzabili]], e da N2 la [[jacobian-matrix|matrice jacobiana]]. Dall'analisi complessa ti servono il principio del massimo modulo per le funzioni olomorfe e il principio del minimo per le [[harmonic-function|funzioni armoniche]].
