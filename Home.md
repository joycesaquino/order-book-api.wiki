# Order book

O que preciso fazer ?

- Permitir que usuários coloquem ordens de compra e venda de Vibranium; (Order Book)
- Créditos e Débitos efetuados corretamente quando uma compra/venda for efetuada; (Wallet)
- Compra e Venda podem ser feita "em trade" Ex.: Mandei uma ordem de compra para quando o valor de vibranium estiver em x reais 
- Apresentar uma solução escalável que aceite 5000 rps;
- Transações com rastreabilidade;
- Histórico de transações;


## Arquitertura
![MELI drawio (3)](https://user-images.githubusercontent.com/12643220/157555267-6fb42030-c964-4023-862c-4e748fcb303b.png)


### Offer Book
- Cada transação uma nova linha
- Histórico

      order {
        type enum
        operation enum
        quantity int
        value long
        createdAt timestamp
      }

### Wallet
- Garantir imutabilidade
- Muito importante ter histórico (Like extrato de banco)
  
      wallet {
        id 
        balance long
        quantity int
      }
