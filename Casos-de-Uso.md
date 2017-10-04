# Casos de Uso
https://docs.google.com/presentation/d/19wDoj_jqi-YJbzYJZf-UBdBicfgwYnNPYw57zoUn74k/edit#slide=id.g1202697ff3_0_35
* Escreva 12 casos de uso diferentes para sua aplicação:
  * 4 resumidos
  * 4 informais
  * 4 completos

![](https://i.imgur.com/xdcKFEa.jpg)

* # Casos de uso Informais 

* Determinar Situação do Sinal
   * Muitas vezes o sinal de um certo objeto pode apresentar comportamento inesperado, como ficar parado por um longo período de tempo ou simplesmente desaparecer, quando isso acontecer, o sistema deve tentar determinar o motivo de tal comportamento, como por exemplo, determinar se a bateria acabou, se o rastreador foi destruído ou se os créditos acabaram. Caso o rastreador pare de funcionar indefinidamente, é mandada uma mensagem de desculpas ao usuário explicando a situação,

* Associar Destinatário
   * Certas vezes, a pessoa que quer receber informações do item não é a mesma que adiciona o item ao aplicativo, portanto, pode-se associar usuários a um certo item, por exemplo, uma produto é enviado por um mercador, e o destinatário deseja saber precisamente o local de seu produto.

* Adicionar créditos

   * Para permitir que o sistema continue funcionando, o chip do rastreador precisa de créditos, o usuário faz micro pagamentos dentro do aplicativo para recarregar os rastreadores associados a ele, onde, além do preço dos créditos, são incluídas taxas para pagar o funcionamento dos servidores, para evitar que o usuário coloque crédito manualmente no seu rastreador, o número do chip é omitido no processo de venda.

* Recuperar itens
   * Caso o usuário deseje recuperar um item distante, o aplicativo pode servir como um Gps, criando uma rota até a posição determinada pelo rastreador.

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
* Notificar
  - O rastreador notifica que o item esta próximo de seu destino:
    - informar quanto falta para chegar
    - informar também sua posição atual
  - O item não se encontra mais em sua rota original:
    - informar qual sua localização atual
  - caso o rastreador tenha sido desativado
    - informar sua localização antes de desativar completamente.
  - Caso a bateria do rastreador fique abaixo de um limite pré-definido.

* Configurar rastreamento
  - Opção de área restrita
    - O usuário deve pre-definir uma área no qual o objeto pode se mover.
    - Se o item sair de certa área, o usuário é notificado.
  - Opção de rota pré-definida
    - O usuário deve traçar uma rota pela qual o objeto deve se mover estritamente.
    - Se o item sair da área, o usuário será notificado.
  - Opção de distância
    - O usuário deve determinar uma distância limite de um local fixo ou de si mesmo
    - Se o item ultrapassar essa distância limite o usuário será notificado.
  - Armazenar rota
    - A cada requerimento de local, a posição do objeto é armazenada e interligada para formar uma rota.
    - A precisão da rota é determinada pela frequência do sinal
  - Frequência de sinal
    - O quão frequentemente a localização do item será requerida.
    - Quanto maior a frequência, mais rápido a bateria vai se esgotar.
  - Velocidade limite
    - O usuário define a velocidade máxima em que um objeto pode se mover
    - Caso a velocidade seja ultrapassada, o usuário é notificado.

* # Casos de uso Resumidos
   * Remover item
      - Selecione um item na tela de rastreamento e clique em remover
      - Itens destinados são removidos automaticamente após alcançarem seus destinos
   * Associar Transportador.
      - Caso o item esteja sendo carregado por alguém, um entregador pode ser associado
      - O usuário pode contatar o transportador através do aplicativo para ter informações mais detalhadas do produto.
    * Vender rastreador
      - É checada lista de encomendas do site
      - O aparelho é empacotado com o IP e manual de instruções e enviado
    * Anexar rastreador
      - Caso o item seja pequeno, o usuário deve usar o adesivo traseiro
      - Caso o item seja grande, o usuário pode esconder o rastreador no item