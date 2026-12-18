# RASPY_KNXGATE_EXE

Eseguibili compilati, file di configurazione e documentazione tecnica per l'interfacciamento hardware tra bus domotici **KNX / Vimar By-me Plus** e piattaforme di automazione su **Raspberry Pi** o **PC (via USB)**.

> 💻 **Cerchi il codice sorgente?** I sorgenti in C/C++ sono disponibili nel repository dedicato: **[papergion/raspy_knxgate_cpp](https://github.com)**

---

## 🤖 Assistente AI per Documentazione e Supporto

Hai dubbi sull'installazione, sui collegamenti hardware o sulla configurazione dei file? 
Puoi interrogare direttamente tutta la documentazione tecnica (manuali PDF, schemi e sorgenti) tramite l'assistente AI dedicato:

👉 **[Apri l'Assistente AI (Gemini Notebook)](https://notebook.google.com/notebook/8f03fdfa-4133-4961-a319-6980f991143d)**

*(Nota: l'assistente risponde basandosi esclusivamente sui documenti ufficiali del progetto. È richiesto un account Google gratuito per l'accesso).*

---

## ✨ Caratteristiche Principali

* **Compatibilità Hardware:** Supporto sia per **Raspberry Pi** (tramite bus GPIO) sia per **PC** (tramite interfaccia USB dedicata).
* **Protocolli Domotici:** Gestione nativa del bus **KNX** e dei sistemi **Vimar By-me Plus** (luci, dimmer, tapparelle, scenari).
* **Integrazione Smart Home:** Comunicazione tramite **MQTT** (con auto-discovery), **TCP** ed emulazione bridge **Philips Hue** per l'integrazione immediata con **Home Assistant**, **Domoticz** e **Amazon Alexa**.
* **Supporto IoT:** Esempi di codice inclusi per microcontrollori **Arduino**.

---

## 🛠️ Programmi ed Eseguibili Inclusi

* `knxgate_y` / `knxgate_x`: Demoni principali di comunicazione e instradamento messaggi tra il bus domotico e la rete.
* `knxdiscover`: Utility per la scansione e l'individuazione automatica dei dispositivi sul bus.
* `knxmonitor`: Strumento di diagnostica e monitoraggio del traffico dati in tempo reale.
* `knxlog`: Gestione e registrazione dei log di sistema ed eventi.
* `knxsystem`: Configurazione dei parametri di sistema e interfacciamento.
* `knxfirmware`: Utility per la gestione e l'aggiornamento del firmware della scheda.

---

## 📂 Struttura della Documentazione (`/doc`)

Nella cartella [`/doc`](./doc) sono disponibili tutti i manuali dettagliati:
* **`/doc/raspberry`**: Schemi di collegamento GPIO, piedinatura e guide di installazione su Raspberry Pi.
* **`/doc/pc_usb`**: Guide e driver per l'utilizzo su PC tramite adattatore USB.
* **`appunti_knx.pdf` & `appunti_by_me_plus.pdf`**: Note tecniche sui protocolli e configurazione dei dispositivi.

---

## 🚀 Avvio Rapido

1. Consulta lo schema di cablaggio nella cartella `/doc/raspberry` (oppure `/doc/pc_usb` se usi l'adattatore USB).
2. Verifica i parametri di rete, del broker MQTT o dell'emulazione Hue nei file di configurazione.
3. Avvia l'eseguibile principale oppure consulta l'**[Assistente AI](INSERISCI_QUI_IL_TUO_LINK)** per ricevere istruzioni passo-passo su misura per il tuo impianto.
