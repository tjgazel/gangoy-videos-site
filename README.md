# Site do Gangoy Vídeos

Site estático (HTML e CSS, sem JavaScript) com a página inicial, a política de privacidade e os termos de uso, em pt-BR e em inglês (`en/`). O arquivo `.nojekyll` faz o GitHub Pages publicar os arquivos como estão.

## 1. Preencher os marcadores (antes de publicar)

| Marcador | O que colocar | Onde aparece |
|---|---|---|
| `{{EMAIL_CONTATO}}` | E-mail de contato (ficará público) | as 6 páginas (link `mailto:` e texto) |
| `{{URL_SITE}}` | `https://<usuario>.github.io/<repositorio>`, **sem barra no final** | `<link rel="canonical">` das 6 páginas |

No PowerShell, na pasta do projeto (troque os dois valores):

```powershell
$email='SEU_EMAIL'; $url='https://<usuario>.github.io/<repositorio>'; Get-ChildItem *.html, en\*.html | ForEach-Object { $t=[IO.File]::ReadAllText($_.FullName).Replace('{{EMAIL_CONTATO}}',$email).Replace('{{URL_SITE}}',$url); [IO.File]::WriteAllText($_.FullName,$t) }
```

Depois faça o commit da alteração.

## 2. Publicar no GitHub Pages

1. Crie um repositório no GitHub (público, no plano gratuito) e envie a branch `main`.
2. Em **Settings → Pages**, em *Build and deployment*, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)**, e salve.
3. Aguarde alguns minutos e abra `https://<usuario>.github.io/<repositorio>/`.

## 3. Verificar o domínio no Google Search Console

Use a mesma conta Google que é proprietária ou editora do projeto "Gangoy Vídeos" no Google Cloud.

1. Em <https://search.google.com/search-console>, **Adicionar propriedade → Prefixo do URL** e informe `https://<usuario>.github.io/<repositorio>/` (com a barra no final).
2. Em **Arquivo HTML**, baixe o arquivo `google….html`.
3. Coloque o arquivo, sem alterar nome nem conteúdo, na raiz deste projeto; faça commit e push.
4. Quando `https://<usuario>.github.io/<repositorio>/google….html` abrir, clique em **Verificar**.
5. Mantenha o arquivo no repositório, senão a verificação se perde.

Se o Google Auth Platform ainda disser que a página inicial não está registrada em seu nome, verifique também a raiz `https://<usuario>.github.io/`: crie o repositório `<usuario>.github.io`, publique nele o arquivo de verificação dessa propriedade e um `index.html` com link para este site.

## 4. URLs para o Google Auth Platform (Branding)

Os revisores leem em inglês, então use as versões em inglês:

| Campo | URL |
|---|---|
| Página inicial do app | `https://<usuario>.github.io/<repositorio>/en/` |
| Política de privacidade | `https://<usuario>.github.io/<repositorio>/en/privacy.html` |
| Termos de Serviço | `https://<usuario>.github.io/<repositorio>/en/terms.html` |
| Domínios autorizados | `<usuario>.github.io` |

As versões em português ficam em `/`, `/privacidade.html` e `/termos.html`.
