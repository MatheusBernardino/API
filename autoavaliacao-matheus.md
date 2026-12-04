# Autoavaliação — Matheus Bernardino de Sousa

- **Nome:** Matheus Bernardino de Sousa (422628)
- **Equipe e trilha:** Matheus Bernardino de Sousa e Joab da Silva Rocha — Trilha B (Curadoria e divulgação / Comunicação)

---

## Parte 1 — O que você fez

**1. Qual era o seu papel declarado no plano? Ele mudou durante o semestre? Por quê?**

No `plano-de-acao.md`, meu papel declarado era **Co-Desenvolvedor Técnico e Gestor de Processos**, responsável pelo pipeline principal (`src/main.py`), módulos de voz/mídia/vídeo (`src/fala.py`, `src/material.py`, `src/video.py`), manutenção semanal do `diario-de-bordo.md`, organização de `evidencias/` e `evidencias.csv`, e abordagem ao público externo. Na prática, o papel se manteve fiel ao planejado, mas acabei absorvendo também a frente de facilitação de uso para o público externo (criação e evolução do notebook no Google Colab com Modo Demonstração, formulário no Google Forms e segunda rodada de divulgação) e a maior parte das atualizações finais de documentação e fechamento dos marcos, já que o ritmo de commits ficou mais concentrado em mim na segunda metade do semestre.

**2. As três coisas mais substanciais que _você_ produziu ou conduziu.**

1. **Orquestração do pipeline ponta a ponta e correções de renderização:** Desenvolvimento de `src/main.py`, `src/fala.py`, `src/material.py` e `src/video.py` (incluindo geração automática de `creditos.txt`, limpeza de pasta temporária em falhas e correção de compatibilidade do parser do MoviePy 2.x com FFmpeg 7+ — entradas de `02/10` e `13/11` no `diario-de-bordo.md`, commit `555d2e4`).
2. **Ambiente de execução sem setup no Google Colab com Modo Demonstração:** Criação do notebook publicado no Google Colab e linkado no `README.md` (entrada de `09/10` no `diario-de-bordo.md`), evoluído em `20/11` com links diretos para chaves gratuitas, download automático de vídeo + créditos e "Modo Demonstração Rápida" dispensando a `GEMINI_API_KEY`.
3. **Gestão de rastreabilidade, higienização e abordagens ao público externo:** Manutenção semanal do `diario-de-bordo.md`, curadoria do `evidencias.csv` e das coletas quinzenais de tráfego, higienização de dados pessoais com reescrita de histórico do Git (`09/10` e `16/10`), criação do Google Forms e condução das rodadas de contato (`evidencias/2026-10-03-dms_criador.pdf` e `evidencias/2026-11-19-rodada_abordagem_colab.pdf`).

**3. Quanto tempo, aproximadamente, a ação consumiu por semana?**

Ao longo das 11 semanas registradas no `diario-de-bordo.md` (18/09 a 27/11), dediquei aproximadamente **30 horas no total** (30h10min somadas, média de ~2h45 por semana, variando de picos de 5h–6h nas semanas de estruturação e Marco 1 até semanas pontuais de manutenção entre 0h na semana de 06/11 e 10min–2h nas demais). O total ficou ligeiramente acima das 28 horas previstas de execução autônoma.

---

## Parte 2 — O que aconteceu com a ação

**1. Retome os indicadores do plano.**

| Indicador                                                      | Planejado                       | Obtido                                                                                                                                                          |
| :------------------------------------------------------------- | :------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Visitantes únicos do repositório público (Contagem)            | Pelo menos 20 visitantes únicos | 8 visitantes únicos somados nas 4 janelas quinzenais (3 em 16/10, 1 em 30/10, 2 em 13/11 e 2 em 27/11 — majoritariamente acessos internos da equipe/disciplina) |
| Avaliação escrita de criadores/editores externos (Qualitativa) | Pelo menos 2 retornos escritos  | 0 retornos escritos e 0 respostas no formulário até 27/11 (apesar de 4 canais/grupos abordados)                                                                 |

**2. Onde a diferença foi maior? Qual é a explicação — e ela é sobre a ação, sobre o público ou sobre a equipe?**

A diferença foi maior no **alcance e engajamento externo**, e a explicação envolve principalmente um **erro no mapeamento de público** somado a uma **limitação do próprio produto**.

No plano, assumimos que escolher canais pequenos (na faixa de poucas centenas de seguidores) tornaria o acesso mais fácil. Na prática, percebemos que ser um canal pequeno não elimina a barreira de acesso: mesmo perfis menores costumam já ter um fluxo de produção e uma identidade visual (branding) em andamento, ou então são contas em fase de teste/aquecimento com pouca transparência e sem canais diretos de contato (como `@oLoboShortsBR`, onde só havia comentários públicos no YouTube). Além disso, do lado do produto, depender apenas de bancos de vídeo gratuitos (Pexels) limita o apelo para quem já produz conteúdo com ferramentas mais avançadas.

**3. Alguém de fora usou o que vocês fizeram? Como vocês sabem disso?**

Até o fechamento do projeto, **não há evidência de uso por pessoas de fora da equipe/disciplina**. Sabemos disso pelo cruzamento entre o tráfego quinzenal do GitHub (sempre entre 1 e 3 visitantes únicos por janela, compatível com os acessos da própria dupla e da avaliação) e o painel do Google Forms com zero respostas registradas (`evidencias/2026-11-22-forms_respostas.png` e `evidencias/2026-11-27-forms_respostas.png`).

**4. O que o público disse que vocês não esperavam ouvir?**

Como não houve retorno escrito do público externo, o próprio silêncio foi o dado mais revelador: mesmo após removermos o atrito de instalação local e de chave de IA (via Modo Demonstração no Colab), a abordagem fria por DM a canais já ativos não gerou interesse suficiente para conversão.

---

## Parte 3 — O que aconteceu com você

**1. O que você não sabia fazer em agosto e sabe agora?**

Aprendi a integrar e orquestrar múltiplas APIs externas de naturezas diferentes (roteiro JSON via Gemini, síntese neural assíncrona via Edge TTS e busca/download de mídia via Pexels) em um pipeline de renderização com MoviePy/FFmpeg, tratando compatibilidade e limpeza de arquivos temporários em caso de falha, além de validar alterações com uma suíte automatizada em `pytest`. Também aprendi na prática a sanitizar histórico do Git com rebase interativo e a empacotar um projeto Python para execução direta no navegador via Google Colab.

**2. Qual foi o erro que custou mais tempo? O que você faria diferente?**

O erro mais custoso — não só em horas, mas em resultado do projeto — foi o **mapeamento inicial do público e o canal de abordagem escolhido**. Passamos semanas investindo em facilitar o produto (Google Colab, Modo Demonstração, Google Forms) tentando alcançar criadores diretamente por DM em canais já ativos do YouTube/TikTok/Instagram, sem retorno.

O que eu faria diferente: em vez de abordar canais já consolidados ou em aquecimento de forma fria, eu validaria a demanda e divulgaria o projeto desde o início em **comunidades abertas onde iniciantes e entusiastas buscam ativamente aprender e testar ferramentas de automação** (como fóruns no Reddit ou servidores de Discord voltados à criação de conteúdo e canais automatizados). Nesses espaços, o público está explicitamente aberto a experimentar protótipos e dar retorno técnico, o que teria permitido ajustar o produto mais cedo com base em feedback real.

**3. O que faltou — de tempo, de acesso, de ferramenta, de orientação — para a ação sair melhor?**

Faltou principalmente **margem de ferramenta/infraestrutura além do estritamente gratuito** para tornar o resultado visual mais competitivo. Utilizar vídeos de acervo gratuito do Pexels é uma boa solução didática e inicial, mas impõe um limite claro à qualidade e à coerência do vídeo final, que fica totalmente dependente das mídias disponíveis para cada palavra-chave.

No cenário atual de IA generativa, o projeto teria evoluído muito se pudéssemos gerar imagens sob medida para cada cena e animá-las em vídeo — por exemplo, se ferramentas modernas de geração visual gratuita tivessem API aberta ou integração programática (como MCP/API pública). A restrição de depender exclusivamente de APIs gratuitas é um gargalo pesado hoje no ecossistema de IA: permite construir um ótimo protótipo educativo, mas limita o quanto a ferramenta consegue entregar valor real para criadores frente às soluções pagas existentes.

**4. Alguma coisa nesta disciplina mudou o que você pensa sobre o que dado público é, ou sobre para quem você programa?**

Sim. Ficou claro que fazer o código funcionar bem na minha máquina (com 19 testes passando e pipeline estável) é apenas metade do problema quando se programa para público externo. A forma como a pessoa descobre o projeto, a barreira de entrada para testar e o valor percebido no resultado final pesam tanto quanto a qualidade técnica do código.

---

## Parte 4 — A equipe

**1. Como o trabalho se distribuiu, honestamente?**

A distribuição foi equilibrada no início do semestre e mais concentrada em mim na reta final. Entre 18/09 e 09/10, dividimos bem as frentes (eu no pipeline principal, vídeo/áudio, Colab e gestão de evidências; Joab no módulo do Gemini, licença MIT, documentação inicial e suíte inicial de testes). Na semana de 06/11, Joab assumiu integralmente o tratamento de falhas do Edge TTS (`TTSError`, 6 novos testes e ajustes no `README.md`). Já nas semanas de acompanhamento, coletas quinzenais, rodadas de contato externo e fechamento dos marcos (16/10–30/10 e 13/11–27/11), a execução prática ficou concentrada em mim, com Joab participando de revisões e reuniões de alinhamento (total registrado no diário: ~30h minhas e 27h do Joab).

**2. O que cada integrante fez que você não teria feito sozinho?**

Joab estruturou a integração inicial com o Gemini usando schema JSON rigoroso com retentativas (`exponential backoff`) e conduziu a implementação completa da camada de resiliência e dos testes unitários com `pytest` (`tests/test_falhas.py` e `tests/test_tts.py`), o que elevou muito a confiabilidade técnica do repositório.

**3. Houve momento em que a equipe travou? Como saiu?**

Houve dois momentos: tecnicamente, quando o Edge TTS passou a retornar erro 403 e, depois, quando o parser do MoviePy 2.x quebrou com metadados `Stream group` do FFmpeg 7+ em vídeos do Pexels — saímos atualizando a dependência, criando `TTSError` com testes dedicados e aplicando um filtro no parser em `src/video.py`. Na frente de extensão, travamos na falta de respostas do público externo; saímos alinhando a estratégia de reduzir o atrito com o Modo Demonstração no Colab e o Google Forms, além de assumir com transparência o resultado nos registros para levar a coleta de impressões para a Socialização.
