# Instruções Gerais

Olá candidato! Este desafio foi projetado para avaliar seus conhecimentos em C# .NET 8, Entity Framework, Windows Forms e padrões de arquitetura. O desafio está dividido em 3 fases de complexidade crescente.

### Requisitos:
* Use C# .NET 8

* Implemente usando Windows Forms com padrão MVVM

* Utilize Entity Framework Core

* Mantenha um repositório Git com commits organizados por fase

* Cada fase deve ser implementada em uma branch separada
## 
# Fase 1: Conceitos Básicos (Branch: fase1-basico)
Objetivo: Criar um sistema básico de cadastro de produtos

### Tarefas:

1. Crie uma aplicação Windows Forms com uma tela para CRUD de produtos

2. A entidade Product deve ter: Id, Name, Price, Category, StockQuantity

3. Implemente operações básicas:
    * Listar produtos
    * Adicionar novo produto
    * Editar produto existente
    * Excluir produto

### Requisitos técnicos:

  * Use DataGridView para exibir os produtos

  * Implemente validações básicas nos campos

  * Use Entity Framework com banco em memória ou SQLite

### Entrega esperada:

  * Repositório com código da Fase 1

  * Commit message: "Fase 1: Implementação básica do CRUD de produtos"
##
# Fase 2: Padrões Avançados (Branch: fase2-avancado)
Objetivo: Refatorar aplicando DI, Generics e Repository Pattern

### Tarefas:

  1. Implemente Dependency Injection no projeto
  2. Crie um repositório genérico usando Generics:

```csharp
public interface IRepository<T> where T : class
{
    Task<T> GetByIdAsync(int id);
    Task<IEnumerable<T>> GetAllAsync();
    Task AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(int id);
}
```
  3. Implemente o padrão Repository para a entidade Product
  4. Adicione serviços com interfaces para regras de negócio
  5. Implemente o padrão MVVM corretamente separando View, ViewModel e Model

### Requisitos Técnicos
  * Use Microsoft.Extensions.DependencyInjection

  * Implemente injeção de dependência nos forms e viewmodels

### Entrega esperada:

  * Merge da branch fase2-avancado para main

  * Commit message: "Fase 2: Implementação de DI, Generics e Repository Pattern"
  ## 
# Fase 3: Reflection e Complexidade (Branch: fase3-complexo)
Objetivo: Implementar funcionalidades avançadas usando Reflection

### Tarefas:

1. Crie um sistema de **exportação dinâmica** de dados:
    * O usuário deve poder selecionar quais propriedades exportar

    * Gere relatórios em CSV com base nas propriedades selecionadas

  2. Implemente um **Validador Dinâmico** usando Reflection:
  ```csharp
    public class DynamicValidator
    {
        public static ValidationResult Validate(object obj)
        {
            // Use reflection para validar propriedades baseado em atributos
        }
    }
  ```
  4. Crie atributos customizados para validação:
  ```csharp
  [AttributeUsage(AttributeTargets.Property)]
  public class RequiredAttribute : Attribute
  {
      public string ErrorMessage { get; set; }
  }
```

  4. Implemente um Service Bus simulado usando generics:
  ```csharp

  public interface IServiceBus<T>
  {
      Task PublishAsync(T message);
      Task SubscribeAsync(Func<T, Task> handler);
  }
```

## Requisitos técnicos:

  * Use Reflection para inspecionar propriedades dinamicamente

  * Implemente generics para criar componentes reutilizáveis

  * Adicione logging usando ILogger

## Entrega esperada:

  * Merge da branch fase3-complexo para main

  * Commit message: "Fase 3: Implementação de Reflection e componentes avançados"
## 
# Prazo de Entrega

* Tempo estimado: 5-7 dias

* Formato de entrega: Link do repositório Git público

Boa sorte! Estamos ansiosos para ver sua solução. Em caso de dúvidas, não hesite em entrar em contato.













  
