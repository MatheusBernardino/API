# Entrega de Marco 3 — 27/11/2026

## Identificação

- **Equipe:** Matheus Bernardino de Sousa (422628) e Joab da Silva Rocha (495920)
- **Marco e data:** Marco 3 — 27/11/2026
- **Trilha:** Trilha B — Curadoria e divulgação (Área Temática: Comunicação)
- **Endereço público do produto:** https://github.com/MatheusBernardino/API
- **Commit ou tag desta entrega:** `17d5bca` (Tag: `marco-3`)

---

## Campo 1 — O que funciona hoje

1. **Executar no navegador sem instalar nada e sem necessidade de chaves de IA (Google Colab):** Abrir `https://colab.research.google.com/drive/14Ck-v9NyS3qpsbuRZjD2pew3ZHHVVgbE?usp=sharing`, informar apenas a chave gratuita do Pexels (obtida em 1 clique pelo link fornecido no próprio notebook), ativar o **Modo Demonstração Rápida** (dispensando `GEMINI_API_KEY`) e receber ao final o download automático do pacote com o vídeo vertical renderizado `video_final.mp4` e o arquivo `creditos.txt`.
2. **Gerar vídeo vertical completo via terminal local:** Executar `python src/main.py`, digitar o tema desejado (ex.: `Curiosidades do Espaço`) e receber na pasta `temp_media/run_<timestamp>_<tema>/` o arquivo `video_final.mp4` sincronizado com narração neural em português e trilha de vídeos em alta resolução do Pexels, acompanhado do relatório de procedência e licenças `creditos.txt`.
3. **Validar a tolerância a falhas offline com a suíte automatizada:** Executar `python -m pytest -v` na raiz do projeto (sem conexão de rede e sem arquivos `.env`) e verificar a aprovação dos 19 testes automatizados (`19 passed`), cobrindo fail-fast de chaves ausentes/inválidas, limite de taxa 429, limites de timeout HTTP (5s/15s/60s), erro 403 do Edge TTS e descarte automático de áudio corrompido/vazio.

---

## Campo 2 — O que mudou desde o marco anterior

- **Passou a existir desde o fechamento do Marco 2 (22/11 → 27/11):**
  - Consolidação do diário de bordo (`diario-de-bordo.md`) com o registro semanal de 27/11 e fechamento do histórico do semestre.
  - Coleta da 4ª janela quinzenal de visitantes únicos no GitHub Insights (27/11), completando o calendário de medições previsto no Campo 7 do plano de ação.
  - Verificação final do painel do formulário de feedback e consolidação das evidências e da ficha de entrega do Marco 3 (`marco-3.md`).
- **Realizado na janela de fechamento do Marco 2 (14/11 a 22/11 — já avaliado na N2, registrado aqui por rastreabilidade):**
  - **Modo Demonstração Rápida no Google Colab:** opção pré-configurada no notebook que permite gerar um vídeo completo sem exigir `GEMINI_API_KEY`, com links diretos de 1 clique para obtenção da chave Pexels e download automático de `video_final.mp4` e `creditos.txt`.
  - **Formulário estruturado de avaliação externa:** criação de formulário rápido no Google Forms (4 perguntas) e inclusão dos links no topo do `README.md` (commit `138eb10`) e no notebook do Colab.
  - **Nova rodada de contato (19/11):** reabordagem direta com link do Colab e formulário para `@seeanimais`, `@estranhascuriosidade` e envio ao grupo `Alunos IUV0005 2026.2` (`evidencias/2026-11-19-rodada_abordagem_colab.pdf`, commit `e1794ba`).
  - **Ajuste de datas no `evidencias.csv` e painel de respostas:** separação das datas de abordagem inicial (`03/10` e `23/10`, commit `28861d2`) e captura do painel do formulário em 22/11 (`evidencias/2026-11-22-forms_respostas.png`, commit `621adc4`).
- **Já existia no Marco 2 (13/11) e foi mantido:**
  - Pipeline de ponta a ponta estável em `src/main.py`, tratamento de exceção `TTSError` com `edge-tts>=7.3.1`, compatibilidade do parser do MoviePy 2.x com FFmpeg 7+ e suíte de 19 testes automatizados com `pytest`.
- **Foi cortado, e por quê:**
  - **Reabordagem pública ao canal `@oLoboShortsBR`:** o canal não possui e-mail público nem perfil no Instagram para contato direto. Como a única via seria publicar comentários com links externos nos vídeos do YouTube (com baixa visibilidade e risco de filtro de spam), optou-se por cortar novas tentativas por esse meio e priorizar canais diretos e o grupo `Alunos IUV0005 2026.2`.

---

## Campo 3 — Alcance

| Indicador                                                    | Planejado                       | Obtido até hoje                                                                                                                                                                                                                                                                                 | Onde está a evidência                                                                                                                                                                                         |
| :----------------------------------------------------------- | :------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Total de visitantes únicos do repositório público (Contagem) | Pelo menos 20 visitantes únicos | `8` visitantes únicos somados nas 4 janelas quinzenais (3 em 16/10 + 1 em 30/10 + 2 em 13/11 + `2` em 27/11). Como não houve retorno dos criadores abordados, avalia-se que possivelmente esses visitantes únicos sejam os próprios alunos membros da equipe ou acessos internos da disciplina. | `evidencias/2026-10-16-visitantes_github.png`, `evidencias/2026-10-30-visitantes_github.png`, `evidencias/2026-11-13-visitantes_github.png`, `evidencias/2026-11-27-visitantes_github.png` e `evidencias.csv` |
| Abordagem e avaliação de criadores externos (Qualitativa)    | Pelo menos 2 retornos escritos  | 4 canais/grupos abordados (`@seeanimais`, `@estranhascuriosidade`, `@oLoboShortsBR` e grupo `Alunos IUV0005 2026.2`). **0 respostas escritas recebidas até o fechamento deste marco.**                                                                                                          | `evidencias/2026-10-03-dms_criador.pdf`, `evidencias/2026-11-19-rodada_abordagem_colab.pdf` e `evidencias.csv`                                                                                                |
| Respostas no formulário de feedback (Contagem)               | Pelo menos 2 respostas          | **0 respostas** registradas no painel do Google Forms até 27/11.                                                                                                                                                                                                                                | `evidencias/2026-11-22-forms_respostas.png`, `evidencias/2026-11-27-forms_respostas.png` e `evidencias.csv`                                                                                                   |

&nbsp;

**O que o público externo disse.** Nenhum dos criadores ou contatos abordados respondeu até o fechamento do Marco 3 (27/11), mesmo após o envio do link do Colab com modo demonstração e do formulário rápido. Como não houve conversão nas abordagens assíncronas, o plano para a Socialização (04/12) é apresentar a demonstração ao vivo do produto e coletar impressões diretamente das pessoas de fora presentes no evento, registrando na folha de presença.

---

## Campo 4 — Obstáculo e replanejamento

- **Obstáculo:** Engajamento nulo do público externo nas abordagens assíncronas (zero retornos nas mensagens diretas e zero respostas no formulário do Google Forms), mantendo o alcance como o principal gargalo do projeto.
- **Tempo custado:** Aproximadamente 4 horas divididas entre a semana de 20/11 (3h dedicadas à formulação das perguntas do Forms, adaptação do notebook com modo demonstração e envio das mensagens) e a semana de 27/11 (1h de acompanhamento, verificação das métricas e redação dos documentos).
- **O que fizemos a respeito:** Desenvolvemos a alternativa que minimiza ao máximo o esforço de teste do usuário (execução pelo Colab sem necessidade de chave do Gemini), registramos formalmente a ausência de respostas como evidência real (`evidencias/2026-11-22-forms_respostas.png` e `evidencias/2026-11-27-forms_respostas.png`) e deixamos a coleta de impressões do público externo para a apresentação aberta da Socialização em 04/12.

---

## Campo 5 — Autopontuação

| Dimensão                            | n.a.? | Pts (0–2) | Por quê, em uma linha                                                                                                                          |
| :---------------------------------- | :---- | :-------- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| D1 Qualidade técnica                |       | 2.0       | Pipeline completo de ponta a ponta, fail-fast consistente, modo demonstração no Colab e 19 testes automatizados passando sem falhas.           |
| D2 Alcance e adequação ao público   |       | 0.5       | 4 rodadas/canais abordados e esforço de facilitação de uso, porém sem respostas obtidas no formulário e baixo tráfego externo.                 |
| D3 Documentação e reprodutibilidade |       | 2.0       | `README.md` detalhado e atualizado com links para o Colab e formulário, orientações de instalação, limites de API, timeouts e licença MIT.     |
| D4 Registro do processo             |       | 2.0       | Diário de bordo atualizado semanalmente até a Semana de 27/11 com horas nominais da dupla e `evidencias.csv` rigorosamente alinhado aos fatos. |
| D5 Autoavaliação e reflexão         | Sim   | -         | Aplicável na Socialização (04/12), em conjunto com as autoavaliações individuais (`autoavaliacao-matheus.md` e `autoavaliacao-joab.md`).       |

&nbsp;

- **Pontos obtidos:** 6.5
- **Pontos aplicáveis:** 8.0 (D1 + D2 + D3 + D4)
- **Nota calculada (10 × pontos obtidos / pontos aplicáveis):** **8.13**

---

## Antes de entregar

- [x] O endereço do produto abre numa máquina que não é a nossa.
- [x] O que o Campo 1 promete foi testado hoje, não na semana passada.
- [x] O `README.md` corresponde ao que o produto faz agora.
- [x] O diário tem entrada de todas as semanas desde o último marco.
- [x] Toda evidência do Campo 3 tem data e está em `evidencias/`.
- [x] O commit informado está publicado.
