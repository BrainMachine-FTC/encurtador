# Site público da equipe BrainMachine

Este ZIP vai na raiz de um repositório separado do BMConnect. O nome do repositório é livre.

1. Atualize o BMConnect pelo ZIP v8. No Firebase bmconect-19ee8, publique os arquivos de regras Firestore e Storage v8.
2. Entre no BMConnect como líder e vá em **Nosso encurtador**. Salve o nome e descrição desejados. Você pode preparar os cartões mesmo antes de definir a URL.
3. Copie a linha exibida em **Copiar configuração** e cole no arquivo **site-config.js** da raiz do novo repositório. Seu ID de equipe é o identificador do catálogo público.
4. No novo repositório, envie todos os arquivos, inclusive **index.html** e **.nojekyll**. Em **Settings → Pages**, selecione publicar de uma branch e escolha **main → /(root)**.
5. Quando o GitHub mostrar a URL do novo site, copie-a para **Nosso encurtador → URL do GitHub Pages do catálogo**. Depois de publicar um cartão, use **Copiar link** para compartilhar o endereço com **#/l/**.
6. Para arquivos enviados, o bucket Firebase Storage precisa aceitar leituras de navegador via CORS. Inclua a origem do GitHub Pages, como **https://seu-usuario.github.io**, nos CORS do bucket, seguindo o README do BMConnect. Repositórios na mesma origem compartilham a mesma configuração CORS.

O catálogo é público e abre sem conta. Somente a líder da equipe pode gravar as configurações e cartões. Dados internos do BMConnect continuam em caminhos protegidos. Para ocultar um cartão e desativar seu endereço curto, desmarque **Publicar no site e ativar o link curto**. Cópias já baixadas e links externos seguem disponíveis em seus próprios destinos.

Para arquivos acima de 100 MB, use uma URL HTTPS de download, por exemplo a página de uma publicação no GitHub Releases.

[Configurar GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
