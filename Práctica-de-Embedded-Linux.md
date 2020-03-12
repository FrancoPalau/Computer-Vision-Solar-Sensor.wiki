# Buildroot

Instalación de dependencias, teniendo como host máquina con Arch Linux o distribución basada en Arch:

```sh
$ sudo pacman -S git wget cpio unzip rsync bc ncurses screen
```

Paquetes como `build-essential` vienen por defecto en la instalación base del sistema operativo.

Se clona el repositorio de buildroot, y en la carpeta `buildroot` se switchea a la versión con la que se trabajará:

```sh
$ git clone git://git.buildroot.net/buildroot
$ cd buildroot
$ git checkout 2019.11.1
```

En la carpeta `configs` se encuentran todas las plataformas sobre las que se puede trabajar. 

```sh
$ ls configs
```

En nuestra aplicación, consiste en una Raspberry Pi 2 Model B (a modo de prueba en paralelo con todo el resto del desarrollo, luego se trabaja en una Raspberry Pi 3). Con la línea anterior podemos observar que se encuentra en la lista `raspberrypi2_defconfig`, por lo tanto:

```sh
$ make raspberrypi2_defconfig
```

Al final de la construcción, se puede observar el siguiente mensaje:

```sh
#
# configuration written to /home/ggf/buildroot/.config
#
```