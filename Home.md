
![](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.001.png)Architekturbeschreibung

\- *StudyWeekly* –

![Ein Bild, das Design, Grafiken, Logo, Screenshot enthält.

Automatisch generierte Beschreibung](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.002.png)





**TECHNISCHE HOCHSCHULE MITTELHESSEN**
MIB14 – Softwareentwicklungsprojekt


**Gruppenmitglieder:**

Erdem Kardas			5365104

Dennis Bezusov		5353493

Tilo Jäkel				5431979

Tabea Kuhn			5377424


# **Inhalt**
[1. Einführung und Ziele	3](#_toc160115015)

[1.1 Aufgabenstellung	3](#_toc160115016)

[1.1 Qualitätsziele	4](#_toc160115017)

[1.1.1 Benutzbarkeit	4](#_toc160115018)

[1.1.2 Zuverlässigkeit	4](#_toc160115019)

[1.1.3 Funktionalität	4](#_toc160115020)

[1.2 Stakeholder	4](#_toc160115021)

[2. Randbedingungen	5](#_toc160115022)

[2.1 Technische Randbedingung	5](#_toc160115023)

[2.2 Organisatorische Randbedingung	5](#_toc160115024)

[3. Kontextabgrenzung	5](#_toc160115025)

[4. Lösungstrategie	6](#_toc160115026)

[5. Bausteinsicht	7](#_toc160115027)

[5.1 Verfeinerungsebene 1	7](#_toc160115028)

[5.1.1 StudyWeekly	8](#_toc160115029)

[5.2 Verfeinerungsebene 2	11](#_toc160115030)

[5.2.1 Whitebox zur Logik	11](#_toc160115031)

[6. Laufzeitsicht	14](#_toc160115032)

[Allgemeiner Verarbeitungsprozess StudyWeekly	14](#_toc160115033)

[Sequenzdiagramm Login StudyWeekly	14](#_toc160115034)

[Sequenzdiagramm Hauptseite StudyWeekly	14](#_toc160115035)

[7. Verteilungssicht	15](#_toc160115036)

[7.1 Detaillierte Beschreibung der Verteilungsicht	15](#_toc160115037)

[8. Querschnittliche Konzepte	16](#_toc160115038)

[8.1 Benutzeroberfläche	16](#_toc160115039)

[8.2 Persistenz	17](#_toc160115040)

[9. Entwurfsentscheidungen	18](#_toc160115041)

[10. Glossar	19](#_toc160115042)

[11. Literaturverzeichnis	20](#_toc160115043)





[Abbildung 1: Kontextabgrenzung	5](#_toc160115044)

[Abbildung 2: Vertiefungsbene 1	7](#_toc160115045)

[Abbildung 3: Vertiefungsebene -  StudyWeekly	8](#_toc160115046)

[Abbildung 4: Verfeinerungsebene 2 - Logik	11](#_toc160115047)

[Abbildung 5: Allgemeiner Verarbeitungsprozess von StudyWeekly	14](#_toc160115048)

[Abbildung 6: Sequenzdiagramm zum Login von StudyWeekly	14](#_toc160115049)

[Abbildung 7: Verteilungssicht	15](#_toc160115050)

[Abbildung 8: Model-View-ViewModel Architekturmuster	16](#_toc160115051)



[Tabelle 1: Stakeholder	4](#_toc160115052)

[Tabelle 2: Technische Randbedingungen	5](#_toc160115053)

[Tabelle 3: Organisatorische Randbedingungen	5](#_toc160115054)

[Tabelle 4: Kontextabgrezungstabelle	5](#_toc160115055)

[Tabelle 5: StudyWeekly Verfeinerungstabelle	8](#_toc160115056)

[Tabelle 6: GUI-Bausteine	9](#_toc160115057)

[Tabelle 7: Login-Bausteine	10](#_toc160115058)

[Tabelle 8: Logik-Bausteine	10](#_toc160115059)

[Tabelle 9: Datenbank-Bausteine	11](#_toc160115060)

[Tabelle 10: Whitebox zur Logik	11](#_toc160115061)

[Tabelle 11: Whitebox - Landing Page	12](#_toc160115062)

[Tabelle 12: Whitebox - Mitschriften	12](#_toc160115063)

[Tabelle 13: Whitebox - Kontoeinstellungen	12](#_toc160115064)

[Tabelle 14: Whitebox - Aufgaben	13](#_toc160115065)

[Tabelle 15: Whitebox - Module	13](#_toc160115066)

[Tabelle 16: Whitebox - Termine	13](#_toc160115067)

[Tabelle 17: Entwurfsentscheidungen	19](#_toc160115068)

[Tabelle 18: Glossar	19](#_toc160115069)


# <a name="_toc160115015"></a>**1. Einführung und Ziele**
Das vorliegende Dokument beschreibt die Architektur der Web-Anwendung „StudyWeekly“.

Diese Anwendung soll für Schüler, Studenten und Dozenten entwickelt werden, welche ihnen die Möglichkeit bietet, ihr Studium auf Wochenbasis effektiv zu konfigurieren und zu planen. Mit einer Vielzahl von Tools bietet die Plattform stets einen klaren Überblick über den aktuellen Studienverlauf. Studierende können ihre aktuellen Module eingeben und für jedes Modul Deadlines, Abgaben und Termine festlegen. Darüber hinaus besteht die Möglichkeit, zu jeder Veranstaltung detaillierte Mitschriften anzulegen. 

## <a name="_toc160115016"></a>**1.1 Aufgabenstellung**
Gemäß dem arc42-Modell sind funktionale Anforderungen eine bedeutende Kategorie von Anforderungen, die die erforderlichen Funktionen einer Software beschreiben. In diesem Kontext sollen die folgenden Funktionen implementiert werden: Erstellung, Bearbeitung und Löschung von Terminen; Erstellung, Bearbeitung und Löschung von Mitschriften; Erinnerung an anstehende Termine; Termine in Kalenderansicht anzeigen lassen.

Für die Benutzer sind zusätzliche Anforderungen vorgesehen: Es soll die Möglichkeit geben, einen individuellen Account zu erstellen und sich damit einzuloggen. Nach dem Einloggen sollen die Studierenden zur Hauptseite der Applikation weitergeleitet werden und dort ihren Kalender vorfinden. Die Applikation soll optisch dem Verwendungszweck entsprechen und eine Navigation mit verschiedenen Punkten anzeigen. Ein Benutzericon mit Informationen und Einstellungsmöglichkeiten sollen vorhanden sein. Es sollte einfach möglich sein, sich auszuloggen und Benachrichtigungen zu erhalten. Die Benutzer sollen ihre Blockzeiten und Module festlegen.

Des Weiteren ist vorgesehen, dass Informationen wie Login-Daten, die Blockzeiten, Termine usw. gespeichert werden sollen. Administratoren sollen die Befugnis haben, verschiedene Inhalte nachträglich zu ändern oder hinzuzufügen, Kategorien und Unterseiten zu erstellen, Rollen zuzuweisen und die Rechteverwaltung zu managen.


## <a name="_toc160115017"></a>**1.1 Qualitätsziele**
### <a name="_toc160115018"></a>**1.1.1 Benutzbarkeit**
Die Benutzeroberfläche der Web-Applikation muss für den Benutzer intuitiv verständlich und bedienbar sein.

### <a name="_toc160115019"></a>**1.1.2 Zuverlässigkeit**
Um Robustheit und Ausfallsicherheit zu gewährleisten, sollte die Software durch die Einbeziehung von Redundanz und eine geringe Kopplung gestaltet werden.

### <a name="_toc160115020"></a>**1.1.3 Funktionalität**
Die Sicherstellung von Datensicherheit und Zugriff erfolgt durch verschiedene Maßnahmen, darunter die Validierung über den internen User-Server als Schnittstelle. Durch diesen Prozess wird eine Session erzeugt, die es dem Client ermöglicht, auf seine Daten zuzugreifen. Zusätzlich werden Nutzerdaten serverseitig verarbeitet, um eine erhöhte Sicherheit zu gewährleisten.

## <a name="_toc160115021"></a>**1.2 Stakeholder**

|**Name/Rolle**|**Berührungspunkt**|**Notwendige Beteiligung**|
| :-: | :-: | :-: |
|Schüler/Student|Schüler einer jeweiligen Schule/Student einer jeweiligen Universität oder Hochschule|<p>- Möglichkeit Schule/Studium effektiv zu konfigurieren & planen</p><p>- Möchte einzelne Aktivitäten nach Dringlichkeit Priorisieren können<br>- Überblick über den aktuellen Schul- oder Studienverlauf</p>|
|Lehrer/Dozent|Lehrer der jeweiligen Schule/Dozent einer jeweiligen Universität oder Hochschule|- Möchte den professionellen Alltag besser organisieren und planen|

<a name="_toc160115052"></a>*Tabelle 1: Stakeholder*


# <a name="_toc160115022"></a>**2. Randbedingungen**
## <a name="_toc160115023"></a>**2.1 Technische Randbedingung**

|**ID**|**Randbedingung**|**Beschreibung**|
| :-: | :-: | :-: |
|TECH 1|Programmiersprache|Die Webanwendung soll mit JavaScript entwickelt werden|
|TECH 2|Betriebssystem|Die Entwicklung der Webanwendung soll plattformunabhängig erfolgen.|
|TECH 3|Datenbank|Die Daten sollen in einer Datenbank gespeichert werden.|

<a name="_toc160115053"></a>*Tabelle 2: Technische Randbedingungen*
## <a name="_toc160115024"></a>**2.2 Organisatorische Randbedingung**

|**ID**|**Randbedingung**|**Beschreibung**|
| :-: | :-: | :-: |
|ORG 1|Zeitliche Eingrenzung|Die Web-App muss bis zum 31.03.2024 fertig entwickelt werden|
|ORG 2|Budget|Die Web-App muss kostenfrei verlaufen|

<a name="_toc160115054"></a>*Tabelle 3: Organisatorische Randbedingungen*


# ![](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.003.png)![](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.004.png)<a name="_toc160115025"></a><a name="_toc160115044"></a>**3. Kontextabgrenzung**
#
|**Nachbarsysteme**|**Beschreibung**|
| :- | :-: |
|User|Der Benutzer verwendet die Webanwendung, um seine Studieninhalte zu organisieren. In diesem Zusammenhang kommuniziert die Webanwendung mit der Mongo-Datenbank, um auf den Benutzer-Account zugewiesene Einstellungen gespeichert und wiedergegeben werden können. Der Benutzer hat außerdem die Möglichkeit, sich Termine und Mitschriften anzusehen und diese anzupassen.|
|Administrator|Die Administrator:innen der Webanwendung haben dieselben Möglichkeiten wie normale Benutzer. Zusätzlich dazu haben Administrator:innen die Befugnis, nicht nur Inhalte zu betrachten, sondern auch die Rechte, systemeigene Inhalte anzupassen. Das bedeutet, dass der Administrator in der Lage ist, die systemeigenen Inhalte zu modifizieren, hinzuzufügen & zu löschen.|

<a name="_toc160115055"></a>*Tabelle 4: Kontextabgrezungstabelle*


# <a name="_toc160115026"></a>**4. Lösungstrategie**
Dieses Projekt hat hauptsächlich das Ziel, eine dynamische und plattformunabhängige Web-Applikation zu entwickeln. Für die Umsetzung dieser Web-App sind folgende Technologien vorgesehen:

\- HTML, CSS, JS

\- Vue JS (Vuetify 2)

\- MeteorJS

\- Mongo-DB

Die Entwicklung der Web-Applikation erfolgt unter Verwendung der JavaScript-Frameworks Meteor und Vue in Kombination. Vue wird als clientseitiges JavaScript-Webframework eingesetzt, um dynamische Benutzeroberflächen zu erstellen. Hierbei werden Komponenten aus der Kombination von HTML, CSS und JavaScript entwickelt, um die Benutzeroberfläche zu gestalten. Vue ermöglicht die effiziente Entwicklung von Komponenten, die jeweils in einer Datei untergebracht sind.

MeteorJS, ein Open-Source Full-Stack JavaScript Webframework, wird auf der Serverseite verwendet. Es ermöglicht die Entwicklung von Web-Applikationen in JavaScript und erleichtert die Pflege der Codebasis.

Die Benutzerdaten sollen in einer MongoDB-Datenbank abgespeichert werden. Meteor bietet hierfür eine geeignete serverseitige Datenbanklösung.

Die Auswahl dieser Technologien wurde unter Berücksichtigung der Stakeholder getroffen. Durch den Einsatz dieser Technologien kann plattformunabhängiger Code entwickelt werden, was den Zugang zur Webanwendung „StudyWeekly“ für alle Schüler/Studierenden und Lehrern/Dozierenden unabhängig vom Betriebssystem ermöglicht.


# <a name="_toc160115027"></a>**5. Bausteinsicht**

## ![](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.005.png)![](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.006.png)<a name="_toc160115028"></a><a name="_toc160115045"></a>**5.1 Verfeinerungsebene 1**





### <a name="_toc160115029"></a>**5.1.1 StudyWeekly**
![Ein Bild, das Text, Diagramm, Plan, Screenshot enthält.

Automatisch generierte Beschreibung](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.007.png)









![](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.008.png)


|<a name="_toc160115046"></a>**Kontextabgrenzung**|**StudyWeekly → Verfeinerung**|
| :-: | :-: |
|Bausteine|5\.1.1.1 GUI<br>5\.1.1.2 Login<br>5\.1.1.3 Logik<br>5\.1.1.4 Datenbank|
|Bausteine|<p>**Login:**</p><p>- Datenbank</p><p>**GUI:**</p><p>- Interaktion mit User</p><p>- Logik Funktionalitäten</p><p>- Login Funktion</p><p>**Logik:**</p><p>- Session Daten (von Login)</p><p>- Datenbank</p>|
|Überlegung|Das Streben nach minimaler Abhängigkeit hat zu diesem Entwurf geführt, der durch die Verringerung unnötiger Verknüpfungen zwischen den Systemkomponenten charakterisiert ist. Die entstandene Architektur zeichnet sich durch ein ausgewogenes Verhältnis von Komplexität und Klarheit aus und bildet somit eine robuste Basis für ein effizientes und zuverlässiges Softwaresystem.|

<a name="_toc160115056"></a>*Tabelle 5: StudyWeekly Verfeinerungstabelle*


#### **5.1.1.1 GUI** 

|**Name**|**GUI**|
| :-: | :-: |
|Zweck|Dieser Baustein hat zwei grundlegende Funktionen: Er stellt sicher, dass die vom Nutzer ausgewählten Daten angezeigt werden, und übernimmt die Verantwortung für die reibungslose Abwicklung aller mit der Darstellung verbundenen Aufgaben. Zusätzlich ist er für sämtlichen Zugriff auf die Daten verantwortlich, auf die der Nutzer gemäß seinen Berechtigungen Zugriff hat.|
|Schnittstellen|Einkommende Datenströme setzen sich aus Nutzereingaben wie Tastatur- und Mausereignissen sowie Skriptdaten zusammen. Ausgehende Datenströme beinhalten HTML-, CSS-, XML- und JavaScript-Code, der an den Nutzer übermittelt wird, sowie Maus- und Tastaturereignisse, die an den Anmeldeprozess und die Funktionen übermittelt werden.|
|Abhängigkeit|Für die Verarbeitung von Benutzereingaben und -befehlen ist eine Anmeldung und Funktionalität erforderlich.|
|Erfüllte <br>Anforderungen|Dieser Baustein hat die Aufgabe, die vom Nutzer ausgewählten Daten und Funktionen in grafischer und textueller Form zu präsentieren. Darüber hinaus fungiert er als Schnittstelle zwischen dem Nutzer und dem Baustein, der für die Verarbeitung der ausgewählten Daten verantwortlich ist. Auf diese Weise leitet er die Eingaben und Befehle des Nutzers an den entsprechenden Verarbeitungsbaustein weiter.|
|Variabilität|Integration des Login-Bausteins in die GUI, um die Kopplung zu reduzieren, was allerdings zu einer eingeschränkten Übersichtlichkeit führen kann. Einbindung des Funktionalitäts-Bausteins, um die Kopplung zu minimieren, was jedoch zu einer verringerten Übersichtlichkeit führen kann.|
|Offene Punkte|Bei einem Ausfall der Bausteine "Login" und/oder "Funktionalität" oder anderer abhängiger Bausteine können Betriebsstörungen im System auftreten.|

<a name="_toc160115057"></a>*Tabelle 6: GUI-Bausteine*
#### **5.1.1.2 Login**

|**Name**|**Login**|
| :-: | :-: |
|Zweck|Dieser Baustein stellt sicher, dass Session-Daten erstellt werden, wenn die GUI die korrekten Login-Daten empfängt. Er ist verantwortlich für die Durchführung der Aufgaben zur Validierung des Nutzers und zum Abgleich von Daten. Darüber hinaus koordiniert er sämtliche Zugriffe auf externe Benutzer-Login-Daten.|
|Schnittstellen|Dieser Baustein verarbeitet Nutzerdaten von der GUI und Nutzer-Login-Daten vom Server. Bei erfolgreicher Übermittlung der Login-Daten durch die GUI erstellt er Session-Daten. Der Baustein validiert die Nutzerdaten, verarbeitet Zugriffe auf externe Login-Daten und gibt als Ausgabe einen Request an den Server sowie eine Login-Validierungssession an die GUI und Funktionalität zurück.|
|Abhängigkeit|Um die von der GUI empfangenen Login-Daten zu überprüfen, benötigt der Baustein Zugriff auf die Nutzer-Login-Daten, die auf dem Server gespeichert sind. Diese externen Daten werden genutzt, um die eingegebenen Login-Daten abzugleichen und sicherzustellen, dass der Nutzer berechtigt ist, auf das System zuzugreifen.|
|Erfüllte <br>Anforderungen|Der Baustein ist verantwortlich für die Generierung von Session-Daten, wenn korrekte Login-Daten von der GUI empfangen werden. Diese Session-Daten enthalten Validierungsinformationen, die es dem Nutzer ermöglichen, auf die Funktionen des Systems zuzugreifen und auf die für diesen speziellen Nutzer zugänglichen Daten.|
|Variabilität|Das interne Insourcing einer Login-Datenbank würde die Abhängigkeit von externen Schnittstellen verringern, jedoch zusätzliche Kosten und Ressourcen erfordern. Das Outsourcing durch die Verwendung einer externen Schnittstelle wie CAS würde die Implementierung und Wartung des Login-Systems reduzieren, aber auch die Abhängigkeit von externen Schnittstellen erhöhen.|
|Offene Punkte|Ausfall der externen Login Daten DB|

<a name="_toc160115058"></a>*Tabelle 7: Login-Bausteine*
#### **5.1.1.2 Logik**

|**Name**|**Logik**|
| :-: | :-: |
|Zweck|Dieser Baustein hat die Aufgabe, die Interaktion zwischen der Nutzer-Funktionalität und der Datenbank, in der die Benutzerdaten gespeichert sind, zu erleichtern. Er stellt sicher, dass die Nutzerdaten gelesen und geschrieben werden können, und übernimmt die Verarbeitung und Aufbereitung dieser Daten. Der Baustein ermöglicht den Zugriff auf die Nutzer-DB-Daten, indem er Anfragen an die Datenbank sendet und empfängt.|
|Schnittstellen|Dieser Baustein bearbeitet Eingaben und Befehle von der GUI sowie Daten in primitiven oder objektorientierten Datentypen. Er ermöglicht es den Nutzern, die Systemfunktionalitäten zu nutzen, indem er mit der Nutzerdatenbank interagiert, Daten liest und schreibt und SQL-Befehle ausführt. Der Baustein kümmert sich ebenso um alle Zugriffe auf Nutzer-DB-Daten und gibt Daten als Objekte an die GUI zurück.|
|Abhängigkeit|Um die angeforderten Objekte von der GUI zu erstellen und zu übermitteln, müssen vorher die entsprechenden Daten aus der Datenbank abgerufen werden.|
|Erfüllte <br>Anforderungen|Dieser Baustein ist für die Verarbeitung und Aufbereitung von Daten verantwortlich. Er liest und schreibt Daten in die Datenbank und gewährleistet, dass die Nutzer die Funktionalitäten des Systems nutzen können. Die Eingaben für diesen Baustein sind GUI-Eingaben/Befehle und/oder primitiv- oder objektbasierte Daten.|
|Variabilität|Für die Validierung des Logins der User wird eine externe Nutzer-Login-Daten Datenbank genutzt.|
|Offene Punkte|Ausfall der Nutzerdaten Datenbank.|

<a name="_toc160115059"></a>*Tabelle 8: Logik-Bausteine*
#### **5.1.1.2 Datenbank**

|**Name**|**Datenbank**|
| :-: | :-: |
|Zweck|Dieser Baustein trägt die Verantwortung dafür, sicherzustellen, dass der Nutzer Zugriff auf seine zugänglichen Daten hat und führt die Aufgaben der Datenverwaltung durch. Außerdem kümmert er sich um sämtliche Zugriffe auf die Nutzerdaten, auf die der Nutzer berechtigt ist.|
|Schnittstellen|Dieser Baustein hat die Aufgabe, die Nutzerdaten sicher und zuverlässig zu verwalten und den Nutzerzugriff auf seine eigenen Daten zu gewährleisten. Er führt alle erforderlichen Aufgaben zur Datenverwaltung durch und ist verantwortlich für sämtliche Zugriffe auf die Daten, auf die der Nutzer zugreifen kann. Konkret empfängt dieser Baustein Datenbankbefehle im SQL-Format und gibt Daten zurück, die durch diese Befehle abgefragt wurden.|
|Abhängigkeit|Benötigt eingehende DB-Befehle, um entsprechende Nutzer-Daten bereitzustellen.|
|Erfüllte <br>Anforderungen|Dieser Baustein ermöglicht die Anpassung, eine externe Datenbank für die Bereitstellung von Nutzerdaten zu verwenden. Dadurch können Abhängigkeiten von einer internen Datenbank reduziert und die Skalierbarkeit sowie die Leistung verbessert werden.|
|Variabilität|Für die Validierung des Logins der User wird eine externe Nutzer-Login-Daten Datenbank genutzt.|

<a name="_toc160115060"></a>*Tabelle 9: Datenbank-Bausteine*

## <a name="_toc160115030"></a>**5.2 Verfeinerungsebene 2**
![](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.009.png)

<a name="_toc160115047"></a>*Abbildung 4: Verfeinerungsebene 2 - Logik*
### <a name="_toc160115031"></a>**5.2.1 Whitebox zur Logik**

|**Verfeinerungsebene 1**|**Logik → Verfeinerung**|
| :-: | :-: |
|Bausteine|5\.2.1.1 Landing Page <br>5\.2.1.2 Mitschriften<br>5\.2.1.3 Kontoeinstellungen<br>5\.2.1.4 Aufgaben<br>5\.2.1.5 Module<br>5\.2.1.6 Termine|
|Bausteine|<p>- Die lokalen Logik-Bausteine sind alle abhängig vom Zugriff auf die Datenbank.</p><p>- Die grafische Darstellung (GUI) der Daten ist abhängig von der Bereitstellung von Inhalten und Funktionalitäten durch die lokalen Logik-Bausteine.</p>|
|Überlegung|Das Streben nach minimaler Abhängigkeit führte zu diesem Entwurf, der durch die Reduzierung unnötiger Verbindungen zwischen den Systembausteinen gekennzeichnet ist. Die resultierende Architektur zeichnet sich durch ein ausgewogenes Verhältnis von Komplexität und Klarheit aus und bietet somit eine robuste Grundlage für ein effizientes und zuverlässiges Softwaresystem.|

<a name="_toc160115061"></a>*Tabelle 10: Whitebox zur Logik*
#### **5.2.1.1 Landing Page** 

|**Name**|**Landing Page**|
| :-: | :-: |
|Zweck|<p>- zuständig für die Bereitstellung von Schnellverknüpfungen zu verschiedenen Bereichen der Web-App</p><p>- gewährleistet, dass der Nutzer über die aktuelle Kalenderwoche informiert wird</p><p>- sorgt dafür, dass dem Benutzer eine Übersicht der anstehenden Aufgaben bereitgestellt wird</p>|
|Schnittstellen|<p>Eingehend: GUI-Befehle, Daten (aus der Datenbank)</p><p>Ausgehend: Daten (Verweis auf eine andere Seite)</p>|
|Abhängigkeiten|Um zu einer anderen Seite der Web-App zu gelangen, muss der Nutzer GUI-Befehle/Aktionen durchführen. Die mit der ausgeführten Aktion verknüpften Daten werden aus der Datenbank abgerufen.|
|Erfüllte Anforderungen|Die User haben eine Übersicht der einzelnen Bestandteile der Web-App|
|Variabilität|Das Festlegen der Blockzeiten und hinzufügen von Terminen|

<a name="_toc160115062"></a>*Tabelle 11: Whitebox - Landing Page*
#### **5.2.1.2 Mitschriften**

|**Name**|**Mitschriften**|
| :-: | :-: |
|Zweck|<p>Verantwortlich dafür, dass der Nutzer Mitschriften erstellen, bearbeiten, und löschen kann</p><p>Erledigt die Aufbereitung der in der Datenbank gespeicherten Mitschrift-Daten des Nutzers</p>|
|Schnittstellen|<p>Eingehend: GUI-Befehle, Mitschriften-Daten (aus der Datenbank)</p><p>Ausgehend: Mitschriften-Objekte</p>|
|Abhängigkeiten|<p>Um die Mitschriften an die GUI zu senden, müssen die entsprechenden. Mitschriften-Daten aus der Datenbank abgerufen werden.</p><p>Um Mitschriften zu erstellen sind GUI-Befehle/Aktionen erforderlich.<br>Mitschriften sind von den Modulen abhängig.</p>|
|Erfüllte Anforderungen|Ermöglicht das Erstellen und die Modifikation von Mitschriften.|
|Variabilität|Ergänzungen wie die Datumsformatierung je nach Standort soll möglich sein.|

<a name="_toc160115063"></a>*Tabelle 12: Whitebox - Mitschriften*
#### **5.2.1.3 Kontoeinstellungen**

|**Name**|**Kontoeinstellungen**|
| :-: | :-: |
|Zweck|Verantwortlich dafür, dass der Benutzer sein Konto anpassen kann. |
|Schnittstellen|<p>Eingehend: GUI-Befehle, Konto-Daten (aus der Datenbank)</p><p>Ausgehend: Konto-Objekte.</p>|
|Abhängigkeiten|Um Nutzerdaten zu verändern, werden diese an die Datenbank weitergeleitet.<br>Aktuellen Kontodaten werden aus der Datenbank in die GUI geladen.|
|Erfüllte Anforderungen|- dient dem Nutzer zum Anpassen des Kontos |
|Variabilität|Die momentanen Kontodaten werden angezeigt.|

<a name="_toc160115064"></a>*Tabelle 13: Whitebox - Kontoeinstellungen*

#### **5.2.1.4 Aufgaben**

|**Name**|**Aufgaben**|
| :-: | :-: |
|Zweck|<p>Verantwortlich dafür, dass der Nutzer Aufgaben erstellen, bearbeiten, und löschen kann</p><p>Erledigt die Aufbereitung der in der Datenbank gespeicherten Aufgaben-Daten des Nutzers</p>|
|Schnittstellen|<p>Eingehend: GUI-Befehle, Aufgaben-Daten (aus der Datenbank)</p><p>Ausgehend: Aufgaben-Objekte</p>|
|Abhängigkeiten|<p>Um die Aufgaben an die GUI zu senden, müssen die entsprechenden Aufgaben-Daten aus der Datenbank abgerufen werden.</p><p>Um Aufgaben zu erstellen sind GUI-Befehle/Aktionen erforderlich.<br>Aufgaben sind von den Modulen abhängig.</p>|
|Erfüllte Anforderungen|Ermöglicht das Erstellen und die Modifikation von Aufgaben.|
|Variabilität|Benutzereingabe eines Datums als Fristende der Aufgabe |

<a name="_toc160115065"></a>*Tabelle 14: Whitebox - Aufgaben*
#### **5.2.1.5 Module** 

|**Name**|**Module**|
| :-: | :-: |
|Zweck|Der Nutzer legt benutzerdefinierte Module an|
|Schnittstellen|<p>Eingehend: GUI-Befehle, Modul-Daten (aus der Datenbank)</p><p>Ausgehend: Modul-Objekte</p>|
|Abhängigkeiten|<p>Um die Module an die GUI zu senden, müssen die entsprechenden Modul-Daten aus der Datenbank abgerufen werden.</p><p>Um Module zu erstellen sind GUI-Befehle/Aktionen erforderlich.</p>|
|Erfüllte Anforderungen|Das Anlegen, Bearbeiten oder Löschen von bestimmten Modulen|
|Variabilität||
<a name="_toc160115066"></a>*Tabelle 15: Whitebox - Module*
#### **5.2.1.6 Termine**

|**Name**|**Termine**|
| :-: | :-: |
|Zweck|<p>Verantwortlich dafür, dass der Nutzer Termine erstellen, bearbeiten, und löschen kann</p><p>Erledigt die Aufbereitung der in der Datenbank gespeicherten Termin-Daten des Nutzers</p>|
|Schnittstellen|<p>Eingehend: GUI-Befehle, Termine-Daten (aus der Datenbank)</p><p>Ausgehend: Termine-Objekte</p>|
|Abhängigkeiten|<p>Um die Aufgaben an die GUI zu senden, müssen die entsprechenden Termin-Daten aus der Datenbank abgerufen werden.</p><p>Um Termine zu erstellen sind GUI-Befehle/Aktionen erforderlich.</p>|
|Erfüllte Anforderungen|Ermöglicht das Erstellen und die Modifikation von Terminen.|
|Variabilität|Erkennungsfarbe des Termins kann frei gewählt werden.|

<a name="_toc160115067"></a>*Tabelle 16: Whitebox - Termine*




# <a name="_toc160115032"></a>**6. Laufzeitsicht**
## <a name="_toc160115033"></a>**Allgemeiner Verarbeitungsprozess StudyWeekly** 

![](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.010.png)![](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.011.png)








## <a name="_toc160115048"></a><a name="_toc160115034"></a>**Sequenzdiagramm Login StudyWeekly**

![](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.012.png)![Ein Bild, das Text, Diagramm, parallel, Reihe enthält.

Automatisch generierte Beschreibung](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.013.png)















## <a name="_toc160115049"></a><a name="_toc160115035"></a>**Sequenzdiagramm Hauptseite StudyWeekly**
Zur besseren Übersicht: <https://prnt.sc/qnCkxV0KJrsw>
# <a name="_toc160115036"></a>**7. Verteilungssicht**
![Ein Bild, das Diagramm, Rechteck, Entwurf, Design enthält.

Automatisch generierte Beschreibung](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.014.png)

<a name="_toc160115050"></a>*Abbildung 7: Verteilungssicht*

## <a name="_toc160115037"></a>**7.1 Detaillierte Beschreibung der Verteilungsicht**
Die Aufteilung der Präsentationsschicht gestaltet sich wie folgt: Die Vue.js-Anwendung ist im Client-Browser integriert. Dieser Client-Browser sendet HTTP-Anfragen an den MeteorJS-Webserver in der Anwendungsschicht. Der Webserver empfängt und verarbeitet die HTTP-Anfragen, leitet sie an die MongoDB-Datenbank in der Datenspeicherschicht weiter, und ruft dort die angeforderten oder zu aktualisierenden Daten ab. Die Rückgabe dieser Daten erfolgt durch den MeteorJS-Webserver über TCP/IP und das MongoDB Wire Protocol. Das MongoDB Wire Protocol ist im Node.js-Treiber implementiert, welcher einen direkten Austausch zwischen Server und Datenbank ermöglicht und von MeteorJS als native Integration für MongoDB genutzt wird. Die vom MeteorJS-Webserver erhaltenen Daten werden anschließend an den Client-Browser weitergeleitet, wo sie mit Vue.js gerendert werden.


# <a name="_toc160115038"></a>**8. Querschnittliche Konzepte**	
## <a name="_toc160115039"></a>**8.1 Benutzeroberfläche**
Die Benutzer haben die Möglichkeit, innerhalb der Web-App sowohl über grafische als auch textuelle Benutzeroberflächen nach Daten zu suchen, sie anzusehen und zu bearbeiten.

Für die Gestaltung der grafischen Benutzeroberfläche wird in der Entwicklung das clientseitige JavaScript-Webframework Vue verwendet.



![](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.015.png)![Mastering Android MVVM Architecture: Developers' Guide | by mutebi brian |  Medium](Aspose.Words.c38fa3fa-d5f2-493b-8123-30f223022342.016.png)<a name="_toc160115051"></a>Vue folgt dem Model-View-ViewModel (MVVM) Architekturmuster, das eine abgewandelte Version des klassischen Model-View-Control (MVC) Musters ist.

Im MVVM werden die verschiedenen Komponenten der Logik in drei Kategorien unterteilt: Model, View und ViewModel.

In diesem Muster ist der Einstiegspunkt in die Anwendung die Ansicht (View).

Die View repräsentiert die grafische Benutzeroberfläche (GUI) und ist für die Darstellung der Informationen verantwortlich. Dabei werden die Informationen aus dem ViewModel genutzt und visuell dargestellt. Im ViewModel sind alle Funktionalitäten enthalten, die direkt mit dem Benutzer interagieren. Außerdem kann die View Veränderungen an das ViewModel mitteilen, die unter anderem durch Benutzer-Click-Events ausgelöst werden.

Das Model enthält die Geschäftslogik und übernimmt Aufgaben, die mit der Datenhaltung zusammenhängen. So kann es Daten aus der MongoDB-Datenbank für die Web-App bereitstellen oder Daten annehmen und zum Speichern an MongoDB weitergeben.

Da das Model und die View nicht direkt miteinander kommunizieren können, wird ein Controller benötigt. Vue übernimmt die Rolle des Controllers, indem es die ViewModel-Schicht nutzt.

Der Controller bzw. das ViewModel ist der Vermittler zwischen dem Model und der View. Es ist für die Datenmanipulation und Aktualisierung verantwortlich. Im ViewModel ist die Logik enthalten, die für die visuelle Repräsentation der Daten notwendig ist. Es kann in beide Richtungen sowohl mit der View als auch mit dem Model kommunizieren. Um die benötigten Daten für die grafische Darstellung zu kennen, werden Benutzeraktionen beobachtet und die erforderlichen Informationen vom Model angefordert und an die View weitergegeben. Ebenso werden erhaltene Informationen von der Oberfläche an das Model weitergegeben. Das ViewModel kann zur Laufzeit auch neue oder modifizierte Daten an die View weiterleiten, um dem Benutzer stets die aktuellen Informationen zu präsentieren.

Quelle: <https://medium.com/@mutebibrian256/mastering-android-mvvm-architecture-developers-guide-3271e4c8908b>
## <a name="_toc160115040"></a>**8.2 Persistenz**
Im Wesentlichen gewährt eine Webanwendung ihren Benutzern Zugang zu einem permanenten Datensatz, der verändert werden kann. Ob Sie nun eine Liste von Aufgaben verwalten oder ein Auto bestellen, das Sie abholen möchten, Sie interagieren mit einer beständigen, jedoch ständig wechselnden Datenschicht. In Meteor wird diese Datenschicht in MongoDB gespeichert, wobei ein Satz zusammengehöriger Daten als „Collection“ bezeichnet wird. In Meteor greifen Sie über Collections auf MongoDB zu, was sie zum primären Persistenzmechanismus für die App-Daten macht.

In einer herkömmlichen, HTTP-basierten Webanwendung kommunizieren der Client und der Server in einer „Anfrage-Antwort“-Weise. Normalerweise stellt der Client RESTful-HTTP-Anforderungen an den Server und empfängt als Antwort HTML- oder JSON-Daten. Es gibt keine Möglichkeit für den Server, Daten an den Client zu „pushen“, wenn Änderungen am Backend vorgenommen werden.

Meteor basiert von Grund auf auf dem Distributed Data Protocol (DDP), um die Datenübertragung in beide Richtungen zu ermöglichen. Beim Erstellen einer Meteor-App müssen Sie keine REST-Endpunkte einrichten, um Daten zu serialisieren und zu senden. Stattdessen erstellen Sie Veröffentlichungsendpunkte, die Daten vom Server zum Client übertragen können. In Meteor ist eine Veröffentlichung eine benannte API auf dem Server, die eine Reihe von Daten erstellt, die an einen Client gesendet werden. Ein Client initiiert ein Abonnement, das eine Verbindung zu einer Veröffentlichung herstellt, und empfängt diese Daten. Diese Daten bestehen aus einem ersten Batch, der gesendet wird, wenn das Abonnement initialisiert wird, und dann aus inkrementellen Aktualisierungen, wenn sich die veröffentlichten Daten ändern. Ein Abonnement kann also als eine Reihe von Daten betrachtet werden, die sich im Laufe der Zeit ändern. In der Regel führt dies dazu, dass ein Abonnement eine serverseitige MongoDB-Collection und den clientseitigen Minimongo-Cache dieser Collection „überbrückt“.

Um Collections zu verwenden, müssen Sie auf dem Client eine Subskription dafür erstellen. Dazu rufen Sie Meteor.subscribe() mit dem Namen der Publikation auf. Wenn Sie dies tun, wird ein Abonnement für diese Veröffentlichung geöffnet, und der Server beginnt mit dem Senden von Daten über die Leitung, um sicherzustellen, dass Ihre Client-Sammlungen aktuelle Kopien der von der Veröffentlichung angegebenen Daten enthalten. Meteor.subscribe() gibt auch ein „Abonnement-Handle“ mit einer Eigenschaft namens .ready() zurück. Dies ist eine reaktive Funktion, die true zurückgibt, wenn die Veröffentlichung als bereit markiert ist (entweder rufen Sie this.ready() explizit auf oder der anfängliche Inhalt eines zurückgegebenen Cursors wird gesendet).

# <a name="_toc160115041"></a>**9. Entwurfsentscheidungen**

|**Datum und Entscheider**|**Entscheidung**|**Gründe und Konsequenzen**|
| :-: | :-: | :-: |
|26\.01.2024<br>Tabea, Dennis, Tilo & Erdem|Es wurde beschlossen, dass die Landing Page die momentane Kalenderwoche wiedergibt.|**Grund:** Der Kalender widerspiegelt die Zentralfunktion der Webanwendung. <br>**Konsequenz:** Der Nutzer hat dadurch eine direkte Übersicht über den Kalender.|
|26\.01.2024<br>Tabea, Dennis, Tilo & Erdem|Es wurde beschlossen, dass der Kalender in der Wochenansicht angezeigt wird. |**Grund: Die** Stundenpläne werden im Allgemeinen in der Wochenansicht dargestellt<br>**Konsequenz:** Der Nutzer hat eine Übersicht über die Woche und es werden Überschneidungen von Terminen vermieden.|
|26\.01.2024<br>Tabea, Dennis, Tilo & Erdem|Es wurde beschlossen, dass die Aufgaben im Navigationsbereich nach Dringlichkeit sortiert werden.|**Grund:** Ein Überblick über die Aufgaben ist relevant für ein erfolgreiches Studium.<br>**Konsequenz:** Der Nutzer sollte mühelos feststellen können, welche Aufgabe die höchste Priorität hat.|
|26\.01.2024<br>Tabea, Dennis, Tilo & Erdem|Es wurde beschlossen, dass es neben der Kalenderansicht, auch eine Modulansicht existiert.|**Grund:** Für die Nachbereitung bietet sich eine Auflistung der Module als sinnvoller an als lediglich die Kalenderansicht allein.<br>**Konsequenz:** Der Nutzer erhält eine listenartige Übersicht seiner Module.|
|26\.01.2024<br>Tabea, Dennis, Tilo & Erdem|Es wurde beschlossen, dass beim Aufrufen eines einzelnen Moduls die Mitschriften und Aufgaben jeweils in einer Liste aufgeführt werden.|**Grund:** Die Mitschriften und Aufgaben sind für ein Modul gleichermaßen relevant.<br>**Konsequenz:** Dies führt zu einer verbesserten Benutzererfahrung, da die Informationen leichter zugänglich und strukturiert präsentiert werden.|

<a name="_toc160115068"></a>*Tabelle 17: Entwurfsentscheidungen*
# <a name="_toc160115042"></a>**10. Glossar**

|**Begriff**|**Bedeutung**|
| :- | :- |
|**Termin**|Sammelbezeichnung für alle Ereignisse unabhängig von ihrer Terminkategorie.|
|**Blockzeiten**|Beschreibt die Zeiten, in die der Studiumsalltag eingeteilt ist.|
|**Block**|Zeitslot von einer Uhrzeit bis zu einer Uhrzeit, in dem modulbezogene Veranstaltungen stattfinden können.|
|**Modul**|Ein Fach eines Studiums.|
|**Mitschrift**|Notizen, welche während eines Termins angefertigt werden|
|**Aufgabe**|Eine Tätigkeit, welche bis zu einem gewissen Zeitpunkt abgeschlossen sein muss.|
|**Klausur**|Ist ein gesonderter Termin, dessen Zeitpunkt wie bei einer Aufgabe behandelt wird|
|**Wochenkalender**|Persönliche Anzeige der momentanen Woche inkl. Termine.|
|**Konto**|Ein Nutzerkonto ist eine individuelle digitale Identität, die es einem Benutzer ermöglicht, sich auf einer Plattform anzumelden und personalisierte Funktionen oder Dienste in Anspruch zu nehmen.|
|**Login**|Der "Login" bezeichnet den Vorgang, bei dem sich ein Benutzer durch Eingabe von Anmeldeinformationen, wie Benutzername und Passwort, auf einer Plattform authentifiziert und Zugriff auf sein Nutzerkonto erhält.|
|**Registrierung**|Die "Registrierung" ist der Prozess, bei dem ein Nutzer neue persönliche Informationen bereitstellt, um ein Nutzerkonto auf einer Plattform zu erstellen und darauf zuzugreifen.|
|**MongoDB**|Ist eine Datenbank|
|**Router**|Verarbeitet eingehende HTTP-Anforderungen und führt die entsprechend aus (Routing von HTTP-Anforderungen).|
|**Collections**|Collections werden für Live-Updates verwendet. Sie sind eine abstrakte Darstellung von Datenbanktabellen. Diese werden z.B von MeteorJS verwendet, um auf Daten zuzugreifen. So können Änderungen in Echtzeit im Client-Browser wiedergegeben werden.|
|**TECH**|technisch|
|**ORG**|organisatorisch|
|**Navigation**|Die Navigation einer Webseite bezieht sich auf die organisierte Struktur und die Interaktionsmöglichkeiten, die es Benutzern ermöglichen, durch die verschiedenen Abschnitte und Inhalte der Website zu navigieren.|

<a name="_toc160115069"></a>*Tabelle 18: Glossar*

# <a name="_toc160115043"></a>**11. Literaturverzeichnis**
Siedersleben, J. (2002). *Softwaretechnik: Praxiswissen für Software-Ingenieure*.

Balzert, H. (2009). Lehrbuch der Softwaretechnik: Basiskonzepte und Requirements Engineering. In *Spektrum Akademischer Verlag eBooks*. https://doi.org/10.1007/978-3-8274-2247-7

























Seite 20 von 20

