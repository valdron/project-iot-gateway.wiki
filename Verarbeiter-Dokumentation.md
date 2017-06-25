# Anforderung
Es soll ermöglicht werden zu entscheiden in welchen Abständen gewissen Daten vom Gateway abgeschickt werden.
Zudem soll das Gateway Vorort Kennzahlen bestimmen, damit mögliche Empfänger der Daten dies selber zu erledigen haben.
# Lösung
Ein Baustein der Anhand einer Konfigurationsdatei bestimmt in welchen Intervallen Daten weitergeleitet werden und was für Kennzahlen bestimmt werden.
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