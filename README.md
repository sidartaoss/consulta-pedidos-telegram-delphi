# Consulta de pedidos pelo Telegram

**PoC 3 · v1.0.0** · Delphi 13 · Horse · Firebird · n8n

Em uma conversa privada, o cliente envia `/pedido 125`. O bot responde com a data de emissão, a situação e o total. A demonstração usa dados fictícios.

[Assistir à demonstração de 90 segundos](https://sidartaoss.github.io/#poc3) · [Baixar a versão 1.0.0](https://github.com/sidartaoss/consulta-pedidos-telegram-delphi/releases/tag/v1.0.0) · [Consultar a homologação](PoC3/HOMOLOGACAO.md)

## Como a consulta funciona

1. O [fluxo n8n](PoC3/pedidos.json) valida o comando e identifica o remetente da conversa privada.
2. A [API Delphi](PoC3/Pedidos.dpr) autentica a chamada e valida os identificadores.
3. A [consulta Firebird](PoC3/PedidoRepository.pas) exige um vínculo ativo entre o usuário do Telegram e o cliente do pedido.
4. O bot devolve os dados autorizados ou uma resposta genérica para pedidos inexistentes ou de terceiros.

| Comando | Resultado observado |
| --- | --- |
| `/pedido 125` | Confirmado · R$ 1.500,00 |
| `/pedido 127` | Pedido indisponível para consulta. |
| `/pedido 128` | Cancelado · R$ 320,00 |
| `/pedido 129` | Rascunho · R$ 89,70 |

## Reproduzir o laboratório

Siga o [guia de instalação e testes](PoC3/README.md) a partir da raiz deste repositório. As duas migrações necessárias estão em [Data/Migrations](Data/Migrations). O guia usa caminhos locais do ambiente original. Ajuste os caminhos das dependências e use credenciais próprias de teste.

Com Node.js 24, é possível verificar a validação e a formatação sem conectar o Telegram.

```sh
node --test PoC3/workflow.test.cjs
```

A vinculação é demonstrativa. Use apenas um banco descartável. Mantenha a API e o editor locais e não compartilhe a pasta de trabalho .lab.

## Origem

O [histórico da migração](HISTORICO.md) relaciona os nove commits desta prova de conceito aos originais do ERP. A [release original](https://github.com/sidartaoss/erp-gestao-empresarial-delphi/releases/tag/poc3-v1.0.0) permanece disponível. O ZIP, o vídeo e o arquivo de hashes são idênticos nas duas releases.
