# Entorno de desarrollo Python en Raspberry Pi
- Instalación de Miniconda a través de instalador oficial

# Workflow con SSH

## Copiar archivos de una máquina a otra

Utilizando comando scp:

```sh
scp <source> <destination>
```

Por ejemplo:

```sh
scp /path/to/file pi@192.168.0.23:/home/pi/path/to/folder
```