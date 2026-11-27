# Active Directory - Laboratori Windows Server

## Panoramica

Questo repository raccoglie laboratori pratici dedicati all'amministrazione di Microsoft Windows Server 2022 e ai servizi di Active Directory.

L'obiettivo è progettare, configurare, verificare e documentare scenari di infrastruttura IT in un ambiente virtualizzato, sviluppando competenze pratiche nell'amministrazione dei server, nella gestione dei domini, nei servizi DNS e nella replica dei dati.

## Ambiente di laboratorio

- **Sistema operativo:** Windows Server 2022 Standard Evaluation
- **Virtualizzazione:** VMware
- **Servizio directory:** Active Directory Domain Services (AD DS)
- **Dominio di laboratorio:** `destronet.local`
- **Server:** `SERVER01` e `SERVER02`

Tutte le configurazioni descritte in questo repository fanno riferimento a un ambiente di laboratorio virtualizzato.

## Laboratori

### Parte 1 - Active Directory e DFS Replication

Questa parte documenta la realizzazione di un ambiente Active Directory composto da due Domain Controller e la configurazione della replica DFS.

Attività svolte:

- Configurazione del dominio Active Directory.
- Installazione e configurazione del Domain Controller `SERVER01`.
- Aggiunta di `SERVER02` al dominio esistente.
- Promozione di `SERVER02` a Domain Controller aggiuntivo.
- Configurazione e verifica dei servizi DNS.
- Configurazione del Global Catalog.
- Verifica della topologia di replica di Active Directory.
- Configurazione e test di DFS Replication.
- Verifica della sincronizzazione del file `test01` da `SERVER01` a `SERVER02`.

**Nota tecnica:** la verifica della topologia di replica di Active Directory e il test di DFS Replication sono attività distinte e vengono documentate separatamente.

### Parte 2 - In preparazione

La seconda parte del progetto verrà documentata in una sezione separata, quando saranno state definite e realizzate le relative attività.

## Obiettivi del progetto

- Sviluppare competenze pratiche nell'amministrazione di Windows Server.
- Comprendere il funzionamento di Active Directory Domain Services.
- Gestire Domain Controller e servizi DNS.
- Comprendere e verificare la replica di Active Directory.
- Configurare e verificare DFS Replication.
- Documentare procedure, configurazioni e risultati dei test in un portfolio tecnico.

## Struttura del repository

La documentazione è organizzata in sezioni separate per ciascuna parte del progetto.

Ogni laboratorio può contenere:

- Documentazione tecnica.
- Procedure di configurazione.
- Schermate delle attività svolte.
- Verifiche e risultati dei test.

## Nota

Questo progetto è realizzato a scopo didattico e professionale in un ambiente virtualizzato.

Nella documentazione non verranno pubblicate password, credenziali o altre informazioni riservate.
