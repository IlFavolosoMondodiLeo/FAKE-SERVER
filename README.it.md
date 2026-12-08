[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)

<div align="center">

# FAKE SERVER

### Windows Batch · Netcat · Test di rete

**Un ambiente leggero per simulare un server locale su Windows.**

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.11.31.png" width="677" alt="Interfaccia principale di FAKE SERVER 1.0">

*L'interfaccia originale di FAKE SERVER 1.0.*

</div>

---

## Panoramica

**FAKE SERVER** è un'applicazione Windows Batch sviluppata per esplorare le comunicazioni client-server attraverso la creazione di un ambiente di simulazione server locale.

Il progetto combina gli script a riga di comando di Windows, Netcat e il file `hosts` per mettere a disposizione un ambiente configurabile destinato agli esperimenti di rete.

L'applicazione è caratterizzata da un'interfaccia testuale, schermate di configurazione interattive e funzioni dedicate alla gestione del file HOSTS e dei relativi backup.

Il progetto è stato pubblicato originariamente il 20 aprile 2023.

## Funzionalità principali

| Funzionalità | Descrizione |
|---|---|
| Interfaccia a console | Menu interattivo con navigazione tramite tastiera |
| Integrazione Netcat | Utilizza Netcat per la comunicazione di rete |
| Configurazione hostname | Consente di selezionare un hostname |
| Configurazione porta | Supporta la selezione di una porta TCP |
| File di risposta | Utilizza `OUTPUT.TXT` come sorgente dei dati |
| Registrazione attività | Registra informazioni sulle connessioni ricevute |
| Backup HOSTS | Crea copie di sicurezza prima delle modifiche |
| Ripristino HOSTS | Ripristina una configurazione precedentemente salvata |
| Gestione backup | Consente di gestire i file di backup precedenti |
| Storico configurazioni | Memorizza hostname e porte precedentemente inseriti |

## Interfaccia

FAKE SERVER utilizza una classica interfaccia del prompt dei comandi di Windows, caratterizzata da una grafica verde su sfondo nero.

### Menu principale

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.11.31.png" width="677" alt="Menu principale di FAKE SERVER">

Il menu principale permette di accedere alle diverse funzioni dell'applicazione:

| Tasto | Funzione |
|---|---|
| `1` | Avvia FAKE SERVER |
| `2` | Interrompe il dirottamento della connessione |
| `3` | Ripristina un precedente backup del file HOSTS |
| `4` | Elimina i file di backup del file HOSTS |
| `5` | Ripristina il file HOSTS originale |
| `6` | Apre il file HOSTS attualmente utilizzato |
| `7` | Apre la directory del file HOSTS |
| `8` | Esce da FAKE SERVER |

Il menu supporta anche la navigazione tramite il tasto `TAB`.

### Selezione hostname

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.12.15.png" width="677" alt="Selezione hostname">

L'applicazione consente di inserire un hostname oppure selezionarne uno tra quelli precedentemente memorizzati.

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.12.19.png" width="677" alt="Hostname inserito in FAKE SERVER">

Gli hostname precedentemente inseriti vengono memorizzati in:

```text
INPUT\HOSTNAME
```

### Configurazione della porta

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.12.28.png" width="677" alt="Selezione della porta">

FAKE SERVER supporta numeri di porta compresi tra `1` e `65535`.

Se non viene specificata alcuna porta, viene utilizzata quella predefinita `80`.

Le porte precedentemente inserite vengono memorizzate in:

```text
INPUT\PORT
```

### File di risposta

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.12.45.png" width="677" alt="Configurazione del file OUTPUT">

L'applicazione utilizza un file denominato `OUTPUT.TXT` come sorgente dei dati di risposta.

Il file può essere modificato con un normale editor di testo. Il suo contenuto determina i dati messi a disposizione del servizio di test locale.

Il formato deve essere coerente con il protocollo utilizzato e con le risposte attese dal client di test.

### Stato del server

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.12.57.png" width="677" alt="Stato di ascolto di FAKE SERVER">

Una volta avviato, il programma visualizza lo stato di ascolto e la porta selezionata.

Netcat fornisce le funzionalità di comunicazione di rete sottostanti.

## Gestione del file HOSTS

FAKE SERVER include diverse funzioni per gestire il file HOSTS di Windows.

Il percorso standard è:

```text
C:\Windows\System32\drivers\etc\hosts
```

Prima di modificare il file, l'applicazione crea delle copie di backup.

Il progetto originale utilizza due schemi di denominazione:

```text
BACKUP\hosts.fakeserver
BACKUP\hosts.YYYYMMDDHHMMSS
```

Il primo file è associato alla sessione corrente di FAKE SERVER. La copia con data e ora conserva invece una versione precedente del file HOSTS.

### Interruzione del dirottamento

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.13.12.png" width="677" alt="Interruzione del dirottamento della connessione">

L'applicazione mette a disposizione una funzione specifica per interrompere il dirottamento e ripristinare la configurazione HOSTS precedente.

### Selezione di un backup precedente

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.15.13.png" width="677" alt="Selezione di un backup HOSTS">

È possibile consultare e selezionare i backup precedenti direttamente dall'interfaccia a console.

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.15.20.png" width="677" alt="Backup HOSTS selezionato">

Dopo aver selezionato un backup, l'applicazione procede al ripristino del file scelto.

<img src="https://ilfavolosomondodileo.wordpress.com/wp-content/uploads/2023/04/screenshot-2023-04-20-15.15.27.png" width="677" alt="Ripristino HOSTS completato">

Al termine del ripristino viene eseguito anche un confronto binario per verificare che il file ripristinato corrisponda al backup selezionato.

## Registrazione delle attività

FAKE SERVER genera un file di log denominato:

```text
LOG.TXT
```

Il log registra informazioni sulle connessioni in ingresso e sui dati ricevuti dall'applicazione.

Può essere utile per studiare le comunicazioni di rete in un ambiente di test controllato.

## Struttura del progetto

L'applicazione originale utilizza i seguenti file e directory:

| File o directory | Funzione |
|---|---|
| `SERVER.BAT` | Applicazione Batch principale |
| `OUTPUT.TXT` | File contenente i dati di risposta |
| `LOG.TXT` | Registro delle connessioni |
| `INPUT\HOSTNAME` | Memorizzazione degli hostname selezionati |
| `INPUT\PORT` | Memorizzazione delle porte selezionate |
| `BACKUP\` | Copie di sicurezza del file HOSTS |
| Netcat | Componente per la comunicazione di rete |

## Requisiti

- Microsoft Windows
- Prompt dei comandi di Windows (`cmd.exe`)
- Netcat
- Privilegi di amministratore per le operazioni che modificano il file HOSTS di sistema

## Installazione e primi passi

1. Scarica il progetto dal repository GitHub.
2. Estrai l'archivio in una directory locale.
3. Verifica la presenza dei file originali e del componente Netcat.
4. Consulta la documentazione del progetto.
5. Utilizza l'applicazione esclusivamente in un ambiente controllato, con sistemi e servizi di tua proprietà o che sei autorizzato a testare.

**Gestione del file HOSTS:** le modifiche a questo file influenzano la risoluzione degli hostname dell'intero computer. Conserva il file originale e verifica che sia stato ripristinato al termine dei test.

## Approfondimenti tecnici

FAKE SERVER riunisce diversi concetti legati alle reti Windows:

- File HOSTS e risoluzione locale dei nomi
- Indirizzo loopback (`127.0.0.1`)
- Porte TCP
- Comunicazione client-server
- Netcat
- Registrazione delle attività di rete
- Scripting e automazione Batch
- Backup e ripristino

Risorse utili:

- [Netcat e Nmap](https://nmap.org/)
- [Wireshark](https://www.wireshark.org/)
- [Documentazione Microsoft sul file HOSTS](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/hosts)

## Informazioni sulla versione originale

| Proprietà | Valore |
|---|---|
| Progetto | FAKE SERVER |
| Versione | 1.0 |
| Autore | Leonardo Pumo |
| Pubblicazione originale | 20 aprile 2023 |
| Piattaforma | Microsoft Windows |
| Tecnologia principale | Windows Batch |
| Componente di rete | Netcat |
| Archivio originale | `FAKE SERVER 1.0 (ilfavolosomondodileo.wordpress.com).zip` |
| Dimensione archivio originale | 5.599.683 byte |
| MD5 originale | `b4239647ed67c161775522ed9a8068ab` |

L'MD5 si riferisce all'archivio originale pubblicato nel 2023. Non identifica eventuali versioni modificate o ricompresse.

## Licenza

FAKE SERVER © 2023 di Leonardo Pumo è distribuito con licenza **Creative Commons Attribuzione - Non commerciale - Condividi allo stesso modo 4.0 Internazionale (CC BY-NC-SA 4.0)**.

[Consulta il testo completo della licenza](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Crediti

**Autore:** Leonardo Pumo  
**Progetto:** Il Favoloso Mondo di Leo  
**Versione:** 1.0

- [Repository GitHub](YOUR_GITHUB_REPOSITORY_URL)
- [Articolo originale](https://ilfavolosomondodileo.wordpress.com/2023/04/20/intromettersi-fra-un-applicazione-ed-il-server-che-usa-per-ricevere-dati/)
- [Nmap](https://nmap.org/)
- [Wireshark](https://www.wireshark.org/)

---

<div align="center">

**FAKE SERVER 1.0**

*Esplorare la simulazione di server locali con Windows Batch e Netcat.*

[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md)

</div>
