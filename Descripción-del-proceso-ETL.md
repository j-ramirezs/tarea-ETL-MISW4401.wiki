En el archivo pdf de diseño ETL se resumen gráficamente todos los detalles del cada proceso (Extracción, Transformación y Carga).

Las tablas se cargaron desde la base de datos WWImportersTransactional en MySQL Workbench. El el diseño del ETL se detallan los campos utilizados.

Posteriormente se realizaron las transformaciones pertinentes con el fin de cumplir con el modelo multidimensional proporcionado por WWImporters.

Finalmente, las tablas nuevas se cargaron a la base de datos Estudiante_50_202314.

Todo el proceso del diseño de la ETL se realizó utilizando PySpark y Jupyter Notebook. En el notebook presente en este repositorio se detalla cada etapa del proceso ETL.