# Auditoria Coca

Arma el Excel `Auditoria.xlsx` (solapas IMPO y EXPO) a partir de los Excel de auditoría del Sidom.

- Fila 2 del Sidom = fila 2 de la auditoría. Se pegan valores, sin fórmulas.
- Las columnas se ubican por su nombre de encabezado.
- **Rojo / COMPLETAR:** factura que el Sidom exportó truncada. Se completa a mano en la app.
- **Amarillo:** casos para revisar (opcional).

## Ejecutar
    pip install -r requirements.txt
    streamlit run app.py

No subir al repo archivos del Sidom ni auditorías: tienen datos del cliente.
