# Conectores Alternativa Sistemas

Plugins para o Grok Build. Cada plugin liga o agente à conta do Portal Alternativa pelo login do Keycloak.

Há três plugins neste repositório:

| Plugin                 | O que conecta                                           | Endereço                                                            |
| ---------------------- | ------------------------------------------------------- | ------------------------------------------------------------------- |
| Portal Alternativa     | Apps, cadastro, usuários, Financeiro e Cotação Online   | `https://portal.alternativasistemas.com.br/mcp/catalogo`            |
| Financeiro Alternativa | Painel, pedidos, conciliação e relatórios do Financeiro | `https://portal.alternativasistemas.com.br/mcp/catalogo/financeiro` |
| Cotação Alternativa    | Cotações e rascunhos do comprador                       | `https://portal.alternativasistemas.com.br/mcp/catalogo/cotacao`    |

## O que você precisa

- Uma conta no Portal Alternativa, já ligada a um cliente.
- Os apps Financeiro e Cotação Online contratados e liberados, se for usar esses plugins.
- O Grok Build com permissão para instalar plugins.

O Client ID `portal-mcp-grok` já vai no plugin. Ele não é senha.

## Como conectar

1. Instale o plugin desejado.
2. Abra o conector MCP do plugin.
3. Entre com a conta do Portal quando o login abrir.
4. Peça, por exemplo: “Liste os apps liberados para mim.”

A compra de app continua no portal web: [https://portal.alternativasistemas.com.br](https://portal.alternativasistemas.com.br).

## O que cada plugin faz

### Portal Alternativa

Lista apps liberados, cadastro, empresas e usuários da conta. Também consulta o Financeiro e a Cotação Online. Ferramentas do Financeiro aparecem com o prefixo `financeiro__`. Ferramentas da Cotação aparecem com o prefixo `cotacao__`.

### Financeiro Alternativa

Consulta empresas, painel de recebimentos, pedidos, liberações, divergências, DRE, fluxo de caixa, conciliação, Open Finance, contestações, alertas e relatórios. Executar um relatório personalizado grava a auditoria da execução e não altera valores.

### Cotação Alternativa

Consulta cotações, propostas, mapa comparativo e relatórios do comprador. Cria e ajusta rascunho. Não publica cotação, não cancela e não gera pedido.

## Documentação

- Combinado: [https://portal.alternativasistemas.com.br/conector](https://portal.alternativasistemas.com.br/conector)
- Financeiro: [https://portal.alternativasistemas.com.br/conector/financeiro](https://portal.alternativasistemas.com.br/conector/financeiro)
- Cotação: [https://portal.alternativasistemas.com.br/conector/cotacao](https://portal.alternativasistemas.com.br/conector/cotacao)
- Privacidade: [https://portal.alternativasistemas.com.br/privacidade](https://portal.alternativasistemas.com.br/privacidade)
- Termos: [https://portal.alternativasistemas.com.br/termos](https://portal.alternativasistemas.com.br/termos)
- Suporte: [https://portal.alternativasistemas.com.br/suporte](https://portal.alternativasistemas.com.br/suporte)

## Licença

MIT. Veja o arquivo `LICENSE`.
