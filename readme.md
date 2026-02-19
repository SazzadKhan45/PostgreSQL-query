-- Query 1: JOIN

SELECT

- FROM bookings b
  INNER JOIN users u
  ON b.user_id = u.user_id
  INNER JOIN vehicles v
  ON b.vehicle_id = v.vehicle_id
  WHERE u.user_name = 'Bob'
  AND v.name = 'Toyota Corolla';

-- Query 2: EXISTS

SELECT \*
FROM vehicles
WHERE status != 'rented';

-- Query 3: WHERE

SELECT \*
FROM vehicles
WHERE status = 'available'
AND type = 'car';

-- Query 4: GROUP BY and HAVING

SELECT v.name, COUNT(b.id) AS total_bookings
FROM vehicles v
JOIN bookings b ON v.id = b.vehicle_id
GROUP BY v.id, v.name
HAVING COUNT(b.id) > 2;
