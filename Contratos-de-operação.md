___________________________________________________________________________________________________________________________
* **OPERAÇÃO:** Nomear Item                                       //CRIAÇÃO, REMOÇÃO, ASSOCIAÇÃO, MODIFICAÇÃO 
* **REFERÊNCIA CRUZADA:** Adicionar Item - CDU001
* **PRÉ-CONDIÇÕES:** Registramento em andamento
* **PÓS-CONDIÇÕES:** Nome do objeto alterado (modificação)
___________________________________________________________________________________________________________________________
* **OPERAÇÃO:** Mandar solicitação
* **REFERÊNCIA CRUZADA:** Associar Transportador - CDU004
* **PRÉ-CONDIÇÕES:** 
  - Associação em andamento
  - Usuário precisa do nick do transportador
* **PÓS-CONDIÇÕES:** Request criada no inbox do transportador (criação)
___________________________________________________________________________________________________________________________
* **OPERAÇÃO:** Restringir Área
* **REFERÊNCIA CRUZADA:** Configurar Item - CDU003
* **PRÉ-CONDIÇÕES:** 
  - Item não pode ser destinado
  - Item precisa ser selecionado
* **PÓS-CONDIÇÕES:** 
  - Mudança na configuração de rastreamento do item (modificação)
  - Criação de área demarcada no mapa(criação)
___________________________________________________________________________________________________________________________
* **OPERAÇÃO:** Determinar Proximidade
* **REFERÊNCIA CRUZADA:** Notificar - CDU002
* **PRÉ-CONDIÇÕES:** 
  - Item tem notificações ligadas para proximidade do destino
  - Usuário solicitou estimação de proximidade manualmente
* **PÓS-CONDIÇÕES:** 
  - Valor do tempo restante é alterado (modificação)