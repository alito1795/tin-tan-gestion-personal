# TIN TAN · Gestión Personal

Aplicación Android para uso personal en la gestión de trabajos de tintado de lunas.

## Funciones
- Registro de propietario, marca, modelo, matrícula o bastidor.
- Tipo de lámina, tonalidad y años de garantía.
- Fecha, certificado, albarán, categoría, tamaño y observaciones.
- Precio base, extras manuales, IVA configurable y total.
- Tarifario editable (IVA excluido por defecto).
- Historial con búsqueda, edición y borrado.
- Exportación CSV y copia/restauración JSON.
- Almacenamiento local en el dispositivo y recursos preparados para funcionar sin conexión.

## Crear la APK gratis con GitHub
1. Sube el contenido de este proyecto a la raíz de tu repositorio GitHub (no subas la carpeta comprimida como un único archivo).
2. Comprueba que `index.html`, `package.json`, `capacitor.config.json`, `www/` y `.github/` estén en la raíz.
3. En GitHub abre **Actions**.
4. Selecciona **Crear APK Tin Tan** y pulsa **Run workflow**. También se ejecuta al subir cambios a `main`.
5. Cuando termine, entra en la ejecución y descarga el artefacto **Tin-Tan-Gestion-Personal-APK**.
6. Descomprime el artefacto y encontrarás `app-debug.apk`. Instálalo en tu Android.

## Importante sobre los datos
Los registros se guardan en el almacenamiento local de la aplicación. Desinstalar la APK o borrar sus datos puede eliminar los registros. Utiliza periódicamente **Copia de seguridad JSON** y conserva el archivo fuera del teléfono.

## Tarifas iniciales
- Turismos: pequeño 80 €, mediano 100 €, grande 120 €.
- SUV / Todoterreno: compacto 90 €, mediano 100 €, grande 120 €.
- Berlina: mediana 120 €, grande 130 €.
- Familiares: mediano 100 €, grande 120 €.
- Furgonetas: pequeña 90 €, mediana 100 €, grande 130 €.

Los precios son editables y el IVA se configura en cada trabajo. Por defecto el IVA está a 0 % para mantener el cálculo de base + extras sin añadir IVA automáticamente.
