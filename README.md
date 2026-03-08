# Hotel de mascotas

El código comienza creando la base de datos pethotel y seleccionándola para trabajar dentro de ella. A partir de ahí se construye toda la estructura necesaria para gestionar un hotel de mascotas, incluyendo animales, clientes, habitaciones y reservas. La primera tabla que se define es mascotas, donde se almacena la información básica de cada animal alojado: su número de chip como identificador único, el nombre, la especie —limitada a perro o gato mediante un ENUM—, la raza y posibles cuidados especiales. Esta tabla permite registrar de forma precisa a cada mascota que puede alojarse en el hotel.

Después se crea la tabla boxes, que representa las habitaciones o espacios donde se alojan las mascotas. Cada box tiene un identificador autoincremental, un número único de habitación, el área disponible, la capacidad, el precio por noche y el tipo de habitación según la especie admitida. También incluye un campo que indica si la habitación dispone de cámara. Esta tabla define la infraestructura del hotel y permite asignar habitaciones adecuadas según las necesidades de cada animal.

A continuación se construye la tabla clientes, donde se almacenan los datos de las personas que contratan los servicios del hotel. El DNI actúa como clave primaria, y se registran el nombre, los apellidos, el teléfono y el correo electrónico. Más adelante se añade un campo adicional llamado puntos_fidelidad, que permite llevar un control de beneficios o recompensas para clientes recurrentes. Esta tabla constituye el registro de propietarios de las mascotas.

Seguidamente se crea la tabla reservas, que es el núcleo del sistema de gestión. Cada reserva tiene un identificador propio y enlaza a una mascota, a un box y a un cliente mediante claves foráneas. También almacena la fecha de entrada, la fecha de salida y el estado de la reserva, que puede estar confirmada, en curso o finalizada. Además, incluye una restricción que garantiza que la fecha de salida siempre sea posterior a la de entrada. Esta tabla permite controlar las estancias de las mascotas y gestionar la ocupación del hotel.

El código continúa creando un índice sobre los apellidos de los clientes, lo que mejora la velocidad de búsqueda cuando se consultan registros por ese campo. También se define una vista llamada v_ocupacion_actual, que combina información de reservas, mascotas y boxes para mostrar únicamente las estancias que están actualmente en curso. Esta vista facilita la consulta rápida de qué habitaciones están ocupadas y por qué mascota, junto con la fecha prevista de salida.

Finalmente, se crea un usuario llamado recepcionista_01, al que se le asigna una contraseña y permisos específicos. Este usuario puede consultar todas las tablas del hotel y tiene permiso para insertar y actualizar registros en la tabla de reservas, lo que le permite gestionar entradas, salidas y modificaciones sin tener acceso completo a operaciones más sensibles. El comando FLUSH PRIVILEGES asegura que los permisos recién asignados se apliquen de inmediato.

## SQL

"""

CREATE DATABASE IF NOT EXISTS pethotel; 
USE pethotel; 

CREATE TABLE mascotas ( 
chip VARCHAR(20) PRIMARY KEY, 
nombre VARCHAR(100) NOT NULL, 
especie ENUM('perro','gato') NOT NULL, 
raza VARCHAR(100), cuidados_especiales TEXT ) ENGINE = InnoDB; 

CREATE TABLE boxes ( 
id_box INT AUTO_INCREMENT PRIMARY KEY, 
numero_box INT NOT NULL UNIQUE, 
area DECIMAL(5,2), 
capacidad INT, 
precio_noche DECIMAL(6,2) NOT NULL, 
tipo_habitacion ENUM('perro','gato') NOT NULL, 
tiene_camara BOOLEAN DEFAULT 0 ) ENGINE = InnoDB;  

CREATE TABLE clientes ( 
dni VARCHAR(15) PRIMARY KEY, 
nombre VARCHAR(100) NOT NULL, 
apellidos VARCHAR(150) NOT NULL, 
telefono VARCHAR(20), email VARCHAR(150) NOT NULL ) ENGINE = InnoDB; 

CREATE TABLE reservas ( 
id_reserva INT AUTO_INCREMENT PRIMARY KEY, 
chip_mascota VARCHAR(20) NOT NULL, 
id_box INT NOT NULL, 
dni_cliente VARCHAR(15) NOT NULL, 
fecha_entrada DATE NOT NULL, 
fecha_salida DATE NOT NULL, 
estado ENUM('confirmada','en curso','finalizada') NOT NULL, 
CONSTRAINT fk_reservas_mascota FOREIGN KEY (chip_mascota) REFERENCES mascotas(chip), 
CONSTRAINT fk_reservas_box FOREIGN KEY (id_box) REFERENCES boxes(id_box), 
CONSTRAINT fk_reservas_cliente FOREIGN KEY (dni_cliente) REFERENCES clientes(dni), 
CONSTRAINT chk_fechas_reserva CHECK (fecha_salida > fecha_entrada) ) ENGINE = InnoDB;

ALTER TABLE clientes 
ADD COLUMN puntos_fidelidad INT DEFAULT 0;

CREATE INDEX idx_clientes_apellidos 
ON clientes(apellidos);

CREATE VIEW v_ocupacion_actual AS 
SELECT 
m.nombre AS nombre_mascota, 
b.numero_box AS numero_habitacion, 
r.fecha_salida 
FROM reservas r 
JOIN mascotas m ON r.chip_mascota = m.chip 
JOIN boxes b ON r.id_box = b.id_box 
WHERE r.estado = 'en curso';

CREATE USER 'recepcionista_01'@'%' 
IDENTIFIED BY 'ContraseñaSegura123';

GRANT SELECT ON pethotel.* 
TO 'recepcionista_01'@'%'; 

GRANT INSERT, UPDATE ON pethotel.reservas 
TO 'recepcionista_01'@'%'; 

FLUSH PRIVILEGES;

"""