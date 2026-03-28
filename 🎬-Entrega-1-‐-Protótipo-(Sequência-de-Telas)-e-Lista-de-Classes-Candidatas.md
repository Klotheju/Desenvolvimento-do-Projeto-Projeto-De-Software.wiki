**Protótipo - Sequência de Telas**

Protótipo (Sequência de Telas).pdf

O protótipo mostra o **fluxo principal (caminho feliz)** do caso de uso, mostrando:

   1º) **Tela de Login** → Autenticação do usuário

   2º) **Tela Principal** → Dashboard com opções de navegação
   3º) **Tela de Cadastro** → Inserção de novos registros
   4º) **Tela de Consulta** → Listagem e filtros
   5º) **Tela de Edição** → Alteração de registros
   6º) **Confirmação de Sucesso** → Feedback ao usuário

**Lista de Classes Candidatas Identificadas**

Durante a análise e realização do protótipo, identificamos as classes candidatas a seguir com seus respectivos :

DOMÍNIO:
├── Usuario
├── Cliente
├── Produto
├── Pedido
├── ItemPedido
├── Categoria
└── Endereco

SERVIÇO:
├── UsuarioService
├── PedidoService
└── ProdutoService

REGRAS DE NEGÓCIO:
├── ValidadorCpf
├── CalculadoraFrete
└── GeradorRelatorio