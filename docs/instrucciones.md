# Instrucciones

Para visualizar archivos .php en tu navegador, necesitas un servidor que interprete el código antes de enviarlo a la pantalla, ya que el navegador por sí solo no lee PHP (a diferencia de HTML).

Dado que ya tienes Docker Desktop y VS Code en tu equipo, existen dos vías principales para lograrlo: la más rápida usando la terminal/Docker y la integrada directamente con una extensión de VS Code.

## Opción 1: Usar Docker (Recomendada — Sin instalar nada extra en Windows)

Esta es la forma más limpia porque usa Docker Desktop (que ya tienes instalado) para levantar un servidor Apache con PHP en segundos, sin modificar la configuración de tu sistema operativo.

1. Abre Docker Desktop y espera a que el ícono de la ballena abajo a la izquierda indique que el motor está activo (Engine running).

2. Abre tu carpeta del proyecto web en VS Code.

3. Abre la terminal integrada de VS Code presionando Ctrl + ñ (o en el menú superior: Terminal > Nueva terminal).

4. Ejecuta el siguiente comando (asegúrate de estar ubicado dentro de la carpeta donde está tu index.php):

```Bash
docker run --rm -p 8080:80 -v "${PWD}:/var/www/html" php:8.2-apache
```

5. Abre tu navegador y entra a http://localhost:8080.

**Verificación**: Deberías ver tu página renderizada correctamente. Si modificas un archivo en VS Code y guardas (Ctrl + S), solo recarga el navegador (F5) para ver el cambio al instante. Para apagar el servidor, presiona Ctrl + C en la terminal de VS Code.

# Control de versiones

No necesitas apagar el servidor Docker para usar Git. Puedes abrir una segunda pestaña en la terminal de VS Code mientras Apache sigue corriendo en la primera.Además, como muestra la esquina inferior izquierda de tu captura (main*) y los indicadores junto a tus archivos (instrucciones.md U y carlos2.png M), Git ya está inicializado localmente en tu carpeta con dos cambios pendientes por guardar, por lo que no hace falta ejecutar git init.

**Paso 1**: Abrir una segunda terminal sin apagar Docker. Mira la barra superior derecha del panel de la terminal (justo a la derecha de donde dice docker).Haz clic en el ícono del signo más + (o presiona Ctrl + Shift + ñ) para abrir una nueva sesión de PowerShell limpia, dejando el contenedor activo en segundo plano.

**Verificación**: Tendrás un cursor libre (PS C:\Users\alfar\Web_eduagencia>) y en la lista lateral derecha de terminales verás dos pestañas: docker y pwsh.   

**Paso 2**: Guardar tu punto de partida en Git local (Commit inicial)Antes de crear el repositorio en GitHub o editar learning.php, asegura tu estado actual en el historial local:Revisa el estado de tus archivos ejecutando:

```PowerShell
git status
```

(Verás carlos2.png como modificado y docs/instrucciones.md sin seguimiento).Prepara todos los archivos actuales para el guardado:

```PowerShell
git add .
```

**Guarda esta versión**: En tu historial local con un mensaje descriptivo..

```PowerShell
git commit -m "Punto de partida antes de actualizar el sitio web"
```

**Verificación**: Al ejecutar git status nuevamente, mostrará nothing to commit, working tree clean y el asterisco junto a main en la barra inferior izquierda desaparecerá.

**Paso 3**: Crear una rama para trabajar seguro en learning.php, crea y cámbiate a una rama de desarrollo en un solo comando:

```PowerShell
git checkout -b feature/actualizacion-learning
```

**Verificación**: La esquina inferior izquierda de VS Code ahora dirá feature/actualizacion-learning en lugar de main. Todo lo que edites desde este momento quedará aislado de tu versión principal.

**Paso 4**: Conectar con GitHub (Cuando decidas crear el repositorio remoto)

Git funciona al 100% de manera local sin internet ni cuenta remota. Cuando crees el repositorio vacío en GitHub (sin marcar Add a README file para evitar conflictos con tu historial local), simplemente enlázalo ejecutando estos comandos en tu terminal:

```PowerShell
git remote add origin https://github.com/calfarod/Web_eduagencia.git
git push -u origin main
git push -u origin feature/actualizacion-learning
```

(Reemplaza el nombre del repositorio en la URL si decides llamarlo distinto en GitHub).