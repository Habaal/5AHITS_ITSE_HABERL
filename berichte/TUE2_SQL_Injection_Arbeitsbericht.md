# TÜ2 SQL Injection – North Pole Task Tracker
## Arbeitsbericht

**Name:** Martin Haberl, Samael Kraml

**Klasse:** 5AHITS 

**Datum:** 21.12.2026

**Resource-ID:** `3621456a-b774-4b8b-9a02-7accd652b742`

**Link zur Aufgabenstellung:** (Aufgabenstellung)[https://www.franzmatejka.at/htl/doc/ITSI_5/itsi5-lecture/05_sqli_task_tracker.html]

---

## 1. Einleitung

Ziel der Aufgabe war es, die absichtlich verwundbare Webanwendung „North Pole Task Tracker“ mittels SQL Injection anzugreifen. Konkret sollten zwei Ziele erreicht werden:

1. Anmeldung ohne gültiges Passwort (Authentication Bypass)
2. Auslesen der Aufgabenliste eines anderen Benutzers und Finden der Flag im Format `HHC{...}`

Die Anwendung lief unter:
```
http://10.10.10.112:8082/?id=3621456a-b774-4b8b-9a02-7accd652b742
```

---

## 2. Vorbereitung und Erkundung

Zuerst wurde eine eigene UUIDv4 als Resource-ID erzeugt, damit eine isolierte Sandbox zur Verfügung steht.

**[Screenshot 1: Erzeugen der UUID (Terminal oder Browser-Konsole)]**

Anschließend wurde die Anwendung im Burp-Browser geöffnet und die HTTP-History beobachtet.

**Feststellungen bei der Erkundung:**
- Es gibt eine Login-Seite mit den Parametern `username` und `password` (POST-Request).
- Nach erfolgreichem Login erscheint eine TODO-Liste mit Suchfunktion.
- Die Resource-ID wird als URL-Parameter `?id=` mitgeführt.
- Ein einfacher Test mit dem Zeichen `'` zeigte, dass die Anwendung auf SQL-Injection reagiert.

**[Screenshot 2: Login-Seite im Browser]**  
**[Screenshot 3: Login-Request in der Burp HTTP-History]**

---

## 3. Login umgehen (Authentication Bypass)

### 3.1 Vorgehen

Beim normalen Absenden des Login-Formulars erschien die Meldung „Only alphanumeric characters are allowed“. Diese Prüfung lief clientseitig (JavaScript) und konnte daher durch Abfangen des Requests in Burp umgangen werden.

Der Request wurde in den Repeater geschickt. Nach mehreren Versuchen stellte sich heraus, dass der Server den `username` strenger prüft als das `password`-Feld. Der erfolgreiche Payload wurde daher im **password**-Feld eingesetzt.

### 3.2 Verwendeter Payload

```http
username=test&password=' OR 1=1) -- 
```

### 3.3 Erklärung der SQL-Abfrage

Die ursprüngliche Abfrage sah vermutlich so aus:

```sql
SELECT * FROM users 
WHERE (username = 'test' AND password = 'EINGABE')
```

Nach dem Einsetzen des Payloads wurde daraus:

```sql
SELECT * FROM users 
WHERE (username = 'test' AND password = '' OR 1=1) -- ')
```

**Warum die Bedingung wahr wird:**
- Durch das Schließen der Klammer und das Einfügen von `OR 1=1` wird die logische Verknüpfung verändert.
- `AND` hat eine höhere Rangfolge als `OR`. Die Bedingung wird daher ausgewertet wie:
  `(username = 'test' AND password = '') OR 1=1`
- Da `1=1` immer wahr ist, liefert die gesamte WHERE-Klausel für jede Zeile `TRUE`.
- Der Rest der Abfrage wird durch `--` auskommentiert.

**[Screenshot 4: Erfolgreicher Login-Request im Repeater mit Payload]**  
**[Screenshot 5: Response nach erfolgreichem Login (Weiterleitung / TODO-Liste)]**

---

## 4. Fremde Aufgabenliste auslesen (Authorization Bypass)

### 4.1 Vorgehen

Nach dem Login wurde eine normale Suche durchgeführt und der entstandene Request in den Repeater übernommen. Der Suchparameter war verwundbar gegenüber SQL Injection.

### 4.2 Verwendeter Payload

```http
' OR 1=1 -- 
```

(URL-kodiert, z. B. `%27+OR+1%3D1+--+`)

### 4.3 Erklärung der SQL-Abfrage

Die ursprüngliche Abfrage sah vermutlich so aus:

```sql
SELECT * FROM tasks 
WHERE user_id = <eigene-id> AND item LIKE '%SUCHBEGRIFF%'
```

Nach dem Einsetzen des Payloads wurde daraus:

```sql
SELECT * FROM tasks 
WHERE user_id = <eigene-id> AND item LIKE '%' OR 1=1 -- %'
```

**Warum die Bedingung wahr wird:**
- Das `LIKE`-Literal wird durch das Hochkomma geschlossen.
- Durch `OR 1=1` wird die Einschränkung auf die eigene `user_id` unwirksam.
- Wegen der Rangfolge von `AND` und `OR` wird die Bedingung wahr für alle Zeilen.
- Der Kommentar `--` entfernt den Rest der ursprünglichen Abfrage.

### 4.4 Ergebnis

Die Response enthielt Aufgaben mehrerer Benutzer (`user_id: 1` und `user_id: 2`).  
In einem Eintrag von `user_id: 2` wurde die Flag gefunden:

```
HHC{y0u_f0und_s0m30n3_3ls3s_t0d0_l1st}
```

Zusätzlich erschien der Header `X-HHC-Completion: true`.

**[Screenshot 6: Such-Request im Repeater mit Payload]**  
**[Screenshot 7: Response mit fremden Aufgaben und Flag]**  
**[Screenshot 8 (optional): Header X-HHC-Completion: true]**

---

## 5. Gegenmaßnahmen

### 5.1 Vermutete SQL-Abfragen nach dem Payload

**Login:**
```sql
SELECT * FROM users 
WHERE (username = 'test' AND password = '' OR 1=1) -- ')
```
→ Die Bedingung ist durch `OR 1=1` immer wahr (siehe Erklärung in Abschnitt 3.3).

**Suche:**
```sql
SELECT * FROM tasks 
WHERE user_id = <eigene-id> AND item LIKE '%' OR 1=1 -- %'
```
→ Die Filterung auf den eigenen Benutzer wird durch `OR 1=1` ausgehebelt (siehe Abschnitt 4.3).

Die Rangfolge von `AND` (höher) und `OR` (niedriger) ist entscheidend dafür, dass die Injection in beiden Fällen funktioniert.

### 5.2 Clientseitige vs. serverseitige Prüfung

Eine Prüfung mit JavaScript im Browser ist **keine** Sicherheitsmaßnahme. Jeder Angreifer kann den Request abfangen (z. B. mit Burp Suite) und die Prüfung einfach umgehen. Clientseitige Validierung dient nur der Benutzerfreundlichkeit.

In diesem Fall gab es auch eine serverseitige Prüfung (besonders auf dem `username`-Feld). Diese war jedoch unvollständig: Das `password`-Feld wurde nicht gleich streng geprüft, und die eigentliche SQL-Abfrage verwendete unsichere String-Verkettung. Dadurch konnte die serverseitige Prüfung umgangen werden.

### 5.3 Prepared Statements (parametrisierte Abfragen)

Prepared Statements verhindern SQL Injection, indem die SQL-Struktur fest vorgegeben wird und Benutzereingaben nur als **Daten** (nicht als Code) übergeben werden. Die Datenbank unterscheidet klar zwischen Befehl und Wert.

**Beispiel in Python (sqlite3):**

```python
# Unsicher (String-Verkettung – verwundbar)
cursor.execute(
    f"SELECT * FROM users WHERE username = '{username}' AND password = '{password}'"
)

# Sicher (Prepared Statement)
cursor.execute(
    "SELECT * FROM users WHERE username = ? AND password = ?",
    (username, password)
)
```

Die Platzhalter `?` werden durch die übergebenen Werte ersetzt, ohne dass SQL-Syntax interpretiert wird.

### 5.4 Authentication und Authorization

Die beiden Lücken umgehen zwei unterschiedliche Sicherheitsmechanismen:

| Mechanismus       | Bedeutung                          | Wo in der Anwendung          | Wie umgangen                      |
|-------------------|------------------------------------|------------------------------|-----------------------------------|
| **Authentication**   | Wer bist du?                      | Login                        | SQL Injection im Login-Formular  |
| **Authorization**    | Was darfst du sehen/tun?          | Suche / Aufgabenliste        | SQL Injection in der Suchfunktion|

**Authentication** stellt die Identität eines Benutzers fest.  
**Authorization** entscheidet, auf welche Ressourcen dieser Benutzer zugreifen darf.

Die Anwendung hat beide Mechanismen versucht umzusetzen (Login-Prüfung und Filterung nach `user_id`), jedoch durch die Verwendung von String-Verkettung in den SQL-Abfragen unwirksam gemacht.

---

## 6. Fazit

Die Aufgabe hat gezeigt, wie gefährlich unsichere SQL-Abfragen sind. Bereits einfache Payloads reichten aus, um sowohl die Authentifizierung als auch die Autorisierung zu umgehen. Besonders deutlich wurde, dass clientseitige Prüfungen keinen Schutz bieten und dass Prepared Statements die zentrale Gegenmaßnahme gegen SQL Injection darstellen.

Die Flag wurde erfolgreich gefunden:
```
HHC{y0u_f0und_s0m30n3_3ls3s_t0d0_l1st}
```

---

## Anhang – Verwendete Payloads

| Stelle     | Payload                  |
|------------|--------------------------|
| Login      | `' OR 1=1) -- `          |
| Suche      | `' OR 1=1 -- `           |
```

Die Datei ist fertig:

**Datei:** ￼render_file￼file_pathￛ/home/workdir/artifacts/TUE2_SQL_Injection_Arbeitsbericht.md￼

Du kannst sie herunterladen. Ersetze nur noch `[Dein Name]`, `[Deine Klasse]` und `[Datum]` und füge deine Screenshots an den markierten Stellen ein.
