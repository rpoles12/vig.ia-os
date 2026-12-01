# Arquitetura e manutenção

**Referência de 01/12/2026.** Para reabrir o projeto em outra conta, veja [Continuidade](CONTINUIDADE.md).

## Estrutura em execução

`public/index.html` é a entrada. Scripts clássicos compartilham os objetos `window.CASE_DATA`, `VigiaEngine`, `VigiaAssistant` e os controladores de interface. Preserve a ordem das tags do HTML. Não é uma aplicação React e não exige compilação de componentes.

| Arquivo / área | Responsabilidade |
| --- | --- |
| `data.js` | Catálogo, cartões e parâmetros internos do caso; contém respostas no cliente. |
| `engine.js` | Regras, validação de etapas, memória e estado da investigação. |
| `vigia.js` | Interpretação local das perguntas, níveis de memória, dicas e destinos sugeridos. |
| `countdown.js` | Duração, bônus únicos e eventos de aviso/expiração. |
| `session-settings.js` | Configuração da rodada e seleção de etapas; apenas memória da página. |
| `intro-video.js` | Porta de entrada do tutorial, atalho de salto da equipe, callback de início e replay do mesmo MP4. |
| `keyboard.js` | Reconhece atalhos de apps e de operador, além de comandos de navegador interceptáveis. O pai e a recapitulação usam o mesmo módulo. |
| `app.js` | Coordenação do jogo, formulários, catálogo, áudio, código e controles da equipe. |
| `desktop.js` / `desktop.css` / `os-v2.css` | Área de trabalho, apps, chat, explorador, janelas e barra de tarefas. |
| `desktop-interactions.js` | Grade invisível, arrasto, persistência de posições na sessão e menu de contexto. |
| `icons.js` / `cursors.css` / `assets/os/` | Ícones, imagens do OS, cursores e recursos visuais. |
| `ambient.js` / `ambient.css` | Trilha contínua, redução de volume durante voz/vídeo e controles. |
| `catastrophic-failure.js` / `.css` | Corrupção visual, trincas, canvas e áudio da expiração. |
| `feedback.js` | Web Audio para confirmações, erros, relógio e avisos. Reproduz os MP3 locais da tela de falha e reduz feedback de respostas durante fragmentos. |
| `encerramento/filme/` | Reconstituição com imagens, dados de cenas e sincronização com a voz. |
| `audio/`, `video/`, `evidencias/` | Arquivos locais de mídia e documentos. |

Há arquivos de estilos e implementação de iterações anteriores preservados para compatibilidade. A lista de scripts e folhas efetivamente carregados está em `index.html` e no HTML da reconstituição. Esta consolidação não substituiu o motor do jogo nem redesenhou a interface.

## Estado e tempo

O motor mantém flags de etapas, documentos consultados, tentativas incorretas e memória. Ler um documento não é pré-condição para acertar. A seleção de etapas é resolvida antes da rodada; etapas desmarcadas são avançadas sem exigir resposta. Na configuração completa, os percentuais são 8 → 34 → 67 → 67 → 100. Nos modos reduzidos, o percentual representa as etapas escolhidas.

O relógio de investigação é iniciado no callback de conclusão do tutorial, por término real ou pelo salto autenticado da equipe. Vozes, consulta à VIG.IA e replay do MP4 não suspendem a investigação. A exibição da chave tem um relógio próprio de 30 segundos. A reconstituição usa outro controle de reprodução. Evite unir esses relógios em uma alteração futura.

| Estado | Como restaurar ou encerrar |
| --- | --- |
| Preparação e investigação normal | Configuração, progresso, chat e disposição do desktop vivem na memória da página. Recarregar restaura os padrões e volta à preparação. |
| Exibição ou entrada da chave | A marca `codeAcknowledged` pertence à partida corrente. A chave usa `performance.now()` em uma janela própria de até 30 s, é limpa da interface ao esconder e não é persistida. |
| Expiração, recapitulação autorizada e parabéns | `sessionStorage['vigia-terminal-phase']` restaura respectivamente `expired`, `reconstruction` ou `complete` na mesma aba. Ao recarregar durante a recapitulação, o áudio pode recomeçar do início e respeita as políticas de autoplay. |
| Nova rodada controlada | Reinício confirmado via operador limpa os marcadores e estado, reseta relógio, mídia e janelas e volta à preparação. As configurações em memória podem ser reaproveitadas. Recarregar restaura os padrões das opções. |

`beforeunload` pede confirmação durante o tutorial ou investigação inacabada quando o navegador permite. Atalhos de navegação são filtrados na página e no iframe da recapitulação. Alterações de modo ou teclas críticas do Windows pertencem à configuração da estação. Veja [Modo quiosque](QUIOSQUE_WINDOWS.md).

## Mídia e voz

O tutorial integrado usa `public/video/Video_inicial.mp4` e dura 100 s. A primeira exibição e o replay usam a mesma URL de mídia declarada em `intro-video.js`, com versão na query para revalidação. A locução é **pt-BR-FranciscaNeural**. O jogo reproduz arquivos prontos. A síntese Microsoft usada na produção é uma etapa externa e não é chamada em execução.

Os fragmentos `audio01.wav`, `audio02.wav` e `audio03.wav` em `public/audio/` usam `#audio-player` e a transcrição em `roteiros.js`. A fila automática em `app.js` avança no fim da faixa e impede que um acerto rápido corte o fragmento anterior. A seleção manual de outra faixa substitui a fila. O replay do tutorial pausa temporariamente o fragmento em andamento e o retoma ao pausar, fechar ou terminar. Abrir a autenticação do operador deixa a voz tocando.

`audio/final_completo.wav` é a narração de 255,08 s. O elemento `#ending-audio` do pai comanda a sessão e encaminha o estado de reprodução ao iframe `encerramento/filme/index.html`. O iframe usa `dados.js` para as cenas e legendas e devolve comandos ao pai via `postMessage`. O fim real da faixa abre a tela de parabéns. `encerramento/index.html` preserva o formato anterior por capítulos e é diferente do iframe vigente.

`audio/trilha/` contém a música ambiente, com volume reduzido durante voz e vídeo por `ambient.js`. `audio/failure/` contém as camadas de falha. O [acervo de continuidade](../acervo/contexto/CONTINUIDADE_COMPLETA.md#produção-audiovisual-e-arquivos-de-origem) registra as correções e as fontes.

O modo de trilha reduzida acompanha fala e vídeo. Alterações de volume devem ser avaliadas ouvindo a sala: medição ou teste automático não confirma conforto e inteligibilidade no equipamento real.

## Construção e publicação

`scripts/check.mjs` verifica arquivos referenciados, capitalização exata, parâmetros de publicação e tamanho individual. `scripts/build.mjs` remove somente a saída `dist/` dentro desta raiz e a recria com `public/`. O build não lê a pasta da equipe, não transforma mídia e não depende de ferramentas de produção antigas.

O servidor local implementa MIME, HEAD e intervalos de bytes para testar MP4 e áudio pelo navegador. Escuta em `127.0.0.1` na porta 4173 por padrão. `npm run preview` usa `dist/`, enquanto `npm start` usa `public/`. A Vercel usa a sua própria entrega estática em produção.

## Fronteira de publicação

| Área | GitHub | Site na Vercel |
| --- | --- | --- |
| `public/` | Sim | Sim, copiada para `dist/` |
| `materiais/` | Sim | Não |
| `docs/`, `tests/`, `scripts/` | Sim | Não; apenas scripts necessários participam do build |
| `acervo/` | Sim, em repositório **Public** | Não |
| `dist/`, `.reports/`, `.env*` | Não | `dist/` é gerada no build; relatórios e ambiente não são publicados |

As respostas necessárias à validação continuam em `public/data.js` e no motor. A fronteira acima separa documentos e produção; ela não oferece sigilo contra inspeção do aplicativo.

## Alterar sem quebrar integrações

| Mudança | Revise em conjunto |
| --- | --- |
| Evidência nova, imagem renomeada ou mudança na solução | Catálogo e chave de `data.js`, validações de `engine.js`, textos e índice de `app.js`, regras de fase em `vigia.js`, referência no guia da equipe e impressos. Valide as diferenças de maiúsculas no build. |
| Dica ou resposta da assistente | `vigia.js` usa `VigiaAssistant.respond` a partir de `engine.js`. Confira contextos e intenções por fase, documentos liberados e caminhos que `desktop.js` e `app.js` abrem. O catálogo legado de intenções em `data.js` serve a caminhos de compatibilidade. |
| Aplicativo, janela ou atalho | `desktop.js`, `desktop-interactions.js`, `keyboard.js`, estilos da barra e lógica de estados em `app.js`. Confira a ordem real de `#task-apps`. |
| Vídeo, áudio ou legenda | Arquivos em `public/`, referências em `intro-video.js` e no filme, transcrições, fontes do acervo e testes de duração. Atualize a query de versão quando trocar mídia reaproveitando o nome. |
| Tempo, código ou fim da partida | `countdown.js`, `session-settings.js`, `app.js`, `feedback.js` e `tests/`. Teste rodada normal, reduzida, expiração e reinício. |



1. Modifique `public/` e os documentos vigentes relacionados.
2. Ao mudar conteúdo do caso, confira consistência com impressos, transcrições, dicas e narrativa final.
3. Execute testes e build. Para mudanças no fluxo de vídeo, janelas ou expiração, execute também o teste de navegador.
4. Revise a versão servida por `npm run preview`.
5. Revise a entrega com o responsável. Ele faz commit e push pelo GitHub Desktop. Evite publicar durante uma rodada em andamento.

Os editáveis e scripts históricos estão em `acervo/fontes/` e acompanham o repositório público. Alguns dependem de caminhos e ferramentas do ambiente de produção original. Eles são arquivos de origem e histórico, não dependências para jogar ou publicar.
