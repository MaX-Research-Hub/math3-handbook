---
title: Note
source: content/N4-ordinary-differential-equations/04-dependence/notes.md
source_hash: "6c602ff9"
translator: agent
reviewed_by: ""
---

## Storia

Thomas Grönwall pubblicò nel 1919 una breve nota sulle derivate delle soluzioni di un sistema rispetto a un parametro [@gronwall1919]. Per dimostrare che la derivata esiste e soddisfa l'equazione variazionale, limitò il rapporto incrementale con un lemma per una funzione $z$ con $0 \le z \le \int (Mz + A)$. Questo lemma è la prima forma della disuguaglianza che porta oggi il suo nome, e l'@exr:dep-gronwall-paper la deriva dal @cor:dep-gronwall-affine.

Joseph Liouville scrisse nel 1838 una nota sulla variazione delle costanti arbitrarie [@liouville1838]. Per un'equazione di ordine $n$, risolta rispetto alla derivata più alta, studiò il determinante delle derivate di $x, x', \dots, x^{(n-1)}$ rispetto ai valori iniziali. Dimostrò che la sua derivata logaritmica è la derivata parziale del membro di destra rispetto a $x^{(n-1)}$. Questa derivata parziale è la traccia della matrice dell'equazione variazionale, quindi il suo risultato è il @thm:dep-liouville per il sistema che l'equazione determina.

Carl Runge estese nel 1895 il metodo del punto medio e il metodo dei trapezi dalla quadratura alle equazioni differenziali, con pendenze calcolate in punti interni al passo [@runge1895]. Wilhelm Kutta derivò nel 1901 le condizioni per i metodi con più pendenze in un passo fino all'ordine $4$, e diede il metodo classico della @prop:dep-rk4-order [@kutta1901]. John Dormand e Peter Prince diedero nel 1980 una famiglia di coppie incorporate, con un metodo di ordine $5$ per il passo e uno di ordine $4$ per la stima dell'errore [@dormand1980].

Edward Lorenz studiò nel 1963 un sistema di tre equazioni che ottenne da un modello di convezione in uno strato di fluido riscaldato dal basso [@lorenz1963]. Lo integrò numericamente con $\sigma = 10$, $\rho = 28$ e $\beta = 8/3$, i valori dell'@eq:dep-lorenz. Scoprì che le sue soluzioni non sono periodiche e che piccole differenze nello stato iniziale crescono fino a rendere le due soluzioni non correlate.

## Dove porta questo capitolo

Il Capitolo 5 studia i sistemi lineari a coefficienti variabili, che includono tutte le equazioni variazionali di questo capitolo. Le loro matrici fondamentali soddisfano il @lem:dep-det, e per l'equazione del secondo ordine ciò dà la formula di Abel dell'@exr:dep-abel. Il Capitolo 9 usa il @thm:dep-differentiable per confrontare un sistema non lineare vicino a un equilibrio con la sua linearizzazione, che è l'equazione variazionale lungo la soluzione costante. Il Capitolo 10 ritorna ai sistemi hamiltoniani dell'@eq:dep-hamilton-form, che conservano la propria energia. Dimostra che un minimo stretto dell'energia è stabile ma non attrattivo, in accordo con la conservazione dell'area della @prop:dep-volume. Il Capitolo 11 traccia ritratti di fase di sistemi nel piano, dove la divergenza riappare nel criterio di Bendixson e Dulac che esclude orbite periodiche.

Il sistema di Lorenz della @sec:dep-sensitive ritorna nel volume sui sistemi dinamici. Quel volume studia insiemi che attraggono soluzioni e misura la crescita degli errori tramite gli esponenti di Ljapunov, e la dipendenza sensibile diventa una parte di una definizione di caos. Il volume sui metodi numerici tratta i metodi della @sec:dep-one-step e della @sec:dep-step-control in modo completo.

## Altri libri

[@teschl2012, Capitolo 2] dimostra la disuguaglianza di Grönwall e la dipendenza dai valori iniziali e dai parametri, e [@teschl2012, Capitolo 3] dimostra la formula di Liouville per i sistemi lineari. [@hirsch2013, Capitolo 7] dimostra la dipendenza continua mediante la disuguaglianza di Grönwall e l'equazione variazionale, e [@hirsch2013, Capitolo 14] tratta il sistema di Lorenz. [@hairer1993, Capitolo I] tratta la dipendenza dai valori iniziali, e [@hairer1993, Capitolo II] tratta la teoria dei metodi di Runge-Kutta, le loro condizioni d'ordine, la dimostrazione della convergenza del @thm:dep-global-error e il controllo del passo.

In Mathlib la maggiorazione della disuguaglianza di Grönwall è `gronwallBound`, e `norm_le_gronwallBound_of_norm_deriv_right_le` lo dimostra per una funzione con una maggiorazione sulla derivata, come si usa nell'@exr:dep-lean. Il teorema `dist_le_of_trajectories_ODE` limita la distanza tra due soluzioni della stessa equazione, che è l'@eq:dep-two-starts, e `discrete_gronwall` è la forma discreta [@mathlib2026].
