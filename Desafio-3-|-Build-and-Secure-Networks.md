Link da Quest: [https://www.cloudskillsboost.google/quests/128](https://www.cloudskillsboost.google/quests/128)

Link do desafio final: [https://www.cloudskillsboost.google/focuses/12068](https://www.cloudskillsboost.google/focuses/12068)

## Tarefa 1

**VPC NETWORK > FIREWALL**
- Delete o firewall que está criado (o meu veio com o nome open-access)

## Tarefa 2

**COMPUTE ENGINE > VM´s**
- Ligue a Máquina bastion clicando no 3 pontinhos direita e clique em Start/Resume ao abrir a
tela
- Clique em START para incializá-a;
- Verifique a tarefa.

## Tarefa 3

**VPC NETWORK > FIREWALL**
- Create a firewall rule;
- Nome da regra: **regra1** (não há um nome pré-definido pelo laboratório);
- Em network selecione a opção disponível (**ACME-VPC**);
- EM TARGET TAGS É A TAG FORNECIDA PELO LAB CONFORME IMAGEM ABAIXO:

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d3-t3-1.png)

- Copie o IP a seguir: ```35.235.240.0/20```, que está nessa página de documentação do serviço IAP como segue na imagem:

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d3-t3-2.png)

Faremos isso para usar o [serviço de encaminhamento de TCP do Identity-Aware Proxy (IAP)](https://cloud.google.com/iap/docs/using-tcp-forwarding) para permitir o acesso administrativo a instâncias de VM que não têm endereços IP externos ou que não permitem acesso direto pela Internet.

- No campo "Source IPv4" ranges COLE O IP QUE VOCÊ COPIOU;
- HABILITE TCP E COLOQUE A PORTA 22, conforme solicitado na tarefa;
- CLIQUE EM CRIAR;
- AGORA VOCÊ VAI TER QUE INSERIR ESSA MESMA REGRA DENTRO DA VM.
**COMPUTE ENGINE > VM MACHINES**;
- ABRA A VM BASTION E CLIQUE EM EDIT E NO CAMPO NETWORK TAGS, COLOQUE A MESMA;
- TAG QUE VOCÊ UTILIZOU LÁ EM CIMA E CLIQUE EM SAVE.

## Tarefa 4

**VPC NETWORK > FIREWALL**
- CREATE FIREWALL RULE
- Nome da regra: **regra2** (não há um nome pré-definido pelo laboratório);
- Em network selecione a opção disponível (**ACME-VPC**);
- EM TARGET TAGS É A TAG FORNECIDA PELO LAB CONFORME IMAGEM ABAIXO:

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d3-t4-1.png)

- EM SOURCE IPV4 RANGES COLOQUE O IP **0.0.0.0/0**;
- HABILITE O TCP E COLOQUEI 80 NA PORTA CONFORME PEDIU NO LAB;
- CLIQUE EM CREATE.

- AGORA VA NA VM **JUICE-SHOP** E ADICIONE A REGRA CRIADA À ELA EM:  **COMPUTE ENGINE > VM MACHINE**
- Verifique a tarefa.

## Tarefa 5

**VPC NETWORK > FIREWALL**
- CREATE FIREWALL RULE;
- Nome da regra: **regra3** (não há um nome pré-definido pelo laboratório);
- Em network selecione a opção disponível (**ACME-VPC**);
- EM TARGET TAGS É A TAG FORNECIDA PELO LAB CONFORME IMAGEM ABAIXO:

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d3-t5-1.png)

- No menu à esquerda, abra em uma nova guia a opção VPC NETWORKS para copiar o **IP interno** da
VPC solicitada pela tarefa, que contém **MGMT** em seu nome;
- Retorne à criação da regra e inclua o IP copiado em **Source IPV4**, habilitando o protocolo TCP e utilizando a porta 22
- CLIQUE EM CREATE;
- AGORA VÁ NA VM **JUICE-SHOP** E ADICIONE A TAG DA TAREFA À ELA EM NETWORK TAGS;
- Ficarão 2 tags mesmo, porque você ESTÁ CONECTANDO UMA MÁQUINA NA OUTRA E DANDO PERMISSÃO;
- Verifique a tarefa.

## Tarefa 6

VÁ EM **COMPUTE ENGINE > VM MACHINE**
- E CLIQUE PARA CONECTAR VIA SSH NA VM BASTION.

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d3-t6-1.png)

NA TELA SSH COLOQUE O COMANDO:

```jsx
gcloud compute ssh juice-shop --internal-ip
```

Com esse comando você acessa a máquina **juice-shop**

- Conceda qualquer permissão solicitada teclando "Y" e enter;
- Pressione enter 2 vezes quando solicitada uma senha para deixá-la vazia;
- Verifique a tarefa.