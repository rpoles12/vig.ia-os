# GitHub → Vercel

Orientação revisada em 01/12/2026 conforme a configuração versionada. Consulte [build da Vercel](https://vercel.com/docs/builds/configure-a-build) e [limites do GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).

## O que está preparado

O site é estático: HTML, CSS, JavaScript e mídia local. A Vercel aceita a importação de um [repositório do GitHub](https://vercel.com/docs/git/vercel-for-github). O preset é Other, com Node 24.x durante a construção. O navegador não depende de Node depois da publicação.

`npm run build` verifica as referências do sistema e copia apenas `public/` para `dist/`. Não há Functions, banco de dados, pagamento, variáveis secretas ou instalação de uma API de IA. O projeto não depende de `next`, `vite` ou outro framework para ser publicado.

## 1. Conferir localmente

Abra o terminal na raiz do clone, onde estão `package.json` e `vercel.json`.

```bash
npm ci
npm test
npm run build
npm run preview
```

Abra `http://127.0.0.1:4173`. Confira o vídeo inicial, um documento, um fragmento de áudio e as configurações. Os testes automáticos não substituem ouvir as caixas de som na sala.

## 2. Enviar pelo GitHub Desktop

O remoto `origin` da cópia revisada é [rpoles12/vig.ia-os](https://github.com/rpoles12/vig.ia-os). A branch local é `main`. Confirme `git remote -v` porque o endereço antigo `rpoless/vig.ia-os-escape-room` pode aparecer em guias históricos. O acervo público contém spoilers do jogo.

1. Selecione a raiz da cópia ativa no GitHub Desktop. A pasta local pode conservar o nome `vig.ia-os-escape-room`, enquanto o clone novo costuma se chamar `vig.ia-os`.
2. Revise as alterações, crie o commit e use **Push origin**.
3. Confira no GitHub se aparecem o README, os prints, os vídeos e a pasta `acervo/`.

Não é necessário tornar o repositório privado. A pasta `acervo/` e os ZIPs de fontes são versionados normalmente; apenas caches, temporários, saídas geradas e credenciais reais ficam ignorados. Use a cópia que tem o remoto e o código atuais. Pacotes anteriores do Desktop e `output/` servem como referência de produção.

## 3. Importar na Vercel

1. Entre na sua conta Vercel e escolha **Add New → Project**.
2. Conecte o GitHub, autorize o acesso ao repositório escolhido e selecione **Import**.
3. Selecione **Other** e mantenha **Root Directory = raiz (`.`)**.
4. Confirme **Build Command = `npm run build`**, **Output Directory = `dist`**, **Node = 24.x**. O arquivo `vercel.json` já define build e saída; `package.json` fixa a linha do Node.
5. Não adicione variáveis de ambiente: esta versão não usa nenhuma.
6. Faça o deploy e teste a URL gerada no computador da escola.

A URL de produção e o vínculo da Vercel não foram verificados na documentação de 01/12/2026. Se o projeto já existir, confira **Settings → Git**, a branch de produção e **Domains** antes de alterar a integração. Para outra conta, confirme permissões no GitHub e na Vercel. Veja [migração](CONTINUIDADE.md#se-a-outra-conta-for-de-desenvolvimento-github-ou-vercel).

## 4. Conferir a primeira URL

- `/` apresenta a preparação da rodada.
- O tutorial de 100 s termina antes de o tempo começar. Verifique a versão atual pelas quatro falas restauradas e confirme que o replay abre o mesmo MP4.
- Documentos, áudio, cursores e a reconstituição carregam sem erro. Confira os atalhos Alt e a expiração na estação real.
- Tentar `/README.md`, `/materiais/` ou `/acervo/` não fornece os arquivos da entrega local.
- Em **Deployments**, a produção corresponde ao commit esperado. Previews de branches servem para revisão antes de levar mudanças à produção.

O `vercel.json` adiciona headers de revalidação de cache para reduzir versões antigas, tipagem estrita de arquivos e orientação para os buscadores não indexarem o jogo. A orientação de não indexação não restringe acesso; qualquer pessoa com o link pode abrir a página, conforme as opções da conta Vercel.

## Atualizar depois

Edite os arquivos de `public/`, execute testes e build, faça commit e push. A integração dispara uma nova implantação. Não edite `dist/`: ela é descartável e será recriada. Evite renomear arquivos de mídia sem atualizar todas as referências; a hospedagem diferencia letras maiúsculas e minúsculas.

## Solução de problemas

| Sintoma | Conferência |
| --- | --- |
| 404 na página inicial | Root Directory na raiz e Output Directory `dist`; build deve terminar com sucesso. |
| Vídeo ou áudio sem som | Clique real em Iniciar, volume do navegador/Windows, permissões e arquivo completo no Git. |
| Documento funciona no Windows e falha na Vercel | Verifique maiúsculas/minúsculas; execute `npm run check`. |
| Alteração não aparece | Compare o commit do deploy ao commit esperado. Abra a URL da implantação nova, confira os arquivos em `public/` e recarregue antes de entregar a estação a outro grupo. |
| Configuração voltou ao padrão | Comportamento esperado ao recarregar; prepare a sessão antes de cada grupo. |
| Sem internet na escola | Use a cópia completa de `public/` localmente; visitar uma vez o site não garante cache offline. |
| Guia da equipe não veio no clone | Confira se foi enviado o commit que inclui `acervo/` e se a cópia está na branch `main` atualizada. |

## Limite da arquitetura

As validações e os códigos dos controles estão no cliente. Publicar somente `dist/` mantém os documentos da equipe fora do site, mas **não torna o gabarito do JavaScript secreto**. Uma versão com verificação protegida, placar ou progresso entre computadores exigiria um backend e outra arquitetura. Isso não é necessário para hospedar esta versão escolar.
