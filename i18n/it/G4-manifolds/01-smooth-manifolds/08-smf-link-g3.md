---
title: Le superfici regolari sono varietà
source: content/G4-manifolds/01-smooth-manifolds/08-smf-link-g3.md
source_hash: "ba2cc6fe"
translator: agent
reviewed_by: ""
---

I lettori di G3 hanno già incontrato le superfici lisce, come sottoinsiemi di $\mathbb{R}^3$. Questa sezione mostra che sono varietà lisce di dimensione $2$ e spiega che cosa aggiunge la nuova definizione.

## Le superfici regolari sono varietà {#sec:smf-link-g3-surfaces link=G3}

G3 ha definito una [[regular-surface|superficie regolare]] $S \subseteq \mathbb{R}^3$ mediante parametrizzazioni locali (@def:rsf-regular-surface). Ogni punto $\mathbf{p} \in S$ appartiene all'immagine di un'applicazione liscia $\mathbf{x} \colon U \to S$, definita su un insieme aperto $U$ di $\mathbb{R}^2$, che è un omeomorfismo su un insieme aperto $\mathbf{x}(U)$ di $S$. Il differenziale di $\mathbf{x}$ è iniettivo in ogni punto (@def:rsf-parametrization).

::: proposition prop:smf-regular-surface (Le superfici regolari sono varietà lisce) {lean="none: this library has not stated it yet"}
Sia $S$ una superficie regolare. Le coppie $\big( \mathbf{x}(U), \mathbf{x}^{-1} \big)$, per le parametrizzazioni $\mathbf{x} \colon U \to S$, formano un atlante liscio di $S$. Quindi $S$ è una varietà liscia di dimensione $2$.
:::

::: proof
$S$ ha la topologia di sottospazio di $\mathbb{R}^3$, quindi è di Hausdorff e a base numerabile. Ogni $\mathbf{x}^{-1}$ è un omeomorfismo dell'aperto $\mathbf{x}(U)$ di $S$ sull'aperto $U$ di $\mathbb{R}^2$, quindi è una carta, e queste carte coprono $S$. L'applicazione di transizione tra due carte di questo tipo è $\mathbf{x}^{-1} \circ \mathbf{y}$, il cambio di parametri, che è un diffeomorfismo per il @thm:rsf-change-of-parameters. Quindi le carte sono in modo compatibili in modo liscio.
:::

Quindi ogni superficie regolare di G3 è una varietà liscia: le sfere, i tori di rotazione e le altre superfici di rotazione della @prop:rsf-revolution, e gli insiemi di livello dei valori regolari del @thm:rsf-level-set. Per $S^2$ le carte stereografiche della @prop:rsf-stereographic sono le carte della @sec:smf-charts. G3 ha dimostrato il @thm:rsf-change-of-parameters con il teorema della funzione inversa, poiché una parametrizzazione è liscia come applicazione in $\mathbb{R}^3$ e si può usare lo spazio attorno a $S$. Una varietà liscia non ha uno spazio attorno a sé, quindi questa compatibilità diventa parte della definizione.

Che cosa aggiunge la nuova definizione? Prima di tutto, spazi che non sono dati dentro $\mathbb{R}^3$. Il piano proiettivo $\mathbb{R}P^2$ è una varietà liscia compatta di dimensione $2$, per il @thm:smf-projective. Non è una superficie regolare in nessuna posizione: il Capitolo 9 mostra che ogni superficie regolare compatta è orientabile, e $\mathbb{R}P^2$ non lo è. In secondo luogo, la dimensione è libera: $SO(3)$ e $\mathbb{R}P^3$ hanno dimensione $3$, e gli spazi di Grassmann hanno ogni dimensione $k(n - k)$. In terzo luogo, le carte sono ora l'oggetto principale, e le parametrizzazioni di G3 sono le loro inverse. In cambio, G4 non può usare il vettore normale di una superficie né la prima forma fondamentale ereditata da $\mathbb{R}^3$, come faceva G3. Il Capitolo 7 introduce una metrica riemanniana su una varietà come struttura aggiuntiva al loro posto.

::: check chk:smf-link-g3
1. Quale carta di $S^2$ corrisponde alla parametrizzazione $\mathbf{x}(u, v) = (u, v, \sqrt{1 - u^2 - v^2})$ di G3?
2. Il cono $z^2 = x^2 + y^2$ non è una superficie regolare. Il cono privato del vertice è una varietà liscia?
:::
