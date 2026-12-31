---
title: Rigidità
source: content/G17-geometric-group-theory/02-quasi-isometries/08-qiso-rigidity.md
source_hash: "5355d59f"
translator: agent
reviewed_by: ""
---

Quanto di un gruppo possiamo determinare dalla sua forma a grande scala? Per alcuni gruppi la risposta è: tutto, a meno di gruppi finiti. Questo si chiama rigidità quasi-isometrica. Enunciamo alcuni risultati senza dimostrazione. Nella tabella, $G$ è un gruppo finitamente generato.

| $G$ è quasi-isometrico a | Allora | Fonti |
| --- | --- | --- |
| $\mathbb{Z}^n$ | $G$ ha un sottogruppo di indice finito isomorfo a $\mathbb{Z}^n$ | [@gromov1981b]; [@drutukapovich2018, Capitolo 16] |
| un gruppo libero di rango finito | $G$ ha un sottogruppo libero di indice finito | [@drutukapovich2018, Capitolo 20]; [@stallings1968]; [@dunwoody1985] |
| $\mathbb{H}^2$ oppure $\pi_1(M_g)$, $g \geq 2$ | $G$ agisce geometricamente su $\mathbb{H}^2$ | [@tukia1988]; [@gabai1992]; [@cassonjungreis1994] |
| $BS(1, n)$, $n \geq 2$ | $G$ ha un sottogruppo normale finito $N$ tale che $G/N$ è commensurabile a $BS(1, n)$ | [@farbmosher1999] |
| $SL(2, \mathbb{Z}[i])$ | $G$ ha un sottogruppo normale finito $N$ tale che $G/N$ è commensurabile a $PSL(2, \mathbb{Z}[i])$ | [@schwartz1995] |

L'ultima riga è un caso di un teorema di Schwartz. Vale per ogni reticolo $\Gamma$ nel gruppo di isometrie di uno spazio simmetrico $Y$ di rango uno, se $\Gamma \backslash Y$ non è compatto e $Y$ non è $\mathbb{H}^2$. Per $\mathbb{H}^2$ è falso: $SL(2, \mathbb{Z})$ compare nella seconda riga, insieme a tutti i gruppi liberi di rango finito almeno $2$.

I gruppi $BS(1, m)$ e $BS(1, n)$ con $m, n \geq 2$ sono quasi-isometrici solo se sono commensurabili, e ciò avviene esattamente quando $m$ e $n$ sono potenze di uno stesso intero [@farbmosher1998]. La @fig:qiso-table mostra alcuni gruppi di questo libro.

::: figure fig:qiso-table {fig=g17-qiso-table width=1.0}
Gruppi finitamente generati in questo libro, dove $K$ è la bottiglia di Klein. Una linea continua unisce gruppi commensurabili. La linea tratteggiata unisce i due gruppi della @prop:qiso-wreath, che sono quasi-isometrici ma non commensurabili. I gruppi in riquadri diversi non sono quasi-isometrici.
:::

::: check chk:qiso-rigidity
1. Sia $G$ quasi-isometrico a $\mathbb{Z}$. Quale riga della tabella si applica e che cosa dà? $G$ deve essere isomorfo a $\mathbb{Z}$?
2. $BS(1, 4)$ e $BS(1, 8)$ sono quasi-isometrici? E $BS(1, 2)$ e $BS(1, 3)$?
:::
