# lane-sysmon

Monitor de recursos para [LaneTK](https://github.com/Ansmoun/lanetk).
Forma parte del ecosistema del entorno [Lane](https://github.com/Ansmoun/lane)
pero es autónomo.

## Requisitos

- LuaJIT
- LaneTK en `/opt/lanetk` o clonado en `~/proyectos/lanetk`
- Servidor X

## Instalación

```sh
git clone https://github.com/Ansmoun/lane-sysmon.git
cd lane-sysmon
sudo tools/install.sh
```

## Uso

```sh
/opt/lane-sysmon/run app.lua
```

## Licencia

GPL-3.0. Ver [LICENSE](LICENSE).
