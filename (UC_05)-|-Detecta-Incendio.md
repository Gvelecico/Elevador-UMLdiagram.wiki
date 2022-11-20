|           | Caso de Uso| | 
|:-----------|--------------------------| --------------------------|  
|Identificação | UC_05|
|Função| Detecta Incendio no elevador |
|Atores | Sistema, Operador|
|Pré-condições| Exceder o peso de carga do elevador|
|Pós-condições| elevadores  se direcionam ao térreo e abrem suas portas.|
|Fluxo Principal|<strong>Ator:  Sistema </strong> <br> 1.  Sistema detecta fumaça iniciando modo de incendio <br> 2. O sistema automaticamente faz o elevador descer ao terreo, e assim que chegar lá abre indefinitivamente as portas do elevador. <br> | <strong> Operador </strong> <br> 3. O operador do elevador monitora a situação pela sala de controle.
|Fluxo de Exceção| 3.1 caso o operador valide a existencia de um falso positivo, ele poderá desativar o modo de incendio| 
|Inclusão|1.1 Caso o operador receba um chamado do hotel constatando um incendio ele poderá ativar manualmente o modo de incendio caso o sistema não funcione.|
|Extensão| 3.2 Se for realmente constatado um incedio no edificio cabe ao operador do elevador ir fisicamente ao elevador para fazer uma revisão do mesmo atestando sua segurança para assim remover o modo de incendio.|
