# Modelagem do Sistema

## Visão geral

Sistema para controlar a compra, o preparo e a revenda de ativos digitais (cursos, livros online, softwares, contas de jogos, artes etc.). Ele registra o que foi comprado, em que estado o produto está, onde foi vendido e calcula o lucro de cada venda considerando as taxas cobradas por cada canal de venda.

O modelo é **genérico**: nenhuma entidade depende de um tipo específico de produto. As particularidades de cada tipo ficam em dados (características), não em colunas fixas.

## Entidades

### Produto

O ativo digital que é adquirido para revenda.

| Atributo | Tipo | Descrição |
|---|---|---|
| id | Número | Identificador único |
| descricao | Texto | Descrição do item (ex.: "Curso completo de Java") |
| categoria | Texto | Tipo do ativo (ex.: CURSO, LIVRO, SOFTWARE, CONTA_JOGO) |
| plataformaCompra | Texto | Onde foi adquirido (ex.: "Hotmart", "Site oficial") |
| precoCompra | Decimal | Quanto foi pago |
| dataCompra | Data | Quando foi adquirido |
| status | Enum | Etapa atual: `COMPRADO`, `EM_PREPARO`, `ANUNCIADO` ou `VENDIDO` |

### Caracteristica

Catálogo de atributos mensuráveis que os produtos podem ter. Existe para evitar colunas fixas na tabela `Produto` (como "número de páginas" ou "horas de vídeo"), já que cada tipo de ativo tem métricas diferentes.

| Atributo | Tipo | Descrição |
|---|---|---|
| id | Número | Identificador único |
| nome | Texto | Nome da métrica (ex.: "Horas de conteúdo", "Número de páginas") |

### ProdutoCaracteristica

O valor de uma característica em um produto específico, registrado na compra e atualizado depois, se mudar.

| Atributo | Tipo | Descrição |
|---|---|---|
| id | Número | Identificador único |
| produto | Referência | Produto ao qual o valor pertence |
| caracteristica | Referência | Característica medida |
| valorCompra | Decimal | Valor no momento da compra |
| valorAtual | Decimal | Valor mais recente |

### Canal

Marketplace ou plataforma onde os produtos são anunciados e vendidos.

| Atributo | Tipo | Descrição |
|---|---|---|
| id | Número | Identificador único |
| nome | Texto | Nome do canal (ex.: "Marketplace A") |
| taxaPercentual | Decimal | Percentual cobrado sobre cada venda (ex.: 13,00) |
| observacoes | Texto | Taxas extras ou regras do canal (ex.: taxa de transferência) |

### Venda

Registro de um produto vendido.

| Atributo | Tipo | Descrição |
|---|---|---|
| id | Número | Identificador único |
| produto | Referência | Produto vendido |
| canal | Referência | Canal onde a venda ocorreu |
| precoVenda | Decimal | Valor pelo qual foi vendido |
| dataVenda | Data | Quando a venda foi fechada |
| taxaAplicada | Decimal | Percentual de taxa vigente **no dia da venda** |

O lucro **não é um atributo**: é calculado (veja a seção seguinte).

## Cálculo do lucro

```
valorRecebido = precoVenda - (precoVenda × taxaAplicada / 100)
lucro         = valorRecebido - precoCompra
```

## Relacionamentos

| Relação | Tipo | Explicação |
|---|---|---|
| Produto ↔ ProdutoCaracteristica | 1 para N | Um produto pode ter várias características (ex.: um curso tem "Horas de vídeo" e "Quantidade de PDFs"). |
| Caracteristica ↔ ProdutoCaracteristica | 1 para N | Uma característica (ex.: "Número de páginas") pode ser usada em vários produtos. |
| Produto ↔ Venda | 1 para 1 | Um ativo é comprado e vendido uma única vez. Se um item igual for comprado de novo, é um novo registro de Produto. |
| Canal ↔ Venda | 1 para N | Um canal acumula várias vendas ao longo do tempo. |

## Decisões de projeto

### Por que separar Caracteristica e ProdutoCaracteristica em vez de colunas no Produto?

O sistema gerencia ativos diversos (e-books, softwares, cursos). Colunas como `paginas` ou `horas_video` deixariam a tabela cheia de valores nulos. Com a tabela intermediária (padrão EAV, *Entity-Attribute-Value*), qualquer métrica nova pode ser criada via API sem alterar a estrutura do banco.

Contrapartida: consultas ficam mais trabalhosas e o banco não valida o tipo de cada valor. Para este projeto, a flexibilidade compensa.

### Por que guardar valorCompra e valorAtual em ProdutoCaracteristica?

Porque o modelo de negócio envolve comprar um ativo, prepará-lo ou melhorá-lo e revendê-lo. Guardar os dois momentos permite medir quanto o ativo evoluiu antes da venda.

### Por que copiar a taxaAplicada para dentro da Venda se ela já existe no Canal?

Para manter a integridade histórica (*snapshot*). As plataformas mudam suas taxas. Se um canal cobra 10% hoje e passa a cobrar 15% amanhã, o lucro das vendas antigas não pode mudar. Gravar a taxa no momento da venda congela essa regra financeira no tempo.

### Por que o lucro não é guardado no banco?

Ele pode ser calculado a partir de dados que já existem. Guardar um valor derivado cria o risco de ele ficar diferente do resultado real caso algum dado seja corrigido.

### Por que guardar a data completa da venda?

A partir da data, o sistema obtém mês e ano quando for necessário gerar relatórios. Guardar o mês separadamente seria redundante.

### Por que o status é um enum?

O status só pode assumir valores de uma lista fixa. Um enum impede valores inválidos (como "vendidoo") e deixa o código mais seguro.

### Por que a plataforma de compra é um texto no Produto e não uma entidade?

Hoje só a plataforma de venda tem regras próprias (taxas). Manter a compra como texto simplifica o modelo. Se no futuro houver taxas na compra, ela pode virar uma entidade.

## Exemplos de uso

### Exemplo 1: curso online

**Produto:** "Curso completo de Java", categoria `CURSO`, comprado na plataforma "Hotmart" por R$ 80,00.

| Característica | Valor na compra | Valor atual |
|---|---|---|
| Horas de conteúdo | 20 | 20 |
| Quantidade de PDFs | 15 | 15 |

**Venda:** no "Marketplace A" (taxa de 10%), por R$ 150,00.

- Valor recebido: 150,00 − 15,00 = R$ 135,00
- **Lucro: 135,00 − 80,00 = R$ 55,00**

### Exemplo 2: e-book

**Produto:** "Guia de investimentos para iniciantes", categoria `LIVRO`, comprado no "Site oficial" por R$ 15,00.

| Característica | Valor na compra | Valor atual |
|---|---|---|
| Número de páginas | 250 | 250 |

**Venda:** no "Marketplace A" (taxa de 10%), por R$ 40,00.

- Valor recebido: 40,00 − 4,00 = R$ 36,00
- **Lucro: 36,00 − 15,00 = R$ 21,00**

### Exemplo 3: conta de jogo (produto com preparo)

Este é o caso em que `valorCompra` e `valorAtual` fazem diferença, pois o produto é preparado antes da venda.

**Produto:** "Conta de jogo com personagens limitados", categoria `CONTA_JOGO`, comprada na plataforma "G2G" por R$ 36,00. Status passa por `COMPRADO`, `EM_PREPARO` (cerca de uma semana de uso) e `ANUNCIADO`.

| Característica | Valor na compra | Valor atual |
|---|---|---|
| Moeda do jogo | 140.000 | 200.000 |
| Tickets de sorteio | 700 | 1.000 |

**Venda:** no canal "GGMax" (taxa de 13%), por R$ 110,00.

- Taxa: 110,00 × 13% = R$ 14,30
- Valor recebido: 110,00 − 14,30 = R$ 95,70
- **Lucro: 95,70 − 36,00 = R$ 59,70**

Ao final da venda, o status do produto passa para `VENDIDO`.
