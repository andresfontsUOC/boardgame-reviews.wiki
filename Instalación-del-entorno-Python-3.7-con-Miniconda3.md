1. Descargamos el instalador desde este enlace https://docs.conda.io/en/latest/miniconda.html (Python 3 para Windows 64-bit).
Se nos descarga el archivo Miniconda3-py37_4.11.0-Windows-x86_64.exe, lo ejecutamos **con permisos de administrador******.

2. En la ventana "Choose Install Location" indicamos C:\Miniconda3 en Destination Folder

![image](https://user-images.githubusercontent.com/84613647/159574688-744e5a11-b7a1-4559-b055-28e1bbdaca40.png)

# Crear entorno de trabajo para el Web Scraping
Puede consultarse la documentación oficial en este enlace: https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html

1. Una vez terminada la instalación abrimos un terminal de Anaconda (Menú inicio Windows > buscamos Anaconda Prompt
![image](https://user-images.githubusercontent.com/84613647/159576421-ed63ce4c-1794-4a83-b949-2a94ba52bbb1.png)

2. Creamos un _environment_ nuevo que se llame `boardgame` en `python3.7`. Usamos el siguiente comando en el terminal de anaconda:

   `conda create -n boardgame python=3.7`

3. Nos pregunta si queremos proceder, indicamos que sí tecleando `y`

¡Listo! Podemos consultar los entornos de conda con el comando `conda env list`. Deberíamos obtener el `base` y el `boardgame`

Para activar el entorno `boardgame` lo hacemos con el comando `conda activate boardgame`. Consultamos las librerías instaladas en un entorno con `conda list`.

## Opcional - Instalar IDE Spyder (Recomendado)
Un IDE para trabajar puede ser Spyder. Para instalarlo, dentro del entorno `boardgame` usamos el comando `conda install -y -c anaconda spyder`.

Spyder instalará también paquetes como `ipython`, `regex`, `six` entre muchos otros.

Para abrir Spyder, usar el comando `spyder` dentro del entorno `boardgame` de anaconda.

## Librerías de Python para Web Scraping
En esta sección añadimos las librerías que utilizaremos para realizar la práctica, junto con las instrucciones de instalación

### Beautifulsoup4
Link de la lib: https://www.crummy.com/software/BeautifulSoup/bs4/doc/
Link anaconda: https://anaconda.org/anaconda/beautifulsoup4

Descripicón pendiente

1. Activamos entorno `boardgame` con el comando `conda activate boardgame` dentro de una sesión de anaconda3

2. Usamos el comando `conda install -y -c anaconda beautifulsoup4` para instalar la librería en nuestro entorno `boardgame`






