# Guia do participante · Imersão em Git/GitHub

Passo a passo de todos os labs do **Hands On ADS 2026**. Siga junto com os slides. Travou? **Levante a mão** ou chame o colega do lado.

> Nos comandos, troque `seu-usuario` pelo **seu usuário do GitHub**.
> Resumo dos comandos: [COLA.md](COLA.md).

**15/12 · Git e GitHub: do primeiro commit à publicação**
[Lab 1](#lab-1--terminal-e-git) · [Lab 2](#lab-2--configurar-o-git) · [Lab 3](#lab-3--primeiro-repositório) · [Lab 4](#lab-4--histórico-e-gitignore) · [Lab 5](#lab-5--publicar-no-github) · [Desafio prático](#desafio-prático--cartão-de-visita-no-ar)

**16/12 · Git na prática: branches e colaboração**
[Lab 6](#lab-6--clone-e-pull) · [Lab 7](#lab-7--branch-e-merge) · [Lab 8](#lab-8--conflito) · [Lab 9](#lab-9--desfazer-com-segurança) · [Lab 10](#lab-10--primeiro-pull-request) · [Desafio final](#desafio-final--roteiro-da-chapada-em-equipe)

---

## Dia 1 · 15/12

### Lab 1 · Terminal e Git

1. Abra o **Git Bash** (Windows) ou o **Terminal** (Linux/Mac).
2. Vá para a Área de Trabalho e confira o Git (versão **2.23 ou mais nova**):

   ```bash
   pwd
   cd ~/Desktop
   pwd
   ls
   git --version
   ```

3. Entre em [github.com](https://github.com) (ou crie sua conta). Escolha um usuário profissional, porque ele vira o endereço do seu perfil e do seu site. **Confirme o e-mail** que o GitHub enviar.

> Atalhos: **Tab** completa nomes, **↑** repete comandos, **Ctrl+C** cancela.

### Lab 2 · Configurar o Git

Use **o mesmo e-mail da conta do GitHub**:

```bash
git config --global user.name "Seu Nome Completo"
git config --global user.email "seu-email@exemplo.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --global --list
```

✅ **Pronto quando** o `--list` mostra seu nome e e-mail.

### Lab 3 · Primeiro repositório

O primeiro repositório vai virar a página do seu perfil no GitHub, por isso a pasta tem o **nome do seu usuário**. Cada repositório é uma pasta: hoje você cria só duas, esta e a do cartão (no desafio).

```bash
cd ~/Desktop
mkdir seu-usuario
cd seu-usuario
git init
ls -a
code .
```

1. No VS Code, crie o arquivo `README.md`.
2. Abra o modelo [modelos/perfil/README.md](modelos/perfil/README.md), clique em **Copy raw file** (ícone de copiar) e cole no seu `README.md`.
3. Troque pelos seus dados e salve.
4. No terminal:

   ```bash
   git status
   git add README.md
   git status
   git commit -m "Cria README de perfil"
   git log
   ```

   > O `git log` abriu uma tela e não sai? Aperte **q**.

✅ **Pronto quando** o `git log` mostra o seu commit com o seu nome.

### Lab 4 · Histórico e .gitignore

**Mudar e comparar.** Faça duas mudanças no `README.md` (o que está aprendendo, um contato). Para **cada** uma:

```bash
git diff
git add README.md
git commit -m "Adiciona contato do LinkedIn"
```

Depois:

```bash
git log --oneline
```

**Ignorar arquivos.**

1. Crie `notas.txt` com qualquer texto. Ele aparece no `git status` como *untracked*.
2. Crie `.gitignore` (pelo VS Code ou com `touch .gitignore`) contendo a linha `notas.txt`.
3. `git status`: o `notas.txt` sumiu e o `.gitignore` apareceu.
4. Faça commit:

   ```bash
   git add .gitignore
   git commit -m "Adiciona .gitignore"
   ```

✅ **Pronto quando** `git log --oneline` mostra 3 commits ou mais e o `notas.txt` não aparece no status.

### Lab 5 · Publicar no GitHub

1. No GitHub: **+ → New repository**.
   - Nome: **igual ao seu usuário** (o GitHub avisa que é um *special repository*)
   - **Public**
   - **Não** marque "Add a README"
2. Copie a URL HTTPS e, dentro da pasta `seu-usuario`:

   ```bash
   git remote add origin https://github.com/seu-usuario/seu-usuario.git
   git push -u origin main
   ```

   Vai abrir uma janela de login do GitHub no navegador: autorize.
3. Abra `github.com/seu-usuario`: o README está no topo do perfil.
4. Em **Settings → Public profile**, coloque foto, nome, bio e cidade.

✅ **Pronto quando** o README aparece no seu perfil.

| Problema | Solução |
| --- | --- |
| `rejected ... fetch first` | Você criou o repositório com README. Rode `git pull origin main --allow-unrelated-histories` e depois `git push` |
| `Permission denied` / `403` | O PC está logado com a conta de outra pessoa. Remova a credencial (veja "Antes de sair") e tente de novo |

### Desafio prático · Cartão de visita no ar

Agora com menos roteiro. Requisitos:

- [ ] Pasta nova `~/Desktop/cartao`, ao lado da pasta do perfil, nunca dentro dela (`cd ~/Desktop` antes)
- [ ] `git init` e um `index.html` a partir do modelo [modelos/cartao/index.html](modelos/cartao/index.html)
- [ ] Personalizado: nome, iniciais, curso, cidade, links
- [ ] **3 commits ou mais**, um por mudança, com mensagens claras
- [ ] Um `.gitignore`
- [ ] Repositório `seu-usuario.github.io` no GitHub (Public, **sem** README) e `push`

Publicando com GitHub Pages:

```bash
git remote add origin https://github.com/seu-usuario/seu-usuario.github.io.git
git push -u origin main
```

No repositório: **Settings → Pages** → *Deploy from a branch* · `main` · `/ (root)`. Espere cerca de 1 minuto (a aba **Actions** mostra o progresso) e abra `https://seu-usuario.github.io`.

✅ **Pronto quando** o cartão abre no celular. Mande o link no grupo dos inscritos.

### Antes de sair (PC do laboratório)

```bash
git config --global --unset user.name
git config --global --unset user.email
```

- **Windows:** Painel de Controle → **Gerenciador de Credenciais → Credenciais do Windows** → remova `git:https://github.com`.
- **Saia** da sua conta do GitHub no navegador.

---

## Dia 2 · 16/12

Comece refazendo o **Lab 2** (nome e e-mail).

### Lab 6 · Clone e pull

```bash
cd ~/Desktop
git clone https://github.com/seu-usuario/seu-usuario.github.io.git cartao
cd cartao
git log --oneline
```

1. No GitHub, abra o `index.html` do cartão → ✏️ → mude uma frase → **Commit changes**. É como se um colega tivesse mexido.
2. No terminal:

   ```bash
   git status   # diz "up to date": o Git ainda não conversou com o GitHub
   git fetch
   git status   # agora: "behind by 1 commit"
   git pull
   git log --oneline
   ```

✅ **Pronto quando** o log local mostra o commit feito pelo site.

### Lab 7 · Branch e merge

```bash
git switch -c feat/links
# adicione um link novo no index.html e salve
git commit -am "feat: adiciona link do Instagram"
git switch main
# abra o index.html: o link sumiu (está só na branch)
git merge feat/links
git push
git branch -d feat/links
```

Rode `git log --oneline --graph --all` depois de cada passo.

✅ **Pronto quando** o link novo aparece em `https://seu-usuario.github.io`.

### Lab 8 · Conflito

```bash
git switch -c tema-escuro
```

1. No `index.html`, troque as variáveis e faça commit (`git commit -am "Aplica tema escuro"`):

   ```css
   --fundo: #0f2a4a;
   --texto: #f6f6f4;
   ```

2. Volte para a main e mude **a mesma linha** de outro jeito:

   ```bash
   git switch main
   ```

   ```css
   --fundo: #e8f5d0;
   ```

   `git commit -am "Muda fundo para verde"`

3. Junte: `git merge tema-escuro` → **conflito**.
4. No VS Code, clique em **Accept Incoming** (fica o tema escuro) ou edite à mão, apagando `<<<<<<<`, `=======` e `>>>>>>>`.
5. Finalize:

   ```bash
   git add index.html
   git commit -m "Merge do tema escuro"
   git log --oneline --graph --all
   git push
   git branch -d tema-escuro
   ```

> Quer desistir do merge no meio? `git merge --abort`.

✅ **Pronto quando** o `--graph` mostra as duas linhas se juntando.

### Lab 9 · Desfazer com segurança

**A · Antes do commit.** Apague metade do `index.html`, salve, veja no `git status` e recupere:

```bash
git restore index.html
```

**B · Commit já enviado.** Troque seu nome por `NÃO SEI`, faça commit e push. Depois desfaça:

```bash
git commit -am "Troca nome"
git push
git revert HEAD     # o VS Code abre com a mensagem: salve e feche a aba
git push
git log --oneline
```

> Caiu numa tela estranha (Vim)? `Esc`, digite `:wq` e `Enter`.

✅ **Pronto quando** o site voltou ao normal e o log mostra o erro **e** o *Revert*.

### Lab 10 · Primeiro Pull Request

```bash
git switch -c feat/sobre-mim
# reescreva o texto "sobre" no index.html
git commit -am "feat: reescreve apresentação"
git push -u origin feat/sobre-mim
```

1. No GitHub: **Compare & pull request** → descreva o que mudou → **Create pull request**.
2. Mande o link do PR para o **colega do lado**.
3. O colega abre **Files changed**, passa o mouse numa linha, clica no **+** e comenta.
4. Ajuste se fizer sentido: `commit` + `push` **na mesma branch** atualiza o PR.
5. **Merge pull request** → **Confirm** → **Delete branch**.
6. No terminal:

   ```bash
   git switch main
   git pull
   ```

✅ **Pronto quando** o PR está *Merged* e o site mostra o texto novo.

### Desafio final · Roteiro da Chapada em equipe

Equipes de 3 ou 4 pessoas.

**Quem cria o repositório (1 pessoa)**

1. **New repository** → nome `roteiro-chapada` → Public → **marque** "Add a README".
2. **Add file → Create new file** → nome `index.html` → cole o modelo [modelos/roteiro-chapada/index.html](modelos/roteiro-chapada/index.html) → **Commit changes**.
3. **Settings → Collaborators → Add people** → adicione cada colega.
4. **Issues → New issue**, uma por pessoa: `Adicionar lugar: NOME DA PESSOA`. Atribua (Assignees) cada issue a quem vai fazer.

**Todo mundo**

1. Aceite o convite (sino 🔔 no GitHub ou e-mail).
2. Clone e crie sua branch:

   ```bash
   cd ~/Desktop
   git clone https://github.com/DONO/roteiro-chapada.git
   cd roteiro-chapada
   git switch -c feat/nome-do-lugar
   ```

3. No `index.html`, adicione **um** `<li>` logo abaixo do comentário `<!-- Cada pessoa adiciona... -->`:

   ```html
   <li>
     <strong>Serra do Tombador</strong>
     <span>Jacobina · indicado por @seu-usuario</span>
     Vista da cidade inteira no fim da tarde.
   </li>
   ```

4. Envie e abra o PR:

   ```bash
   git add index.html
   git commit -m "feat: adiciona Serra do Tombador"
   git push -u origin feat/nome-do-lugar
   ```

   Na descrição do PR, escreva `Closes #N` (o número da **sua** issue). Em **Reviewers**, escolha um colega.
5. O colega revisa (**Files changed → Review changes → Approve**) e **outra pessoa** faz o merge.

**O conflito (vai acontecer)**

Todo mundo mexeu no mesmo lugar da lista, então do 2º PR em diante aparece *This branch has conflicts*.

- **Opção A, no GitHub:** botão **Resolve conflicts** → mantenha **os dois** `<li>` → apague os marcadores → **Mark as resolved** → **Commit merge**.
- **Opção B, no seu PC:**

  ```bash
  git switch main
  git pull
  git switch feat/nome-do-lugar
  git merge main
  # resolva no VS Code: "Accept Both", conferindo o HTML
  git add index.html
  git commit
  git push
  ```

✅ **Pronto quando** todos os PRs estão *Merged*, as issues fechadas e a lista tem um lugar de cada pessoa.

**Bônus:** Settings → Pages → `main` / `(root)`. O roteiro vai ao ar em `https://DONO.github.io/roteiro-chapada`.

### Antes de sair

Repita a limpeza do Dia 1 (config, credencial e logout).

---

## Extra · Mural da turma (branch + PR)

Treine o fluxo de um time de verdade: **ninguém mexe direto na `main`**. Tudo entra por Pull Request, revisado e aprovado por um colega.

> Você precisa estar no time `turma-2026-2` da org ChapadaTECH. Se o `push` der `403`, avise o professor.

1. Clone o repositório da org (não precisa de fork):

   ```bash
   git clone https://github.com/ChapadaTECH/hands-on-ads-2026.git
   cd hands-on-ads-2026
   ```

2. `git switch -c participante/seu-usuario`
3. `cp participantes/_modelo.md participantes/seu-usuario.md` e preencha (não mexa em outros arquivos).
4. Suba a branch:

   ```bash
   git add participantes/seu-usuario.md
   git commit -m "feat: adiciona participante seu-usuario"
   git push -u origin participante/seu-usuario
   ```

5. No GitHub: **Compare & pull request** (base: `main`) → em **Reviewers**, escolha um colega → **Create pull request**.
6. **Quem revisa:** **Files changed** → comente numa linha (**+**) ou **Review changes → Approve**.
7. Ajustes: `commit` + `push` **na mesma branch** atualizam o PR. A aprovação anterior cai, então peça a revisão de novo.
8. Com **1 aprovação** e os comentários resolvidos: **Merge pull request**. A branch é apagada sozinha. No terminal:

   ```bash
   git switch main
   git pull
   ```

> `git push origin main` é recusado (`GH013: Repository rule violations`). Isso é de propósito: é a regra da `main` protegida, como em qualquer empresa.

## Para continuar

- [learngitbranching.js.org](https://learngitbranching.js.org/?locale=pt_BR): branches de forma visual
- [Pro Git em português](https://git-scm.com/book/pt-br/v2): o livro oficial, gratuito
- [GitHub Skills](https://skills.github.com): cursos práticos dentro de repositórios
- [GitHub Education](https://education.github.com/pack): pacote gratuito para estudantes
- [github.com/ChapadaTECH](https://github.com/ChapadaTECH): projetos da comunidade
