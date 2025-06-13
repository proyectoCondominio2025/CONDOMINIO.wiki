Clonado del repo:
$ git clone git@github.com:<tu‑usuario>/condominio.git

$ git clone https://github.com/<tu-usuario>/CONDOMINIO.git

$ cd condominio

Frontend:

$ cd ../frontend

$ npm install

$ npm run dev

Estructura de carpetas:

frontend:

 └─ src/
    ├─ Pages/

    │   ├─ UserPortero/

    │   ├─ UserResidente/

    │   └─ ...

    ├─ components/

    ├─ routes/

    └─ main.jsx

### Backend (Condominio_backend)

- **Tecnologías:** Python
- **Estructura principal:**
  - `/ingresoSmart_backend`: Código fuente principal del backend
- **Funcionalidad:** API RESTful para gestión de datos, autenticación, lógica de negocio y conexión con la base de datos.

#### Instalación Backend

```bash
git clone https://github.com/proyectoCondominio2025/Condominio_backend.git
cd Condominio_backend/ingresoSmart_backend
python -m venv venv
source venv/bin/activate  # En Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
