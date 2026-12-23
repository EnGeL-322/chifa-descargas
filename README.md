# Chifa: sistema de ventas

## Descargar

- **PC (Windows 10 u 11 de 64 bits):** [Chifa-Instalador.exe](https://github.com/EnGeL-322/chifa-descargas/releases/latest/download/Chifa-Instalador.exe)
- **Celular Android:** [Chifa.apk](https://github.com/EnGeL-322/chifa-descargas/releases/latest/download/Chifa.apk)

## Instalar

1. En la PC que guardará las ventas, ejecuta el instalador y elige **PC principal**. Debe quedar prendida para vender.
2. En las demás PC, usa el mismo instalador y elige **PC secundaria**.
3. En cada celular, abre `Chifa.apk` y acepta instalar aplicaciones de este origen.
4. Todos deben estar en el mismo wifi. La app encuentra sola a la PC principal.

La primera vez, abre Chifa en la PC principal para crear el administrador.

## Actualizar

Descarga e instala la versión nueva encima de la anterior. Los datos se conservan.

## Respaldos

La PC principal guarda una copia de las ventas cada noche a las 11:30 p. m., o al prenderla si estaba apagada. Conserva las últimas 30 en
`C:\ProgramData\Chifa\respaldos`. El instalador permite elegir una segunda copia en un USB u otro disco.

Si algo falla, el motivo queda en `C:\ProgramData\Chifa\registros\respaldo-error.txt`. Revisa de vez en cuando que haya copias recientes.

Para recuperar una copia, abre PowerShell **como administrador** y cambia la ruta del final. Reemplaza todos los datos actuales:

    powershell -ExecutionPolicy Bypass -File "C:\Program Files\Chifa\servidor\servidor.ps1" -Accion restaurar -Archivo "E:\Chifa-respaldos\diario-20270101-233000.dump"

## Seguridad

Usa Chifa en un wifi solo para el negocio, con buena clave. Los clientes deben usar otra red, porque los datos viajan sin cifrar.
