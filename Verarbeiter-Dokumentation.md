# Anforderung
Es soll ermöglicht werden zu entscheiden in welchen Abständen gewissen Daten vom Gateway abgeschickt werden.
Zudem soll das Gateway Vorort Kennzahlen bestimmen, damit mögliche Empfänger der Daten dies selber nicht zu erledigen haben.
# Lösung
Ein Baustein der Anhand einer Konfigurationsdatei bestimmt in welchen Intervallen Daten weitergeleitet werden und was für Kennzahlen bestimmt werden.
Die zu verarbeitenden Daten werden dabei aus unserer eigenen Queue geholt. Wir haben uns bewusst für eine Queue entschieden und gegen eine Datenbank oder Ähnliches. Dadurch soll unser System auch auf embedded devices mit wenig Speicher lauffähig und performant sein. Zum Beispiel ist das vom Router (IRF2000 Serie von ads-Tec) verwendete Speichermedium nicht ausgelegt für viele Lese- und Schreibzugriffe. 
# Umsetzung
Realisiert wurde dies mithilfe eines „Verarbeiter“. Dieser Baustein besteht aus mehrere Structs und Funktionen.
Deklaration und Definition in der verarbeiter.h und Implementierung in der verarbeiter.c.
## Deklaration und Definition
Zugriff zum Baustein erfolgt über das Struct IG_Verarbeiter, dieser besitzt folgende Felder:
```c
typedef struct{
    IG_Config * config;
    IG_Datenversender * sender;
    IG_Datenerfasser * erfasser;
    pthread_t th_loop;
    IG_Bool running;
} IG_Verarbeiter;
```
* `config`: Verweis auf die Konfiguration des Verarbeiters
* `sender`: Verweis auf den Versender
* `erfasser`: Verweis auf den Erfasser
* `th_loop`: Deskriptor für den PThread
* `running`: Variable zur Steuerung der Arbeitsschleife

Die Struct's IG_Config, IG_Datenversender, IG_Datenerfasser werden in anderen Kapiteln beschrieben.

Die Konfiguration wird beim Initialisieren des Verarbeiters eingelesen. 
Diese erzeugt Regeln für gewissen eingehende Daten. Bezeichnet werden diese Regeln als IG_Rule. Diese sind Struct's und haben folgende Felder:
```c
typedef struct __IG_Rule IG_Rule;
struct __IG_Rule{
	IG_RuleType rule;
	IG_Int32 outputId;
	IG_funcPtr function;
	IG_DateTime deadline;
	IG_DateTime interval;
	IG_UInt32 size;	// Number of Data
	IG_Data * data;
};
```
* `rule`: Feld um zu bestimmen welche Regelfunktion zugewiesen wird
* `outputId`: Feld um ausgehende Pakete entsprechende ID zuzuweisen
* `function`: Pointer auf Funktion die auf Daten angewandt wird
* `deadline`: Zeitstempel der bestimmt wann Daten zum Senden fällig sind
* `interval`: Wert um neue Werte für deadline zu bestimmen
* `size`: Anzahl an Daten die die Regeln beinhaltet
* `data`: Pointer auf die zu Versenden Daten

Zum Verwalten dieser Regeln wird ein übergeordnetes Struct, eine „Regelmenge“, verwendet
```c
typedef struct{
	IG_Int32 inputId;
	IG_Datatype datatype;
	IG_UInt32 ruleSize; //number of rules in this RuleSet
	IG_Rule * rules;    // pointer to an array of rules	
} IG_Input_RuleSet;
```
Ein IG_Rule kann im Moment folgende IG_RuleTyp haben:
```c
typedef enum{
	IG_RULE_TRANSMIT,
	IG_RULE_AVG,
	IG_RULE_MAX,
	IG_RULE_MIN
} IG_RuleType;
```
Für den Thread der Parallel arbeiten soll um die Daten zu verarbeiten wird folgendes Struct verwendet.
Dieser enthält wichtige Parameter für den Thread.
```c
typedef struct{
	IG_Verarbeiter * verarbeiter;
	IG_UInt32 ruleSetSize;
	IG_Input_RuleSet* ruleSetArray;
} IG_WorkLoopArgs;
```
## Funktionen
Für das Arbeiten mit dem Verarbeiter stehen folgende Funktionen zur Verfügung
### Erzeugen eines Verarbeiters
Zum Erzeugen eines Verarbeiters
```c
IG_Verarbeiter * IG_Verarbeiter_create(IG_Config * config, IG_Datenversender * sender, IG_Datenerfasser * erfasser)
```
Die Funktion allokiert entsprechend Speicher für den Verarbeiter und weist entsprechend die Konfiguration, Sender und 
Erfasser diesem zu.

**Parameter:**
* `config`	=	Pointer auf die IG_Config des Verarbeiters
* `sender`	=	Pointer auf den IG_Datenversender, an den die Daten weitergegeben werden
* `erfasser`	= 	Pointer auf den IG_Datenerfasser, der dem Verarbeiter Daten liefert

**Rückgabewert:**
Pointer auf ein IG_Verarbeiter Struct.

***

### Initialisieren eines Verarbeiters
Initialisierung und Starten eines Verarbeiters.
```c
IG_Status  IG_Verarbeiter_init (IG_Verarbeiter * verarbeiter)
```
Die Funktion liest aus einer Konfiguration die vorhandenen Regeln und erzeugt entsprechend die IG_Rule’s und IG_Input_RuleSet‘s für den Verarbeiter. Anschließend wird der Verarbeiter gestartet.

**Parameter:**
* `verarbeiter`	= 	Pointer auf den zu initialisierenden und startenden Verarbeiter.

**Rückgabewert:**
Status ob alles korrekt verlaufen ist.

***

### Initialisieren der Regeln
Initialisierung der Regeln eines Verarbeiters.
```c
void IG_Verarbeiter_initFunktionen(IG_Input_RuleSet * ruleSetArray, IG_UInt32 ruleSetSize) 
```
Die Funktion geht durch alle Regeln aller Regelmengen durch und weist entsprechend die Regelfunktion an die Regel zu. 

**Parameter:**
* `ruleSetArray`= 	Pointer auf den zu initialisierenden Regeln
* `ruleSetSize`	=	Anzahl der Regelmengen

**Rückgabewert:**
Keiner

***

### Löschen eines Verarbeiters
Zum Erzeugen eines Verarbeiters
```c
void IG_Verarbeiter_delete (IG_Verarbeiter * verarbeiter)
```
Die Funktion löscht einen Verarbeiter und gibt dessen Speicher frei.

**Parameter:**
* `verarbeiter`	= 	Pointer auf den zu löschenden Verarbeiter

**Rückgabewert:**
Keiner

***

### Stoppen eines Verarbeiters
Zum Planmäßigen Stoppen eines Verarbeiters
```c
void IG_Verarbeiter_stop (IG_Verarbeiter * verarbeiter)
```
Die Funktion meldet dem Verarbeiter zu stoppen und wartet dann bis dieser gestoppt ist.

**Parameter:**
* `verarbeiter`	= 	Pointer auf den zu löschenden Verarbeiter

**Rückgabewert:**
Keiner

***

### Anwenden von Regelmengen
Zum Anwenden eines IG_InputRuleSets auf einen Datensatz vom Erfasser.
```c
void IG_Verarbeiter_applyRules(IG_Data * data, IG_InputRuleSet * ruleSetArray, IG_UInt32 ruleSetSize)
```
Die Funktion sucht anhand der Input-ID der Daten die entsprechende Regelmenge und wendet mit Hilfe der IG_Verarbeiter_applyRule diese an die Daten an.

**Parameter:*
* `data`	= 	Pointer auf die Daten
* `ruleSetArray`=	Pointer auf den Array der Regelmengen
* `ruleSetSize`	=	Anzahl der Regelmengen

**Rückgabewert:**
Keiner

***

### Anwenden von Regeln
Zum Anwenden von IG_Rule‘s auf einen Datensatz vom Erfasser.
```c
void IG_Verarbeiter_applyRule(IG_Data * data, IG_ * ruleSet)
```
Die Funktion wendet eine Regelmenge auf einen Datensatz an.

**Parameter:**
* `data`	= 	Pointer auf die Daten
* `ruleSet`	=	Pointer auf die Regelmenge

**Rückgabewert:**
Keiner

***

### Überprüfung der Sendeintervalle
Zum Überwachen der Deadline’s innerhalb der Regeln 
```c
void IG_Verarbeiter_checkIntervals(IG_Input_RuleSet * ruleSetArray, UInt32 ruleSetSize, IG_Queue * queue)
```
Die Funktion überprüft ob ein Datensatz der Regeln fällig zum Senden ist.
Bei überzogener Deadline wird ein IG_Data erzeugt und mit entsprechenden Wert versehen an den Versender geschickt.
Versendet werden die Daten noch im JSON Format.

**Parameter:**
* `ruleSetArray`= 	Pointer auf das Array mit den Regelmengen
* `ruleSetSize`	=	Anzahl der Regelmengen im Array
* `queue`	=	Pointer auf die IG_Queue des Versenders.

**Rückgabewert:**
Keiner

***

### Anwenden von Regeln
Zum Anwenden von IG_Rule‘s auf einen Datensatz vom Erfasser.
```c
void IG_Verarbeiter_applyRule(IG_Data * data, IG_ * ruleSet)
```
Die Funktion wendet eine Regelmenge auf einen Datensatz an.

**Parameter:**
* `data`	= 	Pointer auf die Daten
* `ruleSet`	=	Pointer auf die Regelmenge

**Rückgabewert+e:**
Keiner

***

### Kodierung der Daten in das JSON Format
Umwandeln der Daten in das JSON Format
```c
IG_Char*	IG_Verarbeiter_encodeToJSON(IG_Data * data) 
```
Die Funktion wandelt Daten in einen JSON String um. 

**Parameter:**
* `data`	= 	Pointer auf Daten die ins JSON Format umgewandelt werden.

**Rückgabewert:**
Pointer auf ein IG_Char Array welches den JSON String beinhaltet.

***

### Arbeitsschleife des Verarbeiters
Die Arbeitsschleife die beim Start des Verarbeiters ausgeführt wird.
```c
void * IG_Workloop (void * argument)
```
Die Funktion beinhaltet die Endlosschleife für den Verarbeiter. Diese holt sich ständig Daten aus der Queue des Erfassers und wendet die Regeln an dieser an.
Im Anschluss wird überprüft ob irgendwelche Regeln senden müssen.

**Parameter:**
* `verarbeiter`	= 	Pointer auf den zu initialisierenden und startenden Verarbeiter.

**Rückgabewert:**
Keiner



