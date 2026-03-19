# Análise Arquitetural: Sistema de Filtros Dinâmicos - Projeto Hera ERP

Esta análise crítica avalia a implementação de um parser manual para filtros dinâmicos no backend Java (Spring Boot) do Projeto Hera ERP.

---

## 1. Avaliação das Dúvidas Específicas

### 1. Essa abordagem de construir um parser manual é uma boa prática?
**Não é considerada uma "boa prática" em termos de engenharia de software moderna.**
Embora demonstre domínio técnico, construir um parser manual para algo tão crítico quanto a camada de consulta introduz um "débito técnico acidental". Em sistemas ERP, onde a complexidade das consultas só tende a crescer, manter um parser proprietário desvia o foco do valor de negócio para a manutenção de infraestrutura básica.

### 2. Existem alternativas mais robustas ou padronizadas?
Sim, e são amplamente adotadas pelo mercado:
*   **RSQL / FIQL:** É o padrão de fato para o que você está tentando fazer. A biblioteca `jirutka/rsql-parser` é extremamente robusta, lida com aninhamento complexo e possui integrações prontas com Spring Data JPA (`rsql-jpa-specification`).
*   **Spring Data JPA Specifications:** Permite criar predicados programaticamente de forma desacoplada.
*   **QueryDSL:** Oferece total type-safety em tempo de compilação, o que evita erros de nomes de campos (ex: `marca` vs `marcas`).
*   **Blaze-Persistence:** Para cenários de ERP extremamente complexos com subqueries e performance crítica.

### 3. Quais são os riscos dessa abordagem (manutenção, segurança, performance)?
*   **Segurança (Crítico):** O maior risco é **SQL Injection**. Se o parser não converter os valores para *bind parameters* (PreparedStatement) corretamente, o sistema fica vulnerável. Além disso, parsers baseados em Regex podem sofrer de **ReDoS** (Regular Expression Denial of Service) com strings maliciosas.
*   **Performance:** Filtros aninhados sem limites podem causar estouro de pilha (*Stack Overflow*) no parser se não houver um limite de profundidade. Consultas dinâmicas mal construídas também podem ignorar índices do banco de dados.
*   **Manutenção:** Qualquer novo operador (ex: `BETWEEN`, `LIKE`, `IS NULL`) exigirá alteração no código do parser e novos testes exaustivos.

### 4. Como essa solução poderia escalar em cenários mais complexos?
A escala será difícil. À medida que o ERP cresce, surgirão necessidades como:
*   Filtros em relacionamentos `@OneToMany` ou `@ManyToMany`.
*   Subconsultas dinâmicas.
*   Filtros baseados em funções do banco (ex: `UPPER`, `DATE_FORMAT`).
Um parser manual precisaria ser constantemente reescrito para suportar essas abstrações.

### 5. Existe alguma forma mais limpa ou desacoplada de modelar esse tipo de filtro?
Sim. O ideal é separar o **Contrato da API (RSQL/FIQL)** da **Implementação de Busca (Specifications)**.
O parser deve apenas gerar uma Árvore de Sintaxe Abstrata (AST), que então é visitada por um `Visitor` que mapeia cada nó para um `Predicate` do JPA Criteria API.

### 6. O design atual favorece ou dificulta testes automatizados?
**Dificulta.** Você precisará testar:
1.  O Parser (se a string vira objeto corretamente).
2.  O Mapper (se o objeto vira consulta SQL correta).
3.  O Banco de Dados (se a consulta retorna os dados esperados).
Com RSQL ou QueryDSL, os itens 1 e 2 já estão testados pela comunidade, permitindo que você foque apenas no item 3.

### 7. Você sugeriria alguma mudança arquitetural significativa?
**Sim: Substituir o parser manual pelo `rsql-parser`.**
Isso permitiria que você utilizasse o formato padrão: `genres==sci-fi and (director==Nolan or year>=2000)`.
A transição seria: `API (RSQL) -> RSQL-Parser -> JPA Specification -> Hibernate -> SQL`.

---

## 2. Pontos Fortes vs. Pontos Fracos

### Pontos Fortes
*   **Flexibilidade Total:** Você tem controle absoluto sobre a sintaxe.
*   **Independência de Libs:** Zero dependências externas para essa lógica específica (o que raramente compensa o custo).

### Pontos Fracos e Riscos
*   **Reinventar a Roda:** Alto custo de oportunidade.
*   **Vulnerabilidade a Bugs de Borda:** Tratamento de aspas, escapes, caracteres especiais e nulos.
*   **Acoplamento:** Risco de acoplar o parser diretamente aos nomes das colunas do banco, expondo a estrutura interna do DB na API.

---

## 3. Sugestão Prática (Upgrade Path)

1.  **Imediato:** Adicione validação de profundidade no parser atual para evitar DoS.
2.  **Curto Prazo:** Avalie a biblioteca `rsql-parser`. Ela suporta exatamente o formato que você desenhou (com pequenas variações de operadores).
3.  **Refatoração:** Migre a lógica de construção da query para `Spring Data JPA Specifications`. Isso desacopla o parser da lógica de persistência.

**Exemplo de como ficaria com RSQL:**
```java
// No Controller
@GetMapping("/search")
public List<Carro> search(@RequestParam(value = "search") String search) {
    Node rootNode = new RSQLParser().parse(search);
    Specification<Carro> spec = rootNode.accept(new CustomRsqlVisitor<Carro>());
    return repository.findAll(spec);
}
```

---
*Análise técnica realizada pelo agente Jules para o Projeto Hera ERP.*
