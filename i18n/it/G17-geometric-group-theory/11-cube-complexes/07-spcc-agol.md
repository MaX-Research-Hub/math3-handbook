---
title: Dai gruppi iperbolici alle 3-varietà
source: content/G17-geometric-group-theory/11-cube-complexes/07-spcc-agol.md
source_hash: "389baa18"
translator: agent
reviewed_by: ""
---

Quanto è ampia la classe dei gruppi che sono virtualmente sottogruppi di un gruppo di Artin ad angoli retti? In questa sezione enunciamo teoremi senza dimostrazione (@fig:spcc-chain). Insieme rispondono a domande sulle $3$-varietà che erano aperte da decenni. Una varietà *chiusa* è compatta e senza bordo, ed è *iperbolica* se è un quoziente $\mathbb{H}^3/G$ per un gruppo $G$ di isometrie che agisce liberamente e propriamente. Allora $G = \pi_1(M)$ agisce geometricamente su $\mathbb{H}^3$ (@cor:qiso-universal-cover). Ogni triangolo di $\mathbb{H}^3$ sta in un piano $\mathbb{H}^2$, quindi i triangoli di $\mathbb{H}^3$ sono sottili come quelli di $\mathbb{H}^2$, e $G$ è un gruppo iperbolico.

::: figure fig:spcc-chain {fig=g17-spcc-chain width=1.0}
(catena dei teoremi di questa sezione)
:::

*Passo 1: superfici.* Sia $M$ una $3$-varietà iperbolica chiusa. Kahn e Markovic hanno dimostrato che esiste una superficie iperbolica chiusa $S$ e un'applicazione continua $S \to M$ iniettiva sui gruppi fondamentali [@kahnmarkovic2012, Teorema 1.2]. Le loro superfici sono quasi piatte: il gruppo di $S$ agisce su $\mathbb{H}^3$ quasi come su un piano [@kahnmarkovic2012, Teorema 1.1].

*Passo 2: cubi.* Ognuno di questi gruppi di superficie taglia $\mathbb{H}^3$ in due parti grandi, lungo una superficie vicina a un piano. Bergeron e Wise usano il fatto che questi tagli separano due punti qualsiasi all'infinito, e inseriscono i tagli nella costruzione di Sageev della Sezione 11.3.

::: theorem thm:spcc-cubulation (Bergeron e Wise)
Il gruppo fondamentale di una $3$-varietà iperbolica chiusa agisce liberamente e cocompattamente su un complesso cubico CAT(0).
:::

Questo è [@bergeronwise2012, Teorema 5.3].

*Passo 3: rivestimenti speciali.* Il teorema seguente è di Agol [@agol2013, Teorema 1.1]. La sua dimostrazione usa risultati di Wise sui gruppi iperbolici costruiti da gruppi più piccoli lungo sottogruppi quasiconvessi [@wise2021].

::: theorem thm:spcc-agol (Agol)
Sia $G$ un gruppo iperbolico che agisce propriamente e cocompattamente su un complesso cubico CAT(0) $X$. Allora $G$ ha un sottogruppo $F$ di indice finito che agisce liberamente su $X$, e $X/F$ è un complesso cubico speciale.
:::

*Passo 4: conseguenze.* Sia $Y$ un complesso cubico speciale compatto. Se $\pi_1(Y) \neq 1$, esiste un omomorfismo di $\pi_1(Y)$ su $\mathbb{Z}$ [@haglundwise2008, Teorema 1.5]. Se $\pi_1(Y)$ è iperbolico, ogni suo sottogruppo quasiconvesso è separabile [@haglundwise2008, Teorema 1.3].

::: corollary cor:spcc-betti (Primo numero di Betti virtuale)
Ogni $3$-varietà iperbolica chiusa $M$ ha un rivestimento finito $M'$ il cui primo numero di Betti è positivo.
:::

::: proof
Il gruppo $G = \pi_1(M)$ è iperbolico e infinito. Per il @thm:spcc-cubulation e il @thm:spcc-agol esiste un sottogruppo $F$ di indice finito che è il gruppo fondamentale di un complesso cubico speciale compatto. È infinito, quindi ha un omomorfismo suriettivo su $\mathbb{Z}$. Sia $M' = \mathbb{H}^3/F$. Questo è un rivestimento finito di $M$, e $H_1(M'; \mathbb{Z})$ è l'abelianizzazione di $F$. Quindi ha un quoziente $\mathbb{Z}$.
:::

Agol ha ottenuto di più. Ogni varietà asferica compatta $3$-dimensionale possiede un rivestimento finito che contiene una superficie compatta immersa di genere positivo con gruppo fondamentale iniettivo [@agol2013, Teorema 9.1]. Ogni varietà iperbolica compatta $3$-dimensionale possiede un rivestimento finito che è un fibrato di superfici su una circonferenza, e tutti i suoi sottogruppi finitamente generati sono separabili [@agol2013, Teorema 9.2].

## Le ipotesi

*Iperbolico.* Il @thm:spcc-agol non vale senza questa parola. Esistono gruppi semplici infiniti che agiscono propriamente e cocompattamente su un prodotto di alberi, come Agol osserva dopo il suo teorema. Un gruppo semplice infinito non ha sottogruppi di indice finito se non se stesso, e non è residualmente finito. Quindi per il @cor:spcc-separable non è un sottogruppo di alcun $A_\Gamma$.

*Cubi.* Non si sa se ogni gruppo iperbolico sia residualmente finito. La Sezione 4.8 riporta testi del 2026 che rivendicano controesempi, che noi non abbiamo verificato. Per il @thm:spcc-agol un tale gruppo non agisce propriamente e cocompattamente su alcun complesso cubico CAT(0). Altrimenti avrebbe un sottogruppo residualmente finito $F$ di indice finito. I sottogruppi di indice finito di $F$ hanno anch'essi indice finito in $G$, e la loro intersezione è $1$, quindi $G$ è residualmente finito.

::: check chk:spcc-agol (Verifica)
1. Quale dei quattro passaggi usa il fatto che $M$ ha dimensione $3$?
2. Sia $G$ un gruppo iperbolico e supponi che esso agisca propriamente e cocompattamente su un complesso cubico CAT(0). Perché $G$ è residualmente finito?
:::
