# Previsão do Tempo

Aplicação web para consultar o clima atual de uma cidade. O usuário informa o nome da cidade e a aplicação mostra temperatura, descrição do clima e umidade.

O projeto foi criado para estudar o consumo de APIs e usa a API [OpenWeather](https://openweathermap.org/) como fonte dos dados. Além das informações meteorológicas, o projeto muda o fundo da página conforme a temperatura e atualiza o favicon com o ícone do clima retornado pela API.

Aplicação publicada: [https://previsao-do-tempo-8jrg.onrender.com](https://previsao-do-tempo-8jrg.onrender.com)

## Funcionalidades

- Busca do clima por nome de cidade.
- Exibição da temperatura em graus Celsius.
- Exibição da descrição do clima em português.
- Exibição da umidade relativa do ar.
- Fundo diferente conforme a faixa de temperatura.
- Favicon atualizado com o ícone fornecido pelo OpenWeather.
- Tratamento de cidade vazia, cidade não encontrada e erros da API.
- Limite de 30 requisições por minuto para as rotas iniciadas em `/api/`.

## Tecnologias

- HTML5
- CSS3
- JavaScript
- Node.js
- Express
- Axios
- Dotenv
- Google Closure Compiler
- ESLint

## Pré-requisitos

Antes de iniciar, instale:

- [Node.js](https://nodejs.org/) versão 18 ou superior
- npm, normalmente instalado junto com o Node.js
- Uma chave de API do [OpenWeather](https://home.openweathermap.org/users/sign_up)

## Como executar na própria máquina

### 1. Clonar o repositório

```bash
git clone https://github.com/HellenCristinaP/previsao_do_tempo.git
cd previsao_do_tempo
```

### 2. Instalar as dependências

```bash
npm install
```

### 3. Configurar a chave da API

Crie um arquivo `.env` na raiz do projeto:

```env
OPENWEATHER_API_KEY=sua_chave_do_openweather
```

Substitua `sua_chave_do_openweather` pela chave obtida no painel do OpenWeather. O arquivo `.env` é ignorado pelo Git e não deve ser enviado ao repositório.

### 4. Gerar o JavaScript da interface

O código-fonte do navegador está em `public/script.js`. Execute o build para gerar `public/output.js`, arquivo carregado pelo `public/index.html`:

```bash
npm run build
```

### 5. Iniciar o servidor

```bash
npm start
```

> Sempre que houver alterações em `public/script.js`, execute `npm run build` novamente antes de iniciar ou testar o projeto.

## Como usar

1. Abra a aplicação no navegador.
2. Digite o nome de uma cidade no campo de busca.
3. Clique em **Buscar** ou pressione Enter.
4. Consulte a cidade, temperatura, clima e umidade exibidos na tela.

Se o campo estiver vazio, a cidade não existir ou o serviço estiver indisponível, uma mensagem de erro será apresentada.

## Estrutura do projeto

```text
.
├── public/
│   ├── imgs/       # Imagens usadas como fundo
│   ├── index.html  # Estrutura da página
│   ├── script.js   # Código-fonte da interface
│   ├── output.js   # JavaScript gerado pelo build
│   └── style.css   # Estilos da interface
├── build.js        # Configuração do Google Closure Compiler
├── server.js       # Servidor Express e proxy para o OpenWeather
├── eslint.config.mjs
├── package.json
└── .env            # Chave da API (não versionado)
```

## Funcionamento da aplicação

A interface cria uma consulta com `URLSearchParams` e envia o nome da cidade para a rota interna:

```text
GET /api/weather?city=NOME_DA_CIDADE
```

O servidor Express valida a cidade e a chave da API, consulta o OpenWeather em unidades métricas e com respostas em português brasileiro. A chave permanece no servidor e não é exposta no JavaScript do navegador.

Em caso de cidade vazia, a API local responde com status `400`. Quando a cidade não é encontrada, responde com `404`. Falhas de autenticação ou indisponibilidade do serviço são informadas sem incluir detalhes internos da chave.

## Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run build` | Compila `public/script.js` e gera `public/output.js` |
| `npm start` | Inicia o servidor Express na porta 3000 |

## Desenvolvimento

O projeto usa módulos ES (`"type": "module"`).

Para uma alteração no comportamento da interface:

1. Edite `public/script.js`.
2. Execute `npm run build`.
3. Recarregue a aplicação no navegador.

Para uma alteração no servidor:

1. Edite `server.js`.
2. Reinicie o processo com `npm start`.

## Alterações recentes

- Corrigido o uso de módulos CommonJS para módulos ES no projeto.
- Tema claro aplicado à interface e link do GitHub adicionado ao rodapé.
- Configuração inicial do ESLint adicionada ao projeto.
- Estado atual do servidor: requisições à API local agora possuem limite de 30 chamadas por minuto e timeout de 5 segundos para consultas ao OpenWeather.
- Mensagens de erro da aplicação foram revisadas para cidade vazia, cidade não encontrada, autenticação inválida e falhas temporárias do serviço.

## Solução de problemas

### `O serviço de clima não está configurado`

Confirme que o arquivo `.env` existe na raiz do projeto e contém `OPENWEATHER_API_KEY`.

### `Não foi possível autenticar no serviço de clima`

Confirme se a chave foi copiada corretamente e se está ativa no OpenWeather.

### `Cidade não encontrada`

Verifique a ortografia e tente incluir apenas o nome da cidade ou cidade e país, por exemplo `Recife,BR`.

### Alterações no JavaScript não aparecem

Execute `npm run build` novamente. O navegador deve carregar `public/output.js`, que é o arquivo gerado pelo comando.
