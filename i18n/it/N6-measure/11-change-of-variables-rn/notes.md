---
title: Note
source: content/N6-measure/11-change-of-variables-rn/notes.md
source_hash: "201b4267"
translator: agent
reviewed_by: ""
---

## Storia

Victor Katz [@katz1982] racconta la storia antica della formula. Leonhard Eulero nel 1769 cambiò le due variabili di un integrale doppio e trovò il fattore che oggi scriviamo come determinante [@euler1769]. Joseph-Louis Lagrange nel 1773 calcolò l'attrazione di un ellissoide con un integrale triplo e passò alle coordinate sferiche [@lagrange1773]. Carl Gustav Jacob Jacobi nel 1841 studiò il determinante delle derivate parziali di $n$ funzioni di $n$ variabili e ne dimostrò le proprietà principali, tra cui la regola del prodotto per applicazioni composte [@jacobi1841].

Jacob Schwartz nel 1954 diede una breve dimostrazione che confronta cubetti piccoli con le loro immagini e che ricava la disuguaglianza opposta dall'applicazione inversa [@schwartz1954]. La dimostrazione nella @sec:cvar-theorem segue questo schema, con il teorema di Radon-Nikodym al posto delle stime dirette. Arthur Sard nel 1942 dimostrò che i valori critici di un'applicazione di classe $C^k$ da $\mathbb{R}^m$ a $\mathbb{R}^n$ hanno misura nulla quando $k \ge \max(m - n + 1, 1)$ [@sard1942]. Il @thm:cvar-sard è il caso $m = n$, dove basta $C^1$. G4 dimostra il teorema di Sard per applicazioni lisce tra varietà (@thm:pou-sard), con i valori critici di un'applicazione liscia. Il @thm:cvar-sard riprende due nozioni di G4 in un caso particolare: è il caso di applicazioni di classe $C^1$ tra aperti di $\mathbb{R}^n$, dove un punto critico è un punto con $\det D\varphi = 0$. George Box e Mervin Muller nel 1958 trovarono il metodo della @prop:cvar-box-muller [@boxmuller1958]. Peter Lax nel 1999 dimostrò la formula per applicazioni che coincidono con l'identità all'esterno di un insieme limitato e possono non essere iniettive, con $\det D\varphi$ al posto di $|\det D\varphi|$ [@lax1999]. L'@exr:cvar-lax1999 verifica la sua formula sulla retta.

## Dove porta

Nel Capitolo 12 la misura di Lebesgue e la misura $\sigma$ sulla sfera sono esempi di misure di Radon, e le rotazioni le conservano entrambe. Il Capitolo 13 estende il @thm:cvar-lipschitz-null alla misura di Hausdorff: un'applicazione di Lipschitz con costante $L$ moltiplica $\mathcal{H}^s$ al più per $L^s$ (@prop:haus-lipschitz). G4 integra su una varietà con le carte, e la formula di cambio di variabili mostra che l'integrale non dipende dalle carte. P3 usa la @prop:cvar-density per le densità di funzioni di vettori casuali, e l'integrale gaussiano per la distribuzione normale in $\mathbb{R}^n$.

## Altri libri

Folland [@folland1999, Sezione 2.6] dimostra il teorema di cambio di variabili con cubetti piccoli e l'applicazione inversa. Folland [@folland1999, Sezione 2.7] definisce la misura superficiale con i coni, come nella @def:cvar-surface-measure, e dimostra la formula polare. Spivak [@spivak1965, Capitolo 3] dimostra la formula per integrali di Riemann con una partizione dell'unità, e dimostra il teorema di Sard per applicazioni da $\mathbb{R}^n$ in $\mathbb{R}^n$.

In Mathlib [@mathlib2026], il @thm:cvar-linear è `MeasureTheory.Measure.addHaar_image_linearMap`. La formula di cambio di variabili è `MeasureTheory.integral_image_eq_integral_abs_det_fderiv_smul`, per un'applicazione iniettiva con derivata in ogni punto di un insieme misurabile. Gli insiemi di misura nulla vanno in insiemi di misura nulla per `MeasureTheory.addHaar_image_eq_zero_of_differentiableOn_of_addHaar_eq_zero`, e `MeasureTheory.addHaar_image_eq_zero_of_det_fderivWithin_eq_zero` è il @thm:cvar-sard. La formula polare nel piano è `integral_comp_polarCoord_symm`, e `integral_gaussian` è l'integrale gaussiano sulla retta. Il volume della palla è `InnerProductSpace.volume_ball` e `EuclideanSpace.volume_ball`. La misura sulla sfera è `MeasureTheory.Measure.toSphere`, e `MeasureTheory.integral_fun_norm_addHaar` è l'@eq:cvar-radial.
