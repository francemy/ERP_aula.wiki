  

---

### **1. Configuração do Projeto**
1. **Crie o projeto Spring Boot:**  
   Use o Spring Initializr para criar um projeto com as seguintes dependências:  
   - Spring Web  
   - Spring Data JPA  
   - H2 Database (ou outro banco de dados de sua escolha)  
   - Spring Boot DevTools  

2. **Estrutura do Projeto:**  
   Siga a arquitetura em camadas:  
   ```
   src/main/java/com/example/estoque
   ├── controller
   ├── service
   ├── repository
   ├── model
   └── dto
   ```

---

### **2. Modelagem da Entidade**
**Crie a classe `Produto` para representar o item de estoque.**  
```java
package com.example.estoque.model;

import jakarta.persistence.*;
import java.math.BigDecimal;

@Entity
public class Produto {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String nome;

    private String descricao;

    private BigDecimal preco;

    private Integer quantidade;

    private String fornecedor;

    private String dataValidade;

    // Getters e Setters
}
```

---

### **3. Repository Pattern**
**Crie a interface para acesso ao banco.**  
```java
package com.example.estoque.repository;

import com.example.estoque.model.Produto;
import org.springframework.data.jpa.repository.JpaRepository;

public interface ProdutoRepository extends JpaRepository<Produto, Long> {
    // Métodos de busca personalizados podem ser adicionados aqui
}
```

---

### **4. Serviço de Negócio**
**Implemente a lógica de negócios na camada de serviço.**  
```java
package com.example.estoque.service;

import com.example.estoque.model.Produto;
import com.example.estoque.repository.ProdutoRepository;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

@Service
public class ProdutoService {

    private final ProdutoRepository produtoRepository;

    public ProdutoService(ProdutoRepository produtoRepository) {
        this.produtoRepository = produtoRepository;
    }

    public List<Produto> listarTodos() {
        return produtoRepository.findAll();
    }

    public Produto salvar(Produto produto) {
        return produtoRepository.save(produto);
    }

    public Optional<Produto> buscarPorId(Long id) {
        return produtoRepository.findById(id);
    }

    public void deletar(Long id) {
        produtoRepository.deleteById(id);
    }
}
```

---

### **5. Controller**
**Crie endpoints RESTful para interação com o sistema.**  
```java
package com.example.estoque.controller;

import com.example.estoque.model.Produto;
import com.example.estoque.service.ProdutoService;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/produtos")
public class ProdutoController {

    private final ProdutoService produtoService;

    public ProdutoController(ProdutoService produtoService) {
        this.produtoService = produtoService;
    }

    @GetMapping
    public List<Produto> listarProdutos() {
        return produtoService.listarTodos();
    }

    @PostMapping
    public ResponseEntity<Produto> adicionarProduto(@RequestBody Produto produto) {
        Produto novoProduto = produtoService.salvar(produto);
        return ResponseEntity.ok(novoProduto);
    }

    @GetMapping("/{id}")
    public ResponseEntity<Produto> buscarProduto(@PathVariable Long id) {
        return produtoService.buscarPorId(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deletarProduto(@PathVariable Long id) {
        produtoService.deletar(id);
        return ResponseEntity.noContent().build();
    }
}
```

---

### **6. Builder Pattern**
**Implemente o Builder para a classe `Produto`.**  
```java
package com.example.estoque.model;

import java.math.BigDecimal;

public class ProdutoBuilder {

    private final Produto produto;

    public ProdutoBuilder() {
        this.produto = new Produto();
    }

    public ProdutoBuilder nome(String nome) {
        produto.setNome(nome);
        return this;
    }

    public ProdutoBuilder descricao(String descricao) {
        produto.setDescricao(descricao);
        return this;
    }

    public ProdutoBuilder preco(BigDecimal preco) {
        produto.setPreco(preco);
        return this;
    }

    public ProdutoBuilder quantidade(Integer quantidade) {
        produto.setQuantidade(quantidade);
        return this;
    }

    public ProdutoBuilder fornecedor(String fornecedor) {
        produto.setFornecedor(fornecedor);
        return this;
    }

    public ProdutoBuilder dataValidade(String dataValidade) {
        produto.setDataValidade(dataValidade);
        return this;
    }

    public Produto build() {
        return produto;
    }
}
```

Exemplo de uso do Builder:  
```java
Produto novoProduto = new ProdutoBuilder()
        .nome("Caderno")
        .descricao("Caderno 100 folhas")
        .preco(BigDecimal.valueOf(15.99))
        .quantidade(50)
        .build();
```

---

### **7. Banco de Dados**
**Configure o `application.properties` para usar o banco H2:**  
```properties
spring.datasource.url=jdbc:h2:mem:estoque
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.h2.console.enabled=true
```

---

### **8. Teste o Sistema**
- Execute a aplicação.  
- Acesse o console H2 em `http://localhost:8080/h2-console`.  
- Teste os endpoints usando o Postman ou ferramentas como Swagger.  

Se precisar de ajuda em algum ponto ou quiser adicionar funcionalidades extras, avise! 😊