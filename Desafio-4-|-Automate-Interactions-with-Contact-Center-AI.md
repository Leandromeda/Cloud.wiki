Link da Quest:

[https://www.cloudskillsboost.google/quests/127](https://www.cloudskillsboost.google/quests/127)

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

![image](https://user-images.githubusercontent.com/105340567/181781976-95039b6a-68b1-49a6-af8d-4d24bc94f23e.png)

### ****Tarefa 2: crie uma função do Cloud****

### Vá em Cloud Function e cria uma função

### O nome é o indicado no seu lab

![image](https://user-images.githubusercontent.com/105340567/181782257-8fda15a0-a663-4489-81fe-aaa84585816d.png)

![image](https://user-images.githubusercontent.com/105340567/181782318-92891a3b-4fdb-428b-82e7-a828ec6418b6.png)

![image](https://user-images.githubusercontent.com/105340567/181782348-ecdd2279-2914-4e4e-aa01-d586e8f6c4f1.png)

![image](https://user-images.githubusercontent.com/105340567/181782425-35a4dace-15d6-4037-a279-40b66985624c.png)

### ****Tarefa 3: crie um conjunto de dados do BigQuery****

![image](https://user-images.githubusercontent.com/105340567/181782793-a5a07571-5fc2-41cc-8b94-6b2189d9b4c2.png)

### Crie um dataset com o nome indicado no seu lab

![image](https://user-images.githubusercontent.com/105340567/181782580-396ccaef-3553-497d-a999-0f4fade8542a.png)

### ****Tarefa 4: crie um tópico do Cloud Pub/Sub
Use o nome sugerido no seu lab****

![image](https://user-images.githubusercontent.com/105340567/181782621-7393b310-bc8b-4839-9ab0-a9a9a7253c22.png)

### ****Tarefa 5: crie um bucket do Cloud Storage para preparo do conteúdo****

### Nessa etapa vc vai criar o bucket com o nome sugerido e criar uma pasta com o nome sugerido também (DFaudio-**)

![image](https://user-images.githubusercontent.com/105340567/181783007-6e2cee02-b426-4ca2-85ed-76c3320129cd.png)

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

![image](https://user-images.githubusercontent.com/105340567/181783092-0f88ac80-7356-4247-b3a3-02b4ab57fe9e.png)

![image](https://user-images.githubusercontent.com/105340567/181783127-6c24b700-571a-482d-9145-46fc6deb00a8.png)

Exemplo correto:

![image](https://user-images.githubusercontent.com/105340567/181783164-3c2c90c6-89c2-4e9f-8b01-1ad45b0c4d35.png)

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

![image](https://user-images.githubusercontent.com/105340567/181784806-3deff1c4-61c2-4a81-98b4-0c8a719d1b75.png)

Clique em More > Query Setting e vai abrir o conteúdo da imagem abaixo.

Selecione a opção **Set a destination table for query results**

Em Dataset digite o nome do seu dataset criado e selecione o endereço completo 

Em Table Id coloque o nome que quiser no meu caso só coloquei cópia e clique em **SAVE.**

![image](https://user-images.githubusercontent.com/105340567/181784869-3a296586-0363-42f6-b338-5a1866d25fb7.png)

Agora coloque um ***** entre o SELECT FROM e apague o LIMIT 1000

Clique em **RUN** 🏃🏻‍♂️

![image](https://user-images.githubusercontent.com/105340567/181784926-9c9cfc7a-b513-40d4-b02d-d516d6b81689.png)

Quando finalizar ele vai criar a tabela ao lado com o nome que você inseriu.

![image](https://user-images.githubusercontent.com/105340567/181784981-75303b0c-f568-49cc-a64f-96f36b628e88.png)

Selecione a tabela que acabou de criar e vá em EXPORT > Scan with DLP

![image](https://user-images.githubusercontent.com/105340567/181785181-8f8ec947-ee9b-45f0-9afa-d755895abaf7.png)

CLIQUE EM LEAVE NA TELA QUE APARECER

Preencha o Job ID colocando um nome de sua preferência

![image](https://user-images.githubusercontent.com/105340567/181785272-eec8d871-c642-4757-b9ba-c0730e67a7bd.png)

Clique em Create e na tela que aparecer em CONFIRM CREATE

![image](https://user-images.githubusercontent.com/105340567/181785308-4ab57918-ab20-4ff1-afcb-dc4da95e5814.png)

Nesse ponto ele demora um pouco para terminar

![image](https://user-images.githubusercontent.com/105340567/181785337-f378f16a-ed74-4808-8a5f-750421ad1c28.png)

- Quando a mensagem **DONE** for apresentada, espere cerca de 3 minutos e verifique seu progresso.