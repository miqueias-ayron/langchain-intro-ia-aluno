# Vale a pena pegar a torre?

Nesta atividade individual, você programa um agente ReAct com LangChain. Ele joga xadrez de brancas: testa lances antes de jogar, explica o que recomenda e só age quando você manda. Você é o olheiro: orienta e manda jogar, mas também pode interromper e mover as brancas no tabuleiro, e o agente continua a partir da nova posição. As pretas usam MinMax, que já está pronto.

**[Abra o guia da atividade](https://miqueias-ayron.github.io/langchain-intro-ia/)**. Ele explica cada passo, com exemplos e links. Este README cuida só da instalação.

## 1. Faça o fork e clone

Você precisa de uma conta no GitHub e do [Git](https://git-scm.com/downloads).

Clique em **Fork**, no alto desta página, para criar a sua cópia. Depois, troque `SEU-USUARIO` pelo seu nome no GitHub:

```sh
git clone https://github.com/SEU-USUARIO/langchain-intro-ia-aluno.git
cd langchain-intro-ia-aluno
```

## 2. Instale o uv

O [uv](https://docs.astral.sh/uv/getting-started/installation/) instala as bibliotecas e, se faltar, o próprio Python.

No Windows, pelo PowerShell:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

No macOS ou no Linux:

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Feche o terminal, abra outro na pasta do projeto e confira:

```sh
uv --version
```

## 3. Instale as dependências

```sh
uv sync
```

O comando cria a pasta `.venv` com as versões exatas usadas na atividade. Não é preciso ativá-la nem usar `pip`: `uv run` cuida disso.

## 4. Configure a chave da OpenAI

```sh
cp .env.example .env
```

Abra o `.env` e cole a chave depois de `OPENAI_KEY=`. Use a que o monitor passar ou [crie a sua](https://platform.openai.com/api-keys). O uso é pago.

**Seu fork é público.** Escreva a chave somente no `.env`, que o Git já ignora, e nunca em um arquivo `.py`.

## 5. Confira a instalação

```sh
uv run --locked prototipo.py --verificar modelo
```

A saída esperada é:

```text
TODO 1: complete criar_modelo em prototipo_aluno.py.
```

Tudo pronto. Siga para o [passo 1 do guia](https://miqueias-ayron.github.io/langchain-intro-ia/#passo-1).

## O que você vai editar

Somente `prototipo_aluno.py`. São sete TODOs, na ordem do guia.

| Comando | O que faz | Usa a chave? |
|---|---|---|
| `uv run --locked prototipo.py --verificar tudo` | Confere os sete passos | Não |
| `uv run --locked prototipo.py --posicao A --janela` | Abre o tabuleiro com chat | Sim |
| `uv run --locked prototipo.py --posicao A` | Conversa pelo terminal | Sim |
| `uv run --locked prototipo.py --arvore --posicao A` | Mostra os lances que o MinMax gera | Não |

O resto já está pronto:

| Onde | O que tem |
|---|---|
| `prototipo.py` | Os comandos que você roda |
| `apoio/` | Regras do xadrez, MinMax, conversa e verificações |
| `visualizacao/` | O tabuleiro com chat e a árvore do MinMax |

## Salve e entregue

Ao terminar, envie seu código para o fork:

```sh
git add prototipo_aluno.py
git commit -m "Completa o agente"
git push
```

Entregue o link do seu fork com os itens pedidos no [fim do guia](https://miqueias-ayron.github.io/langchain-intro-ia/#entrega).

## Se a instalação falhar

| O que apareceu | O que fazer |
|---|---|
| `uv` não é reconhecido | Abra um terminal novo. Se continuar, refaça o passo 2. |
| “Falta a chave” | Confira se o `.env` está na pasta do projeto e tem `OPENAI_KEY=` seguido da chave. |
| “AuthenticationError” | A chave está errada ou foi desativada. Copie de novo, sem espaços. |
| A janela não abre | Tire `--janela` do comando e converse pelo terminal. |
