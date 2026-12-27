---
title: MyFotoCatalog
description: Un’app nativa per macOS in stile Lightroom per organizzare le foto per data, applicare regolazioni non distruttive su GPU e ritagliare gli scatti senza abbonamenti.
repository: https://github.com/giuseppefrattura/MyFotoCatalog
---

## Perché l’ho costruito

Prima usavo **Adobe Lightroom**, ma mi sono reso conto che stavo pagando un abbonamento mensile per utilizzare sempre le stesse poche funzioni essenziali. Così ho deciso di ricrearmele da zero su misura in **SwiftUI** e **Core Image**, costruendo un’app nativa per macOS che cresce nel tempo: ogni volta che trovo un progetto interessante o una buona idea in giro, ne studio il funzionamento, ne adatto le funzionalità e le integro nel mio catalogo.

## Organizzazione e workspace a tre colonne

Se importi insieme le foto di più giornate, MyFotoCatalog legge la data di scatto dai metadati e le copia automaticamente in sottocartelle separate per giorno (`AAAA-MM-GG`). L’interfaccia riprende l’impostazione classica a tre colonne:

* **Sinistra:** elenco cronologico delle miniature raggruppate per data.
* **Centro:** anteprima a schermo intero su sfondo grigio neutro per valutare lo scatto senza distrazioni.
* **Destra:** pannello collassabile con i dati EXIF della fotocamera (produttore e modello) e tutti gli strumenti di sviluppo.

![Interfaccia principale di MyFotoCatalog con regolazioni HSL](../assets/myfotocatalog/main_ui.png)
*L’interfaccia a tre colonne di MyFotoCatalog con le miniature per data, l’anteprima centrale, i metadati EXIF e i canali HSL.*

## Regolazioni su GPU e ritaglio interattivo

L’elaborazione delle immagini avviene direttamente sulla GPU grazie a Core Image, con anteprima fluida in tempo reale:

* **Luce e colore:** regolazione di esposizione, contrasto e saturazione globale (dallo `0%` del bianco e nero fino al `200%`).
* **Saturazione selettiva HSL su 8 canali:** tramite un kernel personalizzato (`CIColorKernel` in GLSL) puoi intervenire separatamente su Rosso, Arancione, Giallo, Verde, Acqua, Blu, Viola e Magenta — ad esempio per attenuare il blu del cielo senza spegnere il verde degli alberi.
* **Ritaglio interattivo (Crop):** griglia dei terzi, maniglie angolari trascinabili direttamente sull’anteprima, mascheramento esterno scuro e preset rapidi per **Ritaglio Libero**, proporzioni **Originali**, **Instagram 1:1**, **Instagram 4:5** e **16:9**.

![Strumento di ritaglio interattivo di MyFotoCatalog](../assets/myfotocatalog/crop_ui.png)
*Lo strumento di ritaglio con griglia dei terzi e selezione delle proporzioni (Free, Original, Instagram 1:1 e 4:5).*

## Modifiche non distruttive e controllo degli originali

Tutte le regolazioni e il ritaglio vengono salvati nel catalogo come **ricette versionate**, senza mai sovrascrivere lo scatto originale. Alla prima modifica viene conservata una copia di sicurezza del file, sono disponibili *Annulla* e *Ripristina* nella sessione e l’esportazione in JPEG genera sempre un nuovo file pronto da condividere.
