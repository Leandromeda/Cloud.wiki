Link da Quest: [https://www.cloudskillsboost.google/quests/117](https://www.cloudskillsboost.google/quests/117)

Link do desafio final: [https://www.cloudskillsboost.google/focuses/11044?parent=catalog](https://www.cloudskillsboost.google/focuses/11044?parent=catalog&utm_source=qwiklabs&utm_campaign=skillbadge&utm_medium=lp)

# Tarefa 1: execute um job simples com o Dataflow

Você usou o Dataflow na Quest para carregar dados do Pub/Sub no BigQuery. Agora use o modelo de lote do Dataflow **Arquivos de texto do Cloud Storage para o BigQuery**, que está em "Processar dados em massa (lote)", para transferir dados de um bucket do Cloud Storage (`gs://cloud-training/gsp323/lab.csv`). Veja na tabela a seguir os valores necessários para configurar corretamente o job do Dataflow.

Você precisará certificar-se que:

- criou um conjunto de dados do BigQuery com o nome `lab_817` ;
- criou um bucket do Cloud Storage com o nome `d026608a-fa66-42f2-8d14-dff792bbbb33` .

1.1 - Criar um dataset no **BigQuery** (pesquise na barra de busca):

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t1-4.png)

1.2 - Insira o **Dataset_ID** e a **região** indicados no laboratório. Clicar em **Create Dataset**.

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t1-5.png)

1.3 - Criar um bucket no Cloud Storage com o nome fornecido e na região especificada

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t1-1.png)

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t1-2.png)

1.4 - Certificar-se que o bucket é público para não ter problemas com acesso. Clicar em Create no final da configuração

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t1-3.png)

1.5 - Criar um Job no Dataflow com os dados fornecidos. Clicar em Create

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t1-6.png)

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t1-7.png)

1.6 - Em dataflow template escolher “**Text Files on Cloud Storage to BigQuery**” (batch) e preencher com dos dados forncecidos.

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t1-8.png)

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t1-9.png)

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t1-10.png)

1.7 - Clicar em Run Job e aguardar o término para validar a atividade

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t1-11.png)  ![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t1-12.png)

1.8 - Verifique a tarefa:

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t1-13.png)

# Tarefa 2: execute um job simples com o Dataproc

Você já usou o Dataproc na Quest e agora executará um job do Spark com ele.

Antes disso, faça login em um dos nós do cluster e copie o arquivo /data.txt no hdfs. Use o comando `hdfs dfs -cp gs://cloud-training/gsp323/data.txt /data.txt`.

Use os valores abaixo para executar um job do Dataproc.

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t2-1.png)

2.1 - Crie um cluster na Compute Engine para o Dataproc. Para isso, pesquise por Dataproc na barra de pesquisa. Ao criar o cluster em _Create Cluster_, selecione a opção demonstrada na imagem abaixo e clique em _Create_.

![image](https://user-images.githubusercontent.com/105340567/187313171-eaf3ed7a-e527-4cc6-ae28-1de11264ae5f.png)

2.2 - Definir a região para a mesma fornecida no início. Não mexer no restante da configuração. Clicar em Create ao final e aguardar a criação e alocação das VM’s.

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t2-3.png)

![image](https://user-images.githubusercontent.com/105340567/203209832-06a0f8e0-cb7c-4277-8aa2-a19232174b2d.png)

Observe o cluster criado com sucesso:

![image](https://user-images.githubusercontent.com/105340567/203210994-da5d0d7a-c926-4a05-9b6f-d377da68209a.png)

Observe os nós dos cluster em VM Instances:

![image](https://user-images.githubusercontent.com/105340567/203210346-53dbbeb4-e4e4-4717-bfda-f1a7985936f2.png)

2.3 - Acesse o SSH de um dos nós do cluster:

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t2-7.png)

2.4 - Utilize o comando a seguir para copiar o arquivo **data.txt** para a VM:

```jsx
hdfs dfs -cp gs://cloud-training/gsp323/data.txt /data.txt
```

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t2-9.png)

2.5 - Voltar no Dataproc, clicar no cluster criado anteriormente. Clicar em Submit Job.

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t2-10.png)

2.6 - Preencher com os dados fornecidos para gerar o job. Clicar em Submit ao final.

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t2-11.png)  ![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t2-12.png)

2.7 - Aguardar o job terminar para fazer a verificação da atividade

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t2-13.png)

# Tarefa 3: execute um job simples com o Dataprep

Você já importou arquivos de dados com o Dataprep e os transformou para gerar visualizações. Agora use o Dataprep para importar um arquivo CSV (descrito abaixo) com os dados de execução do laboratório.

Estrutura do arquivo `gs://cloud-training/gsp323/runs.csv`:

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t3-1.png)

3.1 - Abrir o Dataprep e clicar em Import from Cloud Storage

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t3-2.png)

3.2 Clicar em Cloud Storage para selecionar o bucket

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t3-3.png)

3.4 - Pesquisar pelo bucket fornecido e cliclar em Go

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t3-4.png)

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t3-5.png)

3.5 - Clique 2x em Recipe para preparar os dados conforme pedido. 

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t3-6.png)

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t3-7.png)

3.6 - Clicar na coluna 10 e no painel direito clicar com o botão direito do mouse na classificação FAILURE e escolher a opção “Delete rows with selected values”

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t3-8.png)

3.7 - Clicar com o botão direito na coluna 9 e navegar até o item “Filter rows”>“On comumm values”>”Contains”

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t3-9.png)

3.8 - Na tela a direita colocar o padrão para filtragem conforme dado na atividade e clicar em Add para remover todos os registros que atendem a esse filtro.

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t3-10.png)

3.9 - Localize e clique na lupa do **Search Transformations** para renomear as colunas da tabela conforme solicitado:

![image](https://user-images.githubusercontent.com/105340567/203135337-2b474ddc-da71-4363-9312-cf88a07e431f.png)

```jsx
rename type: manual mapping: [column2,'runid'], [column3,'userid'],
[column4,'labid'], [column5,'lab_title'], [column6,'start'], 
[column7,'end'],  [column8,'time'], [column9,'score'], [column10,'state']
```

3.10 - No final, no painel a direita mostra todos os passos feitos até agora

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t3-12.png)

3.11 - Clicar em Run para rodar o job

![image](https://user-images.githubusercontent.com/105340567/203216275-e0027c52-c5c4-4e2c-8bf8-ddecf292f98f.png)

3.12 - Clicar em **Run** novamente, no canto inferior direito (mantenha as configurações padrões):

![image](https://user-images.githubusercontent.com/105340567/203211227-a2ccf1d7-3278-49c1-b3d0-ef28cfef7a89.png)

3.13 - Aguardar o job finalizar para verificar a atividade:

![image](https://user-images.githubusercontent.com/105340567/203211557-307d86fa-45a0-4d28-8518-873511a82977.png)

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t3-16.png)

3.13 - Verifique a tarefa:

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t3-17.png)

# Tarefa 4: IA

Conclua uma das tarefas a seguir.

- Use a API Cloud Speech do Google para analisar o arquivo de áudio `gs://cloud-training/gsp323/task4.flac`. Depois de analisar o arquivo, faça upload do relatório para `gs://qwiklabs-gcp-01-47effadfda7c-marking/task4-gcs-571.result` .

4.1 - Criar uma chave API para usar na chamada do Cloud Speech: **APIs & Services > Credentials > Create Credentials > API Key**.

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t4-2.png)

4.2 - Copiar a chave criada:

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t4-3.png)

4.3 - Acessar via SSH a VM provisionada pelo laboratório (**lab-vm**-algumacoisa):

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t4-4.png)

4.4 - Exportar a chave de API copiada anteriormente para uma variável de ambiente, conforme abaixo:

```jsx
export API_KEY=**MINHA_CHAVE_DE_API_CRIADA**
```

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t4-6.png)

4.5 - Na linha de comando do SSH, crie um arquivo `request.json` e abra usando o editor **nano** para criarmos a solicitação à API Cloud Speech.

```jsx
touch request.json
```

```jsx
sudo nano request.json
```

4.6 - Colar o seguinte conteúdo no arquivo **request.json**. Para salvar o arquivo aperte CTRL+O >ENTER e para fechar aperte CTRL+X:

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
Ficando assim:

![image](https://user-images.githubusercontent.com/105340567/203212142-9c80802f-ceb4-4a39-8560-5a569b0b0336.png)

4.7 - Faça a chamada da API com o seguinte comando no shell do linux.

```jsx
curl -s -X POST -H "Content-Type: application/json" --data-binary @request.json \
"https://speech.googleapis.com/v1/speech:recognize?key=${API_KEY}"
```

4.8 - Deve aparecer o seguinte retorno:

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t4-8.png)

4.9 Execute o comando novamente, agora salvando o conteúdo no arquivo result.json

```jsx
curl -s -X POST -H "Content-Type: application/json" --data-binary @request.json \
"https://speech.googleapis.com/v1/speech:recognize?key=${API_KEY}" > result.json
```

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t4-9.png)

4.10 - Para copiar o conteúdo do arquivo json para o bucket será necessário configurar o IAM & Admin, localize o e-mail que contém **compute@developer** e edite-o clicando no lápis ao final dele.

![image](https://user-images.githubusercontent.com/105340567/203216590-b207c6a7-1c42-4816-9817-dfa39c1349f2.png)

4.11 - Utilize o filtro para localizar o papel **Storage Admin**; selecione e salve.

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t4-11.png)

4.12 - Agora copie o conteúdo de result.json para o bucket fornecido pela atividade, no meu caso foi: **gs://qwiklabs-gcp-01-47effadfda7c-marking/task4-gcs-571.result,** troque para o destacado em amarelo do seu laboratório e execute no SSH da VM.

```jsx
gsutil cp result.json **gs://qwiklabs-gcp-01-47effadfda7c-marking/task4-gcs-571.result**
```

![Untitled](https://github.com/Leandromeda/Cloud/blob/GCP-Foundations/images/d4-t4-12.png)

4.13 - Verifique a atividade.

![image](https://user-images.githubusercontent.com/105340567/203209533-95f8a507-3c79-4a32-bbeb-cff225f03309.png)