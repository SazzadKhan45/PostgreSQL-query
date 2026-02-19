<!-- -- Query 1: JOIN -->

SELECT

- FROM bookings b
  INNER JOIN users u
  ON b.user_id = u.user_id
  INNER JOIN vehicles v
  ON b.vehicle_id = v.vehicle_id
  WHERE u.user_name = 'Bob'
  AND v.name = 'Toyota Corolla';

<!-- -- Query 2: EXISTS -->

SELECT \*
FROM vehicles
WHERE status != 'rented';

<!-- -- Query 3: WHERE -->

SELECT \*
FROM vehicles
WHERE status = 'available'
AND type = 'car';

<!-- -- Query 4: GROUP BY and HAVING -->

SELECT v.name, COUNT(b.id) AS total_bookings
FROM vehicles v
JOIN bookings b ON v.id = b.vehicle_id
GROUP BY v.id, v.name
HAVING COUNT(b.id) > 2;

<!-- Sample Table create -->

-- Users table crate

CREATE TABLE users (
user_id SERIAL PRIMARY KEY,
user_name varchar(100) NOT NULL,
email VARCHAR(100) UNIQUE NOT NULL,
phone VARCHAR(20) NOT NULL,
role VARCHAR(20) NOT NULL
);
drop table users

INSERT INTO users (email, phone, role)
VALUES
('alice@gmail.com', '01711111111', 'customer'),

-- Vehicles table create

CREATE TABLE vehicles (
vehicle_id SERIAL PRIMARY KEY,
name VARCHAR(100) NOT NULL,
type VARCHAR(50) NOT NULL,
model SMALLINT NOT NULL,
registration_number VARCHAR(20) UNIQUE NOT NULL,
rental_price NUMERIC(10,2) NOT NULL,
status VARCHAR(20) CHECK (status IN ('available', 'rented', 'maintenance')) NOT NULL
);

INSERT INTO vehicles
(name, type, model, registration_number, rental_price, status)
VALUES
('Toyota Corolla', 'car', 2022, 'ABC-123', 50.00, 'available'),

-- Bookings table create

CREATE TABLE bookings (
booking_id SERIAL PRIMARY KEY,
user_id INT NOT NULL REFERENCES users(user_id),
vehicle_id INT NOT NULL REFERENCES vehicles(vehicle_id),
start_date DATE NOT NULL,
end_date DATE NOT NULL,
status VARCHAR(20) CHECK (status IN ('pending', 'confirmed', 'completed', 'cancelled')) NOT NULL,
total_cost NUMERIC(10,2) NOT NULL,
CHECK (end_date >= start_date)
);

INSERT INTO bookings (user_id, vehicle_id, start_date, end_date, status, total_cost)
VALUES
(1, 2, '2023-10-01', '2023-10-05', 'completed', 240.00);
