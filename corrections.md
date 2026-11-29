# Corrections : Projet SQL "Réservations de vols" (animateur)

Toutes ces requêtes ont été exécutées et validées avec les `assert` du notebook.
À ne partager qu'après que les membres ont essayé.

---

## Partie 1 : créer les tables

### Table `flights`

```sql
CREATE TABLE flights (
    id             INTEGER PRIMARY KEY,
    flight_number  TEXT NOT NULL,
    origin         TEXT NOT NULL,
    destination    TEXT NOT NULL,
    departure_time TEXT NOT NULL,
    arrival_time   TEXT NOT NULL,
    aircraft       TEXT,
    capacity       INTEGER,
    price_eur      REAL
);
```

### Table `bookings`

```sql
CREATE TABLE bookings (
    id           INTEGER PRIMARY KEY,
    passenger_id INTEGER REFERENCES passengers(id),
    flight_id    INTEGER REFERENCES flights(id),
    booking_date TEXT,
    seat_class   TEXT CHECK(seat_class IN ('economy', 'business', 'first')),
    seat_number  TEXT,
    status       TEXT CHECK(status IN ('confirmed', 'cancelled', 'pending'))
);
```

---

## Partie 2 : requêtes de base

### Requête 1 : vols au départ de Kinshasa (14 résultats)

```sql
SELECT flight_number, destination, departure_time, price_eur
FROM flights
WHERE origin = 'kinshasa'
ORDER BY departure_time;
```

### Requête 2 : vols à moins de 100 euros (6 résultats)

```sql
SELECT flight_number, destination, price_eur
FROM flights
WHERE price_eur < 100
ORDER BY price_eur ASC;
```

### Requête 3 : la passagère Tanaka

```sql
SELECT *
FROM passengers
WHERE last_name = 'Tanaka';
```

---

## Partie 3 : la mission

### Étape 1 : état des réservations (16 confirmed, 2 cancelled, 1 pending)

```sql
SELECT status, COUNT(*) AS count
FROM bookings
GROUP BY status
ORDER BY count DESC;
```

### Étape 2 : chiffre d'affaires par destination

```sql
SELECT f.destination,
       SUM(f.price_eur) AS total_revenue,
       COUNT(*)         AS nb_bookings
FROM bookings b
INNER JOIN flights f ON b.flight_id = f.id
WHERE b.status = 'confirmed'
GROUP BY f.destination
ORDER BY total_revenue DESC;
```

### Étape 3 : demande récurrente (plus d'une réservation)

```sql
SELECT f.destination,
       SUM(f.price_eur) AS total_revenue,
       COUNT(*)         AS nb_bookings
FROM bookings b
INNER JOIN flights f ON b.flight_id = f.id
WHERE b.status = 'confirmed'
GROUP BY f.destination
HAVING COUNT(*) > 1
ORDER BY total_revenue DESC;
```

Résultat attendu : New York JFK (3280 euros, 5 réservations) et Paris CDG (388 euros, 4 réservations).

### Étape 4 : passagers du vol AF5501

```sql
SELECT p.first_name, p.last_name, b.seat_class, b.seat_number
FROM bookings b
INNER JOIN passengers p ON b.passenger_id = p.id
INNER JOIN flights f    ON b.flight_id = f.id
WHERE f.flight_number = 'AF5501'
  AND b.status = 'confirmed';
```

Résultat attendu : Bernard (first), Thomas (business), Tanaka (first), Smith (business).

### Étape 5 : clients sans réservation

```sql
SELECT p.first_name, p.last_name
FROM passengers p
LEFT JOIN bookings b ON b.passenger_id = p.id
WHERE b.id IS NULL;
```

Résultat attendu : Noah Leroy.

### Étape 6 : vols plus chers que la moyenne

```sql
SELECT flight_number, destination, price_eur
FROM flights
WHERE price_eur > (SELECT AVG(price_eur) FROM flights)
ORDER BY price_eur DESC;
```

### Étape 7 : clients avec au moins 2 réservations

Version GROUP BY + HAVING :

```sql
SELECT p.first_name, p.last_name, COUNT(*) AS nb_bookings
FROM passengers p
INNER JOIN bookings b ON b.passenger_id = p.id
GROUP BY p.id, p.first_name, p.last_name
HAVING COUNT(*) >= 2
ORDER BY nb_bookings DESC;
```

Version sous-requête :

```sql
SELECT p.first_name, p.last_name,
       (SELECT COUNT(*) FROM bookings b WHERE b.passenger_id = p.id) AS nb_bookings
FROM passengers p
WHERE (SELECT COUNT(*) FROM bookings b WHERE b.passenger_id = p.id) >= 2;
```

Résultat attendu : Martin, Bernard, Smith, Dubois, Moreau (2 réservations chacun).

### Conclusion : requête du graphique

Identique à l'étape 3.

---

## Erreurs fréquentes à surveiller

| Symptôme | Cause probable | Solution |
|---|---|---|
| `table passengers already exists` | Cellule relancée deux fois | Kernel > Restart, puis tout relancer dans l'ordre |
| `syntax error near ...` dans un CREATE TABLE | Virgule oubliée entre deux colonnes, ou virgule après la dernière | Vérifier les virgules ligne par ligne |
| `no such table: flights` | Cellule de création non exécutée | Exécuter les cellules dans l'ordre |
| `KeyError: 'count'` (étape 1) | Colonne non nommée | Ajouter `AS count` |
| `misuse of aggregate` | `COUNT(*) > 1` écrit dans le WHERE | Utiliser `HAVING` après le `GROUP BY` |
| Trop de résultats à l'étape 2 | Oubli du filtre `status = 'confirmed'` | Ajouter le WHERE |
| 5 passagers au lieu de 4 (étape 4) | Réservations annulées ou en attente incluses | Filtrer sur `confirmed` |
| `Exercice validé` jamais affiché | Un `assert` échoue : lire le message d'erreur | Comparer avec le nombre de lignes attendu |

## Rappel : ordre logique d'une requête

`SELECT` > `FROM` > `JOIN` > `WHERE` > `GROUP BY` > `HAVING` > `ORDER BY`
