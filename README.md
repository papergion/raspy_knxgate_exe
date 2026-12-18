# RASPY_KNXGATE_EXE

Sistema di interfacciamento hardware e software per il collegamento tra bus domotici **KNX / Vimar By-me Plus** e piattaforme di automazione su **Raspberry Pi** o **PC (via USB)**.

---

## 🤖 Assistente AI per Documentazione e Supporto

Hai dubbi sull'installazione, sui collegamenti hardware o sulla configurazione dei file? 
Puoi interrogare direttamente tutta la nostra documentazione tecnica (manuali PDF, schemi e sorgenti C++) tramite l'assistente AI dedicato:

👉 **[Apri l'Assistente AI (Gemini Notebook)]([INSERISCI_QUI_IL_TUO_LINK](https://notebook.google.com/notebook/8f03fdfa-4133-4961-a319-6980f991143d))**

*(Nota: l'assistente risponde basandosi esclusivamente sui documenti ufficiali di questo repository. È richiesto un account Google gratuito per l'accesso).*

---

## ✨ Caratteristiche Principali

* **Compatibilità Hardware:** Supporto sia per **Raspberry Pi** (tramite bus GPIO) sia per **PC** (tramite interfaccia USB dedicata).
* **Protocolli Domotici:** Gestione nativa del bus **KNX** e dei sistemi **Vimar By-me Plus** (luci, dimmer, tapparelle, scenari).
* **Integrazione Smart Home:** Comunicazione tramite protocolli **MQTT** e **TCP** per l'integrazione immediata con **Home Assistant** e **Domoticz**.
* **Controllo Vocale & IoT:** Supporto per comandi vocali tramite **Amazon Alexa** ed esempi di codice per microcontrollori **Arduino**.

---

## 🛠️ Moduli Software Inclusi

* `knxgate_y`: Demone principale di comunicazione e instradamento messaggi tra bus e rete.
* `knxdiscover`: Utility per la scansione e l'individuazione dei dispositivi sul bus.
* `knxmonitor`: Strumento di diagnostica e monitoraggio del traffico dati in tempo reale.
* `knxlog`: Gestione dei log di sistema ed eventi.
* `knxsystem`: Configurazione dei parametri di sistema e interfacciamento.

---

## 📂 Struttura della Documentazione (`/doc`)

Nella cartella [`/doc`](./doc) sono disponibili tutti i manuali dettagliati:
* **`/doc/raspberry`**: Schemi di collegamento GPIO, piedinatura e guide di installazione su Raspberry Pi.
* **`/doc/pc_usb`**: Guide e driver per l'utilizzo su PC tramite adattatore USB.
* **`appunti_knx.pdf` & `appunti_by_me_plus.pdf`**: Note tecniche sui protocolli e configurazione dei dispositivi.

---

## 🚀 Avvio Rapido

1. Consulta lo schema di cablaggio nella cartella `/doc/raspberry` (o `/doc/pc_usb`).
2. Verifica i parametri di rete e broker MQTT nei file di configurazione.
3. Avvia il servizio principale oppure utilizza l'**[Assistente AI](https://notebook.google.com/notebook/8f03fdfa-4133-4961-a319-6980f991143d)** per ricevere istruzioni passo-passo su misura per il tuo impianto.
