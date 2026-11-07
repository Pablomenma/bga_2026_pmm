# practica 04
## el script de la practica 04 es el siguiente:


```python
# Establece la conexión con el clúster HDFS .
import os

import csv

from hdfs import InsecureClient

client = InsecureClient('http://localhost:9870', user = 'root')
print(client)
# Salida: <InsecureClient(url='http://namenode:9870')>


# Fase 1: Conexión y arquitectura del Data Lake
#arrai que almacena las rutas de los directorios que se va a crear.

rutas_datalake = [
    "/datalake/renfe/raw/estaciones",
    "/datalake/renfe/raw/viajeros",
    "/datalake/renfe/processed",
    "/datalake/renfe/logs"
]

#se hace un bucle para crear los directorios  del arrai 
for ruta in rutas_datalake:
    client.makedirs(ruta, permission="755")

creadas = client.list("/datalake/renfe", status=True)

for datos in creadas:
    nombre = datos[0]
    metadatos = datos[1]
    tam = metadatos["length"]
    
    permisos = metadatos["permission"]
    replicacion = metadatos["replication"]

    print(
        f"Nombre: {nombre} - Tamaño: {tam} - "
        f"Permisos: {permisos} - Replicación: {replicacion}"
    )

#Fase 2: Ingesta concurrente de datos crudos (Zona Raw)
ficheros_estaciones = ["estaciones.csv", "feve.csv"]

for fichero in ficheros_estaciones:
    #si el archivo local existe, se sube.
    if os.path.exists(fichero):
        client.upload(
            hdfs_path="/datalake/renfe/raw/estaciones",
            local_path=fichero,
            overwrite=True,
            n_threads=4
        )
    else:
        #si no lo encuentra, imprime un mensaje de error 
        print(f"Advertencia: Archivo local {fichero} no encontrado.")

if os.path.exists("leon_am.csv"):
    client.upload(
        hdfs_path="/datalake/renfe/raw/viajeros",
        local_path="leon_am.csv",
        overwrite=True,
        n_threads=4
    )
else:
    print("Advertencia: Archivo local leon_am.csv no encontrado.")

print("\nMetadatos de archivos en /datalake/renfe/raw/estaciones:")

ficheros_raw_estaciones = client.list(
    "/datalake/renfe/raw/estaciones",
    status=True
)

for nombre, meta in ficheros_raw_estaciones:
    print(
        f"Archivo: {nombre} | "
        f"Tamaño: {meta['length']} bytes | "
        f"Permisos: {meta['permission']} | "
        f"Replicación: {meta['replication']}"
    )


#Fase 3: Procesamiento en Streaming y filtrado (Zona Processed)
objetivvo_provincia = "LEÓN"

ruta_origen_hdfs = "/datalake/renfe/raw/estaciones/estaciones.csv"
ruta_destino_hdfs = "/datalake/renfe/processed/estaciones_filtradas.csv"

IDX_PROVINCIA = 7

total_estaciones_filtradas = 0

with client.read(ruta_origen_hdfs, encoding="latin-1") as lector_stream:
    with client.write(
        ruta_destino_hdfs,
        overwrite=True,
        encoding="latin-1"
    ) as escritor_stream:

        # se copia la cabecera
        cabecera = lector_stream.readline()
        escritor_stream.write(cabecera)

        # ahora recorremos las líneas del fichero
        for linea in lector_stream:
            if not linea.strip():
                continue

            fila = next(
                csv.reader([linea], delimiter=";", quotechar='"')
            )

            if len(fila) > IDX_PROVINCIA:
                provincia_actual = fila[IDX_PROVINCIA].strip().upper()

                if objetivvo_provincia == provincia_actual:
                    escritor_stream.write(linea)
                    total_estaciones_filtradas += 1

print(
    f"Filtrado finalizado. Total estaciones para "
    f"'{objetivvo_provincia}': {total_estaciones_filtradas}"
)

print(
    "\nPrimeras líneas de "
    "/datalake/renfe/processed/estaciones_filtradas.csv:"
)

with client.read(
    ruta_destino_hdfs,
    encoding="latin-1"
) as lector_muestra:

    for _ in range(5):
        linea = lector_muestra.readline()

        if not linea:
            break

        print(linea.strip())



# Fase 4: Registro de auditoría (Logging con append)
ruta_reg_hdfs = "/datalake/renfe/logs/ingesta.log"

# empezamos creando el log con utilizando overwrite=True

evento_1 = (
    "[INICIO] Pipeline ejecutado. "
    "Archivos crudos cargados en /raw.\n"
)

client.write(
    ruta_reg_hdfs,
    data=evento_1,
    overwrite=True,
    encoding="utf-8"
)

# seguimos con añadiendo el segundo evento con append=True

evento_2 = (
    f"[PROCESADO] Se han filtrado un total de "
    f"{total_estaciones_filtradas} estaciones "
    f"para la provincia seleccionada.\n"
)

client.write(
    ruta_reg_hdfs,
    data=evento_2,
    append=True,
    encoding="utf-8"
)

# A continuación  realizamos la  lectura y muestra del log completo

print("Contenido del archivo ingesta.log:")

with client.read(ruta_reg_hdfs, encoding="utf-8") as lector_log:
    print(lector_log.read())

#  Fase 5: Exportación para el equipo de analítica y limpieza (Data Lifecycle)
# se realiza la descarga local para el equipo de ciencia de datos

fichero_descargar = "entrega_estaciones.csv"

client.download(
    hdfs_path="/datalake/renfe/processed/estaciones_filtradas.csv",
    local_path=fichero_descargar,
    overwrite=True
)

print(f"Archivo exportado localmente como '{fichero_descargar}'.")

#  se elimina feve.csv

archivo_feve_hdfs = "/datalake/renfe/raw/estaciones/feve.csv"

client.delete(archivo_feve_hdfs)

print(f"\nArchivo eliminado: {archivo_feve_hdfs}")

print("Contenido actual de /datalake/renfe/raw/estaciones:")

ficheros_restantes = client.list("/datalake/renfe/raw/estaciones")

for f in ficheros_restantes:
    print(f" - {f}")


# a finalmente creamos una función para reiniciar el Data Lake

def reset_datalake():
    """Elimina recursivamente todo el árbol de directorios del proyecto en HDFS."""

    client.delete("/datalake/renfe", recursive=True)

    print("Data Lake /datalake/renfe eliminado con éxito.")
```