---
title: "Regressione con i minimi quadrati"
source: content/P2-statistics/10-least-squares-regression/index.md
source_hash: "78e3d323"
translator: agent
reviewed_by: ""
---

I padri alti tendono ad avere figli alti, ma i figli dei padri più alti sono in media più bassi dei loro padri. Francis Galton scoprì questo nel 1886 con le altezze di 928 figli adulti e dei loro genitori, e lo chiamò regressione verso la mediocrità [@galton1886]. La @fig:ols-opening mostra l'effetto in dati simulati. La nube di punti ha la forma di un'ellisse. La linea tratteggiata segue l'asse lungo dell'ellisse. La linea continua, la retta dei minimi quadrati, è meno ripida: dà l'altezza media dei figli per ogni altezza dei padri.

::: figure fig:ols-opening {fig=p2-ols-opening width=1}
Le altezze di 150 coppie simulate di padri e figli, in centimetri, con correlazione 0.5. La retta tratteggiata, quella delle deviazioni standard, ha pendenza $\frac{s_y}{s_x} = 1.12$. La retta dei minimi quadrati ha pendenza $r\frac{s_y}{s_x} = 0.59$, quindi un figlio è in genere più vicino alla media di suo padre.
:::

A1 ha trovato la retta dei minimi quadrati come problema di algebra lineare: proiettare il vettore delle risposte sullo spazio delle colonne di una matrice (@prop:lsq-projection, @def:regression-line). Questo capitolo aggiunge un modello per gli errori. Quando le risposte sono aleatorie, i coefficienti stimati sono stimatori. Hanno una media e una matrice di covarianza, e con errori normali le loro leggi sono esatte. Queste leggi danno errori standard, intervalli per i coefficienti e intervalli per una nuova risposta.

Un adattamento vale quanto i suoi dati. Le sezioni centrali del capitolo mostrano come un singolo punto può spostare la retta, come trovare questi punti con i valori di leva e la distanza di Cook, e perché un $R^2$ elevato non dimostra niente. Colonne correlate rendono i coefficienti instabili, e la regressione ridge scambia una piccola distorsione per una grande riduzione della varianza. La validazione incrociata sceglie tra modelli di dimensioni diverse, e una formula con i valori di leva la riduce al costo di un solo adattamento. L'ultima sezione spiega perché un programma dovrebbe risolvere problemi di minimi quadrati con una fattorizzazione QR e non con le equazioni normali.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere un modello di regressione lineare con una matrice del disegno, inclusi termini polinomiali, colonne indicatrici e interazioni;
- ricavare lo stimatore dei minimi quadrati e usare la matrice cappello per calcolare valori previsti e residui;
- calcolare la media e la matrice di covarianza dello stimatore, e dimostrare che $s^2$ è non distorto;
- dimostrare che lo stimatore è normale e indipendente da $s^2$ quando gli errori sono normali, e dare intervalli $t$ per un coefficiente, per la risposta media e per una nuova risposta;
- trovare punti anomali con grafici dei residui, valori di leva, residui standardizzati e distanza di Cook;
- misurare la collinearità con i fattori di inflazione della varianza, e spiegare la distorsione e la varianza della regressione ridge;
- scegliere un modello con validazione incrociata leave-one-out, calcolata da un solo adattamento;
- calcolare una regressione in Go con la QR di Householder, e spiegare la perdita di cifre nelle equazioni normali.

## Prerequisiti

Da A1 servono i minimi quadrati e le equazioni normali (@thm:normal-equations, @thm:ata-invertible, @thm:least-squares-unique, @prop:lsq-projection). Servono anche le matrici di proiezione (@def:orthogonal-projection, @prop:orth-projection-matrix), la retta di regressione (@def:regression-line, @prop:regression-line), la fattorizzazione QR con riflessioni di Householder (@thm:least-squares-qr, @alg:householder-qr), la decomposizione ai valori singolari (@thm:svd) e il numero di condizione (@def:condition-number). Dal Capitolo 2 servono vettori normali e loro proiezioni (@thm:sdist-mvn-affine, @thm:sdist-projection-chi-squared) e la legge $t$ (@def:sdist-t). Dal Capitolo 3 servono la distorsione e l'errore quadratico medio (@def:pest-bias, @def:pest-mse, @thm:pest-bias-variance). Da P1 serve l'idea di un [[confidence-interval|intervallo di confidenza]] e di uno [[standard-error|errore standard]].
