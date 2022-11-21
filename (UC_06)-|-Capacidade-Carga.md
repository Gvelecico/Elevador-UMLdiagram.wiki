|           | Caso de Uso| | |
|:-----------|--------------------------| --------------------------|  --------------------------|
|Identificação | UC_06|
|Função| Alertar usuario que o limite de carga foi exceeded |
|Atores | Usuario, Sistema, Operador|
|Pré-condições| Exceder o peso de carga do elevador|
|Pós-condições| peso de carga de volta ao limite aceitavel|
|Fluxo Principal|<strong>Ator: Usuario </strong> <br> 1. Usuario excede o limite de peso do elevador <br> 4. Usuario remove o  peso extra do elevador <br> | <strong> Sistema </strong> <br> 2. O sistema emite um alarme e um aviso alertando o usuario até que a situação seja regularizada <br> 5. Libera o funcionamento do elevador novamente. <br>| <strong> Ator: Operador </strong> <br> 3. Operador monitora a situação . |
|Fluxo de Exceção| 3.1 caso o limite de peso não for regularizada, o operador irá entrar em contato com o usuario para que o mesmo faça-o| | | |
|Inclusão|n/a|
|Extensão| n/a|
