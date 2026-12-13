# Mappa Indoor 3D — I.I.S. "Amedeo Avogadro" (Torino)

Modello tridimensionale interattivo degli spazi interni dell'**Istituto di Istruzione Superiore "Amedeo Avogadro"** di Torino (Corso San Maurizio 8), realizzato a partire dai dati OpenStreetMap elaborati in **GeoLibre**.

## Cosa contiene il progetto
- **Estrusione 3D multi-piano (`Piano 0` – `Piano 3`):** ogni livello è modellato con altezze parametriche (`base_m` e `top_m` calcolate con passo di 4 metri per piano).
- **Separazione degli ambienti interni:** filtro sulle geometrie indoor (`room`, `corridor`, `area`, `hall`, `stairs`) con offset geometrico per rendere visibili i confini tra le singole aule e i corridoi.
- **Layer dedicati per piano ed etichette:** possibilità di accendere o spegnere i singoli piani, visualizzare i nomi/numeri delle aule e ispezionare gli attributi OSM.

## Come aprire la mappa in GeoLibre
1. Vai su **[GeoLibre](https://geolibre.org)** (o apri la tua istanza locale).
2. Clicca su **Project → Open from URL** (oppure **Open project** se hai scaricato il file).
3. Incolla il link diretto (Raw) al file di progetto di questo repository:
   ```text
**[Apri la mappa 3D interattiva nel browser](https://alfcar62.github/Avo3D/Avo3D.html)**
