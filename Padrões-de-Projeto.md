### Singleton
É aplicado por padrão no framework Spring, onde todas as beans são criadas e gerenciadas como singletons.

O Singleton é um padrão de projeto de software que garante que uma classe tenha apenas uma instância e fornece um ponto de acesso global a essa instância. Isso é útil quando você deseja ter um único ponto de controle para uma determinada funcionalidade ou recurso.

![Lista de beans](docs/beans.png)

### Factory
Utilizado para criar instancias de `Usuario` de forma encapsulada, permitindo a criação de diferentes tipos de usuários baseado nas regras de negócio. O padrão Factory é um padrão de criação que fornece uma interface para criar objetos em uma superclasse, mas permite que as subclasses decidam qual classe concreta criar. Isso promove o princípio de abstração e encapsulamento, tornando o código mais flexível e menos acoplado.

```java
package br.ufu.poo2.biblioteca.factory;

import org.springframework.stereotype.Component;

import br.ufu.poo2.biblioteca.model.UsuarioEstudante;

@Component
public class FabricanteEstudante implements FabricaDeUsuarios {
    @Override
    public UsuarioEstudante criarUsuario(String nome, String email, String senha) {
        UsuarioEstudante usuario = new UsuarioEstudante();
        usuario.setNome(nome);
        usuario.setEmail(email);
        usuario.setSenha(senha);
        return usuario;
    }
}
```

### Decorator
Usado para aplicar a multa ou desconto no pagamento do emprestimo do livro. O padrão Decorator é um padrão estrutural que permite adicionar comportamento adicional a objetos existentes dinamicamente, sem modificar sua estrutura. Isso é alcançado por meio da composição de objetos em uma cadeia, onde cada objeto decora o próximo.

```java
package br.ufu.poo2.biblioteca.decorator;

import java.math.BigDecimal;
import java.math.RoundingMode;

import br.ufu.poo2.biblioteca.model.Emprestimo;

public class MultaDecorator implements CalculaPagamentoDecorator {
    private Emprestimo emprestimo;
    private int diasAtraso;

    public MultaDecorator(Emprestimo emprestimo, int diasAtraso) {
        this.emprestimo = emprestimo;
        this.diasAtraso = diasAtraso;
    }

    public float calcularPagamento() {
        float valorBase = emprestimo.calcularPagamento();
        float novoValor = valorBase + 1.5f + (0.05f * diasAtraso);
        float rounded = new BigDecimal(novoValor).setScale(2, RoundingMode.HALF_EVEN).floatValue();
        return rounded;

    }

}

```

### Proxy
Usado no pacote security, no processo de autenticação e segurança. O proxy intercepta as requisições e controla o acesso a aplicação. O padrão Proxy é um padrão estrutural que atua como um substituto para outro objeto para controlar o acesso a ele. É útil em situações em que você deseja adicionar comportamento adicional, como controle de acesso, a um objeto existente.

### Strategy
Usado para definir o tipo de pagamento do emprestimo do livro (Pix, Cartão, Boleto). O padrão Strategy é um padrão comportamental que define uma família de algoritmos, encapsula cada um deles e os torna intercambiáveis. Isso permite que o cliente escolha o algoritmo a ser usado em tempo de execução.

```java
package br.ufu.poo2.biblioteca.strategy;

public class PagamentoBoleto implements PagamentoStrategy {

    @Override
    public boolean realizarPagamento(double valor) {
        return true;
    }

}

```

### Template
Usado na classe de Emprestimo. O padrão Template é um padrão comportamental que define a estrutura de um algoritmo, permitindo que partes específicas desse algoritmo sejam implementadas por subclasses. Isso promove a reutilização de código e permite que as subclasses personalizem o comportamento conforme necessário.