### SRP (Single Responsibility Principle)
Cada classe no sistema tem uma única responsabilidade. Por exemplo, a classe `UsuarioService` é responsável apenas por operações relacionadas ao gerenciamento de usuários. O SRP é um dos princípios do SOLID e afirma que uma classe deve ter apenas uma razão para mudar, ou seja, deve ter uma única responsabilidade. Isso ajuda a manter o código mais organizado, coeso e fácil de manter

```java
@Service
public class UsuarioService {
    public Usuario findById(Long id) { /* ... */ }
    public void saveUsuario(Usuario usuario) { /* ... */ }
}
```

### OCP (Open/Closed Principle)
O sistema foi projetado para ser extensível sem a necessidade de modificar o código existente. Por exemplo, novos tipos de `Emprestimo` podem ser criados e utilizados sem alterar o código existente. O OCP é outro princípio do SOLID que afirma que as entidades de software (classes, módulos, funções, etc.) devem estar abertas para extensão, mas fechadas para modificação. Isso significa que você pode estender o comportamento de uma entidade sem precisar alterar seu código-fonte.

```java
public abstract class Emprestimo {
    public abstract void defineDatas();
}
```

### Inversão de dependência
Princípio gerado automaticamente pelo Spring. A inversão de dependência é um princípio que afirma que as classes de alto nível não devem depender das classes de baixo nível, mas ambas devem depender de abstrações. Isso promove a flexibilidade e a capacidade de alterar as implementações sem afetar as classes de alto nível.

### Lei de Demeter
O sistema foi construido em camadas de forma que cada método só acesse os atributos e métodos de sua própria classe ou de classes em uma camada vizinha

> Usuário <-> Controller <-> Service <-> Repository
