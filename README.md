# Meu Segundo Cérebro

Rotinas, metas, calendário, Bíblia, finanças e oração em um site só. Os dados ficam no seu Firebase (Google), protegidos por login.

Dica: este repositório pode ser público sem risco. A configuração do Firebase não é segredo; quem protege os dados são o login Google e as regras do arquivo `firestore.rules`.

## Passo a passo

### 1. Firebase (guarda os dados)
1. Acesse https://console.firebase.google.com > **Criar um projeto** (pode desligar o Analytics).
2. **Authentication** > Vamos começar > **Google** > Ativar > Salvar.
3. **Firestore Database** > Criar banco de dados > região `southamerica-east1` > modo **produção**.
4. Aba **Regras** do Firestore: apague tudo, cole o conteúdo de `firestore.rules` e **Publicar**.
5. Engrenagem > **Configurações do projeto** > **Seus apps** > ícone `</>` > registre o app Web e copie o bloco `firebaseConfig`.

### 2. Colocar a configuração no site
Abra o `index.html` e procure `COLE_AQUI` (fica no topo do trecho `window.SC_FIREBASE`). Troque cada valor pelo que você copiou. Isso pode ser feito direto no GitHub depois (lápis de editar).

### 3. GitHub (hospeda o site)
1. Crie uma conta em https://github.com, se ainda não tiver.
2. **New repository** (botão `+` no topo) > nome `segundo-cerebro` > Public > Create.
3. Na página do repositório: **uploading an existing file** > arraste `index.html`, `firestore.rules`, `README.md` e `.nojekyll` > **Commit changes**.
   (Se o `.nojekyll` não aparecer para arrastar, pule: o site funciona sem ele.)
4. **Settings** > **Pages** > em *Build and deployment*: Source = **Deploy from a branch**, Branch = **main** / **(root)** > Save.
5. Espere 1 a 2 minutos. O endereço será `https://SEU-USUARIO.github.io/segundo-cerebro/`.

### 4. Liberar o login no seu endereço
No Firebase: **Authentication** > **Configurações** > **Domínios autorizados** > **Adicionar domínio** > `SEU-USUARIO.github.io` (só o domínio, sem https e sem o caminho). Sem isso o botão "Entrar com Google" dá erro.

### 5. Usar
Abra o endereço, entre com o Google e pronto. No celular, use "Adicionar à tela inicial" para virar um app.

## Atualizar depois
No GitHub, abra `index.html` > lápis (Edit) > cole a versão nova > Commit. O site atualiza sozinho em 1 a 2 minutos.

## Se algo der errado
- "Falta colar a configuração do Firebase": faltou o passo 2.
- Erro ao entrar com Google: faltou o passo 4.
- Página 404: espere mais um pouco ou confira o passo 3.4.
- Não salva / "permission denied": confira se as regras do passo 1.4 foram publicadas.
