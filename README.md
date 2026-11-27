# Active Directory -- Laboratori Windows Server

## Panoramica

Questo repository raccoglie laboratori pratici dedicati
all'amministrazione di Microsoft Windows Server 2022 e ai servizi di
Active Directory.

L'obiettivo è progettare, configurare, verificare e documentare scenari
di infrastruttura IT in un ambiente virtualizzato, sviluppando
competenze pratiche nell'amministrazione dei server, nella gestione dei
domini, nei servizi DNS e nella replica dei dati.

## Ambiente di laboratorio

-   **Sistema operativo:** Windows Server 2022 Standard Evaluation
-   **Virtualizzazione:** VMware
-   **Servizio directory:** Active Directory Domain Services (AD DS)
-   **Dominio di laboratorio:** `destronet.local`
-   **Server:** `SERVER01` e `SERVER02`

> Tutte le configurazioni descritte in questo repository fanno
> riferimento a un ambiente di laboratorio virtualizzato.

## Laboratori

### Parte 1 -- Active Directory e replica DFS

Questa parte documenta la realizzazione di un ambiente Active Directory
con due Domain Controller e la configurazione della replica DFS.

Attività svolte:

-   Configurazione del dominio Active Directory.
-   Configurazione del Domain Controller `SERVER01`.
-   Aggiunta di `SERVER02` al dominio esistente.
-   Promozione di `SERVER02` a Domain Controller aggiuntivo.
-   Configurazione dei servizi Active Directory e DNS.
-   Configurazione del Global Catalog.
-   Verifica della topologia di replica di Active Directory.
-   Configurazione della replica DFS.
-   Test di replica bidirezionale di file e cartelle tra i due server.

**Nota:** la verifica della topologia di replica di Active Directory e i
test di replica DFS sono attività distinte. La documentazione dei test
specificherà i risultati effettivamente verificati.

### Parte 2 -- Siti geografici Active Directory: Italia e Australia

**Stato: pianificata**

La seconda parte estenderà il laboratorio simulando un'infrastruttura
distribuita geograficamente tra Italia e Australia.

Attività previste:

-   Creazione e configurazione di siti Active Directory distinti.
-   Associazione delle subnet ai rispettivi siti.
-   Configurazione dei collegamenti tra siti (Site Links).
-   Analisi e verifica della replica di Active Directory tra siti.
-   Progettazione e configurazione di DFS Namespace.
-   Verifica dell'accesso alle risorse condivise tra le sedi.

## Obiettivi del progetto

-   Sviluppare competenze pratiche nell'amministrazione di Windows
    Server.
-   Comprendere il funzionamento di Active Directory Domain Services.
-   Gestire Domain Controller e servizi DNS.
-   Configurare e verificare la replica di Active Directory e DFS.
-   Progettare un'infrastruttura distribuita su più sedi.
-   Documentare attività, configurazioni e test in un portfolio tecnico.

## Struttura del repository

La documentazione sarà organizzata in sezioni separate per ciascuna
parte del progetto, con guide, schermate, diagrammi e risultati dei
test.

## Nota

Questo progetto è realizzato a scopo didattico e professionale in un
ambiente virtualizzato. Nella documentazione non verranno pubblicate
password, credenziali o altre informazioni riservate.
