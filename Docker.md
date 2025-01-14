## Correcciones realizadas en enero
- Cambiadas referencias a localhost por los contenedores.
- Creadas variables de entorno en cada contenedor.

### Antes
```
  interfaz:
    build: 
      context: ./interfaz
    ports:
      - "8080:8080"
    environment:
      - USUARIOS_URL=http://localhost:8081/
      - CONTENIDOS_URL=http://localhost:8082/
      - ESTADISTICAS_URL=http://localhost:8083/
    networks:
      - medifli
    depends_on:
      - usuarios
      - contenidos
      - estadisticas
```

### Después
```
  interfaz:
    build: 
      context: ./interfaz
    ports:
      - "8080:8080"
    environment:
      - USUARIOS_URL=http://usuarios:8081/
      - CONTENIDOS_URL=http://contenidos:8082/
      - ESTADISTICAS_URL=http://estadisticas:8083/
    networks:
      - medifli
    depends_on:
      - usuarios
      - contenidos
      - estadisticas
```

### Acceso a las variables de entorno:

#### Flask

```
BASE_URL = os.getenv('CONTENIDOS_URL')
```

#### Spring Boot

```
@FeignClient(name = "contenidos-client", url = "${CONTENIDOS_URL:http://localhost:8082}")
public interface ContentsClient{
}
```

### Adicional: Script durante el desarrollo

Este script se utiliza cada vez que se realizan cambios que requieran volver a construir e iniciar los contenedores.

```
docker compose down
docker compose build
docker compose up -d
```