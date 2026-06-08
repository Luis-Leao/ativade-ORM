# Evidências — Atividade CRUD com ORM (JPA/Hibernate)

Capturas de tela comprovando a execução das operações CRUD do projeto Pokédex,
utilizando mapeamento objeto-relacional (ORM) com JPA/Hibernate e banco H2.

---

## 0. Compilação do projeto

Build do projeto com Maven, baixando as dependências (Hibernate e H2) e
compilando as classes com sucesso (`BUILD SUCCESS`).

![Compilação](prints/compilacao.jpeg)

---

## 1. CREATE — Cadastro de Pokémons

Inserção de Pikachu, Charizard e Bulbasaur no banco. Observe os comandos
`insert into pokemons` gerados automaticamente pelo Hibernate.

![Create](prints/create.jpeg)

---

## 2. RETRIEVE — Listagem e busca por ID

Listagem de todos os Pokémons (`select ... from pokemons order by`) e busca
de um registro específico pelo ID (`where p1_0.id = ?`).

![Retrieve](prints/retrieve.jpeg)

---

## 3. UPDATE — Atualização de nível

O nível do Pikachu é alterado de 12 para 20. Observe o comando
`update pokemons set ...` gerado pelo Hibernate.

![Update](prints/update.jpeg)

---

## 4. DELETE — Remoção de Pokémon

O Charizard é removido do banco (`delete from pokemons where id = ?`) e a
lista final é exibida sem ele — confirmando também o UPDATE (Pikachu nível 20).

![Delete](prints/delete.jpeg)

---

## Conclusão

As quatro operações CRUD foram executadas com sucesso através do mapeamento
objeto-relacional (ORM). Em nenhum momento foi necessário escrever SQL
manualmente: o Hibernate traduziu as chamadas de objetos Java (`persist`,
`find`, `merge`, `remove`) em comandos SQL automaticamente.
