# Guia de respostas para o prompt do CRM

Respostas de exemplo para as 8 perguntas que o Claude faz quando você usa o arquivo PROMPT_CRM_ADVOCACIA.md. O exemplo é de um escritório de Direito Imobiliário. É uma base: adapte para a sua área e para o que você faz no dia a dia.

## Antes de usar

1. Na **Resposta 1**, troque os textos entre [colchetes] pelos dados do seu escritório. É o único lugar onde você escreve o seu nome: nas mensagens, {advogado}, {escritorio} e {horario} são preenchidos pelo CRM.
2. Nas **outras respostas**, deixe como estão os [colchetes] e as {chaves}. {nome} vira o nome do cliente, e os [colchetes] são o que você completa na hora de enviar, como [dia e horário 1].
3. Se a sua área não for a imobiliária, adapte:
   - Resposta 1: a área de atuação.
   - Resposta 3: os produtos (serviços), as perguntas e os documentos.
   - Resposta 4: as listas marcadas como "Leilão".
   - Resposta 6: a mensagem "Contato fora do horário", que cita a compra do imóvel, e as perguntas e os documentos de cada produto.
   - Resposta 7: o encerramento do Leilão.
4. Não cole dados reais de clientes em nenhuma resposta.

## Como usar

1. Deixe a logo do escritório à mão (.png ou .jpg).
2. Crie uma pasta vazia, por exemplo `CRM Meu Escritório`, e abra uma sessão nova do Claude Code nela.
3. Arraste o PROMPT_CRM_ADVOCACIA.md para a caixa de mensagem e envie: **Siga o arquivo anexado.**
4. A cada pergunta, cole a resposta com o mesmo número. Na pergunta 2, arraste a logo junto.
5. Depois da 8ª, o Claude mostra o resumo e começa a construir. Leva um bom tempo.
6. Leia e aprove as permissões que ele pedir. No fim, instale o app pelo zip que aparece na pasta Downloads.

Se ele fizer alguma pergunta fora das 8, responda: **"Use o padrão da especificação e siga."**

---

## Respostas prontas

### Resposta 1 · Dados do escritório (preencha antes de colar)

```
Escritório: [nome do escritório]
Advogado: [seu nome, como deve aparecer nas mensagens]
Área de atuação: Direito Imobiliário
Quem fala nas mensagens: o próprio advogado, em primeira pessoa
Horário de atendimento: [dias e horário, por exemplo: segunda a sexta-feira, das 08:00 às 18:00]
Prazo da análise: 3 dias úteis
Nome do app: CRM [nome do escritório]
Computador: [Mac ou Windows]
```

### Resposta 2 · Identidade visual (arraste a logo junto)

```
A logo do escritório está anexada. Monte todas as cores do CRM a partir dela: a paleta, uma cor por fase e uma cor por produto. Para o ícone do app, use a inicial ou o símbolo da logo, centralizado, em fundo da cor principal.
```

### Resposta 3 · Produtos

```
São 3 produtos, nesta ordem:

1) Leilão de Imóveis (id: leilao)
Público: mutuário com imóvel financiado levado (ou prestes a ir) a leilão por atraso nas parcelas.
Perguntas da triagem:
- Tem cópia do contrato de financiamento?
- Banco do financiamento
- Como ficou sabendo do leilão?
- Já entrou em contato com o banco ou fez alguma renegociação?
- Motivo do atraso nas parcelas
- O leilão já foi marcado?
- Houve intimação pessoal?
- O e-mail foi conferido (notificações do banco)?
Documentos:
- Contrato de financiamento com o banco (obrigatório)
- Intimações ou notificações recebidas (obrigatório)
- RG e CPF (ou CNH) (obrigatório)
- E-mails recebidos do banco (opcional)
Prazo crítico: rótulo "Data do leilão", etiqueta "leilão".

2) Distrato Imobiliário (id: distrato)
Público: comprador de imóvel na planta que quer desfazer o contrato com a construtora.
Perguntas da triagem:
- Construtora ou incorporadora e nome do empreendimento
- Data aproximada da assinatura do contrato
- Valor do imóvel no contrato
- Quanto já foi pago até agora (aproximado)
- O imóvel já foi entregue? A obra está atrasada?
- Motivo do distrato (desistência, dificuldade financeira, atraso da obra, outro)
- Já assinou distrato ou recebeu proposta da construtora?
- Há financiamento bancário ou alienação fiduciária?
Documentos:
- Documento de identidade com CPF (RG ou CNH) (obrigatório)
- Comprovante de residência (obrigatório)
- Contrato de compra e venda, com quadro-resumo e aditivos (obrigatório)
- Comprovantes de pagamento ou extrato financeiro da construtora (obrigatório)
- Termo de distrato, proposta ou notificação da construtora (se houver) (opcional)
- Conversas e e-mails com a construtora (se houver) (opcional)
Prazo crítico: não tem.

3) Comissão de Corretagem (id: corretagem)
Público: corretor de imóveis que não recebeu a comissão de uma venda que intermediou.
Perguntas da triagem:
- Número do CRECI e se a inscrição está ativa
- Imóvel intermediado (endereço ou descrição)
- Quem contratou a intermediação (vendedor, comprador ou ambos)
- Havia autorização de venda ou contrato de corretagem por escrito? Com exclusividade?
- Percentual ou valor da comissão combinado
- O negócio foi concluído? Data e valor da venda
- Como a venda foi fechada (com sua participação, direto entre as partes depois da sua aproximação, com outro corretor)
- Já cobrou a comissão? Qual foi a resposta?
Documentos:
- Documento de identidade com CPF (RG ou CNH) (obrigatório)
- Carteira ou certidão de regularidade do CRECI (obrigatório)
- Provas da intermediação: conversas, e-mails, fichas de visita, anúncios (obrigatório)
- Prova da venda: escritura, contrato de compra e venda ou matrícula atualizada (obrigatório)
- Autorização de venda ou contrato de corretagem (se houver) (opcional)
- Mensagens ou notificação de cobrança enviadas (se houver) (opcional)
Prazo crítico: não tem.
```

### Resposta 4 · Roteiro de cada fase

```
Manter as 7 fases padrão, com os nomes padrão: Novo contato, Triagem, Diagnóstico, Reunião e proposta, Follow-up, Fechado e Perdido.
Quando houver lista própria do Leilão, ela substitui a lista geral para esse produto.

NOVO CONTATO
Geral:
- Responder pelo mesmo canal e agradecer o contato
- Pedir nome, cidade e WhatsApp
- Cadastrar o lead com a origem e a data do próximo passo
Leilão:
- Responder pelo mesmo canal e agradecer o contato
- Pedir nome, cidade e WhatsApp
- Perguntar se a pessoa possui o contrato de financiamento
- Cadastrar o lead com a origem e a data do próximo passo

TRIAGEM
Geral:
- Fazer a triagem no mesmo dia do primeiro contato
- Enviar as perguntas de triagem
- Pedir todos os documentos
- Anotar as respostas na Ficha e marcar os documentos recebidos
Leilão:
- Fazer a triagem no mesmo dia do primeiro contato
- Enviar as perguntas e pedir todos os documentos
- Há contrato de financiamento?
- O leilão já foi marcado? (registrar a data na Ficha)
- Houve intimação pessoal?
- O e-mail foi conferido?

DIAGNÓSTICO
Geral:
- Conferir os documentos recebidos (se faltar algo essencial, usar uma única vez o lembrete da Triagem)
- Analisar os documentos e os fatos do caso
- Preparar o resumo do caso para a reunião
- Concluir a análise e decidir se o caso é viável
Leilão:
- Conferir os documentos recebidos (se faltar algo essencial, usar uma única vez o lembrete da Triagem)
- Analisar o contrato e as intimações
- Verificar ausência de intimação ou falha na intimação
- Verificar a modalidade de intimação
- Verificar se as tentativas pessoais de notificação foram realizadas
- Calcular o prazo para a realização do leilão
- Verificar se o leilão já ocorreu
- Preparar o resumo do caso para a reunião
- Concluir a análise e decidir se o caso é viável

REUNIÃO E PROPOSTA
- Agendar a reunião e confirmar o horário por mensagem
- Enviar o lembrete na véspera
- Na reunião, apresentar-se e apresentar o escritório
- Explicar o caso e os caminhos possíveis
- Apresentar a proposta de honorários com o modelo do escritório
- Registrar o valor dos honorários e o resultado da reunião

FOLLOW-UP
- 1º retorno em 1 dia útil: o cliente conseguiu avaliar a proposta?
- 2º retorno no 3º dia: ficou alguma dúvida?
- 3º retorno no 7º dia: lembrar a validade da proposta e combinar um prazo
- Registrar a objeção (honorários, prazo ou confiança)

FECHADO
- Enviar o contrato de honorários para assinatura
- Colher a procuração
- Confirmar o pagamento da entrada, se houver
- Conferir se todos os documentos foram recebidos

PERDIDO
- Enviar a mensagem de encerramento
- Registrar o motivo da perda
```

### Resposta 5 · Decisões, retornos e objeções

```
Decisões:
- Triagem: O caso tem base para análise? Sim: aguardar os documentos e, quando chegarem, mover para Diagnóstico. Não: orientar em uma mensagem breve e mover para Perdido (desqualificado/fora do perfil).
- Diagnóstico: O caso é viável? Sim: o próximo contato é só para marcar a reunião; mover para Reunião e proposta. Não: enviar apenas a mensagem de encerramento e mover para Perdido.
- Reunião e proposta: O cliente aceitou na hora? Sim: ir direto ao Fechamento. Pediu tempo: enviar a proposta em PDF com prazo de validade e mover para Follow-up.
- Follow-up: O cliente aceitou a proposta? Sim: seguir para o Fechamento. Não: registrar o motivo e mover para Perdido, ou manter contato mensal com conteúdo.

Retornos do Follow-up: 1º em 1 dia útil, 2º no 3º dia e 3º no 7º dia, contados da entrada na fase.

Objeções: Honorários, Prazo, Confiança, Outro.
```

### Resposta 6 · Mensagens de Novo contato e Triagem

```
Formato: [Título] (produto), seguido do texto. Sem produto indicado, a mensagem vale para todos.

=== NOVO CONTATO ===

[Resposta inicial]
Olá, {nome}! Tudo bem? Aqui é {advogado}, do escritório {escritorio}. Obrigado pelo contato. Para eu dar continuidade ao seu atendimento, poderia me informar seu nome completo e explicar brevemente como posso te ajudar?

[Contato fora do horário]
Olá! Aqui é {advogado}, do escritório {escritorio}. Recebi sua mensagem, mas no momento estou fora do horário de atendimento. Meu horário de atendimento é {horario}. Se quiser adiantar, me conte em poucas linhas o que aconteceu com a compra do imóvel, que eu te respondo assim que retomar o atendimento.

[Cliente pergunta o valor logo de início]
Olá, {nome}! Tudo bem? Aqui é {advogado}, do escritório {escritorio}. Os meus honorários dependem da análise do seu caso, por isso prefiro entender a situação antes de falar em valores. Em poucos minutos de conversa consigo te dizer se existe um caminho e como funciona o meu trabalho. Posso te fazer algumas perguntas iniciais?

[Interessado que já explicou o problema]
Olá, {nome}! Tudo bem? Aqui é {advogado}, do escritório {escritorio}. Entendi a sua situação. Para eu dar continuidade ao atendimento, poderia me informar seu nome completo e a cidade onde você mora? Em seguida, vou te fazer algumas perguntas para entender melhor o seu caso.

=== TRIAGEM ===

[Perguntas de triagem · Leilão] (Leilão de Imóveis)
{nome}, para eu entender o seu caso, me responda por favor:
1) Você tem cópia do seu contrato de financiamento?
2) Com qual banco?
3) Como você ficou sabendo do leilão?
4) Você já entrou em contato com o banco ou fez algum tipo de renegociação?
5) Qual o motivo do atraso nas parcelas?

[Pedido de todos os documentos · Leilão] (Leilão de Imóveis)
Obrigado, {nome}. Para analisar o seu caso com segurança, preciso que você me envie, por aqui mesmo (fotos nítidas ou PDF):
- Contrato de Financiamento com o banco
- Intimações ou notificações recebidas
- RG e CPF (ou CNH)
- E-mails recebidos pelo banco.
Pode enviar aos poucos, conforme for encontrando. Assim que eu receber tudo, faço a análise e te retorno.

[Perguntas de triagem · Distrato] (Distrato Imobiliário)
{nome}, para eu entender o seu caso, me responda por favor:
1) Qual é a construtora e o nome do empreendimento?
2) Quando você assinou o contrato?
3) Qual o valor do imóvel e quanto você já pagou, mais ou menos?
4) O imóvel já foi entregue ou a obra está atrasada?

[Perguntas de triagem · Corretagem] (Comissão de Corretagem)
{nome}, para eu entender o seu caso, me responda por favor:
1) Qual é o seu número de CRECI?
2) Qual imóvel você intermediou e quem te contratou?
3) Havia autorização de venda por escrito? Qual comissão foi combinada?
4) Quando a venda foi concluída e por qual valor?

[Pedido de todos os documentos]
Obrigado, {nome}. Para analisar o seu caso com segurança, preciso que você me envie, por aqui mesmo (fotos nítidas ou PDF):
{lista_documentos}
Pode enviar aos poucos, conforme for encontrando. Assim que eu receber tudo, faço a análise e te retorno.

[Lembrete de documentos pendentes]
Oi, {nome}, tudo bem? Passando para lembrar dos documentos do seu caso. Ainda preciso de: {documentos_pendentes}. Com eles eu consigo concluir a análise. Se tiver dificuldade para encontrar algum, me avise que eu te ajudo.

[Confirmação de recebimento]
Recebi os seus documentos, {nome}. Vou analisar com atenção e te dou retorno em até {prazo_analise} dias úteis. Se eu precisar de mais alguma coisa, aviso por aqui.

[Sem base para análise: orientação breve]
Olá, {nome}! Obrigado por me contar a sua situação. Pelo que você me relatou, o seu caso não se enquadra na minha área de atuação neste momento. [orientação breve]. Se surgir algum fato novo, é só me chamar.
```

### Resposta 7 · Mensagens de Diagnóstico e Reunião e proposta

```
=== DIAGNÓSTICO ===

[Caso viável: convite para a reunião]
Olá, {nome}! Terminei a análise dos seus documentos e o seu caso tem pontos importantes para conversarmos. Gostaria de marcar uma reunião por vídeo com você. Nela eu explico o que encontrei, apresento o escritório e a proposta de honorários e mostro como vamos trabalhar juntos. Tenho disponibilidade em [dia e horário 1] ou [dia e horário 2]. Qual fica melhor para você?

[Confirmação da reunião]
Combinado, {nome}! Nossa reunião está confirmada para {data_reuniao}, [link da videochamada ou endereço do escritório]. Se precisar remarcar, é só me avisar por aqui.

[Convite sem resposta]
Oi, {nome}! Retomando o meu convite para a nossa reunião sobre o seu caso. Consegue me dizer qual horário fica melhor nesta semana? Se preferir, me diga o melhor período do dia e eu me adapto.

[Caso inviável: encerramento · Leilão] (Leilão de Imóveis)
Olá, {nome}! Analisei com atenção os documentos que você enviou. Neste momento não identifiquei fundamento para anular o leilão, por isso não vou dar andamento à contratação. Agradeço a confiança em me procurar e desejo sucesso na solução da sua situação. Se surgir algum fato novo, é só me chamar.

[Caso inviável: encerramento]
Olá, {nome}! Analisei com atenção os documentos que você enviou. Neste momento não identifiquei fundamento para seguir com o seu caso, por isso não vou dar andamento à contratação. Agradeço a confiança em me procurar e desejo sucesso na solução da sua situação. Se surgir algum fato novo, é só me chamar.

=== REUNIÃO E PROPOSTA ===

[Lembrete na véspera]
Oi, {nome}! Passando para lembrar da nossa reunião amanhã, {data_reuniao}, [link da videochamada ou endereço]. Se tiver mais algum documento ou dúvida, pode trazer. Até lá!

[Lembrete no dia da reunião]
{nome}, nossa reunião é hoje às {hora_reuniao}. Segue novamente [link da videochamada ou endereço]. Te espero!

[Cliente não compareceu]
Oi, {nome}! Aguardei você na reunião de hoje e imagino que algo tenha acontecido. Quer remarcar? Tenho disponibilidade em [dia e horário 1] ou [dia e horário 2].

[Pós-reunião: envio da proposta]
{nome}, foi um prazer conversar com você. Conforme combinamos, segue a proposta de honorários em PDF, com o resumo do que vou fazer no seu caso. Ela é válida até {validade_proposta}. Se surgir qualquer dúvida, me chame por aqui.
```

### Resposta 8 · Mensagens de Follow-up, Fechado e Perdido

```
=== FOLLOW-UP ===

[1º retorno (1 dia depois)]
Oi, {nome}, tudo bem? Passando para saber se você conseguiu avaliar a proposta que conversamos na reunião. Fico à disposição para qualquer dúvida.

[2º retorno (3º dia)]
Oi, {nome}! Ficou alguma dúvida sobre a proposta ou sobre como vou conduzir o seu caso? Posso explicar de novo qualquer ponto, por aqui ou em uma ligação rápida.

[3º retorno (7º dia)]
Oi, {nome}! A proposta que te enviei vale até {validade_proposta}. Gostaria de saber se você pretende seguir conosco, para eu organizar a minha agenda. Se preferir esperar ou tiver alguma preocupação, me conte e conversamos.

[Resposta à objeção de honorários]
Entendo, {nome}. Os meus honorários refletem o trabalho que vou fazer: análise, [notificação, negociação e, se necessário, ação judicial]. Posso avaliar uma forma de pagamento que caiba melhor para você. O que ficaria mais confortável?

[Encerramento por falta de resposta]
{nome}, como não tive retorno, vou encerrar o seu atendimento por enquanto, mas a porta continua aberta. Se quiser retomar, é só me chamar por aqui. Desejo tudo de bom na solução do seu caso.

=== FECHADO ===

[Envio do contrato e da procuração]
Que ótimo, {nome}! Fico feliz em cuidar do seu caso. Estou enviando o contrato de honorários e a procuração para assinatura digital. Se tiver qualquer dúvida na hora de assinar, pode me chamar.

[Dados para pagamento da entrada]
{nome}, seguem os dados para o pagamento da entrada: [dados de pagamento]. Assim que o pagamento for confirmado, dou início aos trabalhos. Pode me enviar o comprovante por aqui mesmo.

[Confirmação de assinatura e pagamento]
Recebi a assinatura e o pagamento, {nome}. Obrigado! Já estou organizando os próximos passos e te explico o andamento em até 48 horas.

[Boas-vindas e próximos passos]
Seja bem-vindo(a), {nome}! Os próximos passos do seu caso são: [passo 1]; [passo 2]. Vou te atualizar por [canal] a cada [frequência]. Se tiver qualquer dúvida, pode me chamar.

=== PERDIDO ===

[Encerramento · fora do perfil]
{nome}, obrigado pelo contato. O seu caso não está dentro da minha área de atuação, por isso não vou conseguir ajudar desta vez. Desejo sucesso!
```
