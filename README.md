# 📊 Projeto Sentiment-IA: Pipeline de ETL e NLP com LLM Local

Bem-vindo ao **Sentiment-IA**! Este projeto é um guia prático que demonstra como construir um pipeline completo de Extração, Transformação e Carga (ETL) integrado a um Modelo de Linguagem de Grande Porte (LLM) executado de forma 100% local. 

O objetivo principal é processar resenhas brutas de um aplicativo, estruturá-las utilizando inteligência artificial e gerar insights estatísticos textuais.

---

## 🛠️ Tecnologias e Ferramentas

* **Python 3.x**: Linguagem base para a construção do pipeline e manipulação de estruturas de dados nativas.
* **OpenAI Python SDK**: Biblioteca utilizada para estabelecer a comunicação com o servidor do modelo.
* **LM Studio**: Ferramenta de inferência local para carregar e expor o modelo através de uma API compatível com o ecossistema da OpenAI.
* **Modelo Utilizado**: `google/gemma-3-1b` (um modelo leve, rápido e focado em tarefas de processamento de texto estruturado).

---

## 📂 Arquitetura e Organização de Arquivos

Conforme visualizado na estrutura do projeto, a divisão modular foi desenhada para separar as responsabilidades de integração de API da lógica de negócio principal:

* `Resenhas_App_ChatGPT...txt`: A nossa fonte de dados bruta contendo os textos originais das avaliações.
* `contato_com_llm.py` / `chamada_llm.py`: Módulos de infraestrutura e engenharia de prompt (Prompt Engineering). Isolam a configuração do cliente HTTP e a definição das regras do sistema para o LLM.
* `sentiment-ia.py`: O orquestrador do pipeline. Ele dita o fluxo desde a leitura do arquivo até o pós-processamento e exibição dos resultados.

---

## 🚀 Guia Passo a Passo do Projeto

Vamos entender como o desafio foi resolvido e como o pipeline funciona, etapa por etapa:

### Etapa 1: Extração e Limpeza dos Dados Brutos
O pipeline inicia abrindo o arquivo de texto de forma segura utilizando o gerenciador de contexto `with open` com codificação `utf-8`. 
* Cada linha do arquivo representa uma resenha única.
* Utilizamos a função `.strip()` para higienizar o texto, removendo quebras de linha (`\n`) e espaços em branco desnecessários antes de armazenar os dados em uma lista Python.

### Etapa 2: Transformação e Estruturação com LLM Local
Com a lista de textos limpa, o script principal itera sobre cada resenha e a envia para a função isolada no módulo de comunicação com o LLM. 
* **Configuração de Temperatura (0.0):** Definida estritamente em zero para garantir um comportamento determinístico, minimizando alucinações e garantindo consistência no formato.
* **Prompt de Sistema:** O modelo é instruído com o papel de especialista em análise de dados. Ele recebe a regra estrita de analisar a resenha e responder **exclusivamente** com um objeto JSON estruturado contendo as chaves: `usuario`, `resenha_original`, `resenha_pt` e `avaliacao` (limitada categoricamente às opções *Positiva*, *Negativa* ou *Neutra*).
* **Desserialização:** O texto retornado pelo modelo é convertido de string para um dicionário Python nativo utilizando a biblioteca padrão `json.loads()`.

### Etapa 3: Agregação e Pós-Processamento
A etapa final consiste em consolidar os resultados estruturados através da função `contador_e_juntador`.
* **Métricas Descritivas:** O script realiza uma varredura pelos dicionários gerados, incrementando contadores específicos para monitorar volumetrias de sentimento.
* **Formatação de Saída:** Para simular uma persistência de dados unificada, todos os dicionários estruturados são convertidos para representações textuais em string e concatenados em uma única massa de dados contínua, utilizando o delimitador customizado `#####`.

---

## 💻 Como Configurar e Executar na sua Máquina

### 1. Preparação do Ambiente Local (LM Studio)
1. Baixe e instale o [LM Studio](https://lmstudio.ai/).
2. No campo de busca do aplicativo, procure por `google/gemma-3-1b` (ou o modelo de sua preferência) e realize o download do arquivo no formato GGUF.
3. Vá até a aba de **Local Server** (ícone de seta/rede na lateral esquerda).
4. Selecione o modelo carregado no topo da tela e clique em **Start Server**. O servidor estará disponível no endereço `http://127.0.0.1:1234`.

### 2. Configurando o Ambiente Python (Via Terminal)
Abra o terminal do seu sistema operacional dentro do diretório do projeto e execute os comandos abaixo para isolar suas dependências:

```bash
# 1. Crie o ambiente virtual (venv)
python3 -m venv .venv

# 2. Ative o ambiente virtual
source .venv/bin/activate

# 3. Instale os pacotes necessários listados no requirements
pip install -r requirements.txt
3. Rodando a Aplicação
Com o ambiente ativado e o LM Studio executando o servidor em background, basta iniciar o script orquestrador:

Bash
python sentiment-ia.py
O terminal exibirá a contagem final de avaliações separadas por categoria e, logo em seguida, o bloco unificado de dados estruturados gerados pelo modelo de IA.


### Por que esse modelo é bom?
* **Didático:** Explica os conceitos de ETL, temperatura zero, e *Prompt Engineering*, mostrando que você sabe a teoria por trás do código.
* **Separado por seções claras:** Facilita a leitura rápida de recrutadores ou outros desenvolvedores.
* **Focado na sua realidade:** Ele usa exatamente os mesmos nomes de arquivos e a mesma arquitetura que você construiu.