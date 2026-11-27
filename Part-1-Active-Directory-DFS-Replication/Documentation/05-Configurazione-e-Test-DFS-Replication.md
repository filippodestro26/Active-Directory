# 05 - Configurazione e Test DFS Replication

## 1. Obiettivo

Questa fase del laboratorio ha l'obiettivo di configurare e verificare la replica dei file tra i due Domain Controller:

- **SERVER01**
- **SERVER02**

La funzionalità utilizzata è **DFS Replication (DFSR)**, che consente di mantenere sincronizzati i contenuti delle cartelle replicate tra più server.

## 2. Ambiente di laboratorio

| Componente | Configurazione |
|---|---|
| Dominio Active Directory | `destronet.local` |
| Primo Domain Controller | `SERVER01` |
| Secondo Domain Controller | `SERVER02` |
| Funzionalità | DFS Replication |
| Cartella di test | `Pubblica\Share` |

I due server appartengono allo stesso dominio Active Directory e fanno parte dello stesso ambiente di rete locale.

## 3. Cartella utilizzata per il test

Su SERVER01 è stata predisposta una cartella pubblica denominata `Pubblica`, contenente la cartella `Share`.

All'interno di `Share` è stato creato il file di test:

`test01`

Questa struttura è stata utilizzata per verificare il funzionamento della replica tra i due server.

## 4. Verifica della replica

Il test è stato eseguito creando il file `test01` nella cartella `Share` presente su SERVER01.

Successivamente è stata verificata la presenza dello stesso file nella cartella corrispondente su SERVER02.

### Risultato

La verifica ha avuto esito positivo:

- Il file `test01` è stato creato su SERVER01.
- Il file è comparso anche su SERVER02.
- La replica dei contenuti tra i due server è risultata funzionante.

## 5. Risultato del laboratorio

Il test conferma il corretto funzionamento della replica DFS Replication per la cartella utilizzata.

La sincronizzazione consente ai due server di disporre dei contenuti replicati senza dover copiare manualmente i file.

## 6. Note tecniche

È importante distinguere tra:

- **DFS Replication (DFSR):** tecnologia utilizzata per replicare i contenuti delle cartelle tra server.
- **DFS Namespace (DFSN):** funzionalità distinta che permette di organizzare e presentare le cartelle condivise attraverso uno spazio dei nomi logico.

Questo documento riguarda esclusivamente la replica dei dati tramite DFS Replication.
