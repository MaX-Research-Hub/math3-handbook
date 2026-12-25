---
title: Note
source: content/F4-formal-mathematics/10-large-projects/notes.md
source_hash: "29c733d9"
translator: agent
reviewed_by: ""
---

## Storia

De Bruijn descrisse gli obiettivi di Automath in una conferenza del 1968, pubblicata nel 1970 [@debruijn1970], e la tesi di van Benthem Jutting è la prima verifica di un libro intero [@vanbenthemjutting1977]. Gonthier scrisse della dimostrazione formale del teorema dei quattro colori sulle Notices dell'AMS [@gonthier2008]. Il team del teorema dell'ordine dispari descrisse le proprie librerie e il proprio metodo all'ITP 2013 [@gonthier2013]. L'articolo su Flyspeck racconta in dettaglio la storia della congettura di Keplero e della sua dimostrazione formale [@hales2017]. Per il Liquid Tensor Experiment, leggi la sfida di Scholze [@scholze2022], il suo resoconto dopo il primo anno [@scholze2021] e l'articolo di Commelin e Topaz [@commelin2024]. Tao descrisse il progetto PFR sul proprio blog mentre era in corso [@tao2023]. Buzzard descrisse gli obiettivi del progetto FLT nel suo annuncio [@buzzard2024] e il suo stato in articoli successivi sul proprio blog [@buzzard2026b].

## Dove porta

Il Capitolo 11 esamina dall'interno un progetto dello stesso tipo: math3-lean, che collega gli enunciati di questo libro alle dichiarazioni Lean, con un manifesto al posto di un blueprint. I grafi delle dipendenze di questo capitolo sono i grafi orientati aciclici di D3, e la pianificazione della Sezione 10.2 è un problema di pianificazione (*scheduling*) con vincoli di precedenza. Con più di due lavoratori questo problema è in generale difficile, e la regola del cammino più lungo per primo è un'euristica. La matematica delle Sezioni 10.3-10.5 appartiene a volumi futuri: algebra omologica e matematica condensata, combinatoria additiva, e la teoria delle curve ellittiche e delle rappresentazioni di Galois.

## Altri libri

La documentazione di `leanblueprint` spiega come configurare un blueprint per un nuovo progetto [@massot2021]. I blueprint dei progetti di questo capitolo sono sul web, accanto ai rispettivi repository [@leanliquid2022; @pfr2023; @flt2024], e il blueprint del progetto FLT è anche un breve corso sulla sua dimostrazione [@buzzard2026]. L'articolo di Commelin e Topaz è il miglior testo breve su come organizzare una grande formalizzazione [@commelin2024].
