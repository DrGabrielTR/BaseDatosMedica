OTONEUROLOGÍA · HISTORIA CLÍNICA LOCAL · VERSIÓN GENÉRICA
========================================================

[![DOI 10.5281/zenodo.25281215](https://zenodo.org/badge/DOI/10.5281/zenodo.25281215.svg)](https://doi.org/10.5281/zenodo.25281215)

**Autor de la aplicación · Gabriel Trinidad Ruiz**  
Unidad de Otoneurología (CHUB) · Universidad de Extremadura  
[ORCID 0000-0002-6917-4928](https://orcid.org/0000-0002-6917-4928)

El código de la aplicación se distribuye bajo la [licencia Apache 2.0](LICENSE). La licencia no se aplica a los datos clínicos ni a los logotipos que introduzcan los usuarios.

**Materiales docentes y documentación**

© 2026 Gabriel Trinidad Ruiz. Los materiales docentes y la documentación originales de BaseDatosMedica se distribuyen bajo la licencia [Creative Commons Reconocimiento 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

Puedes compartirlos y adaptarlos, incluso con fines comerciales. Debes reconocer la autoría de Gabriel Trinidad Ruiz, citar la fuente, enlazar la licencia e indicar si has realizado cambios.

Quedan fuera de CC BY 4.0 el código, los materiales de terceros, los logotipos, los datos clínicos y los archivos e informes que generen los usuarios.


Archivo principal: Otoneurologia-generica.html
Es un único archivo autocontenido. No necesita instalación ni conexión a Internet.
Esta versión no lleva ninguna identificación de centro ni de profesional: cada
persona que la utilice añade su propio logotipo y sus datos en el primer uso.


CÓMO ABRIRLO
------------
1. Guarde Otoneurologia-generica.html en una carpeta fija de este equipo.
2. Haga doble clic sobre el archivo para abrirlo en el navegador.
3. Se recomienda Chrome o Edge. También funciona en Firefox y Safari actualizados.
4. La primera vez deberá crear una clave maestra de al menos 8 caracteres.
5. A continuación se abre la ventana «Identificación de la unidad» para añadir
   el logotipo y los datos de la unidad, el centro y el facultativo responsable.


IDENTIFICACIÓN Y LOGOTIPO
-------------------------
- En el primer uso, tras crear la clave, aparece un recuadro para elegir el
  logotipo (PNG, JPG o WebP) y escribir la unidad o servicio, el hospital o
  centro y el facultativo responsable.
- La identificación aparece en la cabecera de la aplicación, en la pantalla de
  bloqueo y en la cabecera de los informes.
- Se guarda cifrada dentro de la base de datos. La pantalla de bloqueo muestra
  una copia de la identificación para reconocer la aplicación antes de poner la
  clave; no se guarda allí ningún dato de pacientes.
- Puede cambiarla en cualquier momento en Seguridad > Identificación y ajustes.
- Si no se elige logotipo se usa un logotipo genérico de la aplicación.
- El texto de seguimiento de los informes también se configura en esa ventana.


LISTA DE PACIENTES
------------------
La lista está oculta por defecto para que la historia ocupe toda la pantalla.
- Pulse «Ver lista de pacientes» para abrirla; el botón cambia a
  «Ocultar lista de pacientes».
- La fila «Ordenar por» permite ordenar por nombre, código o fecha de la última
  revisión. Si el paciente no tiene revisiones se usa la fecha de la primera
  visita. Al pulsar de nuevo el mismo criterio se invierte el orden.
- El buscador de la barra superior filtra por nombre, código o diagnóstico y
  abre la lista automáticamente al escribir.


CLAVE MAESTRA
-------------
La clave no se guarda en ninguna parte y no existe recuperación. Si la olvida,
solo podrá recuperar los datos desde una copia cifrada de la que conserve la clave.


DÓNDE SE GUARDAN LOS DATOS
--------------------------
La base se cifra con AES-256-GCM y, mientras trabaja, se guarda en el
almacenamiento local del navegador (IndexedDB; si no está disponible,
localStorage). No se envía nada a Internet.

IMPORTANTE EN EQUIPOS INSTITUCIONALES
El hospital puede borrar el almacenamiento del navegador al cerrar la sesión de
Windows. Para que los datos sobrevivan entre sesiones, use una de estas opciones:

A) ARCHIVO CIFRADO CONECTADO (Chrome o Edge; recomendado)
   - Pulse «Conectar archivo cifrado» en el aviso amarillo de la parte superior,
     o vaya a Seguridad > Conectar / crear archivo cifrado.
   - Guarde el archivo en una carpeta que se conserve: OneDrive institucional,
     unidad de red o carpeta personal sincronizada. No lo guarde en Descargas
     ni en una carpeta temporal.
   - A partir de ese momento cada cambio se escribe también en ese archivo.
   - En la siguiente sesión, abra Otoneurologia-generica.html y pulse
     «Abrir archivo cifrado» en la pantalla de inicio. Seleccione el mismo
     archivo y escriba la clave maestra.
   - Si el navegador pide permiso para leer o escribir el archivo, acéptelo.

B) COPIA CIFRADA MANUAL (cualquier navegador)
   - Al terminar la jornada: Seguridad > Descargar copia cifrada.
   - Guarde el archivo .otoneuro/.json en un lugar seguro (OneDrive, correo,
     unidad de red) y consérvelo junto con la clave.
   - Al empezar la próxima sesión: «Abrir archivo cifrado» o
     «Restaurar copia cifrada» en la pantalla de inicio.
   - Si el hospital borra Descargas, envíese la copia a su correo institucional
     o súbala a OneDrive antes de cerrar sesión.

El aviso amarillo «Los datos solo están en este navegador» indica que no hay
archivo conectado. No lo ignore si trabaja en un equipo compartido.


COPIAS DE SEGURIDAD
-------------------
Seguridad > Descargar copia cifrada genera un archivo que puede abrir o
restaurar en este u otro equipo. Incluye la identificación y el logotipo.
Guárdelo en un lugar seguro y conserve la clave maestra.
Para recuperarlo: Seguridad > Restaurar copia cifrada desde un archivo
(también disponible en la pantalla de bloqueo).

No existe recuperación de clave. Si la olvida, solo podrá restaurar una copia
cifrada de la que conserve la clave.


INFORMES Y EXCEL
----------------
- Informe: genera texto plano. Puede copiarlo y pegarlo en otra aplicación o
  descargarlo como .txt, sin problemas de saltos de página. La cabecera del
  informe muestra el logotipo y los datos configurados.
- Importar Excel: admite .xlsx, .xls y .csv. Puede descargar una plantilla con
  todas las columnas desde el mismo diálogo. También reconoce las tablas
  antiguas con cabeceras CODE, NAME, SUR1, SUR2, SEX, BIRTH, 1VISIT… y sus
  bloques de revisión (FECHA y umbrales), aunque no se hayan exportado desde
  esta aplicación.
- Exportar Excel: genera un libro con las hojas «Pacientes» y «Revisiones».


GRÁFICO AUDIOMÉTRICO
--------------------
La pestaña Pruebas y cada revisión muestran un audiograma generado a partir de
los umbrales introducidos. Es solo una representación visual: no se guarda como
dato nuevo ni se incluye en el informe. La tabla numérica y el gráfico comparten
fila al 50 % en pantallas anchas; si la ventana es estrecha, el gráfico pasa
debajo de la tabla.

- Círculo rojo: vía aérea del oído derecho. Aspa azul: vía aérea del izquierdo.
- < rojo y > azul con línea discontinua: vía ósea.
- Zona verde: rango normal (hasta 20 dB HL).
- Flecha hacia abajo: ND (sin umbral, 130 dB), representado en 120 dB HL.

El gráfico se actualiza al escribir en la tabla y al cargar los umbrales desde
el texto libre.


UMBRALES AUDIOMÉTRICOS
----------------------
Puede escribir los umbrales en las observaciones de la audiometría de la
primera visita y en el texto libre de cada revisión; se copiarán
automáticamente en la tabla y en el cálculo de PTA/incapacidad.

- Vía aérea, de 125 a 12000 Hz, en orden:
    OD 10 10 10 10 10 20 30 40
    OI 15 15 15 15 15 25 35 45
- Vía ósea, a continuación y separada por //, de 250 a 4000 Hz:
    OD 10 10 10 10 10 20 30 40 // 20 20 20 20 20
    OI 15 15 15 15 15 25 35 45 // 25 25 25 25 25
- ND = no se detecta umbral en esa frecuencia. Se guarda como 130:
    OD 10 10 10 ND ND ND ND ND

También se admite «oído derecho» / «oído izquierdo». Los valores se asignan
en orden desde 125 Hz: si se escriben menos de ocho, se omiten las frecuencias
más agudas (primero 12000 y después 8000). La vía ósea se asigna desde 250 Hz.
Los valores deben ser múltiplos de 5 entre -10 y 120 dB (la ND se convierte en
130); los números sueltos del texto (edad, fechas, porcentajes) se ignoran.


CÓDIGO DEL PACIENTE
-------------------
El código se calcula solo: inicial del nombre y de los dos apellidos, edad en
dos cifras y sexo. Ejemplo: María García López, 55 años, mujer → MGL55F.
Si el nombre o los apellidos son compuestos se usa la inicial de la primera
palabra (Marta Isabel De Paula Rodríguez-Salesas → MDR...).
Con menos de 10 años se antepone un cero (09 para 9 años) y a partir de
100 años se usa siempre 99.

La edad del código es siempre la que tenía el paciente en la primera visita:
no aumenta con el paso del tiempo, aunque se consulte años después. Si se
corrige la fecha de nacimiento o la de la primera visita, o se cambia el
nombre o el sexo, el código se recalcula automáticamente.

En Filiación y en la cabecera de la historia se muestra además la «Edad
actual», calculada con la fecha de hoy. Ese dato sí cambia con el tiempo,
pero no interviene en el código. No se importa de las tablas antiguas: se
calcula solo a partir de la fecha de nacimiento.

Si la tabla antigua trae una columna CODE, se conserva exactamente ese código
en lugar de generar uno nuevo; al exportar se mantiene el mismo, de modo que
coincide con las demás bases de datos. Al corregir el nombre, el sexo o las
fechas de nacimiento o primera visita, se recalcula según esas reglas. Las
columnas antiguas CODE y BIRTH se localizan por su nombre, no por su posición.


CONSEJO
-------
Mantenga siempre una copia cifrada fuera de este equipo (OneDrive, unidad de
red o correo) y consérvela junto con la clave en un lugar seguro. Si conecta un
archivo cifrado, compruebe de vez en cuando que el archivo existe y se
actualiza.
