|           | Caso de Uso| | |
|:-----------|--------------------------| --------------------------|  --------------------------|
|Identificação | UC_04|
|Função| Cadastra usuario VIP |
|Atores | Funcionario Hotel, Usuario VIP, Sistema|
|Pré-condições| Usuario vip precisa ser aprovado pelo hotel em que está hospedado |
|Pós-condições| Usuario VIP , terá acesso ao andar VIP destinado.|
|Fluxo Principal|<strong>Ator: Usuario VIP</strong> <br> 1. Usuario faz solicitação para ser VIP junto para o hotel <br> 4. Usuario faz o reconhecimento pela câmera do elevador e vai ao andar desejado <br> | <strong> Funcionario Hotel </strong> <br> 2. O funcionario do hotel tirará uma foto do rosto hospede VIP e enviará para o sistema| <strong> Ator: Sistema </strong> <br> 3. Recebe arquivo contendo foto do rosto do usuario VIP e liberará o acesso dele para o andar reservado. |
|Fluxo de Exceção| 4.1 Caso o usúario não seja reconhecido o acesso dele não será liberado | | | |
|Inclusão|(UC_01) Gerenciar elevadores|
|Extensão| n/a|