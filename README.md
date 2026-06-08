# Pokédex ORM — CRUD com JPA/Hibernate

Projeto da disciplina de POO demonstrando as operações **CRUD**
(Create, Retrieve, Update, Delete) usando **ORM** (Object-Relational Mapping)
com **JPA / Hibernate** e banco de dados **H2**.

## Tecnologias
- Java 17+
- Maven
- Hibernate 6 (implementação do JPA)
- Banco H2 (não precisa instalar — roda embutido)

## Classe modelo
A entidade `Pokemon` é mapeada para a tabela `pokemons` via anotações JPA
(`@Entity`, `@Id`, `@Column`).

## Como rodar
```bash
mvn compile
mvn exec:java
```

## Estrutura
```
pokedex-orm/
├── pom.xml
├── src/main/java/com/pokedex/
│   ├── model/Pokemon.java      # classe modelo (Entity)
│   ├── dao/PokemonDAO.java     # operações CRUD
│   └── Main.java               # demonstração
└── src/main/resources/META-INF/persistence.xml
```

## Evidências
As capturas de tela comprovando o funcionamento estão em [EVIDENCIAS.md](EVIDENCIAS.md).
