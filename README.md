# Contatore acqua con ESPHome e Home Assistant

Lettura a impulsi del contatore dell'acqua con una **D1 Mini** (ESP8266) e il **reed** già presente nel contatore. Il totale, la portata e i consumi giornalieri, settimanali, mensili e annuali compaiono in Home Assistant e nella dashboard Energia.

> Stato: in uso e in test dalla fine di novembre 2026. Ho cercato di scrivere qui soprattutto i problemi incontrati, perché sono quelli che fanno perdere più tempo.

## Cosa misura

- **Totale acqua** (L), che sopravvive ai riavvii e ai blackout
- **Portata** (L/min), che torna a 0 quando l'acqua si ferma
- Consumo giornaliero, settimanale, mensile e annuale (con gli Helper *Utility Meter* di Home Assistant)
- Segnale Wi-Fi, tempo di attività, motivo dell'ultimo reset

## Hardware

- D1 Mini (ESP8266)  https://link.amazon/B0aaiBf7s
- Contatore con uscita a impulsi tramite reed: **1 impulso = 1 litro**  https://ebay.io/m/foT80G
- Alimentatore USB di marca con cavo (se manca la corrente la scheda non conta)  https://link.amazon/B0cZGxwjg
- Condensatore ceramico 100 nF (facoltativo)   https://link.amazon/B0fu6ga8z
- Cavo collegamento contatore D1 mini (facoltativo)     https://link.amazon/B0bpliM84
- Schede compatibili: D1 Mini o NodeMCU con ESP8266. Per NodeMCU usa `board: nodemcuv2`.
  Con ESP32 il file va adattato

## Collegamenti

Il reed ha due fili senza polarità:

| Reed | D1 Mini |
|------|---------|
| filo 1 | D2 |
| filo 2 | G (GND) |

Il pin D2 usa il pull-up interno, quindi non servono resistenze. Un condensatore da 100 nF in parallelo al reed, vicino alla scheda, è facoltativo: serve solo se compaiono impulsi falsi.

![Schema dei collegamenti](schema-collegamenti.png)

## Installazione

1. Apri il file dei segreti (in ESPHome Builder, pulsante **Secrets**) e aggiungi queste tre righe:
   - `wifi_ssid`: il nome della tua rete Wi-Fi
   - `wifi_password`: la password del tuo Wi-Fi
   - `ap_password`: una password a tua scelta, di almeno 8 caratteri, per la rete di emergenza che la scheda crea se non trova il Wi-Fi
2. In ESPHome crea un nuovo dispositivo e incolla `contatore-acqua.yaml`.
3. Carica il firmware sulla D1 Mini.
4. Home Assistant scopre il dispositivo; aggiungilo da Impostazioni → Dispositivi.

## Home Assistant

1. **Helper → Utility Meter**: crea quattro contatori (giornaliero, settimanale, mensile, annuale) con ingresso `Totale acqua`.
2. **Dashboard Energia**: aggiungi come fonte acqua il sensore `Totale acqua` e come portata il sensore `Portata acqua`.
3. I nomi delle entità dipendono dal nome del dispositivo e dell'area.

### Riallineare il totale con il quadrante

Con i rubinetti chiusi:

1. Leggi il quadrante e calcola i litri (rullo + lancette ×0,1, ×0,01, ×0,001).
2. Nel dispositivo scrivi il valore in **Imposta totale litri** e conferma con Invio.
3. Aspetta almeno 2 minuti, perché la scheda scrive in flash ogni minuto.
4. Ricalibra gli Utility Meter in Strumenti per sviluppatori → Azioni:

```yaml
action: utility_meter.calibrate
target:
  entity_id:
    - sensor.acqua_annuale
    - sensor.acqua_mensile
data:
  value: 1755   # lettura del quadrante in litri
```

Per giornaliero e settimanale usa `value: 0`.

### Card per la dashboard

La card è in [`home-assistant/dashboard-card.yaml`](home-assistant/dashboard-card.yaml).
Serve card-mod (da HACS) per lo stile. Dashboard → Modifica → Aggiungi card → Manuale,
incolla il file e cambia i nomi delle entità con i tuoi.

### Dashboard Energia

1. Vai in Impostazioni → Dashboard → **Energia**.
2. Nella parte dell'acqua aggiungi come fonte il sensore **Totale acqua** del dispositivo.
3. Se la procedura lo chiede, scegli **Portata acqua** come sensore della portata.
4. Non attivare il monitoraggio dei costi, a meno che tu non voglia calcolarli.
5. Se compare il messaggio "Creare sensore acqua?", scegli **Annulla**.

Il sensore **Totale acqua** ha unità `L`, `device_class: water` e `state_class: total_increasing`: sono i valori che Home Assistant si aspetta da un contatore dell'acqua.

#### Attenzione ai salti del totale

La dashboard Energia conta come consumo ogni salto del totale. Se correggi il valore con "Imposta totale litri" e il nuovo numero è molto diverso, nel grafico compare una barra enorme che non è un consumo reale.

Per sistemarla:
1. Strumenti per sviluppatori → **Statistiche**.
2. Cerca `Totale acqua` e apri la riga del tuo dispositivo.
3. Clicca il cestino con l'orologio, scegli l'intervallo con il picco e conferma.
4. Ricalibra gli Utility Meter, come spiegato sopra.

Dopo la prima configurazione i dati possono comparire con un po' di ritardo, anche fino all'ora successiva.

### Allarme perdite

L'automazione è in [`home-assistant/allarme-perdite.yaml`](home-assistant/allarme-perdite.yaml):
manda una notifica se la portata resta sopra 0 per 30 minuti. Impostazioni → Automazioni e scene →
Crea automazione → Modifica in YAML, incolla il file e cambia i nomi delle entità con i tuoi.

Limite: con 1 impulso per litro, l'allarme scatta solo per perdite da circa 0,5 L/min in su.

## Problemi incontrati

- **Totale a 0 dopo aver tolto la corrente:** sull'ESP8266 serve `restore_from_flash: true`.
- **Portate assurde (700-1200 L/min):** impulsi doppi molto ravvicinati, per rimbalzo del contatto e vibrazione di un tubo del riscaldamento. Risolto con `internal_filter: 500ms`, un `clamp` a 60 L/min e accorciando il cavo.
- **Cambiare il totale falsa gli Utility Meter:** dopo ogni correzione vanno ricalibrati.
- **La dashboard Energia conta ogni salto del totale come consumo:** si corregge cancellando le statistiche del sensore in Strumenti per sviluppatori → Statistiche.
- **Portata lenta a tornare a 0:** dipende da `timeout`. Con 1 impulso/litro, un timeout corto non permette di misurare portate molto basse.
- **Reboot continui sul vecchio ESP32:** la causa era la scheda, non il Wi-Fi. Con `reboot_timeout: 0s` su `api` e `wifi` i riavvii spariscono.

## File

- `contatore-acqua.yaml`: configurazione ESPHome
- `secrets.example.yaml`: esempio dei segreti (il vero `secrets.yaml` non va caricato)
- `schema-collegamenti.png`: schema dei collegamenti
- `home-assistant/dashboard-card.yaml`: card per la dashboard
- `home-assistant/allarme-perdite.yaml`: automazione allarme perdite

## Aggiornamenti

- 2026-11-29: prima pubblicazione, con card per la dashboard e allarme perdite

- ## Discussione

Domande, idee e risultati sono benvenuti anche nel gruppo Facebook [Home Assistant + IA] (https://www.facebook.com/groups/1706755344326378/)

 ## Offrimi un caffè

Se il progetto ti è stato utile puoi offrirmi un caffè: 
[paypal.me](https://paypal.me/JuriSusini
)

## Licenza

MIT
