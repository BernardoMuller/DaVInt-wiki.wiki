# 1. Python

Python é uma linguagem de programação de alto nível, interpretada e conhecida por sua legibilidade e versatilidade. O script main.py foi escrito em Python, aproveitando seu rico ecossistema de bibliotecas para manipulação de requisições HTTP, parsing de datas e gerenciamento de fusos horários.

Principais Funcionalidades do Python Utilizadas
* Funções: O script está organizado em funções para encapsular e reutilizar a lógica.
* Formatação de Strings: Utilizada para construir dinamicamente URLs da API.
* List Comprehensions: Simplifica o processamento de dados, especialmente na iteração sobre respostas JSON.

# 2. Biblioteca Requests

A biblioteca Requests é uma biblioteca Python popular para fazer requisições HTTP. Ela simplifica o processo de envio de requisições HTTP/1.1, permitindo interagir com serviços web (como a API do YouTube) de maneira direta.

### Uso no Script
* Requisições GET: O script usa requests.get() para buscar dados da API do YouTube.
* Manipulação de JSON: response.json() é usado para converter as respostas JSON da API em dicionários Python.
Instalação
* Se não estiver instalada, você pode adicionar ao seu ambiente usando:

* bash
* Copiar código
* pip install requests

# 3. Biblioteca Dateutil

A biblioteca dateutil oferece extensões poderosas para o módulo padrão datetime do Python. Ela fornece ferramentas para parsing de datas a partir de strings, gerenciamento de fusos horários e cálculos de deltas relativos.

Uso no Script
* Parsing de Datas ISO 8601: O script usa dateutil.parser.isoparse() para converter strings de timestamp retornadas pela API do YouTube em objetos datetime.
* Gerenciamento de Fuso Horário: Embora não seja explicitamente usada no script, dateutil suporta operações com reconhecimento de fusos horários.
### Instalação
* Você pode instalar esta biblioteca usando:

* bash
* Copiar código
* pip install python-dateutil

# 4. Biblioteca Pytz

Pytz é uma biblioteca Python que traz o banco de dados Olson tz para o Python, permitindo cálculos precisos e multiplataforma de fusos horários. Ela oferece acesso a todos os fusos horários do mundo.

### Uso no Script
* Manipulação de Fusos Horários: O script importa pytz, embora não o utilize diretamente. Ele poderia ser usado para converter objetos datetime para diferentes fusos horários, o que poderia ser útil para estender o script com lógica mais complexa relacionada ao tempo.
Instalação
* Instale pytz com:

* bash
* Copiar código
* pip install pytz

# 5. Módulo JSON

O módulo JSON no Python é uma biblioteca embutida que fornece métodos para fazer parsing de dados JSON (JavaScript Object Notation). O JSON é um formato de dados comum usado para comunicação assíncrona entre navegador/servidor.

### Uso no Script
* Carregando JSON: O script usa json.loads() implicitamente através de response.json() para converter strings JSON em dicionários Python.
* Processamento de JSON: Extrai informações relevantes das respostas da API para processamento adicional.

# 6. Módulo Time

O módulo time fornece várias funções relacionadas ao tempo no Python. Ele inclui funcionalidades para medir a passagem do tempo, fazer pausas e interagir com o relógio do sistema.

### Uso no Script
* Função Sleep: O script usa time.sleep(WAIT_TIME) para pausar a execução entre as requisições à API, ajudando a evitar exceder os limites de taxa da API do YouTube.
