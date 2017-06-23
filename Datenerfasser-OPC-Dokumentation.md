## Übersicht

Initialisieren des Datenerfassers

[[/images/erfasser_sequenzdiagramm.PNG|alt=Sequenzdiagramm]]


## Datenstrukturen

```C
typedef struct{
    IG_Queue * queue;
    IG_Config * config;
    pthread_t erfasserThread;
    IG_Bool running;
} IG_Datenerfasser;
```
* `queue`: Referenz auf eine Queue
* `config`: Referenz für die Konfiguration des Erfassers 
* `erfasserThread`: Thread in dem der Datenerfasser laufen soll
* `Running`: Boolen welcher true oder false wird je nach Status des Clientthreads.

```c
typedef struct {
     IG_Datenversender * sender;  
     IG_Data * data;
     IG_Mqtt *stack;
} readThreadParams;
```
* `client`: Definiert vom open62541 Stack. Ist ein Pointer auf einen OPC Client
* `nodes`: Pointer auf ein Struct welches Informationen über die Knoten auf die zugegriffen werden soll hält (siehe unten).
* `erfasser`: Hält ein Struct welches wiederum Informationen hält (siehe oben).

```c
typedef struct{
    IG_UInt32 anzahlSub;
    IG_OPC_Subscription *subscriptions;
    IG_UInt32 * anzahlItemsArray;
    IG_OPC_Item **itemArray;
}IG_OPC_Nodes;
```
* `anzahlSub`: Anzahl der Subscriptions
* `Subscriptions`: Hält ein Array welches alle Subscriptions enthält
* `AnzahlItemsArray`: Hält ein Array welches Integers enthält. Diese beschreiben die Anzahl der Items in der jeweiligen Subscription.
* `ItemArray`: Ein zweidimensionales Array welche die nötigen Informationen zu jedem Item hält.

### Threadloop
```C
void start_OPC_Client_thread(void * parameter)
```
Diese Funktion ist die Threadfunktion, welche ein paar Parameter benötigt. Somit wird dem Thread ein Struct übergeben.

**Parameter:**
* `parameter` = IG_Datenerfasser_threadparamerters (struct)

**Rückgabewert:**
Keiner

### Initialisieren des Datenerfassers
```c
IG_Status init_erfasser(IG_Datenerfasser * erfasser)
```
Initialisiert einen Datenerfasser welcher übergeben werden muss.

**Parameter:**
* `erfasser` = IG_Datenerfasser

**Rückgabewert:**
Status ob Initialisierung erfolgreich war

### Stoppen der Threadloop
```c
void IG_Datenerfasser_stop(IG_Datenerfasser * erfasser)
```
Stoppt den Datenerfasser Thread. Erfasser welcher gestoppt werden soll muss übergeben werden.

**Parameter:**
* `erfasser` = IG_Erfasser

**Rückgabewert:**
Keiner

### Erstellen eines Datenerfassers
```c
IG_Datenerfasser * IG_Datenerfasser_create_nonBlocking(IG_Config * config)
```
Erstellt einen IG_Datenerfasser welcher eine IG_Queue vom Typ nonBlocking zugewiesen bekommt. Der Datenerfasser an sich 
wird mit der Konfiguration initialisiert welche der Funktion übergeben wird.

**Parameter:**
* `config` = IG_Config

**Rückgabewert:**
Eine Referenz auf einen IG_Datenerfasser 

### Löschen des Datenerfassers
```c
void IG_Datenerfasser_delete(IG_Datenerfasser * erfasser);
```
Gibt den allokierten Speicher des Datenerfasser wieder frei. Dazu muss der Datenerfasser selber der Funktion übergeben werden.

**Parameter:**
* `erfasser` = IG_Datenerfasser

**Rückgabewert:**
Keiner
