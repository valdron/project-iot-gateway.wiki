# Anforderung
Implementierung einer Möglichkeit die Konfigurationsdateien einzulesen und diese
auf einfache Weiße nutzen zu können.

# Lösung
Für jedes Modul das auf eine der Konfigurationsdateien zugreifen muss werden
eigene Funktionen erstellt, welche die zugehörigen Informationen aus der
eingelesenen Konfigurationsdatei extrahieren und entsprechend zurückgeben.
Zusätzlich wird für manche Module eine eigene Datenstruktur erstellt um die
entsprechenden Daten einfacher zurückzuliefern.

# Umsetzung
Benutzen einer xml-Library um die Konfigurationsdateien einzulesen und mit
ihnen zu arbeiten. Als Library nutzen wir libxml2. Implementierung einer
allgemeinen Konfigurationsstruktur sowie spezifischen Funktionen für diese und für
jedes Modul.

## IG_Config
### Erstellen von IG_Config
**IG_Config:**

Datenstruktur welche eine eingelesene Konfigurationsdatei darstellt.
```c
typedef struct{
    IG_ConfigType type;
    xmlDocPtr ptr;
} IG_Config;
```
* `type`: Enum welches darstellt um was für eine Konfiguration es sich handelt. (Für welches Modul)
* `ptr`: Datentyp von libxml2 Pointer auf die eingelesene Konfigurationsdatei

**IG_ConfigResponse:**

Datenstruktur welche nach einer Konfigurationsabfrage zurückgegeben wird.
```c
typedef struct{
    IG_UInt32 responseAmount;
    void * data;
} IG_ConfigResponse;
```
* `responseAmount`: Länge des Resultsets
* `ptr`: Pointer auf Resultset

### Erstellen eines IG_Config
```c
IG_Config * IG_Config_create(char * filename, IG_ConfigType type);
```
Die Funktion sucht nach einer Datei mit dem Namen im Parameter und liest diese
ein. Die Funktion untersucht ebenfalls ob es sich um die korrekte Datei handelt
indem sie die Root-Node des XML-Baums mit der erwarteten vergleicht.

**Parameter:**
* `type`= Beschreibt welche Art von Config eingelesen werden soll.
* `filename` = Der Dateiname der Datei der eingelesen werden soll

**Rückgabewert:**
Gibt einen Pointer auf die auf dem Heap erstellte Datenstruktur zurück

### Löschen von IG_Config
```c
void IG_Config_delete(IG_Config * conf)
```
Die Funktion löscht ein Configstruct und gibt den benötigten Speicher wieder frei.

**Parameter:**
* `conf`: Pointer auf das Configstruct welches gelöscht werden soll

**Rückgabewert:**
Keiner

### Auslesen eines Attributes einer bestimmten Node
```c
IG_Status IG_Config_get_node_attribute(IG_Config * config,
                                       const unsigned char * xpath,
                                       const unsigned char * attr,
                                       unsigned char ** attr_res);
```
Sucht mit einem XPATH-String nach einer Node und einem zugehörigen Atrribute
und schreibt diesen String in den übergebenen Pointer. Falls es mehr als eine
zutreffende Node gibt wird einfach die erste aus dem Resultset benutzt. Falls es
kein Attribut auf der Node gibt wird IG_STATUS_BAD zurückgegeben und der
Pointer wird nicht bearbeitet.

**Parameter:**
* `config`: Das Config-Struct welches benutzt werden soll
* `xpath`: Der Xpath-String der benutzt werden soll um die Node zu finden
* `attr`: Der Name des Attributes von dem man den Wert benutzen will
* `attr_res`: Ein Pointer auf den String in den der Rückgabewert geschrieben werden soll (wird neu allokiert).

**Rückgabewert:**
Es wird der Status zurückgegeben ob alles richtig funktioniert hat.

## IG_Config OPC
Deklarationen spezifisch für das OPC-Modul.

**IG_OPC_Subscription:**

```c
typedef struct {
    IG_UInt32 OPC_subId;
    IG_UInt32 subscription_id ;
    IG_UInt32 timeintervalms ;
} IG_OPC_Subscription;
```
* `OPC_subId`: For the OPC_Client to identify it
* `subscription_id`: To identify it within the xmlfile when getting the items
* `timeintervalms`: Interval with which this subscription shall be used

**IG_OPC_Item:**
```c
typedef struct {
    IG_UInt32   monId;
    IG_UInt32   to_sub_id   ;
    IG_UInt32   nodeid      ;
    IG_Id       internal_id ;
    IG_Queue    *queue;
} IG_OPC_Item;
```
* `monId`: For the OPC_Client
* `to_sub_id`: The sub_id it belongs to  
* `nodeid`: The OPC UA Nodeid    
* `internal_id`: The Internal id it corresponds to
* `queue`: A pointer to the queue where incoming data is written to

### Einlesen von OPC Subscriptions
```c
IG_Status IG_Config_OPC_get_subscriptions(IG_Config * config,
                                          IG_ConfigResponse * response);
```
Liest die OPC_Subscriptions aus der Konfigurationsdatei ein und schreibt sie als
Array in den Pointer auf die ConfigResponse.

**Parameter:**
* `config`: Das Config-Struct welches benutzt werden soll
* `response`: Pointer auf eine ConfigResponse in die das Ergebnis geschrieben werden soll.

**Rückgabewert:**
Status ob alles richtig funktioniert hat.

### Einlesen von OPC Subscriptions
```c
IG_Status IG_Config_OPC_get_items(IG_Config * config,
                                  IG_ConfigResponse * response,
                                  IG_Uint32 subid);
```

Liest die OPC_Items für die Subscription mit der zugehörigen subid aus der
Konfigurationsdatei ein und schreibt sie als Array in den Pointer auf die
ConfigResponse.

**Parameter:**
* `config`: Das Config-Struct welches benutzt werden soll
* `response`: Pointer auf eine ConfigResponse in die das Ergebnis geschrieben werden soll.
* `subid`: Die id der Subscription für die die Items gelesen werden sollen

**Rückgabewert:**
Status ob alles richtig funktioniert hat.

### Einlesen des Verbindungsstrings
```c
IG_Status IG_Config_OPC_get_conn_string(IG_Config * config,
                                        IG_ConfigResponse * response);
```
Es wird der komplette Verbindungsstring als String in die Configresponse
geschrieben.

Formatbeispiel: „tcp://localhost:16667“

**Parameter:**
* `config`: Das Config-Struct welches benutzt werden soll
* `response`: Pointer auf eine ConfigResponse in die das Ergebnis geschrieben werden soll.

**Rückgabewert:**
Status ob alles richtig funktioniert hat.


## IG_Config MQTT

**IG_Config_MQTT_ClientConfig:**

Datenstruktur die alle Verbindungsinformationen für den MQTT-Client enthält:

```c
typedef struct {
    unsigned char * conn_string;
    unsigned char * client_name;
    IG_UInt32       qos_level;
} IG_Config_MQTT_ClientConfig;
```
* `conn_string`: Verbindungsstring
* `client_name`: Mqtt clientname
* `qos_level`: Quality of service level

### Einlesen eines Topic für die zugehörige interne ID
```c
IG_Status IG_Config_MQTT_get_topic(IG_Config * config,
                                   IG_Id id,
                                   IG_ConfigResponse * response);
```
Schreibt den Topicstring in die ConfigResponse.

**Parameter:**
* `config`: Das Config-Struct welches benutzt werden soll
* `response`: Pointer auf eine ConfigResponse in die das Ergebnis geschrieben werden soll.
* `id`: Interne id

**Rückgabewert:**
Status ob alles richtig funktioniert hat.

### Einlesen der Client Configuration
```c
IG_Status IG_Config_MQTT_get_ClientConfig(IG_Config * config,
                                          IG_ConfigResponse * response);
```
Liest die verschiedenen Informationen für den MQTT-Clienten ein und erstellt das
entsprechende Struct und schreibt es in die ConfigResponse

**Parameter:**
* `config`: Das Config-Struct welches benutzt werden soll
* `response`: Pointer auf eine ConfigResponse in die das Ergebnis geschrieben werden soll.

**Rückgabewert:**
Status ob alles richtig funktioniert hat.

## IG_Config Verarbeiter
Deklarationen der Structs in der Dokumentation des Verarbeitermoduls.

### Einlesen der Verarbeitungsregelsets
```c
IG_Status IG_Config_Verarbeiter_get_RuleSets(IG_Config* conf,
                                             IG_ConfigResponse * res);
```
Liest die alle RuleSets aus der Config datei ein und gibt diese als array in der
ConfigResponse zurück.

**Parameter:**
* `config`: Das Config-Struct welches benutzt werden soll
* `response`: Pointer auf eine ConfigResponse in die das Ergebnis geschrieben werden soll.

**Rückgabewert:**
Status ob alles richtig funktioniert hat.

### Einlesen der Verarbeitungsregeln
```c
IG_Status IG_Config_Verarbeiter_get_Rules(IG_Config* conf,
                                          IG_ConfigResponse * res,
                                          IG_Uint32 inid);
```
Liest alle Rules für eine bestimmte Interne Id ein und gibt diese als Array in
der ConfigResponse zurück.

**Parameter:**
* `config`: Das Config-Struct welches benutzt werden soll
* `response`: Pointer auf eine ConfigResponse in die das Ergebnis geschrieben werden soll.
* `inid`: Die interne Id für die alle Regeln gesucht werden

**Rückgabewert:**
Status ob alles richtig funktioniert hat.

## IG_Config Main
Spezielle Funktionen für die Hauptkonfiguration des Programms

### Dateinamen für andere Konfigurationen einlesen
```c
IG_Status IG_Config_Main_get_filename(IG_Config * config,
                                      IG_ConfigResponse * response,
                                      unsigned char * configtag);
```
Liest den entsprechenden dateinamen ein.

**Parameter:**
* `config`: Das Config-Struct welches benutzt werden soll
* `response`: Pointer auf eine ConfigResponse in die das Ergebnis geschriebenwerden soll.
* `configtag`: der Name der XMLNode in dem der Dateiname gespeichert ist

**Rückgabewert:**
Status ob alles richtig funktioniert hat.
