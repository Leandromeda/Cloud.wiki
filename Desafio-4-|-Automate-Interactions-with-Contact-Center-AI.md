Link da Quest:

[[Automate Interactions with Contact Center AI | Google Cloud Skills Boost](https://www.cloudskillsboost.google/quests/127)](https://www.cloudskillsboost.google/quests/127)

### Execute o código abaixo para clonar o repositório do GITHUB

```jsx
git clone https://github.com/GoogleCloudPlatform/dataflow-contact-center-speech-analysis.git
```

E ja abra o repositório em uma janela do navegador pois você vai precisar acessar durante o laboratório.

```html
**https://github.com/GoogleCloudPlatform/dataflow-contact-center-speech-analysis.git**
```

****Tarefa 1: crie um bucket do Cloud Storage****

Crie um bucket regional do Cloud Storage `Nome indicado no seu lab` em `Região indicada no seu lab.`

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fa2b87d2-c072-48e1-a289-b848f0a8931c/Untitled.png)

### ****Tarefa 2: crie uma função do Cloud****

### Vá em Cloud Function e cria uma função

### O nome é o indicado no seu lab

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/02201f1d-c370-42d7-a1bd-04e8bbb68fd5/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/84f60a08-b2f8-4b19-b8c1-664ce3af6379/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e890a822-ec78-4453-8d08-b27207f975b6/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b8025322-f8b7-4552-8d0b-6938c9152170/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/90c17c66-77d1-4ec2-9731-829791ae39cf/Untitled.png)

### ****Tarefa 3: crie um conjunto de dados do BigQuery****

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/71ce1ffe-e071-4dc3-a73b-8dc1e926d13a/Untitled.png)

### Crie um dataset com o nome indicado no seu lab

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/03b1e63b-aa6f-4878-8cf7-14a5402f2823/Untitled.png)

### ****Tarefa 4: crie um tópico do Cloud Pub/Sub
Use o nome sugerido no seu lab****

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f507ee9c-25a0-4325-bf46-8a60eb1e467e/Untitled.png)

### ****Tarefa 5: crie um bucket do Cloud Storage para preparo do conteúdo****

### Nessa etapa vc vai criar o bucket com o nome sugerido e criar uma pasta com o nome sugerido também (DFaudio-**)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/db69c1ed-7f0d-41a6-a69f-cc7aae52dbdb/Untitled.png)

### ****Tarefa 6: implante um pipeline do Cloud Dataflow****

### No shell execute o código abaixo.

```jsx
cd dataflow-contact-center-speech-analysis/saf-longrun-job-dataflow
```

### Execute o código abaixo linha a linha:

```jsx
python -m virtualenv env -p python3
source env/bin/activate
pip install apache-beam[gcp]
pip install dateparser
```

### Agora as próximas linhas:

### **Muito importante executar o código com as variáveis abaixo:**

### **DICA: No Bucket Name coloque o nome do seu primeiro bucket criado não do segundo**

```jsx
export PROJECT_ID=[INSIRA SEU PROJECT ID]
export TOPIC_NAME=(SEU TOPIC NAME PUB/SUB)
export BUCKET_NAME=(SEU PRIMEIRO BUCKET CRIADO)
export DATASET_NAME=(SEU DATASET BIGQUERY)
export TABLE_NAME=transcript
export REGION_NAME=(SUA REGIÃO SUGERIDA NO LAB)
```

### No Próximo código só copie e cole

```jsx
python3 saflongrunjobdataflow.py --project=$PROJECT_ID --input_topic=projects/$PROJECT_ID/topics/$TOPIC_NAME --runner=DataflowRunner --region=$REGION_NAME --temp_location=gs://$BUCKET_NAME/tmp --output_bigquery=$DATASET_NAME.$TABLE_NAME --requirements_file="requirements.txt"

```

### Quando o código acima finalizar tem um link que você vai clicar e verificar se o JobFlow está RUNNING do lado direito se estiver FALSE, você deve executar novamente o código python acima.

Erro de exemplo:

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7d1d6c4c-e620-4cc3-aa5b-31a04479092c/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5b257e75-60b0-4dbb-8c2d-7719e8c24538/Untitled.png)

Exemplo correto:

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d46257af-f4e1-4f03-92f1-d6bfbf75a8d3/Untitled.png)

### ****Tarefa 7: faça upload dos arquivos de áudio de amostra para processamento****

### Execute os códigos para upar os arquivos de audio no seu bucket .

### Nesses códigos abaixo não precisa mudar pois já estão puxando as váriaveis que você executou la em cima.

### Só copie e cole se você realmente executou as váriaveis la de cima colocando os dados do seu lab.

```jsx
gsutil -h x-goog-meta-callid:1234567 -h x-goog-meta-stereo:false -h x-goog-meta-pubsubtopicname:$TOPIC_NAME -h x-goog-meta-year:2019 -h x-goog-meta-month:11 -h x-goog-meta-day:06 -h x-goog-meta-starttime:1116 cp gs://qwiklabs-bucket-gsp311/speech_commercial_mono.flac gs://$BUCKET_NAME
```

```jsx
gsutil -h x-goog-meta-callid:1234567 -h x-goog-meta-stereo:true -h x-goog-meta-pubsubtopicname:$TOPIC_NAME -h x-goog-meta-year:2019 -h x-goog-meta-month:11 -h x-goog-meta-day:06 -h x-goog-meta-starttime:1116 cp gs://qwiklabs-bucket-gsp311/speech_commercial_stereo.wav gs://$BUCKET_NAME
```

Aguarde um tempo para fazer o check dessa tarefa, normalmente demora um tempo mesmo. 

### ****Tarefa 8: execute um job de Prevenção contra perda de dados****

Entre no BigQuery > saf_*** > transcript e clique nos 3 pontinhos e clique em Query

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2142524c-e517-44a6-ada4-3711e3bce9cc/Untitled.png)

Clique em More > Query Setting e vai abrir o conteúdo da imagem abaixo.

Selecione a opção **Set a destination table for query results**

Em Dataset digite o nome do seu dataset criado e selecione o endereço completo 

Em Table Id coloque o nome que quiser no meu caso só coloquei cópia e clique em **SAVE.**

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8166ae96-5f7d-426f-8276-6c258c922de3/Untitled.png)

Agora coloque um ***** entre o SELECT FROM e apague o LIMIT 1000

Clique em **RUN** 🏃🏻‍♂️

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/c2b4a332-7fa0-44dc-a2b5-da134a8cd332/Untitled.png)

Quando finalizar ele vai criar a tabela ao lado com o nome que você inseriu.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d78b24f7-7790-4704-94ac-e349b9c88dda/Untitled.png)

Selecione a tabela que acabou de criar e vá em EXPORT > Scan with DLP

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/128329d6-9ed9-4c6c-8e34-cf6661cde9c8/Untitled.png)

s

CLIQUE EM LEAVE NA TELA QUE APARECER

Preencha o Job ID colocando um nome de sua preferência

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d33ceb9e-2ffe-4f0c-8053-59be054621a9/Untitled.png)

Clique em Create e na tela que aparecer em CONFIRM CREATE

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/3b3dcc11-2031-4b77-9113-733ce0852cba/Untitled.png)

Nesse ponto ele demora um pouco para terminar

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5af314a6-8764-4d0a-858b-0ba5e2a16067/Untitled.png)

Quando terminar e ficar DONE espere uns 3 minutos para dar o check