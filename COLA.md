# Cola de Git

## Configuração (uma vez por máquina)

| Comando | Faz o quê |
| --- | --- |
| `git config --global user.name "Nome"` | Define seu nome nos commits |
| `git config --global user.email "email"` | Define seu e-mail (o mesmo do GitHub) |
| `git config --global init.defaultBranch main` | Repositórios novos começam na `main` |
| `git config --global --list` | Mostra a configuração |

## Dia a dia

| Comando | Faz o quê |
| --- | --- |
| `git init` | Transforma a pasta atual em repositório |
| `git clone URL` | Baixa um repositório com todo o histórico |
| `git status` | O que mudou e em que branch você está |
| `git diff` | Mudanças que ainda **não** foram para o stage |
| `git diff --staged` | Mudanças que **já** estão no stage |
| `git add arquivo` / `git add .` | Coloca no stage |
| `git commit -m "mensagem"` | Registra o que está no stage |
| `git commit -am "mensagem"` | `add` dos arquivos já rastreados + commit |
| `git log --oneline --graph --all` | Histórico resumido, com as branches |
| `git show HASH` | Detalhes de um commit |

## Branches

| Comando | Faz o quê |
| --- | --- |
| `git branch` | Lista as branches |
| `git switch -c nome` | Cria e entra na branch |
| `git switch nome` | Troca de branch |
| `git merge nome` | Traz a branch `nome` para a atual |
| `git merge --abort` | Desiste de um merge com conflito |
| `git branch -d nome` | Apaga a branch (já juntada) |

## Remoto (GitHub)

| Comando | Faz o quê |
| --- | --- |
| `git remote add origin URL` | Liga o repositório local ao GitHub |
| `git remote -v` | Mostra os remotos |
| `git push -u origin main` | Primeiro envio (liga a branch local à remota) |
| `git push` | Envia seus commits |
| `git fetch` | Busca novidades sem mexer nos seus arquivos |
| `git pull` | `fetch` + `merge`: traz e junta |

## Desfazer

| Situação | Comando |
| --- | --- |
| Estraguei um arquivo e **não** dei add | `git restore arquivo` |
| Dei add sem querer | `git restore --staged arquivo` |
| Errei a mensagem do último commit (ainda **não** enviado) | `git commit --amend -m "nova"` |
| Desfazer um commit **já enviado** | `git revert HASH` |
| Ver um arquivo como era antes | `git show HASH:arquivo` |
| Guardar mudanças pela metade | `git stash` · depois `git stash pop` |

> ⚠️ `git reset --hard` e `git push --force` apagam histórico. Em projeto de equipe, prefira `git revert`.

## Conflito

1. Abra o arquivo: o trecho entre `<<<<<<<` e `>>>>>>>` é o conflito.
2. Decida o que fica (uma versão, a outra ou as duas).
3. Apague os marcadores `<<<<<<<`, `=======` e `>>>>>>>`.
4. `git add arquivo` e `git commit`.

## Mensagens de commit

Verbo no presente, curto, um assunto por commit. Padrão *Conventional Commits*:

```
feat: adiciona tela de login
fix: corrige cálculo do frete
docs: explica como rodar o projeto
```

## Socorro

| Mensagem | O que fazer |
| --- | --- |
| `Author identity unknown` | Configure `user.name` e `user.email` |
| `rejected ... fetch first` | Alguém enviou antes: `git pull`, resolva e `git push` |
| `not a git repository` | Você está fora da pasta do projeto: `cd` para ela |
| Tela que não sai (log) | Aperte `q` |
| Tela que não sai (Vim) | `Esc`, digite `:wq`, `Enter` |
