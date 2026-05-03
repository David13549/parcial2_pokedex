# PokeCards Market

Tienda web de cartas digitales de Pokemon con consumo de PokeAPI, coleccion personal y pagos de prueba usando PayPal Sandbox.

## Estado del Proyecto

El proyecto esta funcional y listo para prueba academica:

- Carga cartas desde PokeAPI.
- Muestra imagen, nombre, tipo, estadisticas y precio.
- Permite buscar, filtrar, ordenar y cargar mas cartas.
- Abre un modal de compra por carta.
- Procesa pagos con PayPal Sandbox.
- Desbloquea la carta despues de un pago aprobado.
- Guarda la coleccion en `localStorage`.
- Incluye diseno responsive para escritorio, tablet y movil.

## Credenciales de Prueba PayPal Sandbox

Cuando se abra la ventana oficial de PayPal, usar estas credenciales de comprador:

| Campo | Valor |
| --- | --- |
| Email | `sb-uw47tn50802535@personal.example.com` |
| Contrasena | `Rg)I$^!8` |

Importante: estas credenciales son solo para PayPal Sandbox. No usan dinero real.

## Client ID Configurado

El proyecto ya trae configurado el Client ID de PayPal Sandbox en `index.html` y `js/app.js`:

```txt
AUYnf7fc9l89itBtl03GPaUk7GkpcKTMGct97Gla90jnVqO_v9MR6rfVXyxwH26JW09Guh90MJAowbh8
```

No es necesario cambiarlo para hacer la prueba.

## Como Ejecutar el Proyecto

### Opcion Recomendada: Live Server

1. Abrir la carpeta del proyecto en Visual Studio Code.
2. Instalar la extension **Live Server** si no esta instalada.
3. Dar clic derecho sobre `index.html`.
4. Seleccionar **Open with Live Server**.
5. Abrir la URL generada, normalmente algo como:

```txt
http://127.0.0.1:5500/index.html
```

### Opcion con Python

Desde la carpeta del proyecto:

```bash
python -m http.server 8080
```

Luego abrir:

```txt
http://localhost:8080
```

### Opcion Rapida

Tambien se puede abrir `index.html` directamente en el navegador, pero para una prueba mas estable se recomienda usar Live Server o un servidor local.

## Como Probar la Compra

1. Abrir la aplicacion en el navegador.
2. Esperar a que carguen las cartas Pokemon.
3. Elegir cualquier carta disponible.
4. Presionar el boton **Comprar**.
5. En el modal, presionar el boton oficial de PayPal.
6. Iniciar sesion con las credenciales Sandbox:

```txt
Email: sb-uw47tn50802535@personal.example.com
Contrasena: Rg)I$^!8
```

7. Confirmar el pago dentro de PayPal.
8. Al volver a la app, debe mostrarse el mensaje de carta desbloqueada.
9. La carta comprada debe aparecer como adquirida.
10. Entrar a **Mi Coleccion** para ver la carta guardada.

## Que Debe Ver el Evaluador

- La pantalla principal carga cartas reales desde PokeAPI.
- El buscador filtra por nombre o numero.
- El selector de tipo filtra por categoria.
- El ordenamiento cambia el orden por numero, nombre o precio.
- El boton **Cargar Mas Cartas** agrega mas resultados.
- El modal muestra la carta seleccionada, estadisticas y precio.
- El boton de PayPal aparece dentro del modal.
- El pago con la cuenta Sandbox se aprueba correctamente.
- Despues del pago, la carta queda marcada como adquirida.
- La seccion **Mi Coleccion** muestra las cartas compradas.
- Al recargar la pagina, las cartas compradas se mantienen guardadas en el navegador.

## Estructura del Proyecto

```txt
pokecards-market/
|-- index.html
|-- css/
|   |-- style.css
|-- js/
|   |-- app.js
|-- README.md
```

## Tecnologias Usadas

- HTML5
- CSS3
- JavaScript
- Fetch API
- PokeAPI
- PayPal JavaScript SDK
- PayPal Sandbox
- localStorage

## Archivos Principales

- `index.html`: estructura principal, SDK de PayPal y contenedores de la app.
- `css/style.css`: estilos visuales, animaciones y responsive design.
- `js/app.js`: carga de datos, filtros, render de cartas, coleccion y logica de pago.

## Solucion de Problemas

### No cargan las cartas

- Verificar conexion a internet.
- Recargar la pagina.
- Revisar que PokeAPI este disponible.

### No aparece PayPal

- Verificar conexion a internet.
- Desactivar bloqueadores de anuncios o extensiones que bloqueen scripts externos.
- Probar en Chrome, Edge o Firefox.
- Ejecutar con Live Server en lugar de abrir el archivo directamente.

### El login de PayPal falla

- Confirmar que se esta usando la ventana de PayPal Sandbox.
- Copiar las credenciales exactamente como aparecen:

```txt
Email: sb-uw47tn50802535@personal.example.com
Contrasena: Rg)I$^!8
```

### La coleccion se borra

La coleccion se guarda en `localStorage`. Si se limpia el almacenamiento del navegador o se usa modo incognito, los datos pueden perderse.

## Nota de Evaluacion

Este proyecto usa PayPal Sandbox, por lo tanto las compras son simuladas en un entorno de prueba. No se procesa dinero real.

