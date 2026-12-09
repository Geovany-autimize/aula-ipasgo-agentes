# Referência do Módulo 1: os prompts das Práticas 1 a 7 (versão atual)

Este arquivo é a régua do prompt de revisão. Cada prática traz o prompt inteiro e o checklist dela, na parte ENTREGA.

## Prática 1 · O painel

Você vai criar, na subpasta painel/ desta pasta, um painel web SIMULADO de gestão de plano de saúde para uma aula. Dados 100% fictícios. Interface em português do Brasil, sem travessão.

REGRA GERAL: tudo fica só neste computador e na minha conta do Supabase. Não publique nada em serviço externo e não crie repositório.

1. CONEXÃO PRIMEIRO
• Use o conector do Supabase e o projeto [nome do seu projeto]. Ele é o banco do projeto inteiro: login, dados, API e, mais à frente, o cofre de chaves.
• Antes de criar algo, liste as tabelas existentes e me confirme o projeto.

2. STACK
• React + Vite + Tailwind, visual limpo em azul e branco. Vite sempre na porta 5173 (strictPort).
• Supabase para banco, login e API. Crie painel/.env com VITE_SUPABASE_URL e VITE_SUPABASE_ANON_KEY e um .env.example sem valores. Use a chave anon legacy (a que começa com eyJ). A service role nunca entra em arquivo deste computador (nem .env, nem código do painel); a única exceção é dentro da Edge Function, que usa a variável SUPABASE_SERVICE_ROLE_KEY que o próprio Supabase já fornece a ela.

3. BANCO (por migrations)
• Tabelas: planos, beneficiarios, mensalidades, exames, contatos_cobranca, acoes_agente e api_keys.
• acoes_agente: o que foi pedido, o que foi feito, resultado, origem e data. É o registro de tudo o que o agente fizer.
• api_keys: user_id, nome, chave, criada_em e revogada. RLS: cada usuário só enxerga a própria chave. No máximo uma chave não revogada por usuário (índice único parcial).
• exames: o status é solicitado, autorizado, realizado ou negado.
• View v_inadimplentes: mensalidade vencida e não paga, com dias de atraso e valor devido. Uma linha por mensalidade vencida, com id, nome, telefone e plano do beneficiário. Na tela, agrupe por beneficiário.
• RLS ligado em todas as tabelas, com acesso para usuário autenticado.
• Seed: 3 planos, 40 beneficiários, 12 meses de mensalidades (cerca de 20% dos beneficiários com mensalidade vencida e não paga) e 60 exames (exame com data futura nunca fica como realizado). Datas relativas a hoje: os 12 meses terminam no mês atual. Nas contas de data, use o fuso America/Sao_Paulo.
• Usuário demo: demo@painel.com / Painel@2026, já confirmado. Crie por SQL em auth.users e auth.identities, com as colunas de token como texto vazio (nunca NULL), e teste o login antes de seguir.

4. API DO SISTEMA
• Edge Function "api" com: GET /beneficiarios, GET /beneficiarios/{id}, GET /inadimplentes, GET /exames, POST /exames, POST /contatos-cobranca, GET /acoes-agente e POST /acoes-agente.
• Campos dos POST: /exames (beneficiario_id, tipo, data_exame); /contatos-cobranca (beneficiario_id, canal, observacao); /acoes-agente (pedido, acao, resultado, origem).
• Formato das respostas: as listas vêm embrulhadas com o total ({total, beneficiarios}, {total, exames}, {total, acoes}); GET /inadimplentes devolve {total_mensalidades, total_beneficiarios, valor_total, inadimplentes}.
• Toda chamada exige o header x-api-key. A função confere a chave em api_keys (revogada ou inexistente = 401) e só então lê o banco.
• Publique a função com a verificação de JWT desligada (verify_jwt = false): quem autentica é o x-api-key.
• Explique em uma frase a escolha: um sistema externo não faz login como pessoa, então usa uma chave própria, que pode ser revogada.

5. TELAS
• Login, Dashboard (ativos, receita do mês, % de inadimplência, exames do mês), Beneficiários (busca e detalhe), Inadimplência (lista da v_inadimplentes com botão "Registrar contato de cobrança" e os contatos já registrados), Exames (filtro por status) e Assistente (vazia, com o texto "Em breve: o seu agente vai conversar aqui").
• Contas do Dashboard: receita do mês = mensalidades pagas da competência atual; % de inadimplência = beneficiários com mensalidade vencida e não paga sobre o total de beneficiários.
• Aba "Documentação da API", dentro do painel: URL base com botão Copiar; cada endpoint em um cartão com método, parâmetros, exemplo de requisição (curl) e de resposta JSON.
• No topo dessa aba, a chave de API da conta logada, gerada no primeiro acesso (uma só, mesmo que a tela carregue duas vezes): aparece mascarada, com botões Revelar, Copiar e Gerar nova (revoga a anterior), e o aviso "Guarde esta chave: é com ela que o seu agente vai se conectar ao painel".

6. ENTREGA
• Trabalhe nesta ordem e, ao fim de cada parte, me diga em uma linha o que ficou pronto: conexão, banco, seed, API, telas e documentação.
• Rode o projeto e me passe o endereço local.
• Checklist final: login com o demo, dashboard com números, inadimplentes listados, contato registrado, chave gerada e visível na aba Documentação (o botão Copiar quem testa sou eu) e GET /inadimplentes respondendo com ela.

## Prática 2 · A casa do agente

Você é o meu agente de IA. Esta pasta meu-agente é o projeto inteiro: nela já está painel/, a plataforma que você vai operar. Agora crie SÓ a sua estrutura, sem preencher nada.

1. Na raiz do projeto, crie a pasta agente/. Ela é a sua casa: tudo o que é seu fica dentro dela (é esta pasta que vamos abrir no Obsidian). Não mexa em painel/.
2. Dentro de agente/, crie estas cinco pastas, cada uma com um README.md curto explicando a função dela (descreva só a função da pasta, sem dizer que ela está vazia):
agente/agent/      quem você é: identidade, tom de voz e regras de trabalho
agente/user/       quem eu sou: meu perfil, empresa e rotina
agente/memory/     o que você lembra: o segundo cérebro
agente/knowledge/  material de estudo: documentos, manuais e integrações
agente/sessions/   o registro de cada conversa

Regras desta etapa:
• Não crie identity.md, profile.md nem qualquer outro arquivo de conteúdo.
• Não invente dados sobre mim nem sobre você. agent/ e user/ serão preenchidas na próxima etapa, comigo, por entrevista.
• memory/, knowledge/ e sessions/ ficam só com o README.md por enquanto; elas se enchem com o uso.
• Nada do agente vai para a raiz nem para painel/: as cinco pastas só existem dentro de agente/.
No fim, mostre a árvore do projeto (painel/ e agente/ lado a lado na raiz) e pare.

## Prática 3 · Identidade

Agora vamos preencher agente/agent/ e agente/user/. Me entreviste antes de escrever qualquer coisa.

Faça as perguntas em 2 blocos curtos, em texto corrido, sem opções de múltipla escolha, e espere eu responder cada bloco:
Bloco 1 (sobre mim): meu nome e cargo; empresa e setor; as 3 tarefas que mais se repetem na minha semana; os sistemas que eu uso; como prefiro receber respostas (curto, detalhado, em tópicos).
Bloco 2 (sobre você): que nome você vai ter; qual o seu papel para mim; tom de voz; o que pode fazer sozinho; o que sempre precisa da minha confirmação.

Com as respostas, crie:
• agente/user/profile.md: meu perfil
• agente/agent/identity.md: seu nome, papel e tom de voz
• agente/agent/instructions.md: regras de trabalho, o que pode fazer sozinho e o que precisa da minha confirmação. Escreva só o que eu respondi; não acrescente regras que eu não disse.

Depois crie o arquivo CLAUDE.md na raiz do projeto (meu-agente/CLAUDE.md) com esta regra: no começo de toda conversa nesta pasta, antes de qualquer outra coisa, leia agente/user/profile.md, agente/agent/identity.md, agente/agent/instructions.md e, quando existir, agente/memory/MEMORY.md, e siga o que estiver neles. Acrescente a regra: tudo deste projeto fica só neste computador e no Supabase; nada é publicado em serviço externo.

Mostre os arquivos e pergunte se quero ajustar algo. No fim, me avise: daqui em diante, abra o Claude Code sempre na pasta meu-agente.

## Prática 4 · Segundo cérebro

Monte o segundo cérebro dentro de agente/memory/, na estrutura mínima de memória abaixo. Não mexa em agente/agent/ nem em agente/user/ e não invente dados sobre mim.

Crie:
agente/memory/MEMORY.md     resumo destilado do que mais importa, lido em toda conversa
agente/memory/entities/     uma nota por pessoa, cliente, sistema ou produto
agente/memory/semantic/     fatos e regras que valem sempre
agente/memory/procedural/   como fazer: passo a passo de cada processo
agente/memory/episodic/     o diário: uma nota por dia
agente/memory/hubs/         notas índice de um assunto (ex.: financeiro)

Em cada pasta, um README.md curto: o que guarda, quando uma nota entra ali e como você usa a pasta ao responder.
Crie agente/memory/hubs/indice.md, a nota índice, ligando os README e o MEMORY.md com [[wikilinks]]. Para os README, use o caminho no link: [[entities/README|entities]].
No MEMORY.md, títulos vazios (Sobre o dono, Sobre o negócio, Preferências, Em andamento) e links para [[indice]] e [[regras-das-notas]].
Regra para sempre: nomes de arquivo em minúsculas com hífen (exceto MEMORY.md e os README.md) e toda nota cita as outras com [[nome-da-nota]]. Grave essa regra em agente/memory/semantic/regras-das-notas.md, a única nota de conteúdo desta etapa.
Atualize também o agente/memory/README.md, apontando para o MEMORY.md e para a nota índice.
No fim, mostre a árvore de agente/.

## Prática 5 · Chat e modelo

Agora dê uma interface para você, o agente: a aba Assistente do painel vira o chat onde eu converso com você. Tudo local, usando o Gemini com a chave gratuita do Google AI Studio. Interface em português do Brasil, sem travessão.

IMPORTANTE: nesta etapa você SÓ conversa. Ainda não tem acesso aos dados do painel nem ferramentas. Isso é de propósito: a integração vem na próxima etapa.

1. SERVIDOR LOCAL DO AGENTE
• Crie agente/servidor/ (Node.js + Express, porta 8787). A lista de conversas e o histórico o painel lê direto do Supabase; o envio de mensagens e tudo do Gemini passam por este servidor. Faça com que ele aceite conexões só deste computador (127.0.0.1 e ::1). CORS liberado para http://localhost e http://127.0.0.1 em qualquer porta.
• agente/servidor/.env com SUPABASE_URL e SUPABASE_ANON_KEY (copie de painel/.env) e GEMINI_CHAVE e GEMINI_MODELO (vazias, preenchidas pela tela). Um .env.example sem valores. Nada de service role.
• O painel envia o token do usuário logado em cada chamada; o servidor usa esse token para falar com o Supabase, respeitando o RLS.
• Se a porta 8787 estiver ocupada, mostre um erro claro dizendo como liberar.

2. CHAVE DO GEMINI (tela "Modelo" dentro da aba Assistente)
• Um campo só: "Cole a sua chave do Gemini", com o link aistudio.google.com/apikey. O botão "Buscar modelos" fica sempre ativo.
• Não valide a chave pelo começo dela: o Google tem chaves que começam com AQ. e com AIza. Quem decide se a chave vale é a resposta do Google.
• Antes de usar, limpe a chave: tire espaços, aspas e quebras de linha do começo e do fim.
• Envie a chave sempre no cabeçalho x-goog-api-key. Nunca como Authorization Bearer e nunca na URL. Toda chamada ao Google sai do servidor, nunca do navegador.

3. SÓ OS MODELOS QUE FUNCIONAM NESSA CHAVE
• "Buscar modelos": GET https://generativelanguage.googleapis.com/v1beta/models?pageSize=1000, lendo todas as páginas.
• Fique só com modelos cujo nome começa com gemini-, que tenham generateContent em supportedGenerationMethods e que NÃO tenham no nome: image, tts, live, audio, embedding, transcribe, omni, nano-banana, robotics, computer-use, deep-research, customtools, latest, preview, exp ou pro.
• Teste de verdade no máximo 8 candidatos, em paralelo, 20 segundos de limite cada: generateContent com o texto "ok". Se houver mais de 8, teste primeiro os da ordem de recomendado abaixo e depois os de versão mais nova; os demais aparecem em "ver detalhes" como "não testado" (é esperado, não é erro). Só entra no seletor quem responder 200 e cujo campo modelVersion da resposta seja igual ao nome pedido (isso tira os modelos aposentados, que o Google redireciona em silêncio).
• Os reprovados ficam em "ver detalhes", com o motivo em português: 404 = modelo desativado; 403 ou 429 = sem cota no plano gratuito.
• Recomendado, já selecionado e com o selo "Recomendado: mais leve, rende mais conversas": o primeiro que passou nesta ordem: gemini-3.5-flash-lite, gemini-3.1-flash-lite, qualquer outro com flash-lite no nome, gemini-3.8-flash.
• Guarde a lista testada por 24 horas, num arquivo local do servidor. Botões Trocar chave, Trocar modelo (abre a lista testada; clicar em um modelo já salva) e Testar de novo. A chave salva aparece mascarada, mostrando só os 4 últimos caracteres.

4. CHAMADA AO MODELO E ECONOMIA DE COTA
• POST v1beta/models/{modelo}:generateContent com systemInstruction e contents. Não envie temperature.
• Para modelos cujo nome começa com gemini-3, envie thinkingConfig com thinkingLevel "minimal". Se o Google recusar o campo (erro 400), repita sem ele.
• maxOutputTokens 800.
• Contexto de cada mensagem: agente/agent/identity.md, agente/agent/instructions.md, agente/user/profile.md, agente/memory/MEMORY.md e as últimas 10 mensagens da conversa.
• Regra fixa no systemInstruction: "Você ainda não está conectado ao painel. Se perguntarem sobre beneficiários, inadimplência, exames ou qualquer dado do sistema, responda que ainda não tem acesso e que a conexão é feita na aba Integrações. Nunca invente números."
• Em 429, uma única nova tentativa depois do tempo que o Google indicar (ou 20 segundos). Se falhar de novo, avise no chat: "limite gratuito do Gemini atingido, espere 1 minuto".
• Embaixo de cada resposta, discreto: modelo usado e tokens gastos (usageMetadata).

5. BANCO (migration, no mesmo Supabase)
• conversas (id, user_id, titulo, criada_em) e mensagens (id, conversa_id, papel usuario|agente|erro, conteudo, modelo, tokens, criada_em). RLS: cada usuário vê só as suas.

6. SESSIONS
• Cada conversa também vira uma nota em agente/sessions/AAAA-MM-DD-titulo-curto.md, atualizada a cada mensagem: no topo, data, id da conversa, modelo e a linha "mensagens_na_memoria: 0"; depois as mensagens com horário e autor.

7. INTERFACE (aba Assistente)
• Três partes, em abas internas: Chat, Modelo e Integrações.
• Chat: lista de conversas à esquerda, botão Nova conversa, histórico carregado do Supabase, balões separados (eu à direita, agente à esquerda) com horário, indicador "digitando...", Enter envia e Shift+Enter quebra linha.
• Integrações: um cartão "Painel do plano de saúde" com o selo "Não conectado" e o texto "Próxima etapa: conectar o agente à API do painel". Sem campos por enquanto.
• Erros claros no próprio chat, sempre com a mensagem original do Google junto: chave inválida, modelo desativado, limite gratuito atingido e servidor do agente desligado.

8. ENTREGA
• Ao fim de cada parte, me diga em uma linha o que ficou pronto.
• Rode o servidor e o painel e me passe os dois endereços. Crie na raiz o arquivo COMO-RODAR.md com os comandos para ligar tudo de novo, em Windows e em Mac.
• Checklist: chave aceita, lista só com modelos testados, recomendado salvo, "quem é você?" respondido com a identidade de agente/agent/, "quais beneficiários estão inadimplentes?" respondido com "ainda não tenho acesso", nota criada em agente/sessions/ e histórico de volta depois de recarregar a página.

## Prática 6 · Integração

Agora conecte você, o agente, ao painel. Hoje a aba Integrações mostra "Não conectado". Quero colar ali a chave da API do painel e, a partir daí, você passa a consultar e a agir no sistema pelo chat.

1. COFRE (migration, no mesmo Supabase)
• Confirme que a extensão supabase_vault está ativa; se não estiver, ative.
• Tabela integracoes (id, user_id, nome, url_base, secret_id, conectada_em). Ela guarda só o secret_id, nunca a chave. RLS: cada usuário vê só as suas.
• Duas funções no banco, com security definer e conferindo auth.uid(): salvar_integracao(nome, url_base, chave), que grava a chave no Vault e o secret_id na tabela; e ler_chave_integracao(nome), que devolve a chave só para o dono. Mais remover_integracao(nome).
• O servidor do agente chama essas funções com o token do usuário logado. A chave nunca vai para arquivo, para o navegador depois de salva, nem para a memória do agente.

2. ABA INTEGRAÇÕES
• Cartão "Painel do plano de saúde" com dois campos: URL base da API e Chave da API (os dois estão na aba Documentação da API). Botão Conectar.
• Conectar: o servidor testa GET /inadimplentes com a chave. Deu certo: salva no cofre e o selo vira "Conectado", com a data e a lista do que o agente passa a poder fazer. Deu errado: mostra o motivo (chave errada, URL errada, API fora do ar) e não salva.
• Botão Desconectar: remove do cofre e o selo volta para "Não conectado".

3. FERRAMENTAS DO AGENTE (function calling do Gemini)
• Só existem quando a integração está conectada. Sem conexão, vale a regra antiga: "ainda não tenho acesso".
• Leitura, executa direto: consultar_inadimplentes (GET /inadimplentes), buscar_beneficiario (GET /beneficiarios) e listar_exames (GET /exames).
• Escrita, sempre com a minha confirmação: registrar_cobranca (POST /contatos-cobranca) e agendar_exame (POST /exames). Antes de executar, o chat mostra um cartão "O agente quer fazer isto" com os dados (o nome do beneficiário, não só o id) e os botões Confirmar e Cancelar. Só executa depois do Confirmar. Cancelar responde com um texto fixo, sem nova chamada ao modelo. A confirmação pendente pode ficar só na memória do servidor.
• A cada pergunta o servidor lê a chave do cofre, usa e descarta. No máximo 4 chamadas de ferramenta por pergunta. Resposta da API resumida antes de voltar ao modelo (até 20 linhas), com as mensalidades agrupadas por beneficiário. Toda lista cita o id de cada beneficiário, para o pedido seguinte não precisar consultar de novo.
• No Gemini: declare as ferramentas em tools.functionDeclarations; devolva ao modelo as parts dele exatamente como vieram (com thoughtSignature); responda cada functionCall com um functionResponse com o mesmo id e name, todas juntas no turno seguinte.
• Troque a regra fixa do systemInstruction: conectado, "use as ferramentas para responder com dados reais do painel e nunca invente números"; desconectado, a regra do "ainda não tenho acesso". Diga também ao modelo para chamar a ferramenta de escrita direto, sem pedir confirmação por texto: quem pede a confirmação é o cartão do chat. Isso vale mesmo que agente/agent/instructions.md fale em confirmação: no chat do painel, a confirmação é o cartão, não um "sim" por texto. Não altere o instructions.md.

4. REGISTRO DE TUDO
• Toda ferramenta executada (e toda ação cancelada) vira uma linha em acoes_agente pelo POST /acoes-agente: o que foi pedido, o que foi feito e o resultado.
• Nova aba interna "Atividade" na aba Assistente: a lista das ações do agente, da mais nova para a mais antiga (GET /acoes-agente).
• No balão do chat, um cartão do que foi executado (ex.: "Consultei 8 inadimplentes"), com link para a tela do painel. Guarde esses cartões numa coluna nova acoes (jsonb) em mensagens, para aparecerem depois de recarregar.

5. ENTREGA
• Ao fim de cada parte, me diga em uma linha o que ficou pronto. Atualize o COMO-RODAR.md se algo mudou.
• Checklist: antes de conectar, o agente diz que não tem acesso; chave colada e selo "Conectado"; "quais beneficiários estão inadimplentes?" respondido com dados reais; "registre um contato de cobrança para o primeiro da lista" pede confirmação, executa e aparece na tela Inadimplência; a aba Atividade mostra as ações; a tabela integracoes mostra só o secret_id; depois de Desconectar, o agente volta a dizer que não tem acesso.

## Prática 7 · O agente que aprende

Agora faça você, o agente, aprender com as conversas: o que foi dito no chat do painel vira memória organizada em agente/memory/, ligada por [[wikilinks]].

1. ABA "MEMÓRIA" (nova aba interna da aba Assistente)
• Botão "Consolidar memória" e, no chat, o comando /consolidar. Os dois chamam o mesmo POST /consolidar no servidor. O comando /consolidar e o resultado dele aparecem no chat, mas não são gravados em mensagens.
• Mostra quantas conversas têm mensagens novas ainda fora da memória e, depois de rodar, a lista de notas criadas e atualizadas.
• Enquanto roda, o botão fica travado (sem clique duplo).

2. O QUE A CONSOLIDAÇÃO FAZ
• Lê as notas de agente/sessions/ e pega só as mensagens que ainda não foram para a memória (a linha mensagens_na_memoria do topo da nota diz até onde já foi).
• Pede ao Gemini, com resposta em JSON (responseMimeType application/json) e maxOutputTokens 4000, para extrair só o que apareceu de verdade: entidades (pessoas, sistemas, produtos), fatos e regras, processos, decisões, pendências e, com prioridade, as CORREÇÕES que eu fiz ("não, o certo é..."). Envie junto os nomes das notas que já existem, para ele reaproveitar em vez de criar outra igual.
• Grava em agente/memory/: entities/, semantic/, procedural/, episodic/AAAA-MM-DD.md (o registro do dia, com link para cada session de origem) e hubs/meu-trabalho.md (índice ligado a [[indice]]).
• Nota que já existe recebe um acréscimo com a data; nunca apague nem invente. Cada nota cita a session de origem com [[wikilink]].
• Atualize agente/memory/MEMORY.md com o que mais importa, em linhas curtas: as correções entram em "Preferências" ou "Sobre o negócio".
• No fim, atualize mensagens_na_memoria em cada session lida. Continuar a mesma conversa depois não pode duplicar nota.
• Se o Gemini devolver algo que não é JSON válido, não grave nada e mostre um erro claro.

3. MEMÓRIA EM USO
• O chat continua lendo agente/memory/MEMORY.md em toda mensagem. Acrescente a ferramenta ler_nota (lê um arquivo de agente/memory/ pelo nome) para quando o MEMORY.md não bastar. Ela funciona mesmo sem a integração conectada.
• Acrescente ao systemInstruction: quando eu ensinar uma regra ou corrigir uma resposta, diga que isso vai para a memória na próxima consolidação.
• Registre cada consolidação em acoes_agente quando a integração estiver conectada.

4. ENTREGA
• Ao fim de cada parte, me diga em uma linha o que ficou pronto.
• Checklist: ensinei uma regra no chat e corrigi uma resposta; cliquei em Consolidar memória; apareceram notas novas em agente/memory/ com [[wikilinks]]; MEMORY.md mudou; consolidar de novo logo em seguida, antes de abrir outra conversa, não cria nada; numa conversa nova, a mesma pergunta veio certa.
