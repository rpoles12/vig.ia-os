# Contexto e decisões do projeto

**Referência vigente em 01/12/2026.** Para migrar o trabalho ou iniciar uma conversa em outra conta, use [Retomar em outra conta](CONTINUIDADE.md). Para a solução completa do caso, abra o [guia da equipe](../acervo/equipe/GUIA_DA_EQUIPE.md).

## Proposta

**O Arquivo Corrompido** é um escape room escolar de investigação presencial e digital. O incidente fictício ocorre no Repositório Vértice. O grupo cruza vestígios físicos com registros de um computador parcialmente recuperado para explicar o que aconteceu antes do apagamento. A meta é recompensar comparação de fontes e dedução, com um percurso compreensível para públicos diferentes.

O planejamento inicial considerava grupos de 3 a 5 estudantes. A versão atual prevê aproximadamente 20 minutos para tutorial, validade máxima da investigação, cópia da chave e recapitulação, além do tempo de troca e conversa. O cartaz informa **03/12, das 7h às 15h**. Ele não indica ano, sala ou endereço.

O nome da assistente é **VIG.IA** e o ambiente é **VIG.IA OS**. A marca é **7set.dev**. A identidade usa roxo, preto, branco, contraste de terminal e falhas de transmissão. A interface de computador é fictícia e a expiração encena o apagamento sem alterar arquivos da máquina.

## Como a versão atual se formou

| Período / frente | Decisão e motivo |
| --- | --- |
| Concepção escolar | Criar um caso ficcional que dependa de inferir relações, não apenas de encontrar uma senha escrita. Separar autores, colaboradores e responsabilidades. Personagens e retratos da investigação são fictícios. |
| Pistas e formulários | Confirmar identidade, distinguir acesso físico de digital e ordenar seis eventos antes da conclusão. Aceitar respostas corretas sem impor leitura prévia. Usar documentos indicados e explicações após erro. |
| Fechamento | Manter conclusão em três campos, chave temporária em papel por 30 s, segunda tela de digitação e recapitulação automática. A recapitulação fica no próprio jogo. |
| Assistência e dificuldade | A VIG.IA passou de intenções pontuais para orientação contextual com memória progressiva. Permitir escolher entre as 15 combinações de etapas. Implementar bônus configuráveis nas três primeiras etapas e envio por Enter. |
| Redesenho do OS | Adotar um desktop fictício, ícones, lixeira, grade de arrasto invisível, menus, janelas, explorador com prévias, chat e barra de tarefas. A cronologia permaneceu dentro de Registros. Um arquivo de anotações mostra o objetivo atual e a ajuda no chat cresce conforme a rodada. |
| Produção física | Painel, crachá e pastas complementam a tela. Seis folhas de documentos incluem pistas e distrações. Jornais em fundo branco para impressão com três folhas A3, sem duplicatas. Cartaz em PNG e A4. |
| Adaptação audiovisual | Tutorial de cerca de 1min40s com movimento, exemplos sem gabarito, painel, pastas e crachá. Voz Francisca Neural. Mesma trilha de suspense durante a investigação e redução durante áudio/vídeo. |
| Consolidação e portfólio | Fonte em `public/`, saída estática em `dist/`, documentação, materiais de impressão e acervo versionados. Portfólio público com capa gerada, prints e vídeos. O diretório inicialmente chamado `privado/` passou a `acervo/`. |
| Alertas e encerramento | Avisos sonoros e visuais em 60/30/15 s, contagem final de 10 s e pane com trincas e cursor invisível. A área de trabalho fica inacessível após o término. Após a recapitulação há parabéns e opção de rever. |
| Revisão do tutorial e da narração | Atalho reservado para pular, fila dos fragmentos, retomada após o replay e ajuste de volumes. Quatro falas incompletas dentro do MP4 foram recuperadas e as legendas sincronizadas. A recapitulação usa áudio separado. |
| Atalhos e quiosque | Navegação `Alt+1` a `Alt+4` na ordem dos apps, tentativa de `Win` quando recebido pela página e proteção de navegação durante a sessão. Configuração nativa depende da estação. |

## Regras de design que continuam valendo

- O lado físico dá contexto e ajuda a deduzir. É possível validar respostas no software sem comprovar a leitura de todos os documentos.
- O tutorial ensina a usar o desktop e apresenta a missão sem trazer os nomes da solução, imagens reveladoras, a credencial usada, a hora de confronto ou a chave final.
- A chave fica disponível temporariamente e deve ser passada ao papel. Digitação correta abre a recapitulação automaticamente.
- A tela final de expiração usa o efeito de arquivos corrompidos, trincas, trechos binários e som contínuo. As versões antigas de tela azul e aviso central "sinal perdido" ficam no histórico.
- A equipe regula duração, bônus, etapas, narração automática e alertas sonoros na preparação. Essas opções voltam ao padrão quando a página é recarregada. O estado de expiração ou conclusão é um marcador terminal da aba e ainda se mantém.
- As mudanças de aparência devem parecer parte de um computador fictício, com atalhos e indicadores legíveis. Registros, Arquivos, VIG.IA e Áudios têm funções próprias. Preserve operação por teclado e mensagens de erro específicas.
- Ao trocar uma pista, revise a narrativa, o catálogo, a ajuda contextual, os registros impressos, as transcrições e a reconstituição que citam o mesmo fato.

## O que ler quando houver versões conflitantes

1. Use a solicitação mais recente do responsável para a tarefa atual.
2. Confira o comportamento no código de `public/` e nos testes. O [mapa técnico](ARQUITETURA.md) aponta a entrada correspondente.
3. Para história, gabarito e interpretação de evidências, use o [guia da equipe](../acervo/equipe/GUIA_DA_EQUIPE.md) e compare com `public/data.js`, `public/engine.js` e os arquivos efetivamente referenciados pelo jogo.
4. Consulte o [acervo](../acervo/README.md) para origens e decisões antigas. Os manuais numerados e as capturas antigas misturam estados superados, como VIGIA/3, tela azul, leitura obrigatória, horários anteriores de aviso e referências a pacotes antigos. Use o [changelog](../CHANGELOG.md) para localizar as mudanças mais recentes.

## Estado para entrega

O jogo está quase finalizado. A fonte de trabalho é o repositório cuja cópia revisada tem `origin` em `https://github.com/rpoles12/vig.ia-os.git`. Valide separadamente a versão pública do site, o som e a operação na sala. A estação de quiosque e o Filtro de Teclado seguem como configuração do computador. Placar, sincronização de partidas, validação protegida e uma solução nativa de remapeamento são possíveis evoluções, sem escopo aprovado nesta passagem. Veja [pendências e migração](CONTINUIDADE.md#pendências-reais-da-entrega).
