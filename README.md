# Spring REST Controller - TP2

Application Spring Boot REST avec JPA, H2 Database et Swagger.

## Démarrage

```bash
mvn spring-boot:run
```

## URLs

- **API REST** : http://localhost:8082/banque/comptes
- **Swagger UI** : http://localhost:8082/swagger-ui.html
- **Console H2** : http://localhost:8082/h2-console

## Endpoints REST

- `GET /banque/comptes` - Liste tous les comptes
- `GET /banque/comptes/{id}` - Récupère un compte par ID
- `POST /banque/comptes` - Crée un nouveau compte
- `PUT /banque/comptes/{id}` - Met à jour un compte
- `DELETE /banque/comptes/{id}` - Supprime un compte

## Formats supportés

JSON et XML (selon les en-têtes Accept et Content-Type)

## Configuration H2

- URL JDBC : `jdbc:h2:mem:banque`
- Username : `sa`
- Password : (vide)

