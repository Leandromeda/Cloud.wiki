Roteiro criado por: **Roberto de Souza e Lucas Salomão**

Testado em sala de aula

Link da Quest: [https://www.cloudskillsboost.google/quests/117](https://www.cloudskillsboost.google/quests/117)

Link do desafio final: [https://www.cloudskillsboost.google/focuses/11044?parent=catalog](https://www.cloudskillsboost.google/focuses/11044?parent=catalog&utm_source=qwiklabs&utm_campaign=skillbadge&utm_medium=lp)

# Tarefa 1: execute um job simples com o Dataflow

Você usou o Dataflow na Quest para carregar dados do Pub/Sub no BigQuery. Agora use o modelo de lote do Dataflow **Arquivos de texto do Cloud Storage para o BigQuery**, que está em "Processar dados em massa (lote)", para transferir dados de um bucket do Cloud Storage (`gs://cloud-training/gsp323/lab.csv`). Veja na tabela a seguir os valores necessários para configurar corretamente o job do Dataflow.

Você precisará certificar-se que:

- criou um conjunto de dados do BigQuery com o nome `lab_817` ;
- criou um bucket do Cloud Storage com o nome `d026608a-fa66-42f2-8d14-dff792bbbb33` .

1 - Criar um bucket no Cloud Storage com o nome fornecido e na região especificada

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/23786ac6-fc12-4b3c-8dbc-e1b9a2f1c2a1/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/22515545-eb4b-42d1-8029-bfdce53b1b50/Untitled.png)

1.1 - Certificar-se que o bucket é público para não ter problemas com acesso. Clicar em Create no final da configuração

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/28497855-c59b-4c9e-8695-cd625361f966/Untitled.png)

2 - Criar um dataset no BigQuery

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e4416b33-b9e3-405f-a9d6-6f20ff92c467/Untitled.png)

2.1 - Colocar o Dataset_ID e a região fornecida. Clicar em Create Dataset

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b84cc0e4-74e1-4efa-91ad-eb542db58e37/Untitled.png)

3 - Criar um Job no Dataflow com os dados fornecidos. Clicar em Create

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c685a4cf-9529-47e7-ab3d-293b5532d70e/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2063b5f8-2538-48c1-8b28-3c7c3112bed0/Untitled.png)

3.1 - Em dataflow template escolher “**Text Files on Cloud Storage to BigQuery**” (batch) e preencher com dos dados forncecidos.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/228d850d-8d03-46df-b0a4-4d6204808c25/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b80c202e-98d3-4db9-9c9b-7299b5b002fc/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/706e2994-24f8-4b8a-8953-571d69e0b132/Untitled.png)

3.2 - Clicar em Run Job e aguardar o término para validar a atividade

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/840901ac-4034-4085-8e49-0fec8cff8838/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a180ccae-2eab-40fb-970a-78c98b5c5f64/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/abb3e5e0-b5a3-44f7-86ed-634f200afd68/Untitled.png)

# Tarefa 2: execute um job simples com o Dataproc

Você já usou o Dataproc na Quest e agora executará um job do Spark com ele.

Antes disso, faça login em um dos nós do cluster e copie o arquivo /data.txt no hdfs. Use o comando `hdfs dfs -cp gs://cloud-training/gsp323/data.txt /data.txt`.

Use os valores abaixo para executar um job do Dataproc.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/af5a3ca5-15d2-4c51-b3d1-0faf3f706c7c/Untitled.png)

1 - Criar um cluster para o Dataproc. Clicar em Create Cluster.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5b489877-5974-4e1b-a815-2d443cdb2fe7/Untitled.png)

1.1 - Definir a região para a mesma fornecida no início. Não mexer no restante da configuração. Clicar em Create ao final e aguardar a criação e alocação das VM’s.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/32709c20-c65a-4fcc-adca-c80a052ba6ec/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3e9ddf4d-5548-45dd-9bf9-b78e31c74ae8/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bccbbccc-6195-42a8-a77b-b0cfa5756873/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/51af34da-07e7-405a-912e-3030ce039277/Untitled.png)

2 - Fazer login SSH em um dos nós do cluster.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/072eb3bc-84ad-4fd5-8318-0cee24679cac/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e4eb315b-8404-470a-a8a2-f0ae383db509/Untitled.png)

2.1 - Copiar o arquivo data.txt para a VM

‘

```jsx
hdfs dfs -cp gs://cloud-training/gsp323/data.txt /data.txt
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/63e354db-b5d5-41be-a0d5-597a2b473490/Untitled.png)

3 - Voltar no Dataproc, clicar no cluster criado anteriormente. Clicar em Submit Job

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/531cb351-2895-4455-8efd-1755b41d8954/Untitled.png)

3.1 - Preencher com os dados fornecidos para gerar o job. Clicar em Submit ao final.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4027b26f-39ad-4114-bae8-271bc2a09f79/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0f2e4294-ef82-41fb-b3ab-3e48ccbe5794/Untitled.png)

3.2 - Aguardar o job terminar para fazer a verificação da atividade

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4784f7cc-6b38-4d08-be31-75e3322a7ab7/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/275af2c1-d75f-42f1-b49b-cb3d1d66712c/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1d5cd89a-511e-4d2e-af49-fce828db70ac/Untitled.png)

# Tarefa 3: execute um job simples com o Dataprep

Você já importou arquivos de dados com o Dataprep e os transformou para gerar visualizações. Agora use o Dataprep para importar um arquivo CSV (descrito abaixo) com os dados de execução do laboratório.

Estrutura do arquivo `gs://cloud-training/gsp323/runs.csv`:

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/24203107-31a6-48ba-a9b8-d4035a275e17/Untitled.png)

1 - Abrir o Dataprep e clicar em Import from Cloud Storage

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/82e169af-912f-48b2-bb4d-152c3ea43895/Untitled.png)

1.1 Clicar em Cloud Storage para selecionar o bucket

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/de016898-a695-4a59-a90d-6255afa73fb9/Untitled.png)

1.2 - Pesquisar pelo bucket fornecido e cliclar em Go

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/be695da3-11ee-4b08-b1ca-9f63ad2a4ff7/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f95a7f00-2e6d-4337-8882-87692e59c4ec/Untitled.png)

2 - Clique 2x em Recipe para preparar os dados conforme pedido. 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ad7f3a40-f01e-4613-9ed0-d4b98ee3c53d/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/eda35fa3-6a5a-4ac7-9fbb-8898a27b3eb6/Untitled.png)

2.1 - Clicar na coluna 10 e no painel direito clicar com o botão direito do mouse na classificação FAILURE e escolher a opção “Delete rows with selected values”

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2e31a4e7-cc97-479d-bdd5-d71c66f767ec/Untitled.png)

2.3 - Clicar com o botão direito na coluna 9 e navegar até o item “Filter rows”>“On comumm values”>”Contains”

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f1b9811b-d768-4052-9fea-3ceaee203c70/Untitled.png)

2.4 - Na tela a direita colocar o padrão para filtragem conforme dado na atividade e clicar em Add para remover todos os registros que atendem a esse filtro.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/70aeaf80-53da-4dab-9adf-83b98783882d/Untitled.png)

3 - Clicar com o botão direito em cada coluna, escolher a opção “Rename” e no painel à direita renomear de acordo com o dado abaixo

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fe0089cb-3b2c-4603-8cc0-1b5a8c4a9d7f/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c2c0176a-374c-4693-af07-a9899c1fc51f/Untitled.png)

3.1 - No final, no painel a direita mostra todos os passos feitos até agora

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e14dcb7b-942f-4966-aceb-608256bee465/Untitled.png)

3.2 - Clicar em Run para rodar o job

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c33a452c-4cc9-4ad6-9589-630e28f6bdf7/Untitled.png)

3.3 - Clicar em Run novamente, no canto inferior direito

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/212ba570-1f34-40aa-837c-054383bd143d/Untitled.png)

3.4 - Aguardar o job finalizar para verificar a atividade

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b91c9262-47c7-4364-8d6d-0ee6cd9f4609/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a51350b4-ae51-4840-b267-8e6510b7220b/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9c6418f5-07fb-43bc-ac08-deca470336cf/Untitled.png)

# Tarefa 4: IA

Conclua uma das tarefas a seguir.

- Use a API Cloud Speech do Google para analisar o arquivo de áudio `gs://cloud-training/gsp323/task4.flac`. Depois de analisar o arquivo, faça upload do relatório para `gs://qwiklabs-gcp-01-47effadfda7c-marking/task4-gcs-571.result` .

1 - Criar uma chave de API para usar na chamada do Cloud Speech. Clicar em Credentials

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/af68042d-b906-4e46-9c87-fdb0fa2bcc0b/Untitled.png)

1.1 - Clicar em Create Credentials e escolher a opção API Key.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9fe626cd-4dfe-439e-a634-d3856ce5bfbf/Untitled.png)

1.2 - Copiar a chave criada

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/74239ca1-bd19-472b-b53b-ea01e23b4f57/Untitled.png)

2 - Fazer login SSH na máquina provisionada pela atividade

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/abc84494-2b13-484a-901b-927965e09110/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f69f11ff-1c30-4ade-9831-2580054c6019/Untitled.png)

2.1 - Exportar a chave de API copiada anteriormente para uma variável de ambiente, conforme abaixo

‘

```jsx
export API_KEY=**MINHA_CHAVE_DE_API_CRIADA**
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/481a62db-7ec5-47af-a559-4f4a82f548c6/Untitled.png)

2.2 - Crie um arquivo `request.json`na linha de comando SSH. Ele será usado para criar sua solicitação à API Speech.

```jsx
touch request.json
```

2.3 - Abrir o arquivo usando o nano conforme o comando abaixo

```jsx
sudo nano request.json
```

2.4 - Colar o seguinte conteúdo no arquivo request.json. Para salvar o arquivo aperte CTRL+O >ENTER e para fechar aperte CTRL+X

```jsx
{
  "config": {
      "encoding":"FLAC",
      "languageCode": "en-US"
  },
  "audio": {
      "uri":"gs://cloud-training/gsp323/task4.flac"
  }
}
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3454cddc-8eb1-40f2-9176-60e3ac67f021/Untitled.png)

3 - Faça a chamada da API com o seguinte comando no shell do linux.

```jsx
curl -s -X POST -H "Content-Type: application/json" --data-binary @request.json \
"https://speech.googleapis.com/v1/speech:recognize?key=${API_KEY}"
```

3.1 - Deve aparecer o seguinte retorno

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d3954774-8c4b-452c-acda-66dd8ca45dc9/Untitled.png)

3.2 Execute o comando novamente, agora salvando o conteúdo no arquivo result.json

```jsx
curl -s -X POST -H "Content-Type: application/json" --data-binary @request.json \
"https://speech.googleapis.com/v1/speech:recognize?key=${API_KEY}" > result.json
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/0afcc666-8daa-4d18-810b-4b37bd9556e0/Untitled.png)

4 - Para copiar o conteúdo do arquivo json para o bucket será necessário adicionar uma role na VM. Vá para o IAM & Admin.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e08ef003-2b01-4ced-8226-6bd8561ffae8/Untitled.png)

4.1 - Em Compute Engine, clique no lápis a direita para editar e adicionar uma role para o Storage Admin. Após isso clique em Save.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c5d2cc7b-1933-4056-bb29-633a8d20fd88/Untitled.png)

5 - Agora copie o conteúdo de result.json para o bucket fornecido pela atividade, no meu caso foi: **gs://qwiklabs-gcp-01-47effadfda7c-marking/task4-gcs-571.result,** troque para o seu, ****e execute no shell da VM.

```jsx
gsutil cp result.json **gs://qwiklabs-gcp-01-47effadfda7c-marking/task4-gcs-571.result**
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6d082f43-b075-4b87-9740-97054f15cdd2/Untitled.png)

6 - Verifique a atividade

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/cb34eebf-cca9-4023-b74c-c9fbfc1483b1/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b9efc636-57c9-4695-81a5-0bda72ed46d4/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/def8150f-8f66-4f1e-a065-80204a1963d7/Untitled.png)