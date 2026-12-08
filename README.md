# Stolen Studio: canciones

Canciones que lee la app Stolen Studio desde `raw.githubusercontent.com`.

## Archivos

```
indice.json               lista de canciones
<id>/instrumental.mp3     pista sin voz
<id>/voz.mp3              voz original (misma duración que la instrumental)
<id>/cancion.json         secciones y letra
```

`<id>` es el nombre de la carpeta, en minúsculas y sin espacios (por ejemplo `toxic`).

## indice.json

```json
{
  "canciones": [
    { "id": "toxic", "titulo": "Toxic", "artista": "Britney Spears" }
  ]
}
```

El orden de la lista es el orden en que salen en la app.

## cancion.json

```json
{
  "titulo": "Toxic",
  "artista": "Britney Spears",
  "duracion": 198.8,
  "secciones": [
    { "nombre": "Estrofa 1", "inicio": 13.22, "fin": 40.2, "cantable": true, "grupo": "estrofa" }
  ],
  "letra": [
    { "tiempo": 13.72, "texto": "Baby, can't you see I'm calling?" }
  ]
}
```

- `duracion`: segundos de la canción.
- `secciones`: en orden y seguidas, desde 0 hasta `duracion`.
  - `inicio` y `fin` en segundos.
  - `cantable`: `true` si el usuario puede grabar su voz en esa sección.
  - `grupo`: nombre común para las secciones que se cantan igual (`"estribillo"`, `"pre-estribillo"`...), o `""` si no se repite.
- `letra`: líneas en orden de tiempo. `tiempo` es el segundo en que empieza la línea. Una línea con `texto` vacío (`""`) marca un silencio. Puede ser una lista vacía si la canción no tiene letra.

Material de audio usado exclusivamente con fines educativos (asignatura Informática Audiovisual, Universidad de Oviedo).
