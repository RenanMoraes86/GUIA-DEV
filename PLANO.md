# Plano de estudo: sistema de chamados

**Objetivo:** em 14 dias, entender como uma aplicação web funciona, do clique ao banco e de volta, e conseguir ler, completar e explicar código, inclusive o gerado por IA.

**Ritmo:** 2 a 3 horas por dia.

**Sistema:** o usuário trabalha em uma empresa e abre chamados de suporte. Ele cria, consulta, muda o status e exclui chamados.

**Tecnologias:** HTML, CSS e JavaScript puro; API em C# (.NET 10); banco SQLite.

**Ferramentas:** Windows, com o VS Code, o terminal integrado dele (PowerShell) e o navegador. Git, .NET e SQLite são usados por comandos no terminal, não por botões.

## Como funciona cada dia

1. **Revisão (10 min):** responder, sem consultar, às perguntas do dia anterior.
2. **Caso do usuário (15 min):** o que ele faz e vê na tela.
3. **Por trás da tela (30 min):** o que o navegador, a API e o banco fazem.
4. **Prática (60 a 90 min):** a partir do dia 3, a IA gera um trecho incompleto, explica, e o estudante completa.
5. **Fechamento (15 min):** explicar com as próprias palavras o que aprendeu e fazer commit e push pelo terminal, com a mensagem no padrão Conventional Commits. No dia 1 não há commit: o Git começa no dia 2.

Só passe para o dia seguinte quando cumprir o item **Pronto quando**. Se faltar algo, comece o próximo dia por ele.

## Antes de começar

- [ ] Conta no GitHub e acesso ao repositório
- [ ] VS Code com as extensões C# Dev Kit, Live Server e REST Client
- [ ] Git, .NET 10 e SQLite, instalados pelo terminal do VS Code:

```powershell
winget install Git.Git
winget install Microsoft.DotNet.SDK.10
winget install SQLite.SQLite
```

Feche e abra o VS Code e confira:

```powershell
git --version
dotnet --version
sqlite3 --version
```

O `dotnet` deve mostrar uma versão que começa com 10.

---

## Fase 1: terminal, web e Git (sem programar)

### Dia 1: terminal, HTTP e aba Network

- **Caso:** o usuário digita "Impressora não liga", clica em Salvar e o chamado aparece na lista.
- **Conceitos:** terminal, pasta atual, caminho; cliente, servidor, requisição, resposta, método, URL, header, corpo, JSON e status.
- **Prática 1, terminal (30 min):** no VS Code, abrir o terminal em Terminal > Novo Terminal.

| Comando | O que faz |
|---|---|
| `pwd` | mostra a pasta atual |
| `ls` | lista arquivos e pastas |
| `cd nome` | entra em uma pasta |
| `cd ..` | volta uma pasta |
| `mkdir nome` | cria uma pasta |
| `code arquivo.txt` | abre ou cria um arquivo no VS Code |
| `code .` | abre a pasta atual no VS Code |
| `clear` | limpa a tela |

  - [ ] Criar a pasta `treino`, entrar nela e conferir com `pwd`
  - [ ] Criar `front` e `api` dentro dela e listar com `ls`
  - [ ] Entrar em `front`, criar um arquivo, salvar e ir para `api` com `cd ../api`
  - [ ] Usar Tab para completar nomes, seta para cima para repetir comandos e Ctrl+C para parar um programa

- **Prática 2, HTTP no terminal (15 min):** o navegador não é o único cliente. Use `curl.exe`, com o `.exe`, porque no PowerShell `curl` pode ser outro comando.
  - [ ] Executar `curl.exe -i https://jsonplaceholder.typicode.com/todos/1` e achar status, headers e corpo
  - [ ] Trocar por `/todos/99999` e comparar o status

- **Prática 3, aba Network (45 min):** abrir `https://jsonplaceholder.typicode.com` com a aba Network aberta (F12).
  - [ ] Acessar `/todos/1` e anotar método, status e resposta
  - [ ] Acessar `/todos/99999` e explicar o status
  - [ ] Voltar à página inicial, colar o código abaixo no Console e achar o corpo enviado e o status
  - [ ] Fazer uma busca em um site que você usa e achar a requisição correspondente

```js
fetch("/posts", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ title: "Meu chamado" })
});
```

**Pronto quando:** você navega entre pastas sem consultar, escolhe uma requisição na Network e diz método, URL, status e corpo.

### Dia 2: o caminho completo do dado e Git

- **Caso:** o mesmo chamado do usuário, agora com cada passo da ida e da volta.
- **Conceitos:** validação, banco de dados, ida e volta do dado; repositório, commit, push e mensagens no padrão Conventional Commits.
- **Prática:**
  - [ ] Desenhar no papel o caminho: clique, JavaScript, JSON, POST, API, validação, INSERT, banco, resposta 201, tela
  - [ ] Marcar no desenho o que muda se o título vier vazio e se o banco falhar
  - [ ] Configurar nome e e-mail do Git, uma única vez
  - [ ] No terminal, ir até a pasta onde o projeto vai ficar e clonar o repositório
  - [ ] Fazer o ciclo abaixo duas vezes, lendo o `git status` antes e depois de cada comando

```powershell
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"

git clone URL_DO_REPOSITORIO
cd NOME_DO_REPOSITORIO
code .

git pull
git status
git add desenho-fluxo.jpg
git commit -m "docs: adiciona desenho do fluxo do dado"
git push
```

  - [ ] No segundo ciclo, criar um `README.md` com o nome do projeto e subir com `docs: cria readme`

**Mensagens de commit:** o projeto usa o padrão Conventional Commits, comum em empresas. A mensagem diz o tipo da mudança e o que ela faz:

```
tipo: descrição curta no presente
```

| Tipo | Quando usar | Exemplo no projeto |
|---|---|---|
| `feat` | nova funcionalidade para o usuário | `feat: adiciona exclusão de chamado` |
| `fix` | correção de um erro | `fix: impede chamado sem título` |
| `docs` | documentação, como README e desenhos | `docs: adiciona desenho do fluxo do dado` |
| `style` | só aparência do código, como espaços e indentação | `style: ajusta indentação do app.js` |
| `refactor` | muda o código sem mudar o comportamento | `refactor: separa repositório de chamados` |
| `test` | testes automatizados | `test: adiciona teste de validação do título` |
| `chore` | configuração e manutenção | `chore: adiciona .gitignore` |

Regras:

- Um commit por mudança. Se a mensagem precisa de "e", provavelmente deveriam ser dois commits.
- Descrição curta, em minúsculas, sem ponto final.
- `style` é sobre a formatação do código, não sobre o CSS da página. Mudar o visual da tela é `feat`.

Em todo commit do projeto, a IA sugere a mensagem e explica a escolha do tipo. Com o tempo, tente escrever a sua antes de ver a sugestão.

**Pronto quando:** você explica o desenho sem ajuda, faz commit e push sozinho pelo terminal e diz qual tipo usar para cada exemplo da tabela.

> Guarde o desenho. A cada dia, marque nele a parte que acabou de construir.

---

## Fase 2: a tela

### Dia 3: HTML e CSS

- **Caso:** o usuário abre a página e vê um formulário e uma lista de chamados.
- **Conceitos:** estrutura do HTML, formulário, `label`, `id`, seletores CSS e ligação entre os arquivos.
- **Prática:** criar `front/index.html` e `front/style.css` e abrir com o Live Server.

**Pronto quando:** a página tem formulário e lista, e você explica para que serve cada `id`.

### Dia 4: JavaScript, dados e funções

- **Caso:** o usuário quer saber quantos chamados estão abertos.
- **Conceitos:** `const` e `let`, função, `return`, array, objeto, `for...of` e `===`.
- **Prática:** criar `front/app.js` com uma lista de chamados em memória e uma função que conta os abertos. Conferir no Console.

**Pronto quando:** você cria uma função que recebe uma lista e devolve um valor.

### Dia 5: JavaScript, eventos e tela

- **Caso:** o usuário clica em Salvar e o chamado aparece, ainda sem servidor. Ao apertar F5, ele some.
- **Conceitos:** `querySelector`, `addEventListener`, `preventDefault`, `createElement`, `textContent` e `replaceChildren`.
- **Prática:** ler o formulário, guardar no array e mostrar a lista.

**Pronto quando:** você adiciona chamados pela tela e explica por que eles somem com o F5.

---

## Fase 3: o servidor

### Dia 6: C#

- **Caso:** um programa de terminal em que o usuário cadastra e lista chamados.
- **Conceitos:** classe, propriedade, método, `List<T>` e as diferenças em relação ao Java.
- **Prática:** `dotnet new console -o treino-csharp` e criar a classe `Chamado`.

**Pronto quando:** você cria uma classe, guarda objetos em uma lista e os percorre.

### Dia 7: primeira API

- **Caso:** o usuário abre o chamado 99, que não existe, e vê "Chamado não encontrado".
- **Conceitos:** rota, endpoint, GET, POST e os status 200, 201, 400 e 404.
- **Prática:**
  - [ ] Na raiz do projeto, executar `dotnet new gitignore` (para não subir `bin` e `obj`) e `dotnet new web -o api`
  - [ ] Entrar na pasta com `cd api`
  - [ ] Criar `GET /chamados`, `GET /chamados/{id}` e `POST /chamados`, com lista em memória
  - [ ] Rodar com `dotnet run --urls http://localhost:5000`
  - [ ] Abrir um segundo terminal e testar o GET com `curl.exe -i http://localhost:5000/chamados`; testar o POST com um arquivo `.http` (REST Client)

**Pronto quando:** cada rota devolve o status correto e você explica o motivo.

### Dia 8: ligar a tela à API

- **Caso:** o usuário salva um chamado, e ele continua na lista depois do F5.
- **Conceitos:** `fetch`, `async/await`, `response.ok` e CORS.
- **Prática:** trocar o array do JavaScript por chamadas à API e conferir tudo na Network.

**Pronto quando:** você acompanha o POST e o GET na Network e aponta o código que disparou cada um.

> Reinicie a API: os chamados somem. A fase 4 resolve isso.

---

## Fase 4: o banco e a aplicação completa

### Dia 9: SQL

- **Caso:** o usuário fecha apenas o chamado dele, sem mexer nos dos colegas.
- **Conceitos:** tabela, coluna, chave primária, `SELECT`, `INSERT`, `UPDATE`, `DELETE` e `WHERE`.
- **Prática:** no terminal, criar um banco de treino com `sqlite3 treino.db` e executar os comandos. Use `.mode box` para ver os resultados em tabela, `.tables` para listar as tabelas e `.quit` para sair.

```sql
CREATE TABLE chamados (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  titulo TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'Aberto'
);
```

**Pronto quando:** você escreve os quatro comandos sem consultar.

### Dia 10: a API grava no banco

- **Caso:** a empresa reinicia o servidor e os chamados do usuário continuam lá.
- **Conceitos:** conexão, comando, parâmetros e SQL injection.
- **Prática:**
  - [ ] Na pasta `api`, executar `dotnet add package Microsoft.Data.Sqlite`
  - [ ] Na mesma pasta, criar a tabela do dia 9 com `sqlite3 chamados.db`
  - [ ] Trocar a lista em memória por `SELECT` e `INSERT`
  - [ ] Incluir o arquivo do banco no `.gitignore`

**Pronto quando:** os dados sobrevivem ao reinício e você explica por que não se monta SQL juntando textos.

### Dia 11: CRUD completo e validação

- **Caso:** o usuário muda o status para "Fechado" e exclui um chamado aberto por engano.
- **Conceitos:** PUT, DELETE, status 204, validação na tela e na API.
- **Prática:** criar `PUT /chamados/{id}` e `DELETE /chamados/{id}`, com os botões na tela.

**Pronto quando:** as quatro operações funcionam e a API recusa dados inválidos mesmo sem a tela.

### Dia 12: camadas e debug

- **Caso:** o usuário relata que conseguiu salvar um chamado sem título. Onde está o problema?
- **Conceitos:** endpoint, serviço e repositório; breakpoint e inspeção de variáveis.
- **Prática:**
  - [ ] Separar o código em endpoint (HTTP), serviço (regras) e repositório (SQL)
  - [ ] Colocar um breakpoint em cada camada e seguir um POST
  - [ ] Achar e corrigir o problema relatado pelo usuário

**Pronto quando:** você diz em qual camada cada regra deve ficar e segue uma requisição no debugger.

---

## Fase 5: trabalhar com IA e apresentar

### Dia 13: funcionalidade nova com IA

- **Caso:** o usuário quer ver só os chamados abertos.
- **Conceitos:** pedir com contexto, revisar, testar, branch e pull request.
- **Prática:**
  - [ ] Escrever o que a funcionalidade deve fazer antes de pedir à IA
  - [ ] Criar um branch com `git switch -c filtro-status` e gerar o filtro por status
  - [ ] Explicar cada linha e testar um status que não existe
  - [ ] Abrir o pull request e responder à revisão

**Pronto quando:** você explica todo o código e aponta ao menos uma coisa que mudaria nele.

### Dia 14: README e apresentação

- **Prática:**
  - [ ] Escrever o README: o que é, como rodar, telas e o que você aprendeu
  - [ ] Clonar em outra pasta e rodar seguindo só o README
  - [ ] Apresentar em 10 minutos: demonstração, caminho do dado e uma dificuldade que resolveu

**Pronto quando:** outra pessoa consegue rodar o projeto, e você explica o caminho do clique ao banco e de volta.

---

## Se atrasar

Corte nesta ordem: estilo da página, botões de editar e excluir na tela, separação em camadas. **Não corte** a fase 1 (o terminal inclusive), o debug nem a explicação do caminho do dado.

## Depois das duas semanas

Testes automatizados, Entity Framework, login e publicação na internet, um de cada vez.
