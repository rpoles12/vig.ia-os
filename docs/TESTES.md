# Testes e homologação

## Conferências reproduzíveis

Use Node 24 na raiz da entrega:

```bash
npm ci
npm test
npm run check
npm run build
```

Não é necessário baixar bibliotecas para as verificações padrão. Os testes exercitam progressão, respostas corretas sem leitura obrigatória, tentativas erradas, bônus únicos, limites do relógio e todas as 15 combinações não vazias de etapas. Também conferem a estrutura de publicação, referências com capitalização exata e o servidor HTTP, incluindo vídeo por intervalos de bytes.

O workflow do GitHub repete instalação, testes e build no Linux, onde diferença entre maiúsculas e minúsculas afeta os caminhos. Não marque uma publicação como concluída apenas porque o build local passou: o endereço real precisa ser aberto depois do deploy.

## Navegador, opcional

O teste visual requer Google Chrome e Playwright. Se não estiverem disponíveis no ambiente de desenvolvimento, instale temporariamente:

```bash
npm install --no-save --package-lock=false playwright@1.62.1
npm run build
npm run test:browser
```

A instalação temporária não muda o pacote da hospedagem. O teste inicia o próprio servidor de `dist/`, abre Chrome sem janela e verifica vídeo inicial, início do relógio, replay, janelas, configurações, fluxo completo de respostas, chave, inserção, reconstituição e expiração. A reprodução do primeiro vídeo é acelerada apenas durante a verificação; o fluxo continua esperando seu término real. Relatórios e capturas ficam em `.reports/` e são ignorados pelo Git.

## Matriz de regressão para novas mudanças

| Área | O que confirmar |
| --- | --- |
| Tutorial | Aguardar o fim real e verificar que o relógio só roda depois. Em outro ensaio, testar salto autorizado e senha incorreta. Testar mídia carregando, erro/repetição e retorno à preparação. |
| Áudio | Identificar se o problema é no MP4, num fragmento WAV ou na reconstituição. No tutorial, conferir cenas 4, 7, 10 e 11 citadas no relatório de restauração. Acertar rapidamente a identidade enquanto o primeiro fragmento toca, esperar fila e testar a retomada após o replay. |
| Janelas e teclado | Alternar com os ícones e Alt+1 a Alt+4. Com campo de texto em edição ou documento aberto, o atalho não deve trocar o app. Testar Esc, Tab, Enter, zoom e navegação no visualizador. Separar eventos JavaScript simulados de teclas reais reservadas pelo Windows. |
| Regras de jogo | Enviar erro e acerto em cada fase, com e sem leitura prévia. Testar sequência da cronologia por arrasto e alternativa de botão, o bônus único, uma configuração reduzida e pelo menos uma fase sem bônus. |
| Final | Conferir janela de 30 s, ocultação sem retorno, erro e acerto na inserção, áudio completo, tela de parabéns, replay e restauração do estado terminal ao recarregar. |
| Expiração | Configurar uma rodada curta. Conferir 15 s e a faixa final de 10 s. Numa rodada mais longa, antecipar teste de 60 e 30 s. Checar pane, som, cursor, Esc, recarga e reinício via operador. |
| Publicação | Abrir a revisão servida por `dist/` e depois a URL da Vercel. Comparar commit e referência do MP4, testar leitura por intervalos, vídeos/áudios e confirmar que o acervo fica fora da saída. |

## Conferência humana na escola

- Imprimir uma prova, conferir tamanho real e orientar A4/A3 corretamente.
- Montar o painel, esconder pastas e crachá, disponibilizar papel e caneta.
- Ajustar a sessão pela engrenagem e conferir as etapas selecionadas.
- Usar mouse e teclado reais para abrir documentos, arrastar cartões e acionar Enter nas respostas.
- Ouvir narração, fragmentos, música reduzida durante voz/vídeo e efeitos da expiração no volume escolhido para a sala.
- Concluir uma rodada, anotar o código e assistir à reconstituição.
- Em outra rodada curta, deixar o tempo terminar e confirmar que Esc não devolve a área de trabalho.
- Reiniciar para o próximo grupo e confirmar novamente tempo, etapas e som.

Som, conforto visual, legibilidade das impressões e qualidade das pistas para o público dependem dessa prova presencial. A conferência automatizada verifica funcionamento e carregamento, não substitui a experiência real.

## Última conferência local · 01/12/2026

Base do jogo: commit `4bebe44`, Node 24.22.3, saída local servida por HTTP.

- **25 testes automatizados passaram**, incluindo as 15 combinações de etapas.
- A checagem encontrou **167 arquivos publicados, 148 referências e 25 evidências**, sem falhas. O build gerou `dist/` a partir de `public/`.
- **69 verificações no Chrome passaram**, sem erros da página ou requisições malsucedidas. [Relatório da rodada](../acervo/verificacao/browser/2026-12-01.json)

A evidência refere-se ao ambiente local. Produção na Vercel, volume no equipamento da escola e a captura das teclas pelo Windows são conferências separadas.

## Evidências de conferências anteriores

Em 26/11 foram registradas **69 verificações no Chrome** ao servir a cópia local por HTTP, sem erros da página ou requisições falhas. A cobertura incluiu tutorial, replay, janelas, formulários, chave, recapitulação, expiração e reset. Houve testes separados de atalhos no Chrome e Edge com eventos `Win` simulados na página. No Windows, `Win+E` e `Win+L` continuaram nas mãos do sistema durante o teste real. Isso ainda precisa de homologação no equipamento da escola.

O [relatório da restauração do tutorial](../acervo/fontes/video_inicial/VERIFICACAO_RESTAURACAO_FALAS.json) registra os quatro trechos refeitos e a decodificação do MP4. A conferência de carregamento, tempo e fim do vídeo é uma prova de reprodução, distinta da audição no equipamento usado pelos participantes.

Na consolidação de 24/11:

- **25 testes automáticos passaram**, incluindo as 15 combinações de etapas, progressão, bônus, servidor HTTP e links da documentação.
- **64 verificações no Chrome passaram**, cobrindo o primeiro vídeo até o fim real, início da contagem, replay, janelas, Enter, ajuda após erros, ordenação, exibição de 30s, chave correta/incorreta, reconstituição e expiração.
- **Nenhum erro de execução da página nem carregamento HTTP malsucedido** foi registrado nessa rodada de navegador.
- Os PDFs foram conferidos: 9 páginas A4 horizontais no cenário, 6 A4 verticais nos documentos, 3 A3 verticais nos jornais e 1 A4 vertical no cartaz.

Esses resultados se referem à cópia local servida por HTTP. A conferência da URL real na Vercel e da sala continua sendo uma etapa posterior à publicação na conta do responsável.
