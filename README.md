# Curso (Demo Spring Boot) ✅

**Projeto demo em Spring Boot para fins de aprendizado.**

---

## 📌 Descrição
Projeto simples que expõe uma API para gerenciar `Produto`s. Ideal para estudar Spring Boot, JPA e padrões básicos de projeto.

## ⚙️ Pré-requisitos
- Java 17+ (ou a versão configurada no `pom.xml`)
- Maven 3.6+

## ▶️ Como executar
- Rodar em modo desenvolvimento:

```bash
mvn spring-boot:run
```

- Buildar o JAR:

```bash
mvn clean package
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

- Rodar testes:

```bash
mvn test
```

## 🧪 Endpoints (exemplo)
- GET /produtos
- GET /produtos/{id}
- POST /produtos
- PUT /produtos/{id}
- DELETE /produtos/{id}

(Use o `ProdutoController` para ver os detalhes dos endpoints.)

## 📜 Licença
Use como quiser para estudo.