# 📖 Fábula

A Fábula é uma aplicação que escreve histórias contigo. Dás uma ideia, ela escreve, e depois decides o que acontece a seguir.

## Índice

1. [Primeiro arranque](#primeiro-arranque)
2. [Arranjar uma chave gratuita](#arranjar-uma-chave-gratuita)
3. [A tua primeira história](#a-tua-primeira-história)
4. [Comandos](#comandos)
5. [Atalhos do teclado](#atalhos-do-teclado)
6. [Tutoriais](#tutoriais)
7. [Problemas comuns](#problemas-comuns)
8. [Privacidade](#privacidade)

## Primeiro arranque

1. Faz duplo clique em `fabula.exe`.
2. Se o Windows disser "O Windows protegeu o seu PC", e recebeste o ficheiro de quem confias, carrega em **Mais informações → Executar mesmo assim**.
3. Na primeira vez, abre-se a janela das chaves.

## Arranjar uma chave gratuita

A chave é como uma palavra-passe que deixa a Fábula usar um serviço de inteligência artificial. **Uma chega para começar.** Várias fazem com que fiques menos vezes sem resposta.

| Fornecedor | Onde criar a chave |
|---|---|
| Google Gemini | https://aistudio.google.com/apikey |
| OpenRouter | https://openrouter.ai/keys |
| Groq | https://console.groq.com/keys |
| NVIDIA | https://build.nvidia.com |
| Z.ai (GLM) | https://z.ai/manage-apikey/apikey-list |
| Cohere (só uso não comercial) | https://dashboard.cohere.com/api-keys |

1. Abre o site e cria uma conta.
2. Procura "API keys", cria uma chave e copia-a.
3. Na Fábula, carrega em **F2**, escolhe o fornecedor com as setas e carrega em **Enter**.
4. Cola a chave (**Ctrl+V** ou botão direito do rato) e carrega em **Enter**.

Para apagar uma chave: abre esse fornecedor e carrega em **Ctrl+D**.

⚠️ Não partilhes as tuas chaves com ninguém. Os planos gratuitos e as suas condições podem mudar.

## A tua primeira história

Escreve uma ideia e carrega em **Enter**. Pode ser muito simples:

```
um gato astronauta
```
```
surpreende-me
```

No fim, a Fábula faz-te uma pergunta sobre o que acontece a seguir. **Responde normalmente** e a história continua. Para começar outra, escreve `/nova`.

## Comandos

Escreve `/` para veres a lista. O que está entre `< >` é obrigatório e entre `[ ]` é opcional (não escrevas os parênteses).

### Histórias

| Comando | O que faz |
|---|---|
| `/nova` | começa uma história nova |
| `/continuar [o que acontece]` | continua a história |
| `/mudar <alteração>` | reescreve a história com essa alteração |
| `/genero [nome]` | define o género; sem nome, volta a ser livre |
| `/tom [nome]` | define o tom; sem nome, volta a ser livre |
| `/tamanho curta\|media\|longa` | define o tamanho |
| `/lingua <nome>` | define a língua (por omissão, português de Portugal) |

### Guardar e abrir

| Comando | O que faz |
|---|---|
| `/guardar [nome]` | guarda a história |
| `/abrir <ficheiro>` | abre uma história guardada |
| `/copiar` | copia a história, para colares noutro sítio |
| `/pasta [caminho]` | mostra ou muda a pasta das histórias |
| `/pasta padrao` | volta à pasta original |

### Ensinar a Fábula

| Comando | O que faz |
|---|---|
| `/nome <nome>` | como queres que te chame |
| `/ensinar <preferência>` | guarda algo que gostas |
| `/gostei` | aprende o estilo da história atual |
| `/aprender <ficheiro>` | aprende com um ficheiro `.txt` ou `.md` |
| `/memoria` | mostra o que aprendeu |
| `/esquecer <número, ficheiro ou tudo>` | apaga da memória |
| `/criador [texto]` | mostra as notas gerais ou acrescenta uma |
| `/criador apagar` | apaga todas essas notas |

### Fornecedores e programa

| Comando | O que faz |
|---|---|
| `/providers` | configura as chaves |
| `/models` | escolhe o modelo que escreve |
| `/addprovider <nome> <url> <modelos>` | junta outro fornecedor (avançado) |
| `/delprovider <nome>` | remove um fornecedor que juntaste |
| `/atualizar` | instala a versão nova |
| `/ajuda` | mostra a ajuda |
| `/sair` | fecha a Fábula |

## Atalhos do teclado

| Tecla | O que faz |
|---|---|
| **F1** | ajuda |
| **F2** | chaves |
| **F3** | modelos |
| **Shift+Tab** | liga ou desliga o guardar automático |
| **PgUp / PgDn** | sobe e desce na história |
| **Esc** | cancela ou fecha uma janela |
| **Ctrl+C** | fecha |

No ecrã inicial, mexe o rato de um lado para o outro para folheares o livro. 📚

## Tutoriais

### 1. Um romance "enemies to lovers"

```
/genero romance
/tamanho media
Dois arquitetos rivais ficam presos no escritório durante uma tempestade.
```

Depois responde à pergunta, ou escreve:

```
/continuar ele defende-a numa reunião e finge que não foi nada
```

### 2. Mudar o que não gostaste

```
/mudar mais diálogos e um final em aberto
```

### 3. Ensinar o teu estilo

```
/ensinar gosto de slow burn e de humor nos diálogos
```

Quando uma história te agradar mesmo, escreve `/gostei`. Para veres o que ficou guardado, `/memoria`.

### 4. Aprender com um ficheiro

Escreve `/aprender ` (com o espaço), arrasta o ficheiro para a janela e carrega em **Enter**. Cabem cerca de 6000 caracteres no total.

### 5. Guardar numa pasta tua

```
/pasta D:\As minhas histórias
```

As histórias antigas não mudam de sítio. Para as veres no `/abrir`, copia-as para a pasta nova.

### 6. Atualizar

Quando aparecer "Há uma versão nova", escreve `/atualizar`, depois `/sair`, e abre outra vez. As tuas chaves, memória e histórias mantêm-se.

## Problemas comuns

| O que vês | O que fazer |
|---|---|
| "Falta uma chave gratuita" | carrega em F2 e junta uma chave |
| "Chave recusada" | copia a chave completa outra vez, ou cria uma nova |
| "Todos os modelos estão ocupados ou no limite" | espera um pouco ou junta outro fornecedor |
| O ecrã parece parado e o título diz "Selecionar" | carrega em Enter ou Esc |
| A história ficou cortada | escreve `/continuar` |
| A Fábula recusou o pedido | pede uma história; ela só escreve ficção |
| Não encontras uma história | escreve `/pasta` para veres onde estão |

## Privacidade

- As chaves, preferências e memória ficam no teu computador, em `.fabula\config.json`, na tua pasta de utilizador.
- O que escreves, e o que a Fábula aprendeu, é enviado ao fornecedor para gerar a história. Nos planos gratuitos pode ser usado para treinar modelos.
- Não escrevas moradas, palavras-passe ou outros dados pessoais.

Boas histórias! ✨
