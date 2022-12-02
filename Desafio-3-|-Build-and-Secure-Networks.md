Trilha: [https://www.cloudskillsboost.google/quests/128](https://www.cloudskillsboost.google/quests/128)

Link do desafio final: [https://www.cloudskillsboost.google/focuses/12068](https://www.cloudskillsboost.google/focuses/12068)

## Tarefa 1

**VPC NETWORK > FIREWALL**
- Delete a regra **open-access** presente no Firewall para prevenir o acesso público.

## Tarefa 2

**COMPUTE ENGINE > VM´s**
- Inicialize a máquina **bastion** clicando nos 3 pontinhos à direita, em seguida em Start/Resume;
- Clique em **START** para inicializá-la;
- Verifique a tarefa.

## Tarefa 3 (Regra 1)

**VPC NETWORK > FIREWALL**
- Create a firewall rule;
- Nome da regra: **regra1** (não há um nome pré-definido pelo laboratório);
- Em **Network** selecione a opção disponível (**ACME-VPC**);
- EM TARGET TAGS É A TAG FORNECIDA PELO LAB CONFORME IMAGEM ABAIXO:

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d3-t3-1.png)

- Copie o IP a seguir: ```35.235.240.0/20``` e cole no campo **Source IPv4** ranges;

Faremos isso para usar o [serviço de encaminhamento de TCP do Identity-Aware Proxy (IAP)](https://cloud.google.com/iap/docs/using-tcp-forwarding) para permitir o acesso administrativo a instâncias de VM que não têm endereços IP externos ou que não permitem acesso direto pela Internet, conforme o link da documentação fornecido no laboratório.

- Habilite o protocolo TCP utilizando a porta 22, conforme solicitado na tarefa;
- CLIQUE EM CRIAR;
- Introduza a tag dessa regra em **Network Tags** ao editar a VM Bastion;
- **COMPUTE ENGINE > VM MACHINES** - ABRA A VM BASTION E CLIQUE EM EDIT PARA TAL;
- Salve a alteração e cheque seu progresso.

## Tarefa 4 (Regra 2)

**VPC NETWORK > FIREWALL**
- Create a firewall rule;
- Nome da regra: **regra2** (não há um nome pré-definido pelo laboratório);
- Em **Network** selecione a opção disponível (**ACME-VPC**);
- EM TARGET TAGS É A TAG FORNECIDA PELO LAB CONFORME IMAGEM ABAIXO:

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d3-t4-1.png)

- EM SOURCE IPV4 RANGES COLOQUE O IP **0.0.0.0/0**;
- Habilite o protocolo TCP utilizando a porta 80, conforme solicitado;
- CLIQUE EM CREATE.

- AGORA VA NA VM **JUICE-SHOP** E ADICIONE A REGRA CRIADA À ELA EM:  **COMPUTE ENGINE > VM MACHINE**
- Verifique a tarefa.

## Tarefa 5 (Regra 3)

**VPC NETWORK > FIREWALL**
- Create a firewall rule;
- Nome da regra: **regra3** (não há um nome pré-definido pelo laboratório);
- Em **Network** selecione a opção disponível (**ACME-VPC**);
- EM TARGET TAGS É A TAG FORNECIDA PELO LAB CONFORME IMAGEM ABAIXO:

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d3-t5-1.png)

- No menu à esquerda, abra em uma nova guia a opção VPC NETWORKS para copiar o **IP interno** da
VPC solicitada pela tarefa, que contém **MGMT** em seu nome;
- Retorne à criação da regra e inclua o IP copiado em **Source IPV4**, habilitando o protocolo TCP e utilizando a porta 22
- CLIQUE EM CREATE;
- AGORA VÁ NA VM **JUICE-SHOP** E ADICIONE A TAG DA TAREFA À ELA EM NETWORK TAGS;
- Ficarão 2 tags mesmo: uma tag para permitir a conexão entre as máquinas e outra fornecendo permissão;
- Verifique a tarefa.

## Tarefa 6

VÁ EM **COMPUTE ENGINE > VM MACHINE**
- E CLIQUE PARA CONECTAR VIA SSH NA VM BASTION.

![image](https://user-images.githubusercontent.com/105340567/201002010-3d906766-46c3-4e2c-9274-2f41af9217e7.png)

No terminal do SSH execute o comando:

```jsx
gcloud compute ssh juice-shop --internal-ip
```

Com esse comando você acessa a máquina **juice-shop**.

- Conceda qualquer permissão solicitada teclando "Y" e enter;
- Pressione enter 2 vezes quando solicitada uma senha, deixando-a vazia;
- Verifique a tarefa.