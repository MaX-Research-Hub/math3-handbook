---
title: Categorie di funtori
source: content/F6-category-theory/02-functors/06-fnt-functor-categories.md
source_hash: "01614dbc"
translator: agent
reviewed_by: ""
---

Le trasformazioni naturali si compongono e ogni funtore ha una trasformazione identità. Quindi i funtori da $\mathcal{C}$ a $\mathcal{D}$ sono gli oggetti di una categoria. Le trasformazioni naturali si compongono anche in un secondo modo, in sequenza tra due funtori, e i due modi coincidono per la legge di scambio.

## Composizione verticale

Siano $F, G, H \colon \mathcal{C} \to \mathcal{D}$ funtori, e siano $\alpha \colon F \Rightarrow G$ e $\beta \colon G \Rightarrow H$ trasformazioni naturali. Il loro composto verticale $\beta \circ \alpha \colon F \Rightarrow H$ ha componenti $(\beta \circ \alpha)_X = \beta_X \circ \alpha_X$. È naturale: per $f \colon X \to Y$,
$$ H(f) \circ \beta_X \circ \alpha_X = \beta_Y \circ G(f) \circ \alpha_X = \beta_Y \circ \alpha_Y \circ F(f) , $$
per il quadrato di $\beta$ e poi per il quadrato di $\alpha$. La trasformazione identità $1_F$ ha componenti $1_{F(X)}$.

::: definition def:fnt-functor-category (Categoria di funtori)
Sia $\mathcal{C}$ piccola e $\mathcal{D}$ localmente piccola. La **categoria di funtori** $[\mathcal{C}, \mathcal{D}]$ ha come oggetti i funtori $\mathcal{C} \to \mathcal{D}$ e come morfismi le trasformazioni naturali, con composizione verticale e trasformazioni identità.
:::

::: lean def:fnt-functor-category
:::

Le leggi di una categoria valgono componente per componente, poiché valgono in $\mathcal{D}$. Le condizioni di grandezza garantiscono che ogni insieme Hom sia un insieme. Una trasformazione naturale è una famiglia di morfismi indicizzata dall'insieme degli oggetti di $\mathcal{C}$, quindi le trasformazioni da $F$ a $G$ formano un sottoinsieme del prodotto degli insiemi $\mathcal{D}(F(X), G(X))$. Per il @thm:fnt-componentwise-iso, gli isomorfismi di $[\mathcal{C}, \mathcal{D}]$ sono gli isomorfismi naturali.

::: example ex:fnt-functor-categories (Categorie di funtori)
1. $[\mathsf{B}G, \mathsf{Set}]$. Gli oggetti sono le azioni di $G$ sugli insiemi, per la @prop:fnt-actions. Una trasformazione naturale $\alpha$ tra due azioni su $X$ e $Y$ ha una sola componente, un'applicazione $\alpha \colon X \to Y$. Il suo quadrato di naturalità per $g$ dice $\alpha(g \cdot x) = g \cdot \alpha(x)$. Quindi i morfismi sono le applicazioni equivarianti, e $[\mathsf{B}G, \mathsf{Set}]$ è la categoria degli insiemi con azione di $G$.
2. $[\mathsf{2}, \mathsf{Set}]$. Un oggetto è un'applicazione $f \colon X_0 \to X_1$. Un morfismo da $f$ a $g \colon Y_0 \to Y_1$ è una coppia di applicazioni $a_0 \colon X_0 \to Y_0$ e $a_1 \colon X_1 \to Y_1$ con $g \circ a_0 = a_1 \circ f$, un quadrato commutativo. Questa è la categoria comma di $\mathsf{Set}$.
3. $[\mathcal{I}, \mathcal{D}]$ per una categoria discreta $\mathcal{I}$. Un funtore è una famiglia di oggetti $(D_i)_{i \in \mathcal{I}}$, e una trasformazione naturale è una qualsiasi famiglia di morfismi $D_i \to E_i$, poiché non ci sono quadrati da verificare. Quindi $[\mathcal{I}, \mathcal{D}]$ è un prodotto di copie di $\mathcal{D}$.
4. $[\mathsf{1}, \mathcal{D}]$ è isomorfa a $\mathcal{D}$: un funtore da $\mathsf{1}$ sceglie un oggetto, e una trasformazione naturale sceglie un morfismo.
:::

La funzione `SetNats` del pacchetto conta i morfismi di $[\mathcal{C}, \mathsf{FinSet}]$ tra due funtori. Per il funtore $F \colon \mathsf{2} \to \mathsf{FinSet}$ che manda $0 \to 1$ nell'applicazione da un insieme di $3$ elementi su un insieme di $2$ elementi che identifica due punti, trova $15$ trasformazioni naturali da $F$ a $F$. L'@exr:fnt-count-nats ti chiede di trovarle a mano.

## Composizione orizzontale

Ora metti due funtori in sequenza. Siano $F, G \colon \mathcal{C} \to \mathcal{D}$ con $\alpha \colon F \Rightarrow G$, e $H, K \colon \mathcal{D} \to \mathcal{E}$ con $\beta \colon H \Rightarrow K$. I composti $H \circ F$ e $K \circ G$ vanno da $\mathcal{C}$ a $\mathcal{E}$, e ci sono due modi da $HF(X)$ a $KG(X)$:
$$ K(\alpha_X) \circ \beta_{F(X)} = \beta_{G(X)} \circ H(\alpha_X) . $$
I due coincidono, poiché questa equazione è il quadrato di naturalità di $\beta$ per il morfismo $\alpha_X \colon F(X) \to G(X)$.

::: definition def:fnt-horizontal (Composizione orizzontale)
La **composizione orizzontale** di $\alpha \colon F \Rightarrow G$ e $\beta \colon H \Rightarrow K$ è la trasformazione naturale $\beta \ast \alpha \colon H \circ F \Rightarrow K \circ G$ con componenti $(\beta \ast \alpha)_X = K(\alpha_X) \circ \beta_{F(X)}$.
:::

::: lean def:fnt-horizontal
:::

È naturale: per $f \colon X \to Y$, il quadrato di $\beta \ast \alpha$ si divide nel quadrato di $\alpha$ a cui è applicato $K$ e nel quadrato di $\beta$ in $F(f)$. Due casi hanno un nome proprio. Per un funtore $H$ e $\alpha \colon F \Rightarrow G$, il whiskering $H\alpha = 1_H \ast \alpha$ ha componenti $H(\alpha_X)$. Per $\beta \colon H \Rightarrow K$ e un funtore $F$, il whiskering $\beta F = \beta \ast 1_F$ ha componenti $\beta_{F(X)}$. La definizione dice $\beta \ast \alpha = K\alpha \circ \beta F$.

::: example ex:fnt-horizontal (Composti orizzontali)
Sia $\mathcal{D} = \mathcal{E} = \mathsf{B}G$ per un gruppo $G$. Un funtore $\mathsf{B}G \to \mathsf{B}G$ è un endomorfismo di $G$, e una trasformazione naturale $c \colon \chi \Rightarrow \omega$ tra due di essi è un elemento $c$ con $\omega(g) c = c \chi(g)$ per ogni $g$. Sia $\mathcal{C} = \mathsf{1}$. Un funtore $\mathsf{1} \to \mathsf{B}G$ sceglie l'unico oggetto, e una trasformazione naturale tra due di essi è un qualsiasi elemento $a \in G$. Il composto orizzontale di $a$ e $c$ è $\omega(a) c$, che è uguale a $c \chi(a)$.
:::

## La legge di scambio

Quattro trasformazioni naturali disposte a quadrato si possono comporre in due ordini. La @fig:fnt-interchange le disegna.

::: figure fig:fnt-interchange {fig=f6-fnt-interchange width=0.85}
Tre funtori $F, G, H \colon \mathcal{C} \to \mathcal{D}$ con $\alpha \colon F \Rightarrow G$ e $\beta \colon G \Rightarrow H$, e tre funtori $I, J, K \colon \mathcal{D} \to \mathcal{E}$ con $\gamma \colon I \Rightarrow J$ e $\delta \colon J \Rightarrow K$. Il programma verifica la legge di scambio nel caso dell'@ex:fnt-horizontal per il gruppo $S_3$, per tutti gli $\alpha$ e $\beta$, e per tutti i $\gamma$ e $\delta$ tra cinque endomorfismi di $S_3$: $2412$ casi.
:::

::: theorem thm:fnt-interchange (Legge di scambio)
Nella situazione della @fig:fnt-interchange,
$$ (\delta \circ \gamma) \ast (\beta \circ \alpha) = (\delta \ast \beta) \circ (\gamma \ast \alpha) . $$
:::

::: proof
Entrambi i lati vanno da $I \circ F$ a $K \circ H$. In un oggetto $X$, il lato sinistro è
$$ K(\beta_X \circ \alpha_X) \circ \delta_{F(X)} \circ \gamma_{F(X)} = K(\beta_X) \circ K(\alpha_X) \circ \delta_{F(X)} \circ \gamma_{F(X)} . $$
Il lato destro è $K(\beta_X) \circ \delta_{G(X)} \circ J(\alpha_X) \circ \gamma_{F(X)}$. Il quadrato di naturalità di $\delta$ per $\alpha_X$ è $K(\alpha_X) \circ \delta_{F(X)} = \delta_{G(X)} \circ J(\alpha_X)$, quindi i due lati sono uguali.
:::

::: lean thm:fnt-interchange
:::

La legge afferma che un diagramma di funtori e trasformazioni naturali ha un unico composto, indipendentemente dall'ordine in cui si compongono le sue parti. Categorie, funtori e trasformazioni naturali formano una struttura a tre livelli, una 2-categoria. Il Capitolo 13 incontra di nuovo questa struttura in Mathlib.

::: check chk:fnt-functor-categories
1. Descrivi gli oggetti e i morfismi di $[\mathsf{B}(\mathbb{Z}/2), \mathsf{Set}]$.
2. In $[\mathsf{2}, \mathsf{Set}]$, quando il morfismo $(a_0, a_1)$ è un isomorfismo?
3. Sia $\alpha \colon F \Rightarrow G$ e sia $H$ un funtore. Scrivi la componente di $H\alpha$ in $X$, e verifica che $H\alpha$ è naturale.
:::
