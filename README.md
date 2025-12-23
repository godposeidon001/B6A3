# Vehicle Booking System – SQL Queries

This repository contains a set of SQL queries designed for a **Vehicle Booking System** database.  
The queries demonstrate the use of **JOINs, subqueries, filtering, grouping, and aggregation** to retrieve meaningful data from relational tables.

---

## 📂 Database Tables Used

- **users** – stores customer information  
- **vehicles** – stores vehicle details  
- **bookings** – stores booking records linking users and vehicles  

---

## 🧾 SQL Queries Included

### 1️⃣ Booking Details with Customer and Vehicle Information
Retrieves booking details along with the customer name and vehicle name using `INNER JOIN`.

```sql
SELECT 
    b.booking_id,
    u.name AS customer_name,
    v.name AS vehicle_name,
    b.start_date,
    b.end_date,
    b.status
FROM bookings b
INNER JOIN users u ON b.user_id = u.user_id
INNER JOIN vehicles v ON b.vehicle_id = v.vehicle_id;
```

### 2️⃣ Vehicles That Have Never Been Booked
Finds vehicles that do not appear in the bookings table using `NOT EXISTS`.

```sql
SELECT *
FROM vehicles v
WHERE NOT EXISTS (
    SELECT 1
    FROM bookings b
    WHERE b.vehicle_id = v.vehicle_id
);
```

### 3️⃣ Available Vehicles of Type Car
Filters vehicles that are currently available and of type `car`.

```sql
SELECT *
FROM vehicles
WHERE status = 'available'
AND type = 'car';
```

### 4️⃣ Vehicles Booked More Than Two Times
Counts the number of bookings per vehicle and returns only those booked more than twice.

```sql
SELECT 
    v.name AS vehicle_name,
    COUNT(b.booking_id) AS total_bookings
FROM bookings b
INNER JOIN vehicles v ON b.vehicle_id = v.vehicle_id
GROUP BY v.name
HAVING COUNT(b.booking_id) > 2;
```

## 🛠 Concepts Demonstrated

```bash
INNER JOIN
NOT EXISTS subquery
WHERE clause filtering
GROUP BY and HAVING
Aggregate functions (COUNT)
```

## 👨‍🎓 Author
Syed Sowad Ephraim Ali  
godposeidon001@gmail.com
