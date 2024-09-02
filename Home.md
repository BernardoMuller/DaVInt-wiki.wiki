# 1. Introdução

O script main.py foi desenvolvido para interagir com a API do YouTube e obter e processar mensagens de chat ao vivo de uma transmissão ao vivo do YouTube. O script busca o ID do chat ao vivo, recupera as mensagens e calcula o tempo decorrido desde o início da transmissão para cada mensagem usando o horário do sistema.

### Casos de Uso
* Monitoramento da atividade de chat ao vivo durante uma transmissão no YouTube.
* Análise de dados do chat ao vivo para identificar padrões ou obter insights.
* Exportação de dados do chat ao vivo para arquivamento ou análise posterior.

# 2. Configuração

### Requisitos
* Python 3.x: O script foi escrito em Python, portanto, é necessário ter o Python instalado.
Bibliotecas:
* requests: Para fazer requisições HTTP à API do YouTube.
* dateutil.parser: Para fazer parsing de informações de data e hora.
* pytz: Para gerenciamento de fuso horário.
* json: Para manipulação de dados JSON.
* time: Para funções relacionadas ao tempo.
### Instale as bibliotecas necessárias usando:
*  bash
*  Copiar código
*  pip install requests python-dateutil pytz
*  Configuração
*  Chave da API (API Key): Obtenha uma chave da API de Dados do YouTube no Google Developer Console. Substitua o placeholder no script pela sua chave da API:
* python
*  Copiar código
* API_KEY = 'SUA_API_KEY_AQUI'
*  ID do Vídeo: Substitua o placeholder pelo ID do vídeo do YouTube da transmissão ao vivo que você deseja monitorar:
*  python
*  Copiar código
*  VIDEO_ID = 'SEU_VIDEO_ID_AQUI'
*  Tempo de Espera
* *WAIT_TIME: O script faz uma pausa de alguns segundos entre as requisições à API para evitar exceder o limite de taxa da API. O padrão é definido como 20 segundos, mas pode ser ajustado conforme necessário.

# 3. Funções

* get_live_details()
* Propósito: Busca detalhes de uma transmissão ao vivo, em particular o activeLiveChatId e o actualStartTime.
* Parâmetros: Nenhum.
* Retorna:
* activeLiveChatId: O ID do chat ao vivo ativo.
* actualStartTime: A hora de início da transmissão ao vivo em UTC.
* Uso:
> python
> Copiar código
> live_chat_id, live_start_time = get_live_details()
> get_chat_messages(live_chat_id, live_start_time_utc)
* Propósito: Obtém mensagens do chat ao vivo e calcula o tempo decorrido desde o início da transmissão para cada mensagem.
* Parâmetros:
* live_chat_id: O ID do chat ao vivo ativo.
* live_start_time_utc: A hora de início da transmissão ao vivo em UTC.
* Retorna: Uma lista de dicionários, cada um contendo:
* id: ID da mensagem.
* time_elapsed: Tempo decorrido desde o início da transmissão.
* author: Autor da mensagem.
* message: Conteúdo da mensagem.
> Uso:
> python
> Copiar código
> chat_messages = get_chat_messages(live_chat_id, live_start_time)

# 4. Uso

* Executando o Script
* Configure o API_KEY e VIDEO_ID com suas próprias credenciais.
* Execute o script:
> bash
> Copiar código
> python main.py
> O script irá recuperar mensagens do chat ao vivo e exibi-las com o tempo decorrido desde o início da transmissão.
> Interpretando os Resultados
> Cada mensagem é exibida com o tempo decorrido desde o início da transmissão, permitindo a análise da atividade do chat em tempo real.

# 5. Exemplos de Uso

python
Copiar código

***

 live_chat_id, live_start_time = get_live_details()
 > if live_chat_id:
 > >  chat_messages = get_chat_messages(live_chat_id, live_start_time)
 > >> for message in chat_messages:
 > > >print(f"[{message['time_elapsed']}] {message['author']}: {message['message']}")

>>  else:
> > >print("ID do chat ao vivo não encontrado ou a transmissão ao vivo não começou.")

***

### Possíveis Extensões
* Armazenamento de Dados: Modificar o script para salvar os dados do chat em um banco de dados ou arquivo para análise futura.
* Monitoramento em Tempo Real: Integrar o script a um dashboard em tempo real ou sistema de notificações.
Tecnologias Usadas no main.py