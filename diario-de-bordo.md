### Entradas

#### Semana de 18/09

- **Quem trabalhou e quanto:** Matheus — 4h; Joab — 4h
- **O que foi feito:**
  - Inicialização e estruturação do repositório no GitHub, remoção de arquivos e instruções de template (`LEIA-ME.md`), configuração do esqueleto do `README.md` e redação da primeira versão do `plano-de-acao.md` (Matheus).
  - Pesquisa exploratória de viabilidade técnica comparando projetos de VTubers versus automação para Canais Dark, levantamento das diretrizes da Trilha B (Comunicação) e alinhamento da proposta técnica da equipe (Joab).
- **Obstáculo:** Escolha entre os temas de VTubers e Canais Dark; custou ~2h de discussão da equipe. Resolvido optando por Canais Dark devido à menor complexidade técnica de integração de APIs REST e facilidade de replicação pelo público.
- **Contato com o público:** Nenhum contato nesta semana.
- **Evidência coletada:** n.a. (semana de alinhamento conceitual, pesquisa e estruturação inicial do repositório).
- **Próxima semana:** Estruturar o guia de instalação no `README.md` e testar as requisições básicas na API do Edge TTS e Pexels.

---

#### Semana de 25/09

- **Quem trabalhou e quanto:** Matheus — 5h; Joab — 4h
- **O que foi feito:**
  - Estruturação dos diretórios de código (`src/`) e rastreabilidade (`evidencias/`), configuração de dependências (`requirements.txt`), variáveis de ambiente (`.env.example`), implementação dos scripts de validação inicial (`src/teste_edge_tts.py` e `src/teste_pexels.py`) e consolidação das primeiras evidências e planilha `evidencias.csv` (Matheus).
  - Redação do tutorial técnico inicial no `README.md` com pré-requisitos, instruções de instalação do ambiente, obtenção de chaves de API e roteiro de execução dos testes de síntese de voz e busca de mídia (Joab).
- **Obstáculo:** Entender a estrutura e o funcionamento das APIs que serão usadas na automação (Edge TTS, Pexels e Gemini); custou ~2h de leitura e testes de rotas. Resolvido com scripts de teste dedicados.
- **Contato com o público:** Nenhum contato nesta semana.
- **Evidência coletada:** Print da execução do terminal e arquivos de teste salvos em `evidencias/2026-09-25-execucao-terminal.png`, `evidencias/2026-09-25-teste-audio-edgetts.mp3` e mídias do Pexels(`2026-09-25-teste-pexels-video.mp4`,`2026-09-25-teste-pexels-imagem-id-9784238.jpeg`,`2026-09-25-teste-pexels-imagem-id-4900859.png` ), catalogadas no `evidencias.csv`.
- **Próxima semana:** Integrar a geração de roteiros com a API do Gemini (`src/gerador_roteiro.py`), estruturar o fluxo principal no `src/main.py` e preparar a entrega do Marco 1 (02/10).

---

#### Semana de 02/10

- **Quem trabalhou e quanto:** Matheus — 6h; Joab — 5h
- **O que foi feito:**
  - Modularização do pipeline de áudio (`src/fala.py`), download e corte de mídias (`src/material.py`), montagem e renderização com MoviePy (`src/video.py`), orquestrador completo (`src/main.py`), rotina de extração e salvamento de créditos dos criadores do Pexels (`creditos.txt`), redação da ficha `marco-1.md` e consolidação final das evidências (Matheus).
  - Implementação do gerador de roteiros com a Gemini API (`src/gerador_roteiro.py`) com schema estruturado em JSON para 8 cenas, engenharia de prompt para gerar termos de busca compatíveis com o Pexels, tratamento de instabilidade/erro 503 com retentativas automáticas e atualização do `README.md` com o guia de execução da pipeline completa (Joab).
- **Obstáculo:** Garantir a formatação estrita do JSON retornado pelo Gemini e contornar erros temporários de sobrecarga 503 da API; custou ~3h. Resolvido refinando o system prompt e adicionando exponential backoff.
- **Contato com o público:** Mapeamento dos criadores de conteúdo e canais dark (@oLoboShortsBR, @seeanimais e @estranhascuriosidade) e envio de mensagens e e-mails de abordagem e convite de teste após termos a pipeline funcional do Marco 1; sem resposta ainda (aguardando feedback para o Marco 2).
- **Evidência coletada:** Captura do tráfego do GitHub em `evidencias/2026-10-02-acessos_github.png`, abordagem aos criadores em `evidencias/2026-10-03-dms_criador.pdf` e atualização da planilha `evidencias.csv`.
- **Próxima semana:** Acompanhar o retorno e o feedback do público externo e iniciar os refinamentos de usabilidade e tratamento de falhas.

---

#### Semana de 09/10

- **Quem trabalhou e quanto:** Matheus — 4h; Joab — 6h
- **O que foi feito:**
  - Higienização de dados pessoais em evidências e expurgo definitivo do histórico Git via rebase interativo; padronização métrica de tráfego do repositório (191 visualizações acumuladas) e definição formal de rotina de coleta quinzenal no `marco-1.md` e `plano-de-acao.md`; preparação de ambiente na nuvem via Google Colab com link de execução direta e badge no `README.md`; registro da nova evidência de testes unitários no `evidencias.csv` (Matheus).
  - Criação do arquivo formal de licença de código aberto `LICENSE` (MIT) e sua documentação no `README.md`; refatoração de resiliência e tratamento de falhas em `src/main.py` e `src/material.py` (fail-fast com exceções customizadas `ChaveInvalidaError`/`PexelsError` e adição de timeouts explícitos nas requisições do Pexels: 5s conexão, 15s busca e 60s download); implementação da suíte de 13 testes unitários automatizados com `pytest` em `tests/test_falhas.py` (Joab).
- **Obstáculo:** Garantir testes reproduzíveis sem consumir cotas reais das APIs ou expor credenciais em testes automatizados; custou ~2h. Resolvido utilizando `unittest.mock` para simular cenários de chaves ausentes, respostas 401 de autenticação e timeouts de rede de forma totalmente determinística.
- **Contato com o público:** Disponibilização de acesso sem necessidade de setup local através do Google Colab para facilitar testes por criadores sem familiaridade com terminal e Python.
- **Evidência coletada:** Registro e captura da execução integral da suíte de 13 testes unitários com pytest em `evidencias/2026-10-11-execucao_pytest.png` e atualização do repositório e planilha `evidencias.csv`.
- **Próxima semana:** Acompanhar feedback dos criadores contatados, analisar sugestões de novos formatos de vídeo e aprimoramentos no modelo já criado para o Marco 2.

---

#### Semana de 16/10

- **Quem trabalhou e quanto:** Matheus — 3h; Joab — 0h
- **O que foi feito:**
  - Correção das inconsistências apontadas no diário de bordo: ajuste da referência para `src/fala.py`, especificação dos timeouts reais do Pexels e atualização dos nomes exatos das evidências de 25/09 (Matheus).
  - Abertura de chamado junto ao suporte do GitHub para solicitação de _garbage collection_ e limpeza de cache de commits órfãos, já atendido e concluído pela plataforma (Matheus).
  - Coleta do print de tráfego na data fixa de 16/10 (`evidencias/2026-10-16-visitantes_github.png`), registro no `evidencias.csv` e alinhamento do Campo 7 no `plano-de-acao.md` para visitantes únicos (Matheus).
- **Obstáculo:** Nenhum obstáculo técnico enfrentado nesta semana.
- **Contato com o público:** Nenhum contato nesta semana.
- **Evidência coletada:** Captura da tela de tráfego quinzenal em `evidencias/2026-10-16-visitantes_github.png`, registrada no `evidencias.csv`.
- **Próxima semana:** Iniciar a resolução das pendências do Marco 2 (tratamento de erro 403 do Edge TTS no `src/fala.py` para não gerar áudio vazio e anexar a evidência do 3º criador).

---

#### Semana de 23/10

- **Quem trabalhou e quanto:** Matheus — 1h; Joab — 0h
- **O que foi feito:**
  - Atualização do documento `evidencias/2026-10-03-dms_criador.pdf` com a inclusão da evidência visual de abordagem ao canal @oLoboShortsBR (página 3), sanando a comprovação dos 3 contatos externos solicitados pelo professor para o Marco 2 (Matheus).
- **Obstáculo:** Nenhum obstáculo técnico enfrentado nesta semana.
- **Contato com o público:** Registro formalizado da abordagem ao canal @oLoboShortsBR via YouTube Shorts anexado às evidências.
- **Evidência coletada:** Inclusão da captura de tela do comentário ao criador @oLoboShortsBR no PDF `evidencias/2026-10-03-dms_criador.pdf`.
- **Próxima semana:** Próxima coleta quinzenal fixa de tráfego do GitHub em 30/10 e implementação do tratamento de erro 403 do Edge TTS no `src/fala.py`.

---

#### Semana de 30/10

- **Quem trabalhou e quanto:** Matheus — 10min; Joab — 0h
- **O que foi feito:**
  - Coleta do print quinzenal de tráfego do repositório na segunda data fixa estipulada (`evidencias/2026-10-30-visitantes_github.png`) e registro da medição no `evidencias.csv` (Matheus).
- **Obstáculo:** Nenhum obstáculo técnico enfrentado nesta semana.
- **Contato com o público:** Nenhum contato nesta semana.
- **Evidência coletada:** Captura da tela de tráfego quinzenal em `evidencias/2026-10-30-visitantes_github.png` (1 visitante único nos últimos 14 dias), registrada no `evidencias.csv`.
- **Próxima semana:** Implementar o tratamento de falha 403 do Edge TTS em `src/fala.py` (evitando arquivo `.mp3` vazio), limpar linhas de execução de teste do `evidencias.csv` (mantendo apenas indicadores do Campo 7) e preparar a entrega do Marco 2.

---

#### Semana de 06/11

- **Quem trabalhou e quanto:** Matheus — 0h; Joab — 5h
- **O que foi feito:**
  - Tratamento da falha do Edge TTS em `src/fala.py`: nova exceção `TTSError` com mensagem clara para 403, outros erros HTTP, erro de rede, timeout e áudio ausente, apagando o `.mp3` vazio ou incompleto; `src/main.py` passou a encerrar com código 1 nesses casos (Joab).
  - Testes automatizados da falha do TTS em `tests/test_tts.py` (6 testes, sem internet), somando 19 testes na suíte (Joab).
  - Correção do `README.md`: linha do Edge TTS na tabela de falhas e tabela de procedência dos timeouts, separando o 10s dos scripts de teste dos 5s, 15s e 60s do `src/material.py` (Joab).
  - Limpeza do `evidencias.csv`, mantendo só os indicadores do Campo 7 (visitantes únicos e abordagem ao público externo) e ajuste da descrição dos visitantes únicos (Joab).
- **Obstáculo:** Nenhum obstáculo técnico enfrentado nesta semana.
- **Contato com o público:** Nenhum contato nesta semana.
- **Evidência coletada:** Execução da suíte completa com `python3 -m pytest -v`, mostrando os 19 testes aprovados (13 de `tests/test_falhas.py` e 6 de `tests/test_tts.py`) em `evidencias/2026-11-06-execucao_pytest.png`; e execução de `python src/main.py` que para na primeira falha com a mensagem "GEMINI_API_KEY inválida ou sem permissão. Confira o arquivo .env." em `evidencias/2026-11-06-execucao_chave_gemini_invalida_terminal.png`.
- **Próxima semana:** Coletar o print de visitantes únicos em 13/11 e registrar no `evidencias.csv`; fechar a ficha do Marco 2 com o SHA do commit e pontos de 0,5 em 0,5.

---

#### Semana de 13/11

- **Quem trabalhou e quanto:** Matheus — 2h; Joab — 1h
- **O que foi feito:**
  - Redação da ficha de entrega `marco-2.md` e revisão dos itens de escopo, cortes e autopontuação da equipe (Matheus).
  - Revisão do Campo 2 e Campo 4 do `marco-2.md`, separando os entregáveis do Marco 1 e detalhando os commits de cada melhoria do Marco 2 (Joab).
  - Coleta do print quinzenal de tráfego na terceira data fixa estipulada (`evidencias/2026-11-13-visitantes_github.png`) e registro de 2 visitantes únicos no `evidencias.csv` (Matheus).
  - Correção de compatibilidade do parser do MoviePy 2.x com FFmpeg 7+ em `src/video.py` (ignorando linhas `Stream group` de vídeos do Pexels) e limpeza automática da subpasta de execução em `src/main.py` caso ocorra falha no meio do pipeline (Matheus).
- **Obstáculo:** Falha no parser do MoviePy (`AttributeError` em `ffmpeg_reader.py`) ao abrir vídeos do Pexels contendo metadados `Stream group #0:0` no FFmpeg 7+; custou ~1h de diagnóstico e teste local. Resolvido filtrando a linha no parser em `src/video.py` e removendo a pasta temporária incompleta em caso de erro em `src/main.py`.
- **Contato com o público:** Nenhum retorno recebido dos 3 criadores abordados até o fechamento do Marco 2; planejada nova rodada de abordagem direta com envio do link do Google Colab para o Marco 3.
- **Evidência coletada:** Captura da tela de tráfego quinzenal em `evidencias/2026-11-13-visitantes_github.png` (2 visitantes únicos nos últimos 14 dias), registrada no `evidencias.csv`.
- **Próxima semana:** Realizar nova rodada de abordagem ao público externo com foco no uso via Google Colab e acompanhar feedbacks para o Marco 3 (27/11).

---

#### Semana de 20/11

- **Quem trabalhou e quanto:** Matheus — 3h; Joab — 1h
- **O que foi feito:**
  - Reunião de alinhamento da equipe para análise da devolutiva do Marco 2, discussão da estratégia de facilitação do uso via Google Colab e definição das perguntas do formulário de feedback e novos canais de divulgação (Matheus e Joab).
  - Criação de formulário de avaliação rápida no Google Forms (4 perguntas) e inclusão do link no `README.md` e no notebook do Google Colab (Matheus).
  - Aprimoramento do notebook do Google Colab com links diretos de 1 clique para criação de chaves gratuitas, inclusão de "Modo Demonstração Rápida" (que permite gerar vídeos de teste sem necessidade de `GEMINI_API_KEY`) e download automático do `creditos.txt` junto ao `video_final.mp4` (Matheus).
  - Separação das datas de abordagem dos criadores no `evidencias.csv` (`03/10` para os dois primeiros via DM e `23/10` para o terceiro via comentário no YouTube), atendendo ao apontamento da avaliação do Marco 2 (Matheus).
  - Nova rodada de contato com o público externo enviando o link direto do Google Colab e do formulário de feedback para `@seeanimais`, `@estranhascuriosidade` e para o grupo de estudantes da UFC `Alunos IUV0005 2026.2` (Matheus).
- **Obstáculo:** O canal `@oLoboShortsBR`, que também deveria ser reabordado nesta rodada, não disponibiliza canal de contato direto (como e-mail ou perfil no Instagram), restando apenas a seção pública de comentários dos vídeos no YouTube; por ser um meio de baixa visibilidade para mensagens com múltiplos links, optou-se por não contatá-lo novamente por essa via e expandir a divulgação para o grupo `Alunos IUV0005 2026.2`.
- **Contato com o público:** Reabordagem via DM no Instagram/TikTok aos canais `@seeanimais` e `@estranhascuriosidade` e divulgação no grupo de WhatsApp `Alunos IUV0005 2026.2`, com link direto para teste no Google Colab e formulário de avaliação.
- **Evidência coletada:** Capturas das novas abordagens consolidadas em `evidencias/2026-11-19-rodada_abordagem_colab.pdf` e registradas no `evidencias.csv`.
- **Próxima semana:** Coletar as respostas recebidas no formulário de feedback (dia 22/11 e nas semanas seguintes) e o 4º print quinzenal de visitantes únicos (27/11) para consolidar a entrega do Marco 3.

---

#### Semana de 27/11

- **Quem trabalhou e quanto:** Matheus — 2h; Joab — 1h
- **O que foi feito:**
  - Verificação e acompanhamento contínuo do painel do Google Forms e dos canais de mensagem direta, constatando a permanência de zero respostas do público externo abordado (Matheus).
  - Coleta da 4ª captura de tela quinzenal de tráfego de visitantes únicos no GitHub Insights (`evidencias/2026-11-27-visitantes_github.png`) na data estipulada no plano de ação para fechamento do ciclo (Matheus).
  - Redação e fechamento da ficha de entrega do Marco 3 (`marco-3.md`), documentando os resultados obtidos, cortes realizados e a fundamentação da autopontuação da equipe (Matheus e Joab).
  - Alinhamento da dupla sobre a preparação para a Socialização (04/12), prevendo a apresentação da demonstração ao vivo do produto e o registro das impressões do público presente na folha do evento (Matheus e Joab).
- **Obstáculo:** Manutenção do engajamento nulo do público externo nas abordagens assíncronas (nenhuma resposta no formulário nem retorno nas DMs enviadas em 19/11), mantendo o alcance como o principal gargalo do projeto.
- **Contato com o público:** Nenhum novo contato realizado nesta semana além do monitoramento dos canais já abordados em 19/11 e acompanhamento do formulário de avaliação.
- **Evidência coletada:** Registro do painel com zero respostas em `evidencias/2026-11-27-forms_respostas.png` (dando sequência ao registro de `22/11`) e print quinzenal de tráfego de visitantes únicos em `evidencias/2026-11-27-visitantes_github.png`, ambos catalogados no `evidencias.csv`.
- **Próxima semana:** Preparar o roteiro de apresentação e ensaio da demonstração ao vivo para a Socialização (04/12), imprimir as folhas de registro de presença do público externo e concluir as autoavaliações individuais (`autoavaliacao-matheus.md` e `autoavaliacao-joab.md`).
