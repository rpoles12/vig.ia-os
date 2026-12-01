# Dossiê de continuidade e produção

**Corte de referência de 01/12/2026. Contém referências à solução.** O projeto original reúne jogo digital, caso fictício, sala de investigação e materiais de divulgação. Para retomar em outra conta, comece pelo [guia de transferência](../../docs/CONTINUIDADE.md). O [guia da equipe](../equipe/GUIA_DA_EQUIPE.md) é a referência operacional e narrativa.

## Fonte de trabalho e responsabilidades

- A fonte ativa é `public/` na raiz do repositório. Na cópia revisada, o remoto `origin` aponta para `https://github.com/rpoles12/vig.ia-os.git` e o código de partida é o commit `4bebe44`. A pasta ainda pode se chamar `vig.ia-os-escape-room` por razões históricas.
- O workspace de produção, o pacote antigo do Desktop e as saídas `output/vigia_os_sistema` são referências anteriores. Não copie arquivos deles por cima do jogo sem comparar versões e verificar qual conjunto está em produção.
- `dist/` é saída derivada. `materiais/` reúne os finais para imprimir/divulgar. `acervo/fontes/` guarda as fontes e o contexto técnico. `acervo/historico/` preserva instruções, planejamentos e provas de versões anteriores. `INVENTARIO_ORIGEM.json` é inventário de proveniência e pode registrar arquivos anteriores às correções finais.
- O acervo faz parte do repositório público e contém spoilers. O site serve somente `dist/`. As credenciais do painel e o gabarito da experiência estão no cliente e devem ser tratados como controles do jogo.
- O responsável pediu planejamento antes de executar quando o escopo é dividido em etapas e reservou commit e push para si, pelo GitHub Desktop. Entregue arquivos conferidos e informe estado do build, teste de navegador e pendências externas.

## Continuidade narrativa e pedagógica

O caso trata da invasão do Repositório Vértice, de dois acessos concedidos por pessoas diferentes, do confronto fatal e do apagamento de registros. O grupo precisa separar quem articula e invade, quem fornece cada acesso e quem realiza a ação no confronto. O [gabarito narrativo](../equipe/GUIA_DA_EQUIPE.md#verdade-narrativa) registra a cadeia causal, os nomes canônicos e a linha temporal. O [catálogo da equipe](../equipe/CARTOES_E_CATALOGO.json) registra a ordem dos seis cartões e os documentos para conferência.

Preserve estas distinções ao escrever novas pistas:

- O nome do perfil legado, a assinatura do log, o arquivo estudantil e o lote de projetos são referências diferentes. A equipe encontra o invasor comparando o registro digital ao arquivo estudantil.
- A credencial emprestada identifica o acesso físico e seu titular. Quem aparece usando a credencial pode ser outra pessoa. A conta de manutenção e as mensagens explicam o acesso digital e a atuação remota.
- O minuto do confronto e o término da cópia são eventos distintos. A câmera oferece uma conferência do intervalo e do último quadro válido. Ela não determina o segundo exato da morte.
- Os documentos administrativos de suprimentos e sinalização são distrações. Os demais funcionários do painel ajudam a compor o ambiente, e a presença no painel não indica culpa. Os retratos P01–P08 representam funcionários e P09 é o perfil estudantil separado.
- A leitura é útil, mas as validações não exigem abrir todos os arquivos. As pistas impressas devem continuar suficientes para despertar comparação, enquanto as digitais e a VIG.IA dão caminhos adicionais. O tutorial evita nomes, imagens reveladoras e chave da solução.

Ao editar o caso, compare `data.js`, `engine.js`, `vigia.js`, `app.js`, as transcrições `audio/roteiros.js`, o `dados.js` da reconstituição, o material impresso e o guia. A alteração de um nome, número, horário ou identificador pode quebrar mais de uma dessas fontes. O [mapa de impacto](../../docs/ARQUITETURA.md#alterar-sem-quebrar-integrações) ajuda a localizar dependências.

## Mapa de materiais e decisões visuais

| Material | Final e fonte |
| --- | --- |
| Identidade VIG.IA OS, papel de parede, ícones e cursores | Em execução em `public/assets/os/`. Kit, logos e estudos em `acervo/fontes/identidade_visual/`. As referências aprovadas para o redesenho estão no [roteiro de implementação arquivado](../historico/planejamento_os/ROTEIRO_IMPLEMENTACAO.md). |
| Nove retratos fictícios | `acervo/fontes/retratos_personagens/` contém a galeria, os prompts e os PNGs. A diagramacão e revisão das folhas ficam em `acervo/fontes/producao_e_editaveis/`. |
| Cenário, crachá e fichas | Usar o [PDF A4 horizontal de nove páginas](../../materiais/impressao/01_cenario/Cenario_A4_horizontal.pdf). Editáveis, matrizes e dados de produção estão no acervo. |
| Documentos em duas pastas | Usar o [PDF A4 vertical de seis folhas](../../materiais/impressao/02_documentos/Documentos_A4_vertical.pdf). A proposta vigente é Pessoal com duas folhas e Registros com quatro. Os nomes e a distribuição estão no guia da equipe. |
| Jornais | [PDF A3 de três folhas](../../materiais/impressao/03_jornais/Jornais_A3_3_folhas.pdf), fundo branco, sem cópias adicionais. Inclui dois jornais e uma folha de manchetes/recortes. Imagens junto do PDF, registros de geração em `acervo/fontes/jornais/`. |
| Divulgação | [Cartaz PNG](../../materiais/divulgacao/Cartaz_03-12.png) e [PDF A4](../../materiais/divulgacao/Cartaz_03-12_A4.pdf), com 03/12 das 7h às 15h. Fontes de geração em `acervo/fontes/divulgacao/`. |
| Portfólio | [README](../../README.md), capa/prints em `docs/assets/` e vídeo de navegação em `docs/videos/`. O MP4 do tutorial aparece no portfólio por link para `public/video/`. |

Antes de diagramar ou mandar imprimir, confira [formatos, escala e ordem](../../materiais/impressao/README.md). As imagens e os PDFs de produção são fontes de referência. Para a operação, sempre escolha os PDFs finais de `materiais/`.

## Produção audiovisual e arquivos de origem

### Tutorial de 100 segundos

O [MP4 final](../../public/video/Video_inicial.mp4) é o mesmo que roda na abertura e no replay. [Cenas](../fontes/video_inicial/cenas.json), [legendas](../fontes/video_inicial/legendas.srt), [tempos de voz](../fontes/video_inicial/audio/temporizacao.json), áudios brutos e processados, imagens do storyboard e trilha mixada ficam em `acervo/fontes/video_inicial/`. A captação dos aplicativos foi feita com o sistema rodando e integrada à montagem. O roteiro didático anterior serve como referência visual. [Storyboard histórico](../historico/video_inicial/PLANEJAMENTO_STORYBOARD.md)

A voz aprovada é **pt-BR-FranciscaNeural**, base `+5%` e `-2Hz`. O serviço da Microsoft foi utilizado para produzir as faixas. Durante o jogo, a mídia é local. A revisão de 26/11 encontrou falas truncadas no MP4 original em quatro cenas:

| Cena | Conteúdo restaurado | Palavras verificadas |
| --- | --- | --- |
| 4 | Navegação pelos aplicativos e barra de tarefas | 16 |
| 7 | Como consultar a VIG.IA e ampliar a orientação com a memória | 22 |
| 10 | Próximos passos, tempo, memória, papel e caneta | 16 |
| 11 | Anotação da chave, recapitulação e início da investigação | 18 |

As 72 palavras dos quatro trechos foram conferidas com metadados de palavras retornados pela síntese. As outras oito falas tiveram o tamanho comparado com novas sínteses completas. A revisão reencaixou as falas nas cenas, sincronizou legendas, recompôs a mixagem e preservou os 100 s do vídeo. O FFmpeg decodificou o MP4 e o Chrome confirmou término real, início da rodada e o mesmo arquivo no replay. O resultado técnico não substitui ouvir a reprodução nas caixas da sala. [Relatório de restauração](../fontes/video_inicial/VERIFICACAO_RESTAURACAO_FALAS.json)

Para uma nova revisão, confira o roteiro frase a frase, verifique a contagem das palavras sintetizadas e confirme que início e fim de cada frase cabem na cena. Use as fontes versionadas para refazer a mixagem e as legendas. Os scripts em `acervo/fontes/scripts_historicos/` foram arquivados com dependências e caminhos da época. Seus caminhos não são portáveis de imediato, e os temporários de renderização da conta anterior podem não acompanhar o clone. Adaptar essa produção é uma tarefa separada do build normal. Ao trocar novamente o MP4, atualize sua referência de versão em `public/intro-video.js`, confira o início e o replay e regenere `dist/`.

### Fragmentos, reconstituição e efeitos

- `public/audio/audio01.wav` abre a investigação, `audio02.wav` orienta os acessos e `audio03.wav` descreve o confronto. `public/audio/roteiros.js` fornece as transcrições. A VIG.IA do chat usa regras locais e responde em texto. A voz ouvida na investigação vem das gravações.
- Houve dois tipos de corte. Na investigação, um acerto rápido substituía a faixa antes de terminar. A correção usa fila automática, redução da trilha e retomada da fala ao pausar/fechar o replay. Também se evitou pausar a fala só por abrir o painel reservado. No vídeo de abertura, o corte estava no arquivo, corrigido na remontagem acima. Ao relatar um novo corte, registre se foi no tutorial, no fragmento ou na recapitulação e informe o minuto, o navegador e as ações feitas.
- A reconstituição jogável é o iframe `public/encerramento/filme/index.html`, controlado pelo áudio do pai. A faixa PCM `final_completo.wav` equivale à concatenação dos oito `final01.wav` a `final08.wav`, com duração verificada de **255,08 s**. `dados.js` vincula narração, tempo, cenas e legendas. O fim real abre a tela de parabéns e o replay é opcional. O formato antigo por capítulos permanece em `public/encerramento/index.html` como referência.
- Trilha **Long Note One**, de Kevin MacLeod, toca em loop na investigação. `ambient.js` reduz o volume durante fala e mídia. A falha usa MP3s de estática, zumbido e vidro, além de imagens e animações do OS. Os créditos completos estão em [Licenças](../../LICENCAS.md) e `docs/licencas/`.

## Histórico encontrado dentro do repositório

- [Apresentação escolar arquivada](../historico/apresentacao/Apresentacao_SESI.pdf).
- [Dossiê narrativo anterior](../historico/documentacao_anterior/00_GUIA_DE_CONTINUIDADE/01_DOSSIE_CONTINUIDADE.md) e [histórico de decisões anteriores](../historico/documentacao_anterior/00_GUIA_DE_CONTINUIDADE/04_HISTORICO_E_PENDENCIAS.md).
- [Mapa do pacote anterior](../historico/documentacao_anterior/00_GUIA_DE_CONTINUIDADE/03_MAPA_DO_PACOTE_E_MANUTENCAO.md) e [planejamento visual do OS](../historico/planejamento_os/Roteiro_e_Referencias.pdf).
- `acervo/verificacao/` conserva provas da consolidação inicial. As conferências atuais estão registradas em [Testes](../../docs/TESTES.md). Relatórios produzidos no computador em `.reports/` são ignorados no Git por padrão.

As instruções antigas podem usar `VIGIA/3`, outra navegação, localizações antigas ou a tela azul. O contrato vigente está no [guia do jogo](../../docs/JOGO.md) e na [arquitetura](../../docs/ARQUITETURA.md). Use a seção [pendências reais](../../docs/CONTINUIDADE.md#pendências-reais-da-entrega) como abertura para a próxima fase de trabalho.
