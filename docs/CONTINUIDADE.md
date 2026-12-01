# Retomar o VIG.IA OS em outra conta

**Referência de 01/12/2026.** O Arquivo Corrompido está quase finalizado. A revisão do comportamento partiu do commit `4bebe44` (`atalhos documentação`) da branch `main`. O remoto `origin` da cópia revisada é `https://github.com/rpoles12/vig.ia-os.git`. O nome antigo `rpoless/vig.ia-os-escape-room` permanece no histórico, e a pasta local pode continuar se chamando `vig.ia-os-escape-room`.

## Comece por aqui

1. Abra o clone que contém esta documentação. Em outra máquina, clone o remoto atual ou transfira uma cópia integral do repositório com `public/`, `docs/`, `acervo/`, `materiais/`, `scripts/`, `tests/` e os arquivos da raiz. Para incluir esta documentação pelo Git, faça commit e push dela na conta de origem antes de clonar.
2. Na raiz, confirme a cópia com `git status -sb`, `git remote -v` e `git log -5 --oneline`. Se o endereço tiver mudado desde a entrega, use o remoto que o responsável confirmar.
3. Leia o [mapa de leitura](#mapa-de-leitura) e execute a versão local antes de mudar a interface ou o enigma.

```bash
git clone https://github.com/rpoles12/vig.ia-os.git
cd vig.ia-os
npm ci
npm start
```

Use **Node 24.x**. Abra `http://127.0.0.1:4173/`. No Windows, se a política do PowerShell bloquear `npm.ps1`, use `npm.cmd` com os mesmos argumentos. Para jogar offline, também funciona abrir [public/index.html](../public/index.html) em Chrome ou Edge, mantendo toda a pasta `public/` ao lado do HTML. O servidor local é a melhor comparação com o deploy HTTP.

O projeto usa HTML, CSS e JavaScript sem dependências de execução, banco, servidor de autenticação ou chamada à IA. Clonar o projeto recupera os arquivos versionados. Conversas, ferramentas instaladas no computador anterior e permissões das contas GitHub/Vercel exigem acesso próprio. O estado da rodada pertence à aba.

## Mapa de leitura

| Se você vai… | Comece por… |
| --- | --- |
| Entender o projeto e seus materiais | [README](../README.md), [contexto e decisões](CONTEXTO.md) e [changelog](../CHANGELOG.md) |
| Entender as regras sem conhecer a solução | [Fluxo, etapas e atalhos](JOGO.md) |
| Alterar código ou interface | [Arquitetura e dependências](ARQUITETURA.md) e [testes](TESTES.md) |
| Operar ou alterar o caso | [Guia da equipe e gabarito](../acervo/equipe/GUIA_DA_EQUIPE.md) e [cartões/catálogo](../acervo/equipe/CARTOES_E_CATALOGO.json) **(spoilers)** |
| Retomar a produção visual ou audiovisual | [Dossiê de continuidade do acervo](../acervo/contexto/CONTINUIDADE_COMPLETA.md) **(spoilers)** |
| Imprimir e montar a sala | [Impressão](../materiais/impressao/README.md), [divulgação](../materiais/divulgacao/README.md) e guia da equipe |
| Preparar a estação | [Edge e quiosque do Windows](QUIOSQUE_WINDOWS.md) |
| Publicar ou migrar contas | [GitHub → Vercel](PUBLICACAO.md) e [organização na nuvem](NUVEM.md) |

## Contrato da versão quase final

- **Rodada:** preparação → boas-vindas → tutorial de 100 s → área de trabalho e início da contagem. O atalho reservado da organização pode pular o tutorial usando a senha da sessão. O replay do MP4 pelo desktop mantém a contagem em andamento.
- **Investigação:** quatro etapas possíveis, Identidade → Acessos → Cronologia → Conclusões. A equipe seleciona pelo menos uma. As 15 combinações de etapas funcionam. Acertos independem da consulta prévia aos documentos. Erros orientam a revisão e indicam evidências.
- **Relógio e aparência:** 12min30s iniciais, bônus padrão de 15 s uma vez em cada uma das três primeiras etapas, avisos em 60, 30 e 15 s e contagem final de 10 s. Memória e tempo ficam na barra. A expiração usa corrupção visual, trincas e cursor invisível.
- **Assistente:** VIG.IA interpreta perguntas com regras locais e amplia o apoio conforme a memória. O chat vincula pistas aos documentos e aos aplicativos. Os áudios são fragmentos pré-gravados e o chat apresenta as respostas em texto.
- **Fechamento:** a chave aparece por até 30 s para anotação. A tela seguinte pede a chave e a validação abre a recapitulação no mesmo computador. Depois de ouvir a recapitulação, a tela de parabéns oferece replay. Expiração, reconstituição autorizada e conclusão são preservadas ao recarregar a mesma aba. Use o reinício do operador para o grupo seguinte.
- **Áudio:** a narração automática usa uma fila. A trilha se reduz durante voz e vídeo. Rever o tutorial pausa a fala e permite retomá-la do ponto anterior. O tutorial atual inclui as quatro falas restauradas de Francisca Neural. A recapitulação tem sua própria faixa de 255,08 s.
- **Teclado:** `Alt+1` Arquivos, `Alt+2` VIG.IA, `Alt+3` Registros, `Alt+4` Áudios. O jogo também aceita `Win+E` e `Win+1` a `Win+4` quando o navegador recebe esses eventos. Bloquear `Win+L` depende do Windows, da conta do quiosque e do Filtro de Teclado. O comportamento do sistema operacional precisa ser testado na estação.
- **Publicação:** `npm run build` copia `public/` para `dist/`. Os impressos, o portfólio e o acervo ficam no repositório. O acervo contém spoilers, e gabarito e credenciais de operação do jogo podem ser lidos no JavaScript. Use credenciais de conta reais apenas nos serviços de GitHub/Vercel.

## Se a outra conta for de desenvolvimento, GitHub ou Vercel

- **Chat/assistente:** abra o repositório atualizado na nova conversa e envie o texto abaixo. Para trabalho narrativo, aponte também o guia da equipe.
- **GitHub:** confirme se a nova conta tem acesso de escrita ao remoto ou trabalha em um fork. Se optar por outro remoto, confirme o endereço e o estado do `main` antes de apontar `origin`. Preserve `.github/`, os arquivos de configuração e os binários do jogo.
- **Vercel:** confirme qual projeto, repositório e branch estão ligados e se a nova conta tem acesso ao projeto/domínio. Se houver uma URL em uso, valide a estratégia de continuidade do domínio antes de mudar a integração. GitHub, projeto da Vercel e domínio têm permissões próprias. [Integração GitHub–Vercel](https://vercel.com/docs/git/vercel-for-github)
- **Outro computador ou pacote sem Git:** copie o repositório completo para editar. Para apenas jogar offline, copie `public/` inteira. Os arquivos de produção históricos podem pedir ferramentas e caminhos do ambiente original. O build normal usa os binários prontos já versionados.

## Texto para colar na nova conversa

> Continue o projeto escolar **O Arquivo Corrompido / VIG.IA OS** a partir da pasta deste repositório. Comece por `docs/CONTINUIDADE.md`, `docs/CONTEXTO.md`, `docs/JOGO.md` e `docs/ARQUITETURA.md`. Se a tarefa envolver pistas, respostas ou montagem da sala, leia `acervo/equipe/GUIA_DA_EQUIPE.md` e `acervo/contexto/CONTINUIDADE_COMPLETA.md`. Use `public/` como fonte do jogo e consulte `acervo/historico/` para rastrear decisões antigas. Confira o estado do Git e a solicitação atual antes de editar. Quando eu pedir planejamento, monte as etapas e espere minha autorização para implementar. Preserve as regras já aceitas e faça as verificações pertinentes. Eu faço commit e push no GitHub Desktop. Minha próxima tarefa é: [descreva a tarefa].

## Pendências reais da entrega

| Item | Situação e critério de encerramento |
| --- | --- |
| Versão na Vercel | Configuração está no repositório. Compare o commit em **Deployments** com `main` e abra a URL de produção para verificar mídia, teclado e fluxo. A URL final e o log de produção não foram verificados nesta passagem. |
| Quiosque/teclas do Windows | `Win+E` e `Win+L` ainda foram capturados pelo Windows no teste de uso. `Alt+1` a `Alt+4` funcionam no jogo. A TI precisa configurar e testar a estação dedicada se o evento exigir o bloqueio de `Win+L`. |
| Teste presencial | Ouvir tutorial, fragmentos, recapitulação e alertas nas caixas da sala. Conduzir rodada ganha e rodada expirada, conferir reinício e troca de grupo. |
| Impressão e cenário | Fazer prova de tamanho e contraste, montar painel, separar as duas pastas e o crachá, conferir páginas A3 e anotar como a sala real será organizada. |

Use [Testes](TESTES.md) para registrar o que foi verificado. Para trabalho novo, atualize o documento vigente da área e o [changelog](../CHANGELOG.md), preservando o histórico arquivado como referência.
