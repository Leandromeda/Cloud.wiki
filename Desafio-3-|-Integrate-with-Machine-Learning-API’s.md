Roteiro criado por: **Cainã** e **Marcos Vinícius**

Testado em sala de aula 

Link da Quest:

[[Integrate with Machine Learning APIs | Google Cloud Skills Boost](https://www.cloudskillsboost.google/quests/136)](https://www.cloudskillsboost.google/quests/136)

**IMPORTANTE**: Os testes não funcionaram quando o idioma de tradução do lab cai em **Francês**, os testes foram concluídos com sucesso apenas nos idiomas **Inglês** e **Japonês**

## Tarefa 1: ****configure uma conta de serviço para acessar as APIs de machine learning, o BigQuery e o Cloud Storage****

1. Crie uma conta de serviço que atribua as credenciais para o script:

```powershell
gcloud config set project [ID DO SEU PROJETO]
```

```powershell
export SANAME=challenge
```

```powershell
gcloud iam service-accounts create $SANAME
```

1. Após criar a conta, vincule a ela os papéis `BigQuery Role` e `Cloud Storage Role` , não esqueça de trocar as variáveis em roxo.

```powershell
gcloud projects add-iam-policy-binding $DEVSHELL_PROJECT_ID \
	--member=serviceAccount:$SANAME@$DEVSHELL_PROJECT_ID.iam.gserviceaccount.com \
	--role=**[BigQuery Role SUGERIDO]**
```

```powershell
gcloud projects add-iam-policy-binding $DEVSHELL_PROJECT_ID \
	--member=serviceAccount:$SANAME@$DEVSHELL_PROJECT_ID.iam.gserviceaccount.com \
	--role=**[Cloud Storage Role SUGERIDO]**
```

Obs.: Não esquecer o espaço e ponto no final do próximo comando!

```powershell
gsutil cp gs://$DEVSHELL_PROJECT_ID/analyze-images-v2.py .
```

## ****Tarefa 2: crie e faça o download de um arquivo de credenciais para sua conta de serviço****

1. Faça o download do arquivo de credenciais do IAM em formato JSON.

```powershell
gcloud iam service-accounts keys create sa-key.json \
	--iam-account $SANAME@$DEVSHELL_PROJECT_ID.iam.gserviceaccount.com
```

1. Configurar a variável de ambiente que fornece o nome do arquivo de credenciais para o script Python.

```powershell
export GOOGLE_APPLICATION_CREDENTIALS=${PWD}/sa-key.json
```

## ****Tarefa 3 e 4: modifique o script Python para extrair texto dos arquivos de imagem e traduzir o texto usando a API Translation****

Abrir o editor do PowerShell (OPEN EDITOR)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dce03a0d-354e-4d60-9578-87a13c9f175c/Untitled.png)

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d5357416-c9ed-4d80-8b5e-59f15fac3d1c/Untitled.png)

Encontrar o arquivo [analyze-images-v2.py](http://analyze-images-v2.py/) no Explorer.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4cee994a-be50-4107-8e0e-9cd40d5ef16d/Untitled.png)

SUBSTITUIR TUDO PELO CÓDIGO ABAIXO:

```python
import os
import sys

# Import Google Cloud Library modules
from google.cloud import storage, bigquery, language, vision, translate_v2

if ('GOOGLE_APPLICATION_CREDENTIALS' in os.environ):
    if (not os.path.exists(os.environ['GOOGLE_APPLICATION_CREDENTIALS'])):
        print ("The GOOGLE_APPLICATION_CREDENTIALS file does not exist.\n")
        exit()
else:
    print ("The GOOGLE_APPLICATION_CREDENTIALS environment variable is not defined.\n")
    exit()

if len(sys.argv)<3:
    print('You must provide parameters for the Google Cloud project ID and Storage bucket')
    print ('python3 '+sys.argv[0]+ '[PROJECT_NAME] [BUCKET_NAME]')
    exit()

project_name = sys.argv[1]
bucket_name = sys.argv[2]

# Set up our GCS, BigQuery, and Natural Language clients
storage_client = storage.Client()
bq_client = bigquery.Client(project=project_name)
nl_client = language.LanguageServiceClient()

# Set up client objects for the vision and translate_v2 API Libraries
vision_client = vision.ImageAnnotatorClient()
translate_client = translate_v2.Client()

# Setup the BigQuery dataset and table objects
dataset_ref = bq_client.dataset('image_classification_dataset')
dataset = bigquery.Dataset(dataset_ref)
table_ref = dataset.table('image_text_detail')
table = bq_client.get_table(table_ref)

# Create an array to store results data to be inserted into the BigQuery table
rows_for_bq = []

# Get a list of the files in the Cloud Storage Bucket
files = storage_client.bucket(bucket_name).list_blobs()
bucket = storage_client.bucket(bucket_name)

print('Processing image files from GCS. This will take a few minutes..')

# Process files from Cloud Storage and save the result to send to BigQuery
for file in files:    
    if file.name.endswith('jpg') or  file.name.endswith('png'):
        file_content = file.download_as_string()
        
        # TBD: Create a Vision API image object called image_object 
        # Ref: https://googleapis.dev/python/vision/latest/gapic/v1/types.html#google.cloud.vision_v1.types.Image
        from google.cloud import vision_v1
        import io
        client = vision.ImageAnnotatorClient()

        # TBD: Detect text in the image and save the response data into an object called response
        # Ref: https://googleapis.dev/python/vision/latest/gapic/v1/api.html#google.cloud.vision_v1.ImageAnnotatorClient.document_text_detection
        image = vision_v1.types.Image(content=file_content)
        response = client.text_detection(image=image)
    
        # Save the text content found by the vision API into a variable called text_data
        text_data = response.text_annotations[0].description

        # Save the text detection response data in <filename>.txt to cloud storage
        file_name = file.name.split('.')[0] + '.txt'
        blob = bucket.blob(file_name)
        # Upload the contents of the text_data string variable to the Cloud Storage file 
        blob.upload_from_string(text_data, content_type='text/plain')

        # Extract the description and locale data from the response file
        # into variables called desc and locale
        # using response object properties e.g. response.text_annotations[0].description
        desc = response.text_annotations[0].description
        locale = response.text_annotations[0].locale
        
        # if the locale is English (en) save the description as the translated_txt
        if locale == '**en**':
            translated_text = desc
        else:
            # TBD: For non EN locales pass the description data to the translation API
            # ref: https://googleapis.dev/python/translation/latest/client.html#google.cloud.translate_v2.client.Client.translate
            # Set the target_language locale to 'en')
            from google.cloud import translate_v2 as translate            
            client = translate.Client()
            translation = translate_client.translate(text_data, target_language='**en**')
            translated_text = translation['translatedText']
        print(translated_text)
        
        # if there is response data save the original text read from the image, 
        # the locale, translated text, and filename
        if len(response.text_annotations) > 0:
            rows_for_bq.append((desc, locale, translated_text, file.name))

print('Writing Vision API image data to BigQuery...')
# Write original text, locale and translated text to BQ
# TBD: When the script is working uncomment the next line to upload results to BigQuery
errors = bq_client.insert_rows(table, rows_for_bq)

assert errors == []
```

ATENÇÃO! Realizar a modificação no local indicado do código acima usando a variável  `Locale` fornecida em seu LAB!

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/80cc7130-181a-4b2b-a604-0ee1740d7f0d/Untitled.png)

Salvar o script: FILE>SAVE ALL

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/58fd76bf-56d4-4487-86b4-1e2c134be1dc/Untitled.png)

Voltar para o terminal do powershell:

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/94b3cd40-093a-4160-b710-e6681c0897dd/Untitled.png)

Executar o script python pelo powershell:

```powershell
python3 analyze-images-v2.py $DEVSHELL_PROJECT_ID $DEVSHELL_PROJECT_ID
```

IMPORTANTE: Caso dê erro no script no editor, troque para o terminal, abra o arquivo com o comando nano e remova os espaços em verde perto da linha 94:

## ****Tarefa 5: identifique o idioma mais usado nas placas do conjunto de dados****

Abrir o BIGQUERY
Navegar até o SEU_PROJETO>IMAGE_CLASSIFICATION_DATASET>IMAGE_TEXT_DETAIL
Abrir uma QUERY em uma nova aba.

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e644230a-61b9-4a55-9e5a-3c304eaac39d/Untitled.png)

Executar a QUERY abaixo (RUN):

```sql
SELECT locale,COUNT(locale) 
as lcount FROM image_classification_dataset.image_text_detail 
GROUP BY locale 
ORDER BY lcount DESC
```

**FIM** 🙂