# Site do Gangoy Vídeos

Site estático (HTML e CSS, sem JavaScript) com a página inicial, a política de privacidade e os termos de uso, em pt-BR e em inglês (`en/`). O arquivo `.nojekyll` faz o GitHub Pages publicar os arquivos como estão.

## 1. Preencher o e-mail de contato (antes de publicar)

Falta um marcador: `{{EMAIL_CONTATO}}`, o e-mail de contato (ficará público). Ele aparece nas 6 páginas, no link `mailto:` e no texto.

No PowerShell, na pasta do projeto (troque o valor):

```powershell
$email='SEU_EMAIL'; Get-ChildItem *.html, en\*.html | ForEach-Object { $t=[IO.File]::ReadAllText($_.FullName).Replace('{{EMAIL_CONTATO}}',$email); [IO.File]::WriteAllText($_.FullName,$t) }
```

Depois faça o commit da alteração.

## 2. Publicar no GitHub Pages

1. Envie a branch `main` para <https://github.com/tjgazel/gangoy-videos-site> (o repositório precisa ser público no plano gratuito).
2. Em **Settings → Pages**, em *Build and deployment*, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)**, e salve.
3. Aguarde alguns minutos e abra `https://tjgazel.github.io/gangoy-videos-site/`.

## 3. Verificar o domínio no Google Search Console

Use a mesma conta Google que é proprietária ou editora do projeto "Gangoy Vídeos" no Google Cloud.

1. Em <https://search.google.com/search-console>, **Adicionar propriedade → Prefixo do URL** e informe `https://tjgazel.github.io/gangoy-videos-site/` (com a barra no final).
2. Em **Arquivo HTML**, baixe o arquivo `google….html`.
3. Coloque o arquivo, sem alterar nome nem conteúdo, na raiz deste projeto; faça commit e push.
4. Quando `https://tjgazel.github.io/gangoy-videos-site/google….html` abrir, clique em **Verificar**.
5. Mantenha o arquivo no repositório, senão a verificação se perde.

Se o Google Auth Platform ainda disser que a página inicial não está registrada em seu nome, verifique também a raiz `https://tjgazel.github.io/`: crie o repositório `tjgazel.github.io`, publique nele o arquivo de verificação dessa propriedade e um `index.html` com link para este site.

## 4. URLs para o Google Auth Platform (Branding)

Os revisores leem em inglês, então use as versões em inglês:

| Campo | URL |
|---|---|
| Página inicial do app | `https://tjgazel.github.io/gangoy-videos-site/en/` |
| Política de privacidade | `https://tjgazel.github.io/gangoy-videos-site/en/privacy.html` |
| Termos de Serviço | `https://tjgazel.github.io/gangoy-videos-site/en/terms.html` |
| Domínios autorizados | `tjgazel.github.io` |

As versões em português ficam em `/`, `/privacidade.html` e `/termos.html`.
