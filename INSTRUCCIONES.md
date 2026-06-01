# 🍽️ CampusSnack — Arranque rápido

## BACKEND (Django)

```cmd
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_data
python manage.py runserver
```

El servidor arranca en: http://localhost:8000

Cuentas de prueba creadas por seed_data:
- admin@cafeteria.es  / admin123   (rol administrador)
- alumno@cafeteria.es / alumno123
- profe@cafeteria.es  / profe123

---

## FRONTEND (React + Vite)

Abre otra terminal:

```cmd
cd frontend
npm install
npm run dev
```

La app arranca en: http://localhost:5173

---

## Notas

- La base de datos es SQLite (db.sqlite3), se crea sola al hacer migrate.
- El frontend usa proxy de Vite para conectarse al backend en desarrollo.
- Para producción en Render, configurar la variable DATABASE_URL.
