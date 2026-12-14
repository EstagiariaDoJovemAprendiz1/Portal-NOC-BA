# Política de Privacidade — NOC Assistant

**Última atualização:** 14 de dezembro de 2026  
**Versão da extensão:** 1.6

## Sobre esta política

Esta política descreve como a extensão NOC Assistant, utilizada em conjunto
com o Portal NOC BA, trata informações durante consultas a sistemas
operacionais e de telecomunicações. A extensão deve ser usada apenas por
pessoas autorizadas e nos ambientes aprovados pela organização responsável
pelos sistemas consultados.

## Informações tratadas

De acordo com as funcionalidades utilizadas, a extensão pode processar:

- Número do bilhete de atendimento (BA) e números de telefone associados,
  como origem, destino, número Claro e número da operadora.
- Dados retornados pelas consultas, incluindo data e hora, bilhetador,
  origem, destino, rotas de entrada e saída, resultado da chamada, LAC,
  Cell ID e informações técnicas de rede, como localização, HLR, IMEI e
  tecnologias disponíveis.
- Resultados e status de consultas de anti-spam, Sample, remessas e retestes.
- Nome de usuário e senha do TRACE quando o usuário opta por salvá-los nas
  configurações da extensão.

## Como e por que as informações são usadas

As informações são usadas para automatizar consultas iniciadas pelo usuário,
apresentar os resultados no Portal NOC BA e preencher os dados necessários
nos sistemas correspondentes. A extensão também pode usar a sessão já
autenticada do navegador para consultar o Artel.

## Armazenamento e retenção

Os dados de consulta e os resultados temporários são armazenados no
armazenamento local da extensão no perfil do Chrome e na memória de sessão do
navegador, conforme necessário para concluir e exibir uma consulta. Esses
dados podem ser atualizados ou limpos ao iniciar uma nova consulta, reabrir o
portal ou encerrar o fluxo.

Credenciais personalizadas do TRACE ficam no armazenamento local do perfil do
Chrome até serem removidas pelo botão **Remover** nas configurações da
extensão, ou até que os dados da extensão sejam removidos do navegador. Esse
armazenamento local não é criptografado pela extensão.

## Transmissão e compartilhamento

Para executar as consultas solicitadas, os dados estritamente necessários são
enviados aos sistemas integrados correspondentes, que incluem Artel, TRACE,
SPS, EPAP, Anti-Spam/Power BI, Sample e Remessas. Esses sistemas podem
processar as informações de acordo com suas próprias regras, controles de
acesso e políticas de privacidade.

A extensão não envia os dados a um servidor próprio do desenvolvedor, não os
vende e não os utiliza para publicidade. Ela não implementa analytics ou
rastreamento próprios.

## Segurança

O acesso ao armazenamento local depende da segurança do perfil do Chrome e
do dispositivo utilizado. A extensão não adiciona criptografia própria aos
dados armazenados. Alguns sistemas internos integrados podem ser acessados
por conexões HTTP; nesses casos, a proteção da comunicação depende dos
controles e da rede da organização. Use a extensão somente em dispositivos e
redes autorizados e siga as regras internas para o tratamento de dados.

## Opções do usuário

O usuário decide quando iniciar uma consulta de BA. Algumas informações
operacionais, como retestes, podem ser consultadas automaticamente quando o
portal é aberto. Credenciais personalizadas do TRACE podem ser removidas nas
configurações da extensão. A remoção da extensão ou dos dados dela no Chrome
também remove os dados armazenados pelo NOC Assistant nesse perfil, sem
afetar registros mantidos pelos sistemas consultados.

## Contato

**Contato sobre privacidade:** [gabriella-0705@hotmail.com](mailto:gabriella-0705@hotmail.com)

