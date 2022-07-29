Link da Quest:

[https://www.cloudskillsboost.google/quests/126)](https://www.cloudskillsboost.google/quests/126)

## Crie um Bucket

- Crie um Bucket com o seu Project ID do quicklabs, na região central (Iowa)
- Depois vá em notebooks (ai platform > view notebooks instances)
    
![image](https://user-images.githubusercontent.com/105340567/181776203-eebe2fe5-85ef-49a7-b39a-b8b5e4f28565.png)
    
- Crie um novo notebook, com as especificações descritas em seu desafio
- Após a criação, abra seu **JupterLab**
- Verifique seu progresso.
    
## ****Faça o download do Challenge Notebook****

- Em seu JupterLab, abra o terminal e clone o repositório:
    
    ```jsx
    git clone https://github.com/GoogleCloudPlatform/training-data-analyst
    ```
    
- Acesse a pasta **training-data-analyst-/quests/dei**
- Abra o arquivo do notebook **what-if-tool-challenge.ipynb**
- Rode os blocos de códigos até a etapa "**Create and train your TensorFlow models**"
- Verifique seu progresso.
    

## ****Crie e treine seus modelos****

- Abaixo dos comentários iniciados por **#**, adicione o código do treino a seguir:
    
    ```python
    model = Sequential()
    model.add(layers.Dense(200, input_shape=(input_size,), activation='relu'))
    model.add(layers.Dense(50, activation='relu'))
    model.add(layers.Dense(20, activation='relu'))
    model.add(layers.Dense(1, activation='sigmoid'))
    model.compile(loss='mean_squared_error', optimizer='adam', metrics=['accuracy'])
    model.fit(train_data, train_labels, epochs=10, batch_size=2048, validation_split=0.1)
    ```
    
- Seu bloco de código deverá ficar assim:
    
![image](https://user-images.githubusercontent.com/105340567/181776537-d2837a38-bea2-4b96-bbc3-d222550953e3.png)
    

- Execute o código até a etapa onde ele pede o segundo modelo (**Train your second model on the limited dataset**)    
- Novamente, abaixo dos comentários iniciados por **#**, adicione o código do treino a seguir:
    
    ```python
    limited_model = Sequential()
    limited_model.add(layers.Dense(200, input_shape=(input_size,), activation='relu'))
    limited_model.add(layers.Dense(50, activation='relu'))
    limited_model.add(layers.Dense(20, activation='relu'))
    limited_model.add(layers.Dense(1, activation='sigmoid'))
    limited_model.compile(loss='mean_squared_error', optimizer='adam', metrics=['accuracy'])
    limited_model.fit(limited_train_data, limited_train_labels, epochs=10, batch_size=2048, validation_split=0.1)
    ```    
- Execute os blocos até a etapa "**Deploy your models to the API Platform**", substitua as informações do seu ID de Projeto (**GCP_PROJECT**) e bucket (**MODEL_BUCKET**) com as informações do seu laboratório;
    
- Execute os comandos e, quando chegar na etapa "**Using the What-if Tool to interpret your model**" complete com o código a seguir logo após o comentário **##Add WitConfigBuilder code here**:
    
    ```python
    config_builder = (WitConfigBuilder(
        examples_for_wit[:num_datapoints],feature_names=column_names)
        .set_custom_predict_fn(limited_custom_predict)
        .set_target_feature('loan_granted')
        .set_label_vocab(['denied', 'accepted'])
        .set_compare_custom_predict_fn(custom_predict)
        .set_model_name('limited')
        .set_compare_model_name('complete'))
    WitWidget(config_builder, height=800)
    ```
    
- Ficando:
    
![image](https://user-images.githubusercontent.com/105340567/181776672-5d781c3a-5013-46e0-8996-d49d52da83aa.png)

- Não execute ainda, mantenha a página aberta e siga as próximas etapas;
- Verifique seu progresso.
    

## ****Implante os modelos na AI Platform****

- Vá em Models:
    
![image](https://user-images.githubusercontent.com/105340567/181776755-1aec2503-b582-47b4-bfa9-3ac134732377.png)

- Depois crie um novo modelo:
    
![image](https://user-images.githubusercontent.com/105340567/181776802-829d6440-adea-4c23-a215-946c12f36a2d.png)

- Em Model Name, coloque o nome que está pedindo no seu lab:
    
![image](https://user-images.githubusercontent.com/105340567/181776887-92a787b1-4ab3-4869-b9ac-fb3918c98884.png)

    - Aqui:
    
![image](https://user-images.githubusercontent.com/105340567/181776923-465372c8-bd0e-4964-8dd4-b9e67e044d0e.png)
 
- Cole o nome do modelo e vá em **CREATE**

- Depois de criado, clique no nome do modelo e vá em **NEW VERSION**
    
![image](https://user-images.githubusercontent.com/105340567/181777026-aa78277e-ff4e-4803-a14f-87acb931184a.png)

- Coloque as informações solicitadas no seu lab:
    
![image](https://user-images.githubusercontent.com/105340567/181777114-07130ee9-d3f2-4aa2-9d92-8cfe4954a047.png)

![image](https://user-images.githubusercontent.com/105340567/181777140-fd325f3b-3710-49f3-ad1d-c897a7ae96c1.png)

- Aguarde o término da criação;
- Enquanto isso, duplique a guia atual e repita o processo de criação do modelo para criar o **modelo Limited** de seu laboratório;
- Após os 2 modelos estarem criados, com suas respectivas versões, execute o último bloco de código do Jupter Lab e finalize o laboratório.
    
![image](https://user-images.githubusercontent.com/105340567/181777316-528fb6d9-3417-4136-8872-e671cab6e51f.png)