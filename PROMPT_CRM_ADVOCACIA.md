# CRM para escritórios de advocacia · prompt de geração

> **Instrução para o Claude (quem recebe este arquivo na conversa):**
> Este arquivo é o pedido do usuário. Não resuma, não comente e não execute o "Passo a passo", que foi escrito para pessoas. Faça o seguinte:
> 1. Confira se você consegue criar arquivos e rodar comandos no computador do usuário, como no Claude Code. Se não conseguir (por exemplo, num chat comum do claude.ai), diga em uma frase que este arquivo precisa ser usado no Claude Code, na aba Code do app Claude, aberto numa pasta vazia, e pare.
> 2. Siga o texto do bloco "Prompt", no fim deste arquivo, como se o usuário tivesse colado esse texto na conversa. Comece agora pela pergunta 1 do item 11, sem introdução.
> 3. Construa o CRM na pasta de trabalho atual. Se ela já tiver outros arquivos, crie dentro dela uma subpasta "crm-escritorio" e trabalhe só nela.

Este prompt faz o Claude Code construir um CRM de atendimento de leads sob medida para o seu escritório e entregar um aplicativo instalado no seu computador.

**O que o CRM faz:**
- Funil em colunas, do primeiro contato ao fechamento, com roteiro e decisões em cada fase.
- Ficha completa de cada lead: perguntas da triagem, checklist de documentos com anexos, dados da reunião e da proposta, histórico.
- Mensagens prontas que abrem o WhatsApp com o texto já preenchido (nome do cliente, documentos que faltam, data da reunião).
- Retornos de follow-up agendados, indicadores e comparativo entre os seus serviços.
- Cores tiradas da sua logo.

Tudo é manual e fica no seu computador. Não há integração com o WhatsApp por API, nem mensalidade de sistema.

## O que você precisa

- Um computador Mac ou Windows.
- O Claude Code instalado e com login feito. A assinatura Pro é suficiente. No chat comum do claude.ai não funciona, porque lá o Claude não consegue gerar o app no seu computador.
- A logo do escritório em .png ou .jpg.
- As respostas das 8 perguntas, de preferência já escritas num arquivo à parte. Veja a seção abaixo.

## As 8 perguntas que o Claude vai fazer

1. **Dados do escritório:** nome do escritório, nome do advogado, área de atuação, quem fala nas mensagens (você mesmo, em primeira pessoa, ou um atendente, com o nome dele), horário de atendimento, em quantos dias úteis você conclui a análise de um caso, nome do app e se o computador é Mac ou Windows.
2. **Logo:** você anexa o arquivo, arrastando para a caixa de mensagem.
3. **Produtos (os serviços que você vende):** para cada um, o nome, quem é o cliente, as perguntas que você faz na triagem, os documentos que pede (obrigatórios e opcionais) e, se houver, uma data crítica do caso (audiência, leilão, prazo de recurso).
4. **Fases e roteiro:** as fases padrão são Novo contato, Triagem, Diagnóstico, Reunião e proposta, Follow-up, Fechado e Perdido. Você pode manter, renomear ou acrescentar fases. Depois, diz o que fazer em cada fase, ou responde "sugira você".
5. **Decisões, retornos e objeções:** o que decide a passagem de cada fase, em quais dias fazer os retornos depois da proposta e as objeções mais comuns. Se quiser, responda "use o padrão".
6. **Mensagens de Novo contato e Triagem.**
7. **Mensagens de Diagnóstico e Reunião e proposta.**
8. **Mensagens de Follow-up, Fechado e Perdido.**

Nas perguntas 6 a 8, cole as mensagens que você já usa no WhatsApp. Se não tiver, responda "escreva você" e o Claude escreve no seu tom. Nas suas mensagens, escreva {nome} onde entra o nome do cliente e use [colchetes] para o que você completa na hora, como [dia e horário].

**Dica:** quanto mais detalhadas as respostas 3 e 4, mais o CRM fica com a cara do seu escritório. Não cole dados reais de clientes em nenhuma resposta.

## Passo a passo

1. Crie uma pasta vazia para o CRM, por exemplo `CRM Meu Escritório`.
2. Abra o Claude Code nessa pasta. No app Claude, é a aba Code, escolhendo a pasta.
3. Arraste este arquivo para a caixa de mensagem e envie junto a frase: **Siga o arquivo anexado.** O Claude começa direto pela pergunta 1. Se preferir, copie o prompt do fim do arquivo (só o que está dentro do bloco) e cole na conversa, que dá no mesmo.
4. Responda as 8 perguntas, uma de cada vez. Na pergunta 2, arraste a logo junto com a resposta.
5. O Claude mostra um resumo (fases, produtos e as cores tiradas da logo) e começa a construir sozinho. Leva um bom tempo. Quando ele pedir permissão para instalar pacotes ou rodar comandos, aprove.
6. No fim, o app aparece compactado na pasta Downloads, junto com um arquivo "Como instalar". Siga as instruções desse arquivo.
7. Para ajustar alguma coisa depois, volte à mesma conversa e peça em português comum, como "troque a mensagem de boas-vindas por esta" ou "acrescente o documento X no produto Y". Depois, peça para gerar o app de novo. Os dados que você já cadastrou continuam lá.

Se o Claude fizer alguma pergunta fora das 8, responda: **"Use o padrão da especificação e siga."**

---

## Prompt (copie tudo o que está dentro do bloco)

```
Construa um CRM de atendimento de leads para um escritório de advocacia, como aplicativo de computador (Mac ou Windows, conforme a minha resposta 1). O controle é todo manual: o advogado move os leads pelo funil, copia mensagens prontas e abre o WhatsApp com o texto preenchido. Não há integração por API. Os dados do escritório você vai coletar comigo pela entrevista do item 11, no final. Siga a especificação abaixo.

=== 1. Tecnologia ===
- Python 3.9+ (no Mac, o do sistema; no Windows, o do python.org, instalando se faltar), FastAPI, uvicorn, SQLite em modo WAL, pydantic 2, python-multipart.
- Frontend sem framework: um index.html, um app.js e um styles.css servidos em /static, com atualização da tela a cada 3 segundos (polling, pausado quando a janela está oculta). Coloque ?v=N nos links do CSS e do JS para não pegar cache antigo.
- App: pywebview abrindo o servidor local (no Mac, Cocoa/WKWebView, empacotado como .app; no Windows, WebView2/EdgeChromium, empacotado como .exe), sempre com PyInstaller.
- Todos os textos da interface em português do Brasil.

=== 2. Estrutura ===
app/config.py      lê o .env (sem sobrescrever variáveis já definidas) e expõe as configurações
app/funil.py       fases, roteiros, decisões, produtos, perguntas, documentos, funções e mensagens prontas padrão
app/db.py          banco SQLite e regras de datas
app/main.py        API FastAPI e painel
app/static/        index.html, app.js, styles.css, logo (o arquivo anexado)
desktop.py         janela do app
icone.png e mais icone.icns (Mac) ou icone.ico (Windows), requirements.txt, iniciar.sh ou iniciar.bat (roda no navegador em localhost:8000), README.md, .env.example, .gitignore

=== 3. config.py ===
ESCRITORIO, ADVOGADO, AREA, LINK_AGENDA, PRAZO_ANALISE_DIAS_UTEIS, HORARIO_ATENDIMENTO, FUSO (padrão America/Sao_Paulo), PAINEL_USUARIO e PAINEL_SENHA (Basic Auth, que fica desligado quando a senha está vazia), DATA_DIR (padrão ./data), DB_PATH = DATA_DIR/crm.db, UPLOADS_DIR = DATA_DIR/uploads.

=== 4. Funil (funil.py) ===
- FASE_ATRACAO = fase 1 "Atração por conteúdo" (só aparece no Fluxograma).
- Fases-base, com ids fixos porque a lógica do app depende deles: novo_contato, triagem, diagnostico, reuniao, followup, fechado e perdido. Nomes padrão: Novo contato, Triagem, Diagnóstico, Reunião e proposta, Follow-up, Fechado, Perdido. Descrições padrão: "Primeiro contato: responder pelo mesmo canal e cadastrar o lead"; "Mesmo dia: perguntas e todos os documentos"; "Análise interna, sem contato com o cliente"; "A proposta é apresentada na reunião"; "Retornos programados até a decisão"; "No dia da aceitação: contrato, procuração e entrada"; "Desqualificado, inviável ou sem retorno".
- Se eu pedir na resposta 4, renomeie fases-base (só o nome e a descrição mudam; o id e a lógica ficam) ou acrescente fases extras entre Novo contato e Fechado. Uma fase extra tem id próprio, roteiro, mensagens e o botão "Mover para <próxima fase>" na barra de ações, sem botões de decisão. O retorno padrão dela é de +3 dias, ou o prazo que eu informar.
- ETAPAS: lista de {id, fase, nome, descricao, tarefa, extra}, numerada a partir de 2 na ordem do funil (Perdido sem número). ETAPAS_ATIVAS = todas, menos fechado e perdido. ETAPAS_PROPOSTA = reuniao e followup.
- ROTEIRO = {etapa: {"todos": [...], "<produto>": [...]}}. Uma lista com o id do produto substitui a "todos" para aquele produto. Função roteiro(etapa, produto).
- DECISOES = {triagem, diagnostico, reuniao, followup: texto}. Padrão, se eu não informar:
  Triagem: "O caso tem base para análise? Sim: aguardar os documentos e, quando chegarem, mover para Diagnóstico. Não: orientar em uma mensagem breve e mover para Perdido."
  Diagnóstico: "O caso é viável? Sim: o próximo contato é só para marcar a reunião. Não: enviar apenas a mensagem de encerramento e mover para Perdido."
  Reunião e proposta: "O cliente aceitou na hora? Sim: ir direto ao Fechamento. Pediu tempo: enviar a proposta com prazo de validade e mover para Follow-up."
  Follow-up: "O cliente aceitou a proposta? Sim: seguir para o Fechamento. Não: registrar o motivo e mover para Perdido, ou manter contato mensal com conteúdo."
- FOLLOWUP_DIAS: dias de cada retorno, contados da entrada no Follow-up. Padrão [1, 3, 7], com o 1º em dias úteis e os outros em dias corridos. A quantidade de retornos (N) é o tamanho da lista.
- OBJECOES: padrão Honorários, Prazo, Confiança, Outro.
- PRODUTOS = {id: {nome, publico, perguntas: [{id, texto}], documentos: [{id, nome, obrigatorio}], prazo_critico opcional: {rotulo, tag}}}. A ordem do dicionário é a ordem na tela. O prazo crítico é uma data importante do caso (exemplos: data do leilão, da audiência, fim do prazo de recurso).
- lista_documentos(produto): "- nome" por linha.
- FUNCOES: papéis que os botões de ação da ficha usam para achar a mensagem certa. Nunca procure mensagens pelo título.
  triagem_confirmacao      confirmação de recebimento dos documentos (botão "Documentos completos")
  triagem_sem_base         orientação breve para caso sem base (botão "Sem base para análise")
  diagnostico_convite      convite para a reunião, caso viável (botão "Viável · marcar reunião")
  diagnostico_inviavel     encerramento, caso inviável (botão "Inviável · encerrar")
  reuniao_proposta         envio da proposta depois da reunião (botão "Pediu tempo")
  reuniao_ausencia         cliente que não compareceu (botão "Cliente não compareceu")
  fechamento_contrato      envio do contrato e da procuração (botões "Aceitou na hora" e "Aceitou a proposta")
  followup_1 … followup_N  um para cada retorno do Follow-up (botão "Nº retorno")
  followup_encerramento    encerramento por recusa ou falta de resposta (botão "Não aceitou")
- MODELOS_PADRAO = lista de (etapa, produto|"todos", titulo, texto, funcao|None). Leia cada mensagem que eu fornecer, identifique pela intenção do texto se ela cumpre alguma função e grave a função. Uma função pode ter uma versão geral e versões por produto. Toda função precisa de pelo menos uma mensagem "todos": se faltar alguma, escreva no mesmo tom das minhas e avise no resumo.
- Variáveis preenchidas na hora: {nome} (primeiro nome), {cidade}, {produto}, {advogado}, {escritorio}, {link_agenda}, {data_reuniao} ("dd/mm às HHhMM"), {hora_reuniao}, {honorarios} (R$ no formato brasileiro), {validade_proposta} (dd/mm/aaaa), {prazo_analise}, {lista_documentos}, {documentos_pendentes} (os que faltam no checklist, separados por "; "), {horario}. Variável sem valor vira um [marcador] para completar à mão. Texto entre [colchetes] é sempre manual. Ao gravar as minhas mensagens, troque por variáveis os trechos que correspondem a elas: o nome do cliente, a lista de documentos, a data da reunião e o prazo.
- VERSAO_MODELOS = 1.

=== 5. Banco (db.py) ===
Tabelas:
- leads: id, telefone UNIQUE (só dígitos, DDI+DDD+número), nome, canal ('whatsapp'), produto, etapa ('novo_contato'), etapa_desde, origem, cidade, respostas (JSON {pergunta_id: texto}), honorarios REAL, reuniao_em, proximo_retorno, prazo_critico (data), resultado_reuniao, validade_proposta, objecao, followup_feitos INT 0, contato_mensal INT 0, roteiro (JSON {etapa: [itens marcados]}), resumo_caso, motivo_perda, observacoes, criado_em, atualizado_em.
- mensagens: id, lead_id, autor ('equipe'), tipo, conteudo, documento_id, status ('manual'), criado_em. Guarda as mensagens que a equipe registrou como enviadas.
- documentos: id, lead_id, item (id do documento do checklist ou NULL), observacao, arquivo (caminho relativo "lead_id/arquivo", ou '' quando é só uma marcação manual), mime, nome_original, criado_em.
- modelos: id, etapa, produto ('todos'), titulo, texto, funcao, ordem.
- ajustes: chave, valor (guarda versao_modelos).
- eventos: id, lead_id, descricao, criado_em (histórico).
Na inicialização: cria as tabelas, adiciona por ALTER TABLE as colunas que faltarem e insere as mensagens padrão quando versao_modelos < VERSAO_MODELOS. Só insere as que ainda não existem (pela chave etapa+produto+título), para nunca apagar mensagens editadas pelo escritório.
Datas em ISO com fuso. Regras do próximo retorno ao entrar em cada fase:
- novo_contato: +1 hora.
- triagem: hoje às 18:00. Se faltar menos de 1 hora para as 18:00 ou for fim de semana, vai para o próximo dia útil às 18:00.
- diagnostico: + PRAZO_ANALISE_DIAS_UTEIS dias úteis.
- reuniao: data da reunião se já houver; senão +3 dias.
- followup: 1º retorno conforme FOLLOWUP_DIAS, às 10:00. Ao entrar na fase, zera followup_feitos e contato_mensal.
- fechado: hoje às 18:00.
- fase extra: o prazo dela.
Toda mudança de fase grava um evento "Movido para <fase> · <motivo>". Em Perdido, o motivo vai para motivo_perda.
excluir_lead apaga mensagens, eventos, documentos, o lead e a pasta uploads/<id>.
checklist(lead) devolve os documentos com o campo recebido, as perguntas com resposta, faltam_obrigatorios, faltam_perguntas e completo.
Indicadores (respeitando o filtro de produto): leads ativos, propostas em aberto (quantidade e soma dos honorários), fechados (quantidade e soma), conversão = fechados ÷ (fechados + perdidos), retornos atrasados (ativos com retorno vencido) e quantidade por fase.

=== 6. API (main.py) ===
GET  /api/config                 etapas, fase_atracao, produtos, roteiro, decisoes, objecoes, followup_dias, funcoes, escritorio, advogado, prazo_analise
GET  /api/leads?produto=         leads com docs_recebidos, docs_total e atrasado, mais os indicadores
POST /api/leads                  {nome, telefone, produto, cidade, origem (padrão "Cadastro manual"), proximo_retorno}. Valida pelo menos 10 dígitos e telefone repetido.
GET  /api/leads/{id}             lead, checklist, mensagens, documentos, eventos e modelos do produto com o texto já preenchido
PATCH /api/leads/{id}            edita os campos da ficha (valida produto e telefone; respostas vazias são descartadas). Ao salvar a data da reunião com o lead em Reunião, ela vira o próximo retorno.
DELETE /api/leads/{id}           exclui tudo do lead
POST /api/leads/{id}/mover       {etapa, motivo}
POST /api/leads/{id}/registrar-envio  {texto}: registra uma mensagem enviada pelo WhatsApp
POST /api/leads/{id}/checklist   {item, recebido}: marca ou desmarca um documento sem arquivo
POST /api/leads/{id}/documentos  upload (arquivo, item). O arquivo substitui a marcação manual daquele item.
GET  /api/documentos/{id}        abre o arquivo inline (confere se o caminho está dentro de UPLOADS_DIR)
POST /api/leads/{id}/roteiro     {texto, feito}: marca um item do roteiro da fase atual
POST /api/leads/{id}/decisao     {acao, texto, motivo}: grava a mensagem (se houver) e aplica a ação:
     triagem_completa → diagnostico | triagem_sem_base → perdido ("Desqualificado/fora do perfil")
     diagnostico_viavel → reuniao | diagnostico_inviavel → perdido ("Caso inviável")
     reuniao_aceitou → fechado | reuniao_pediu_tempo → followup
     reuniao_nao_compareceu → continua em Reunião, resultado "Não compareceu", retorno +1 dia
     followup_aceitou → fechado | followup_recusou → perdido (motivo informado)
     followup_mensal → contato_mensal = 1, retorno +30 dias
     Recusa (400) quando a ação não corresponde à fase atual do lead. Se houver fase extra entre duas fases-base, a ação que levaria à fase seguinte leva para a fase extra.
POST /api/leads/{id}/followup    {texto}: soma 1 em followup_feitos, grava a mensagem e agenda o próximo retorno conforme FOLLOWUP_DIAS (às 10:00). Depois do último, o retorno vai para a validade da proposta ou +2 dias.
GET/POST/PUT/DELETE /api/modelos  CRUD das mensagens prontas, com o campo funcao (valida fase, produto e função; título e texto obrigatórios)
GET  /saude, GET / (index.html), /static

=== 7. Interface ===
Topo (fundo claro da paleta): logo com 92px de altura, para o subtítulo da logo ficar legível, e o selo "CRM". Abas: Pipeline, Fluxograma, Comparativo, Mensagens prontas. A aba ativa fica com fundo na cor principal.

Pipeline:
- Título "Funil de atendimento" e botão "Novo lead".
- 5 indicadores em cartões coloridos: Leads ativos, Propostas em aberto (com a soma dos honorários), Fechados (com a soma), Conversão (X de Y decididos), Retornos atrasados (fundo vermelho claro quando houver).
- Filtro por produto em chips: Todos e um chip por produto.
- Kanban com uma coluna por fase, na ordem de ETAPAS. Cada coluna tem borda superior de 5px e fundo levemente tingido na cor da fase. No cabeçalho: nome da fase (17,5px, negrito, na cor da fase), contador em pílula colorida, "FASE N" (ou "ENCERRADOS") em fonte mono, a descrição e um <details> "Roteiro da fase" com os itens.
- Card: nome do cliente (16px, negrito); faixa colorida com o nome do produto (bloco de largura total, texto branco, uma cor por produto, cinza claro com texto cinza para "Produto a definir"); etiquetas: docs X/Y, honorários, cidade, prazo crítico ("<tag> em N dias", vermelha se faltarem 7 dias ou menos, "<tag> hoje", "<tag> já ocorreu"), no Follow-up "retornos n/N" ou "contato mensal", "retorno dd/mm HH:MM" (vermelha se atrasado); prévia da última mensagem registrada.
- Arrastar e soltar entre colunas: soltar o card muda a fase na hora, em qualquer direção, sem abrir janela, sem exigir mensagem e sem passar pelo WhatsApp. Isso vale também para as fases que têm decisão (de Diagnóstico para Reunião, de Reunião para Follow-up). A única pergunta é o motivo, ao soltar em Perdido; cancelar deixa o lead onde estava. Um toast confirma ("<nome> movido para <fase>").
- Arrastar o card e trocar a fase no seletor da ficha dão o mesmo resultado e usam a mesma função. Enviar mensagem é sempre opcional e fica nos botões da barra de ações da ficha.
- Regra para toda a interface: nunca impeça uma mudança de fase nem a condicione ao envio de mensagem, e nunca mostre um aviso mandando usar uma opção que está em outro lugar da tela ou fora da área visível.
- Layout de tela cheia: body com 100% de altura, flex em coluna e overflow hidden; main com flex 1 e overflow auto; .kanban com grid-template-columns repeat(<número de fases>, minmax(185px, 1fr)) ocupando a altura restante (com mais de 7 fases, reduza o mínimo até 160px); cada coluna com height 100% e a lista de cards rolando por dentro. Resultado: em tela cheia, a partir de uns 1350px de largura com 7 fases, tudo cabe sem barra de rolagem e as colunas descem até o fim da janela. Com a janela reduzida, aparecem as rolagens horizontal e vertical. Fonte base de 15px.

Modal Novo lead: Nome, WhatsApp (DDI + DDD + número, placeholder 5511999998888), Produto (A definir + produtos), Cidade, Origem (Instagram, indicação…), Data do próximo passo (datetime-local). Depois de criar, a ficha abre.

Ficha do lead (gaveta lateral à direita, até 760px de largura, fecha com ×, Esc ou clique fora):
- Cabeçalho com borda superior na cor da fase: nome; botão vermelho "Excluir lead" com confirmação ("O lead, as mensagens registradas, o histórico e os arquivos anexados serão apagados. Não dá para desfazer."); telefone, origem e data de entrada; seletor de fase (muda a fase direto, igual a arrastar o card, e antes grava o que foi digitado nos campos da fase e ainda não foi salvo); seletor de produto.
- Subabas: Etapa atual (abre por padrão), Mensagens, Ficha, Documentos, Histórico.
- Barra de ações: fica logo abaixo das subabas, em Etapa atual, fixa e fora da área que rola, com fundo tingido. Tem um botão para cada ação da fase e o rótulo "Decisão" (ou "Próximo passo", se a fase não tiver decisão). Os botões precisam estar sempre à vista e clicáveis, sem rolar a ficha, em qualquer tamanho de janela. Não coloque ações no fim da ficha, depois do roteiro, do resumo ou dos formulários.
- Janela da ação: abre no centro da tela só ao clicar num botão da barra, nunca ao arrastar o card ou trocar a fase no seletor. É o caminho para enviar a mensagem e mudar de fase de uma vez. Traz título, nome do lead, explicação, avisos (documentos que faltam, validade não salva), um textarea já preenchido com a mensagem da função correspondente (a versão do produto do lead, se houver; senão a geral), "Cancelar" e o botão que abre o WhatsApp com o texto e depois chama /decisao. Esc fecha só a janela, não a ficha. A janela já é a confirmação: não peça uma segunda. Antes de abri-la, grave o que foi digitado nos campos da fase e ainda não foi salvo, para nada se perder e a mensagem sair com os dados atuais.
- Etapa atual: bloco com "FASE N", nome, descrição e próximo retorno (etiqueta "atrasado" quando vencido); "Roteiro da fase · X de Y" com checkboxes; aviso "Decisão: …"; e os campos da fase. Em cada fase, os botões da barra e os campos são:
  · Novo contato: botão "Mover para <próxima fase>".
  · Triagem: "Documentos completos" (avisa quais obrigatórios faltam, tem a opção "mover sem enviar mensagem") e "Sem base para análise".
  · Diagnóstico: data do prazo crítico com contagem de dias (para produtos que têm); textarea "Resumo do caso para a reunião" com botão Salvar; botões "Viável · marcar reunião" e "Inviável · encerrar" na barra.
  · Reunião e proposta: data e hora da reunião, honorários, validade da proposta e resultado, com botão Salvar; botões "Aceitou na hora" (vai para Fechado), "Pediu tempo" (avisa se a validade não foi salva, vai para Follow-up) e "Cliente não compareceu".
  · Follow-up: lista dos N retornos com as datas, marcados conforme feitos ("hoje ou atrasado" no próximo); botão "Nº retorno" com a mensagem da função followup_N (chama /followup); seletor de objeção; botões "Aceitou a proposta" e "Não aceitou" (com campo de motivo) e "Contato mensal" (manter contato mensal com conteúdo).
  · Fase extra: roteiro, decisão (se houver) e botão "Mover para <próxima fase>".
  · Perdido: mostra o motivo.
  · No fim, "Mensagens desta fase": cada mensagem pronta da fase com os botões Copiar e WhatsApp. O WhatsApp abre o app e registra a mensagem como enviada.
- Mensagens: seletor de mensagens prontas agrupado por fase (fase atual primeiro), textarea, botões "Copiar texto" (pergunta se deve registrar como enviada) e "Abrir no WhatsApp" (abre https://wa.me/<telefone>?text=<texto> e registra). Abaixo, a lista "Mensagens enviadas".
- Ficha: perguntas da triagem do produto com textarea de resposta; Contato (nome, WhatsApp, cidade, origem, data do prazo crítico se o produto tiver, próximo passo); Reunião e proposta (reunião, honorários, validade, objeção, resultado); observações internas; motivo da perda quando Perdido; botão "Salvar ficha".
- Documentos: checklist com checkbox (opcionais marcados como "(opcional)"); formulário de anexo (arquivo + "Qual documento?"); lista de arquivos com link para abrir.
- Histórico: eventos com data e hora.

Fluxograma: fase 1 e depois cada fase como um passo numerado com borda na cor da fase, a tarefa ("O que fazer"), o roteiro e a decisão. Depois do Diagnóstico, dois ramos: Viável (convite para reunião com o advogado) e Sem viabilidade (encerramento e Perdido).

Comparativo: tabela com uma coluna por produto (cabeçalhos nas cores dos produtos), linhas Leads recebidos, uma linha "Em <fase>" para cada fase ativa, Fechados, Perdidos, Conversão, Honorários fechados e Ticket médio. Abaixo, um cartão por produto com o público e os documentos pedidos.

Mensagens prontas: um grupo por fase (título na cor da fase e selo "FASE N"), cada mensagem editável (título, produto, função opcional e texto) com os botões Excluir, Copiar e Salvar, e "+ Nova mensagem" em cada grupo. A mensagem que tem função mostra uma etiqueta com o nome do botão que a usa. No topo, a explicação das variáveis e dos [colchetes].

Avisos rápidos (toast) só para confirmar o que foi feito (salvou, copiou, moveu) e para erros, nunca para dizer onde fica uma opção. Datas no formato brasileiro.

=== 8. Paleta ===
Nenhuma cor é predefinida: toda a paleta sai da logo anexada. Leia a imagem, extraia as cores dominantes (ignorando o fundo branco ou transparente) e monte as variáveis CSS: cor escura principal (texto, botões primários, aba ativa), duas famílias de apoio com versões clara e escura, fundo geral numa versão bem clara e neutra de uma cor da logo, fundo do topo um tom acima, um tom de vermelho que combine com a paleta para perigo e Perdido, e uma cor por fase, indo das mais claras nas fases iniciais até as mais fechadas no Fechado. Cada produto ganha uma cor própria da paleta, usada na faixa do card, nas etiquetas e no Comparativo. Garanta contraste legível de texto branco sobre as cores das faixas, contadores e cabeçalhos. No resumo antes de construir, mostre a paleta escolhida com os códigos hexadecimais.

=== 9. App (desktop.py) ===
- Antes de importar o app: DATA_DIR na pasta de dados do usuário (Mac: ~/Library/Application Support/<NOME DO APP>; Windows: %APPDATA%\<NOME DO APP>) e PAINEL_SENHA vazio (o servidor só escuta em 127.0.0.1).
- Escolhe uma porta livre, sobe o uvicorn numa thread, espera /saude responder e abre webview.create_window(<NOME DO APP>, url, js_api=Ponte(), width=1440, height=900, min_size=(1000, 650), maximized=True).
- Ponte: abrir_link(url) abre no navegador ou no WhatsApp do computador (só https:// e http://127.0.0.1); copiar(texto) usa pbcopy no Mac e a área de transferência do Windows via ctypes (CF_UNICODETEXT), sem dependências extras. No app.js, abrirLink e copiarTexto usam window.pywebview.api quando ela existe e caem para window.open e navigator.clipboard no navegador. Links com target=_blank também passam pela ponte.
- Ícone: um elemento da logo (a inicial ou o símbolo) centralizado em fundo da cor principal, como icone.png (1024px) e icone.icns (Mac, com iconutil) ou icone.ico (Windows, com Pillow).
- Build (numa .venv com os requirements, mais pywebview, pyinstaller e Pillow):
  Mac:
    pyinstaller --noconfirm --windowed --name "<NOME DO APP>" --icon icone.icns --osx-bundle-identifier br.adv.<nome-sem-espaços>.crm --add-data "app/static:app/static" --collect-submodules uvicorn --hidden-import app.main desktop.py
    ditto -c -k --sequesterRsrc --keepParent "dist/<NOME DO APP>.app" ~/Downloads/"<NOME DO APP>.zip"
  Windows:
    pyinstaller --noconfirm --windowed --name "<NOME DO APP>" --icon icone.ico --add-data "app/static;app/static" --collect-submodules uvicorn --hidden-import app.main desktop.py
    compacte a pasta dist\<NOME DO APP> em %USERPROFILE%\Downloads\<NOME DO APP>.zip (PowerShell Compress-Archive)
- Escreva "<NOME DO APP> - Como instalar.txt" na pasta Downloads, em linguagem simples:
  Mac: descompactar, arrastar para Aplicativos, primeira abertura com clique direito > Abrir (o app não é assinado).
  Windows: descompactar numa pasta fixa (por exemplo Documentos), criar um atalho do .exe na área de trabalho, e na primeira abertura, se aparecer o aviso do Windows, clicar em "Mais informações" > "Executar assim mesmo".
  Nos dois: onde ficam os dados, que atualizar é só substituir o app (os dados ficam) e um roteiro curto de uso por fase.

=== 10. Testes antes de entregar ===
- No navegador (uvicorn em localhost:8000): criar um lead de cada produto, passar por todas as fases usando os botões da barra de ações, conferir que cada janela abre preenchida com a mensagem da sua função, marcar documentos, anexar um arquivo, registrar todos os retornos do Follow-up, contato mensal, Perdido com motivo, editar e criar mensagens prontas, excluir um lead.
- Mudança de fase, em 1440x900 e 1000x650 (o tamanho mínimo da janela): arrastar com o mouse um card de cada fase para a seguinte, incluindo Diagnóstico → Reunião e Reunião → Follow-up, e repetir pelo seletor da ficha. Em cada caso, confira que o lead mudou de fase na hora, sem janela, sem abrir o WhatsApp e sem registrar mensagem. Arrastar para Perdido pede só o motivo.
- Botões da barra de ações: cada um abre a sua janela, e o botão de enviar e mover está inteiro dentro da tela e responde ao clique nos dois tamanhos.
- Ficha aberta em cada fase, nos mesmos dois tamanhos: todos os botões da barra de ações à vista sem rolar, e ainda à vista depois de rolar até o fim.
- Layout: 1512x900 e 1440x820 sem nenhuma barra de rolagem (com 7 fases); 1100x650 com rolagem.
- No app empacotado: abrir, criar e excluir um lead e conferir que os dados ficam na pasta de dados do usuário.

=== 11. Como vamos trabalhar ===
Antes de escrever qualquer código, colete os dados do escritório comigo fazendo exatamente as 8 perguntas abaixo, uma por vez, na ordem, com o número e o texto como estão escritos. Espere a minha resposta antes de passar para a próxima. Não faça outras perguntas e não sugira respostas. Quando eu responder "use o padrão", use o padrão desta especificação. Quando eu responder "escreva você" ou "sugira você", escreva com base na área, nos produtos e no tom que eu informei.

1. Quais são os dados do escritório? Informe: nome do escritório, nome do advogado, área de atuação, quem fala nas mensagens (o próprio advogado, em primeira pessoa, ou um atendente, com o nome dele), horário de atendimento, prazo da análise em dias úteis, nome do app e se o computador é Mac ou Windows.
2. Qual é a identidade visual? Anexe a logo do escritório.
3. Quais são os produtos (serviços) do escritório? Para cada um: nome, público, perguntas da triagem, documentos (obrigatórios e opcionais) e, se houver, o prazo crítico (uma data importante do caso, como audiência ou leilão).
4. Quais são as fases e o roteiro de cada uma? As fases padrão são Novo contato, Triagem, Diagnóstico, Reunião e proposta, Follow-up, Fechado e Perdido. Você pode manter, renomear ou acrescentar fases. Depois, liste o que fazer em cada fase, ou responda "sugira você".
5. Quais são as decisões de cada fase, os dias dos retornos do Follow-up e as objeções mais comuns? Pode responder "use o padrão".
6. Quais são as mensagens prontas de Novo contato e Triagem? Precisam existir pelo menos a confirmação de recebimento dos documentos e a orientação para caso sem base. Se não tiver, responda "escreva você".
7. Quais são as mensagens prontas de Diagnóstico e Reunião e proposta? Precisam existir pelo menos o convite para a reunião (caso viável), o encerramento (caso inviável), o envio da proposta depois da reunião e a mensagem para o cliente que não compareceu. Se não tiver, responda "escreva você".
8. Quais são as mensagens prontas de Follow-up, Fechado, Perdido e das fases que você acrescentou? Precisam existir pelo menos uma mensagem para cada retorno do Follow-up, o encerramento por recusa ou falta de resposta e o envio do contrato. Se não tiver, responda "escreva você".

Quando você mesmo escrever mensagens: estilo de WhatsApp, curtas, cordiais, no tom de quem fala (resposta 1), usando as variáveis. Além das funções obrigatórias, inclua as que todo escritório usa: resposta inicial, contato fora do horário, cliente que pergunta o valor logo de início, perguntas da triagem por produto, pedido de todos os documentos, lembrete de documentos pendentes, confirmação e lembretes da reunião, resposta à objeção de honorários, dados para pagamento da entrada, boas-vindas e encerramento por estar fora do perfil.

Depois da 8ª resposta, mostre um resumo curto: fases, produtos, paleta com os códigos e a função atribuída a cada mensagem. Em seguida comece a construir, sem pedir confirmação. Siga a especificação do início ao fim: construir, testar no navegador, gerar o app, o zip e o arquivo "Como instalar".
```
