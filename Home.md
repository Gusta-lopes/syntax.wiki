🚀 Painel de Simulação ARDA
ARDA (Agente de Resposta a Disrupções de Atracação) é uma interface web projetada para simular e analisar o impacto de alterações no tempo estimado de chegada (ETA) de navios em um terminal portuário. A ferramenta consome dados de um webhook para obter planos de ação gerados por IA, oferecendo soluções proativas para evitar conflitos de atracação e minimizar o impacto na cadeia logística.

Interface principal da aplicação

✨ Funcionalidades
Formulário Interativo: Permite ao usuário inserir manualmente o identificador de um navio e seu novo ETA.

Comunicação em Tempo Real: Envia os dados da simulação para um webhook e processa a resposta de forma assíncrona.

Visualização Dinâmica de Resultados: Exibe os planos de reagendamento recebidos em cards com design moderno e de fácil leitura.

Interface Responsiva: O layout se adapta a diferentes tamanhos de tela, de desktops a dispositivos móveis.

Feedback Visual: Inclui animações de carregamento (loading spinner) durante a análise e badges coloridos para indicar o status de cada operação.

Tratamento de Erros: Exibe mensagens claras caso ocorra uma falha na comunicação com a API ou se a resposta for inválida.

🛠 Tecnologias Utilizadas
O projeto foi construído utilizando tecnologias web padrão, sem a necessidade de frameworks complexos, garantindo leveza e portabilidade.

HTML5: Estrutura semântica do conteúdo.

CSS3: Estilização avançada, incluindo Flexbox, Grid, animações e o efeito glassmorphism.

JavaScript (Vanilla): Manipulação do DOM e lógica da aplicação, com uso da Fetch API para as requisições HTTP.

Font Awesome: Biblioteca de ícones.

Google Fonts: Tipografia (família de fontes "Inter").

⚙ Como Funciona
O usuário preenche os campos Identificador do Navio e Novo ETA do Navio no formulário.

Ao clicar em "Analisar Impacto", o JavaScript captura os valores e os envia em uma requisição POST para o endpoint do webhook.

A interface exibe uma animação de carregamento enquanto aguarda a resposta do servidor.

O webhook processa a requisição e retorna um array de objetos JSON, cada um representando um plano de ação para os navios afetados.

O JavaScript recebe a resposta, a interpreta e cria dinamicamente os cards de resultado na tela, exibindo as informações de forma organizada.

📦 Instalação e Uso
Como este projeto consiste em um único arquivo auto-contido, não há necessidade de um processo de build ou instalação de dependências.

Clone este repositório:

git clone [https://github.com/seu-usuario/arda-simulation-panel.git](https://github.com/seu-usuario/arda-simulation-panel.git)

Navegue até o diretório do projeto:

cd arda-simulation-panel

Abra o arquivo index.html em qualquer navegador web moderno (Google Chrome, Firefox, Microsoft Edge, etc.).

🔌 API (Webhook)
A aplicação está configurada para interagir com o seguinte endpoint:

URL: https://n8n.hackathon.souamigu.org.br/webhook-test/syntasquad

Método: POST

Formato do Corpo da Requisição (Request Body)
{
  "identificadorNavio": "MSC-XYZ-123",
  "novoETA": "2025-09-21T18:00:00.000Z"
}

Formato da Resposta Esperada (Response Body)
[
  {
    "nome_embarcacao": "MSC-XYZ-123",
    "terminal_agendado": "B03",
    "hora_agendada": "2025-09-21T18:30:00Z",
    "status_operacao": "agendado",
    "detalhes_status": "Reagendado para o Berço B03 para evitar conflito. Impacto mínimo na operação."
  },
  {
    "nome_embarcacao": "COSCO-ABC-456",
    "terminal_agendado": "B01",
    "hora_agendada": "2025-09-21T17:00:00Z",
    "status_operacao": "em_operacao",
    "detalhes_status": "Operação mantida sem alterações."
  }
]

📜 Licença
Este projeto está licenciado sob a Licença MIT. Veja o arquivo LICENSE para mais detalhes.

<p align="center">
Feito com ❤ por <b>SyntaSquad</b>
</p>