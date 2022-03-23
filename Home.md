# Order book

O que preciso fazer ?

- Permitir que usuários coloquem ordens de compra e venda de Vibranium;
- Créditos e Débitos efetuados corretamente quando uma compra/venda for efetuada;
- Compra e Venda podem ser feita "em trade" Ex.: Mandei uma ordem de compra para quando o valor de vibranium estiver em x reais 
- Apresentar uma solução escalável que aceite 5000 rps;
- Transações com rastreabilidade;
- Histórico de transações;


## Arquitertura
![MELI drawio (1)](https://user-images.githubusercontent.com/12643220/159602408-f73da6b6-38b8-4f63-bdac-2151d4966901.png)

### Banco de dados

- Escolhi o Dynamo considerando um banco auto-gerenciado o qual não preciso me preocupar com scale e disponibilidade, salvo a preocupação com as configurações que seriam feitas considerando WCU e LCU de acordo com o volume das requisições;
- A modelagem usando o tipo do evento como hash key e o status como range key irá me permitir fazer uma busca otimizada de todas as transações do tipo e status que preciso, as mesmas seriam ordenadas por data garantindo uma fila para o match entre compra e venda;
- O uso do Dynamo Stream vai permitir que a arquitetura seja estimulada a cada evento permitindo que as ordens que eventualmente não derem match e fiquem com status IN_TRADE em algum momento sejam concluídas
- O uso da maquina de estados considerando a disponibilidade do registro de compra e venda irá garantir que compra e venda deem match com um único registro, garantindo assim a consistência no fluxo;
- Caso um registro já tenha "race condition" na atualização do mesmo seria usado o ConditionalCheckFailed do banco como parâmetro para retentativa no match desse registro com outros possíveis.


### Order Book API

![Untitled Diagram drawio](https://user-images.githubusercontent.com/12643220/159604280-63e1cc95-41b9-4994-8a89-f4ca1764f955.png)


- API feita em Java com spring
- Transaction Id gerado a cada requisição que será propagado pela arquitetura para uso de trace distribuído.
- Apenas fluxo de escrita no Banco de dados

Input

      order {
        userId long
        operationType enum
        quantity int
        value long
      }

     
### Wallet
- Garantir imutabilidade
- Muito importante ter histórico (Like extrato de banco)
  
      wallet {
        id 
        balance long
        quantity int
      }
