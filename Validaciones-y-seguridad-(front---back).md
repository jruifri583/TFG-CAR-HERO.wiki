Validaciones importantes:
- Email: formato y unicidad.
- Password: longitud mínima (8), complejidad opcional.
- Dirección y lat/lng: si lat/lng presentes, comprobar rango válido.
- Placa vehículo: regex por país si aplica.
- Estados de request: validación de transiciones permitidas (ej: no pasar de 'finalizado' a otro estado).

Seguridad:
- Autenticación por token (Sanctum o JWT).
- HTTPS obligatorio en producción.
- Rate limiting en endpoints sensibles (login).
- Sanitizar inputs y usar prepared statements (Eloquent lo hace).
- Guardar contraseñas con bcrypt.