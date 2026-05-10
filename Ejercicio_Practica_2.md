
# Guía de Implementación: Seguridad y Roles en PostgreSQL (RBAC)

Esta guía detalla la configuración de seguridad para el ERP de una empresa agroindustrial. El objetivo es implementar un modelo de **Control de Acceso Basado en Roles (RBAC)** en una base de datos PostgreSQL.

## 1. Configuración Inicial del Entorno

Antes de aplicar las reglas de seguridad, se debe crear la estructura base de la base de datos y sus esquemas.

```sql
-- Crear la base de datos
CREATE DATABASE erp_guanacaste;

-- Conectarse a la base de datos
\c erp_guanacaste

-- Crear los esquemas de trabajo
CREATE SCHEMA ventas;
CREATE SCHEMA recursos_humanos;
```

---

## 2. Blindaje Inicial (Hardening)

Por defecto, PostgreSQL permite que el rol `PUBLIC` (todos los usuarios) se conecte a las bases de datos y cree objetos en el esquema `public`. El primer paso es restringir esto.

```sql
-- Revocar el permiso de crear tablas/objetos en el esquema público
REVOKE CREATE ON SCHEMA public FROM PUBLIC;

-- Bloquear la conexión predeterminada a la base de datos para usuarios no autorizados
REVOKE CONNECT ON DATABASE erp_guanacaste FROM PUBLIC;
```

---

## 3. Definición de Roles de Acceso

Para gestionar los permisos de forma eficiente, creamos roles en lugar de asignar permisos directamente a cada usuario.

### A. Rol Auditor (Lectura Global)
Este rol puede ver todo en ambos esquemas, pero no puede modificar nada.

```sql
CREATE ROLE auditor_externo;

-- Permisos de conexión y uso de esquemas
GRANT CONNECT ON DATABASE erp_guanacaste TO auditor_externo;
GRANT USAGE ON SCHEMA ventas, recursos_humanos TO auditor_externo;

-- Permisos sobre tablas actuales
GRANT SELECT ON ALL TABLES IN SCHEMA ventas TO auditor_externo;
GRANT SELECT ON ALL TABLES IN SCHEMA recursos_humanos TO auditor_externo;

-- Permisos automáticos para tablas futuras
ALTER DEFAULT PRIVILEGES IN SCHEMA ventas GRANT SELECT ON TABLES TO auditor_externo;
ALTER DEFAULT PRIVILEGES IN SCHEMA recursos_humanos GRANT SELECT ON TABLES TO auditor_externo;
```

### B. Rol Vendedor (Lectura/Escritura Parcial)
Acceso total de manipulación de datos (DML) únicamente en el esquema de ventas.

```sql
CREATE ROLE vendedor;

-- Permisos de conexión y uso de esquema específico
GRANT CONNECT ON DATABASE erp_guanacaste TO vendedor;
GRANT USAGE ON SCHEMA ventas TO vendedor;

-- Permisos DML en tablas actuales (SELECT, INSERT, UPDATE, DELETE)
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA ventas TO vendedor;

-- Permisos automáticos para tablas futuras
ALTER DEFAULT PRIVILEGES IN SCHEMA ventas GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO vendedor;
```

### C. Rol Gerente de RH (Acceso Mixto)
Control total en Recursos Humanos y solo lectura en Ventas para cálculos de comisiones.

```sql
CREATE ROLE gerente_rh;

-- Permisos de conexión y uso de esquemas
GRANT CONNECT ON DATABASE erp_guanacaste TO gerente_rh;
GRANT USAGE ON SCHEMA recursos_humanos, ventas TO gerente_rh;

-- Permisos en Recursos Humanos (Lectura/Escritura)
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA recursos_humanos TO gerente_rh;
ALTER DEFAULT PRIVILEGES IN SCHEMA recursos_humanos GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO gerente_rh;

-- Permisos en Ventas (Solo Lectura)
GRANT SELECT ON ALL TABLES IN SCHEMA ventas TO gerente_rh;
ALTER DEFAULT PRIVILEGES IN SCHEMA ventas GRANT SELECT ON TABLES TO gerente_rh;
```

---

## 4. Creación y Asignación de Usuarios

Una vez definidos los roles (las "plantillas" de permisos), creamos los usuarios finales y los vinculamos a sus respectivos roles.

```sql
-- Creación de usuarios con contraseñas seguras
CREATE USER kpmg_audit WITH PASSWORD 'Pass_Auditoria_2024';
CREATE USER carlos_ventas WITH PASSWORD 'Ventas_Seguro_123';
CREATE USER ana_gerente WITH PASSWORD 'RH_Gestion_456';

-- Asignación de roles a los usuarios (Herencia de permisos)
GRANT auditor_externo TO kpmg_audit;
GRANT vendedor TO carlos_ventas;
GRANT gerente_rh TO ana_gerente;
```

---

## 5. Glosario de Comandos Utilizados

*   **`GRANT CONNECT`**: Permite al usuario entrar a la base de datos.
*   **`GRANT USAGE`**: Permite al usuario "ver" o entrar a un esquema (sin esto, no puede ver las tablas aunque tenga permiso sobre ellas).
*   **`ALTER DEFAULT PRIVILEGES`**: Es fundamental para la automatización. Asegura que si alguien crea una tabla nueva mañana, el rol correspondiente tenga acceso automáticamente sin intervención manual.
*   **`REVOKE ... FROM PUBLIC`**: Elimina los permisos que PostgreSQL otorga "por cortesía" y que son un riesgo de seguridad en entornos reales.

---

## Notas de Configuración del Servidor (pg_hba.conf)

Si al intentar conectarte con los nuevos usuarios recibes el error `Peer authentication failed`, debes editar el archivo de configuración de PostgreSQL para permitir autenticación por contraseña (`md5` o `scram-sha-256`) en lugar de `peer`:

1.  Editar: `sudo nano /etc/postgresql/16/main/pg_hba.conf`
2.  Cambiar la línea de `local all all peer` a `local all all md5`.
3.  Reiniciar el servicio: `sudo systemctl restart postgresql`.
