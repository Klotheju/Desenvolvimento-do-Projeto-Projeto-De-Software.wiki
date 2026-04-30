**Diagrama de Classes do Domínio**

**[DiagramaDeClassesDoDomínioCOMPLETO.drawio.png](https://github.com/Tchamao/Desenvolvimento-do-Projeto-N1-Projeto-De-Software/blob/main/DiagramaDeClassesDoDom%C3%ADnioCOMPLETO.png)**

**Descrição do Diagrama de Classes do Domínio**

O diagrama segue o **roteiro do [Material de Apoio - Como Construir um diagrama de Classes](https://graduacao.mackenzie.br/mod/resource/view.php?id=917607)** e representa:
🎯 **Entidades Principais:**

Assinante (Cliente Principal)

Assinatura (Contrato Recorrente)

Cesta (Entrega Semanal)

Pedido (Compra Pontual)

Pagamento (Cartão/Boleto)

Produto (Frutas, Legumes, Verduras)

✨ **Características do Modelo:**

**Relacionamentos:**

Composição (Assinatura ↔ Confirmacao) - Ciclo de Vida Dependente

Composição (Cesta ↔ ItemCesta) - Itens Não Existem Sem Cesta

**Herança:**

Pagamento → Cartao, Boleto

Catalogo → Produto

**Cardinalidades:**

Assinante 1 → 0..* Assinatura (Um Cliente Pode Ter Várias Assinaturas)

Assinatura 1 → 0..* Pedido (Uma Assinatura Gera Nenhum ou Vários Pedidos)

Cesta 1 → * ItemCesta (Uma Cesta Contém Vários Itens)

Pedido 1 → 0..1 Pagamento (Pagamento Pode Estar Pendente)

🔗 Repositório GitHub

**[Klotheju/Desenvolvimento-do-Projeto-Projeto-De-Software](https://github.com/Klotheju/Desenvolvimento-do-Projeto-Projeto-De-Software/)**

**[Retornar ao Índice](https://github.com/Klotheju/Desenvolvimento-do-Projeto-Projeto-De-Software/wiki/Wiki-do-Projeto-%E2%80%90-Desenvolvimento-do-Projeto-(Projeto-De-Software))**