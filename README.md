# Projetos desenvolvidos com apoio de IA

Sou **Ulysson Fontenele Nobre**, da DataStock. Aqui apresento sistemas que desenvolvo com apoio de IA, da automação comercial ao ensino de programação.

Cada projeto parte de um problema concreto e mostra a solução, as tecnologias usadas e uma captura do sistema em funcionamento. Novos projetos serão adicionados à vitrine conforme forem desenvolvidos.

- [PDV DataStock](#pdv-datastock) · Ponto de venda publicado online
- [GestãoFrota](#gestãofrota) · Inspeções, abastecimentos e manutenção
- [WMS Control](#wms-control) · Estoque e endereçamento de armazém
- [SnackBox](#snackbox) · Pedidos e operação de delivery
- [PyQuest](#pyquest) · Aprendizado gamificado de Python

## PDV DataStock

Um ponto de venda online que reúne caixa, produtos, estoque e indicadores comerciais. A venda começa pela leitura do código de barras e termina com o lançamento da forma de pagamento e a atualização do estoque. O painel consolida faturamento, ticket médio e margem para acompanhar o desempenho da loja.

**Tecnologias** · Python, Streamlit, SQLite e Plotly

![Painel do PDV DataStock com indicadores de vendas, formas de pagamento e margem](imagens/pdv-datastock.png)

[Acessar o PDV online](https://app.datastockbi.com.br/) · [Conhecer recursos e planos](https://datastockbi.com.br/pdv)

## GestãoFrota

Centraliza o histórico dos veículos. O motorista registra quilometragem, abastecimentos e checklists, e o supervisor aprova as inspeções. A gestão acompanha consumo e solicitações de manutenção por veículo.

**Tecnologias** · Python, Streamlit e SQLite

![Painel do GestãoFrota com veículos ativos, quilometragem total e abastecimentos de demonstração](imagens/gestaofrota.jpg)

[Ver a apresentação do projeto no LinkedIn](https://pt.linkedin.com/posts/ulysson-fontenele-nobre-287a26125_sistema-de-gest%C3%A3o-de-frota-saas-claude-activity-7492782887394754560-Xmy_)

## WMS Control

Organiza a movimentação de produtos dentro do armazém. O sistema relaciona cada produto a um endereço, reserva estoque para pedidos e orienta a separação. Quando uma posição precisa de reposição, o fluxo de abastecimento registra a pendência.

**Tecnologias** · React, TypeScript, FastAPI e SQLite

**Estágio** · Em desenvolvimento

![Estoque do WMS Control com produtos fictícios, saldo disponível e estoque baixo em destaque](imagens/wms-control.jpg)

## SnackBox

Um sistema de delivery para lanchonetes. O cliente monta o pedido em um cardápio digital e acompanha seu andamento. A loja atualiza o catálogo, acompanha a fila e muda o status de cada pedido conforme avança.

**Tecnologias** · Python, Streamlit e SQLite

**Estágio** · Projeto local

![Cardápio do SnackBox Delivery com filtro de categoria, preços e botão para adicionar ao carrinho](imagens/snackbox.jpg)

## PyQuest

Transforma o aprendizado de Python em uma jornada de missões. O aluno avança por módulos, resolve exercícios com feedback e acompanha sua evolução. Professores têm uma visão do progresso da turma.

**Tecnologias** · Python, Streamlit e SQLite

![Mapa da jornada do PyQuest com módulos de Python e progressão do aluno](imagens/pyquest-jornada.jpg)

## Sobre esta vitrine

O repositório reúne a documentação e as imagens de apresentação. As capturas de GestãoFrota, WMS Control, SnackBox e PyQuest foram feitas em ambientes locais de demonstração com dados fictícios.

[Conhecer a DataStock](https://datastockbi.com.br/)
