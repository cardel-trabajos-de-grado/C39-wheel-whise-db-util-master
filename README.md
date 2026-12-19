# Wheel Wise: carga del catálogo

Utilidad en TypeScript que descarga un catálogo de motocicletas y lo guarda en una base de datos de Supabase.

| | |
|---|---|
| Trabajo de grado | Prototipo web de un sistema de recomendación de compras de motocicletas |
| Autor | Robinson López Sanclemente |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2024 |
| Repositorios del trabajo | [C39-wheel-wise--](https://github.com/cardel-trabajos-de-grado/C39-wheel-wise--): prototipo final y versión más completa, con cliente y servidor<br>[C39-wheel-whise-db-util-master](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-db-util-master): extracción y carga del catálogo de motocicletas (este repositorio)<br>[C39-wheelwiseDemo-backend](https://github.com/cardel-trabajos-de-grado/C39-wheelwiseDemo-backend): demostración inicial del backend<br>[C39-wheelwise](https://github.com/cardel-trabajos-de-grado/C39-wheelwise): primer frontend<br>[C39-wheel-whise](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise): variante del primer frontend, con redirección tras el ingreso<br>[C39-wheel-whise-back](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-back): plantilla de backend sin desarrollar<br>[C39-wheel-whise-](https://github.com/cardel-trabajos-de-grado/C39-wheel-whise-): interfaz alterna en Remix |
| Repositorio original | https://github.com/RobinsonJr017/wheel-whise-db-util-master |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C39-wheelwise-web/ |

## De qué trata

El trabajo de grado construyó un prototipo web que recomienda motocicletas según las necesidades del comprador. La versión más completa es [C39-wheel-wise--](https://github.com/cardel-trabajos-de-grado/C39-wheel-wise--), donde se describe el trabajo entero.

El documento del trabajo (julio de 2024) cita este repositorio como el extractor de datos del proyecto. Los commits van de febrero a mayo de 2024.

## Cómo funciona

1. `src/util.ts` consulta la API del sitio supre.com.co y guarda en archivos JSON las motocicletas, marcas, estilos, frenos, arranques y transmisiones.
2. `src/scrap.ts` descarga las fotos, cambia sus direcciones por rutas locales y escribe `motos-scraped.json`.
3. `src/index.ts` lee ese archivo e inserta o actualiza los registros en Supabase.

`dbinit.sql` crea ocho tablas: `Moto`, `MotosMarca`, `MotosTransmision`, `MotosFreno`, `MotosSuspension`, `MotosTipoArranque`, `Color` y `MotoColor`. La tabla principal guarda precio, cilindraje, potencia, torque, peso y demás datos de la ficha técnica.

## Tecnologías

TypeScript compilado con SWC, el cliente de Supabase, Got para las consultas HTTP y dotenv.

## Estructura del repositorio

```text
src/index.ts             carga en Supabase
src/scrap.ts             descarga de fotos
src/util.ts              consultas a la API del catálogo
src/types/Moto.ts        tipos de los datos descargados
src/db.supabase.ts       tipos generados de la base de datos
dbinit.sql               creación de las tablas
```

## Cómo ejecutarlo

Los pasos salen del código y de los manifiestos; no se volvieron a probar. Falta `package.json`, así que primero hay que reconstruirlo con las dependencias de `pnpm-lock.yaml`.

Después se crean las tablas con `dbinit.sql`, se definen las variables `SUPA_URL` y `SUPA_SERVICE_KEY` de un proyecto propio de Supabase, se compila `src/` y se ejecuta `index.js`.

## Limitaciones

- `index.ts` importa `scrap.ts`, que busca `motos.json` al cargarse. En una copia limpia ese archivo no existe todavía, porque la descarga del catálogo ocurre después.
- La carga de `MotoColor` está comentada.
- El prototipo final consulta una tabla `motos` con los nombres de marca y estilo incluidos, distinta de la tabla `Moto` de este esquema. El documento menciona la importación de un archivo `.csv`, que no está en el repositorio.
- No hay pruebas automatizadas.

## Licencia

El repositorio no declara licencia.
