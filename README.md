# sql-select-fundamentals
Sos analista de datos junior en TechStore. El equipo de finanzas necesita tres reportes a partir de la tabla sales y te los pidió por escrito. Tu tarea es escribir las consultas SQL correspondientes, documentarlas correctamente y subirlas a un repositorio GitHub organizado.

--¿Por qué es mala práctica usar SELECT * en producción? Mencioná al menos dos razones concretas (rendimiento, mantenibilidad, seguridad).

--Usar SELECT * FROM en producción es mala práctica porque sobrecarga la red al transferir datos innecesarios, degrada el rendimiento de la base de datos al impedir optimizaciones clave, y provoca fallas en las aplicaciones si el esquema de la tabla cambia en el futuro.

1. Provoca un consumo excesivo de la red y memoriaLa instrucción recupera todas las columnas de la tabla. Si tu tabla contiene columnas muy pesadas, como campos de texto largo (BLOBs/TEXT) o datos binarios, y la aplicación solo necesita consultar dos campos (por ejemplo, el nombre y el ID), el tamaño de la respuesta se multiplica. Esto satura el ancho de banda y ralentiza la aplicación.
2.  Impide la optimización de los índices (Covering Indexes)Las bases de datos pueden optimizar consultas utilizando índices de cobertura, los cuales contienen exactamente la información solicitada sin necesidad de buscar en la tabla principal.Al utilizar SELECT * FROM fuerzas al motor a realizar lecturas adicionales en el disco duro para recuperar las columnas faltantes, lo que consume más recursos deEntrada/Salida (E/S).
3.  Es vulnerable a cambios en la estructura de la tabla (Schema Drift)Si en el futuro se añade una columna nueva a la tabla (por ejemplo, contraseña) y tu código utiliza SELECT *, esa nueva información se incluirá automáticamente en la respuesta y se enviará a la aplicación. Esto genera riesgos de seguridad, o bien puede provocar errores si el código dependía de recibir una cantidad específica de columnas (algo muy común al mapear resultados en lenguajes fuertemente tipados).

--¿Por qué son importantes los alias para un stakeholder no técnico? Explicá con un ejemplo concreto cómo un alias transforma toal_amount en algo que cualquier persona del área de finanzas puede interpretar directamente.


--Para un stakeholder no técnico, los alias son fundamentales porque traducen lenguaje de sistemas complejo a términos de negocio comprensibles. Actúan como etiquetas amigables que facilitan la autonomía para analizar datos, tomar decisiones y entender los indicadores clave de rendimiento (KPIs) sin necesidad de saber programar.
Los alias ofrecen las siguientes ventajas clave:Legibilidad mejorada: Ocultan nombres de bases de datos crípticos o técnicos (por ejemplo, transformar id_usr_T1 en ID de Usuario).Autonomía en herramientas de BI: Permiten interactuar directamente con tableros en plataformas como Microsoft Power BI o Tableau utilizando la misma terminología que el equipo de marketing, finanzas o ventas.Consistencia empresarial: Aseguran que diferentes departamentos utilicen los mismos nombres para referirse a las métricas del negocio



