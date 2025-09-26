

## 📌 Atividade de Teste para Trainee

### Objetivo

Criar uma aplicação Laravel simples para cadastro e listagem de **Produtos** com interface em **HTML + Bootstrap** e um pouco de **lógica no backend**.


### **Especificações da Atividade**

1. **Modelagem (Laravel)**

   * Criar uma tabela `products` com os campos:

     * `id`
     * `name` (string, obrigatório)
     * `price` (decimal, obrigatório)
     * `stock` (inteiro, obrigatório)
     * `created_at`, `updated_at`

2. **Cadastro de Produtos**

   * Criar uma página em **Laravel Blade** usando **Bootstrap** com um formulário para cadastrar novos produtos.
   * Validar no backend:

     * Nome não pode ser vazio.
     * Preço deve ser maior que 0.
     * Estoque deve ser inteiro ≥ 0.

3. **Listagem de Produtos**

   * Criar uma página que mostre todos os produtos cadastrados em uma **tabela responsiva (Bootstrap)**.
   * Na listagem, exibir:

     * Nome
     * Preço
     * Estoque
     * Situação do estoque:

       * Se `stock == 0` → Mostrar em vermelho “Esgotado”.
       * Se `stock > 0` → Mostrar em verde “Disponível”.

4. **Extra**

   * Adicionar um campo de busca por nome de produto.
   * Mostrar a soma total do valor de todos os produtos (`SUM(price * stock)`).


### **Critérios que avaliamos**

* Uso correto de **HTML + Bootstrap** para layout básico e responsivo.
* Estruturação simples de **rotas, controllers e models** no Laravel.
* Conhecimento básico de **validação no Laravel**.
* Um pouco de lógica de programação (cálculo do estoque e soma dos valores).
* Clareza e organização do código.
