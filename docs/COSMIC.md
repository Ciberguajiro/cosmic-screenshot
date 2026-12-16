# cosmic-screenshot en COSMIC

Categoría: Núcleo del escritorio

## Rol en COSMIC
Herramienta de capturas de pantalla (interfaz y CLI).

## Relación con otros componentes
Se usa desde la sesión y se relaciona con los flujos de captura/portales; componente acotado, buen primer destino.

## Build, check y pruebas
```bash
just build-release
just check
```

Puntos de entrada útiles: `src/` y `justfile`.

Dificultad orientativa: ★

## Contribución en este fork
- Fork: `Ciberguajiro/cosmic-screenshot` · Upstream: `pop-os/cosmic-screenshot`
- Crea una rama antes de editar (`git switch -c fix/...`): este submódulo suele estar en HEAD separado y el repo padre fija un commit concreto.
- Compila y valida este componente antes de actualizar el gitlink en el repo padre.
- Flujo completo: `cosmic-epoch/docs/CONTRIBUTING.md`
- Mapa del escritorio: `cosmic-epoch/docs/ARCHITECTURE.md`
