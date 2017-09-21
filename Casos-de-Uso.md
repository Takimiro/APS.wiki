# Casos de Uso
https://docs.google.com/presentation/d/19wDoj_jqi-YJbzYJZf-UBdBicfgwYnNPYw57zoUn74k/edit#slide=id.g1202697ff3_0_35
* Escreva 12 casos de uso diferentes para sua aplicação:
  * 4 resumidos
  * 4 informais
  * 4 completos

* # Casos de uso Informais 
  
 * Rastreamento por perímetro fechado
   - O usuário deseja que um de seus pertences permaneça dentro de um perimetro, e será notificado caso o mesmo saia do perímetro
   - O objeto saiu do perimetro
 * O sinal do rastreador foi bloqueado
    * É determinado o motivo do bloqueio
        - A bateria do rastreador esgotou
        - O rastreador foi roubado 
        - O rastreador explodiu
    - É mandada uma mensagem de desculpas ao usuário explicando a situação
    - A ultima localização do objeto é checada e imediatamente é mandado um esquadrão de cachorros farejadores para 
      checar em que direção o objeto foi
* O rastreador foi hackeado
  - O destino foi alterado para fins maliciosos
  - Os pertences do usuário foram parar muito longe de seu destino real
* O sinal do rastreador ficou estático 
  - O individuo/objeto rastreado se livrou do rastreador
     - O individuo a ser rastreado não estava de acordo e apenas se livrou do rastreador.(**Obervação: O contratante terá de arcar com o custo de um novo**)
     - O individuo cansou de ter um stalker no pé dele e "se libertou"
     - O objeto pode ter balançado muito, o que ocasionaria a queda do rastreador
     - O objeto pode ter sido roubado e os ladrões encontraram e quebraram o rastreador
  - O indivíduo carregando o rastreador morreu
     - É enviada uma mensagem de condolência para o usuário
  - O transporte carregando o objeto estacionou

* # Casos de uso Completos
 * Adicionar item
    - O usuário deve dar um nome e ícone ao objeto
       - Caso não seja definido um ícone, será usado um default
       - Caso não seja definido um nome, o registro de item não será possível
    - Deve ter previamente o rastreador anexado ao objeto
    - Deve ser informado o ip do rastreador
    - O aplicativo deve verificar a disponibilidade do rastreador via ip
       - Caso o IP não esteja disponível, a registração não será possível
       - Caso esteja, o item será registrado.
 * Reestocar itens
     - É feito uma previsão de vendas para o mês
     - Encomenda-se itens necessários dos fornecedores
         - A quantidade de itens encomendados é definido pela previsão
         - Se algum fornecedor não tiver os itens necessários ou atrasar a entrega, é procurado um novo.
         - É feito um teste de qualidade nos itens para evitar explosões
             -Em caso de explosões:
                 -Inicia-se processo judicial contra atual fornecedor
                 -Procura-se novo fornecedor
     - Se não houver verbas suficientes para reestoque:
         - É procurado uma opção mais barata para o mesmo item
         - Se ainda não houver verba suficiente:
             - É feito um empréstimo com o banco que tiver menos juros
             - O salário dos funcionários é diminuído 
             - Se ainda assim não houver verba suficiente
                 - As ações da empresa são negociadas
                 - O funcionários são demitidos
* Notificações
  - O rastreador notifica que o iten esta próximo de seu destino:
    - informar quanto falta para chegar
    - informar também sua posição atual
      - O item não se econtra mais em sua rota original:
        - informar qual sua localização atual
        - caso o rastreador tenha sido desativado
        - informar sua localização mais recente.
         - O rastreador envia notifições em intervalos de tempo determinado:
            - caso as notificações se atrasem
            - verificar se o sinal do rastreador esta sofrendo alguma interferência.
          
          


* # Casos de uso Resumidos
   * Remover item
      - Selecione um item na tela de rastreamento e clique em remover
      - Itens destinados são removidos automaticamente após alcançarem seus destinos
   * Definir prioridade
      - Quanto maior a prioridade de um item, mais frequentemente a localização é atualizada
      - Baixa prioridade ajuda a economizar bateria.
    * Vender rastreador
      - É checada lista de encomendas do site
      - O aparelho é empacotado com o IP e manual de instruções e enviado
    * Anexação de rastreador
      - Caso o item seja pequeno, o usuário deve usar o adesivo traseiro
      - Caso o item seja grande, o usuário pode esconder o rastreador no item