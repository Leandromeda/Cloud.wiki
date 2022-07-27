Link da Quest:

[[Explore Machine Learning Models with Explainable AI | Google Cloud Skills Boost](https://www.cloudskillsboost.google/quests/126)](https://www.cloudskillsboost.google/quests/126)

Roteiro criado por: **Luiz Claudio Chiavini** e **Marcos Vinícius de Araújo Souza**

Testado e validado em sala de aula

## Crie um Bucket

- Crie um Bucket com o seu Project ID do quicklabs, na região central (Iowa)
- Depois vá em notebooks (ai platform > view notebooks instances)
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1ecbdba7-602a-4496-8dc5-3b9870ff4bda/Untitled.png)
    
- Crie um novo notebook, com as especificações descritas em seu desafio:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/084a5c02-98ab-4b66-aacf-4d9c4593e2ff/Untitled.png)
    
- Após a criação, abra seu **JupterLab**
- Finalize esta etapa:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bd857532-a2b6-4ee7-8b4b-e32d144659c5/Untitled.png)
    

## ****Faça o download do Challenge Notebook****

- Em seu JupterLab, abra o terminal e clone o repositório:
    
    ```jsx
    git clone https://github.com/GoogleCloudPlatform/training-data-analyst
    ```
    
- Acesse a pasta e arquivo citados:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5dddf5ab-45c4-4bdb-9934-84e619d212ed/Untitled.png)
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e7713eb2-d000-42bf-a523-4597a13562db/Untitled.png)
    
- Rode os blocos de código até esta etapa:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7571a87b-5cf9-4075-bb88-3248bb753af3/Untitled.png)
    
- Verifique seu progresso:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/130894ea-dd92-43a9-bb53-b48a9305f260/Untitled.png)
    

## ****Crie e treine seus modelos****

- Crie o treino abaixo dos comentários em:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/866b12b6-1c95-45a9-8d1e-048cea5db8dd/Untitled.png)
    
- Adicione o seguinte código:
    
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
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/462e6149-855f-4c2e-9f2a-b21a9cf5490a/Untitled.png)
    

- Execute o código até a etapa onde ele pede o segundo modelo:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b0873775-505b-4adb-89f7-a995649f66d0/Untitled.png)
    
- Abaixo dos comentários, coloque o seguinte trecho:
    
    ```python
    limited_model = Sequential()
    limited_model.add(layers.Dense(200, input_shape=(input_size,), activation='relu'))
    limited_model.add(layers.Dense(50, activation='relu'))
    limited_model.add(layers.Dense(20, activation='relu'))
    limited_model.add(layers.Dense(1, activation='sigmoid'))
    limited_model.compile(loss='mean_squared_error', optimizer='adam', metrics=['accuracy'])
    limited_model.fit(limited_train_data, limited_train_labels, epochs=10, batch_size=2048, validation_split=0.1)
    ```
    
- Ficando assim:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/72c2598e-db74-45f4-b850-7584efbcca47/Untitled.png)
    
- Execute os blocos e quando chegar na etapa abaixo, substitua as informações do seu ID de Projeto e Bucket:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/73ee2440-ef7e-4bc2-85bc-8f495ff11bd8/Untitled.png)
    
- Execute os comandos e quando chegar na etapa abaixo complete com o código a seguir:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/27c45cb5-f7d5-425e-8716-2deb4dcf7162/Untitled.png)
    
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
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e2ddaaa2-feae-475d-9b3d-7818f5ae2cea/Untitled.png)
    
- Não execute ainda, mantenha a página aberta e siga as próximas etapas.
- Verifique seu progresso:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/44821da7-d8fe-4b1c-97e1-9898e1a64c3a/Untitled.png)
    

## ****Implante os modelos na AI Platform****

- Vá em Models:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1670fded-6756-42c2-be5a-c68f8632d6a6/Untitled.png)
    
- Depois crie um novo modelo:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6f755a1e-8cdf-4cb7-b528-3ee48431ba27/Untitled.png)
    
- Em Model Name, coloque o nome que está pedindo no seu lab:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4dd0a7f4-6b18-4048-bb05-34a7410ad5e2/Untitled.png)
    
    - Aqui:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a8c7c0bc-7b43-4197-87af-77d53f74450d/Untitled.png)
    
- Cole o nome do modelo e vá em **CREATE**

- Depois de criado, clique no nome do modelo e vá em **NEW VERSION**
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/b9b8c698-41e3-4805-9a5d-97c0b65c1f4f/Untitled.png)
    
- Coloque as informações solicitadas no seu lab:
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6e8614e6-2505-42c7-aec7-df9cb453c583/Untitled.png)
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fe3ecbdd-8c21-442b-ac4b-3045ee4a3b78/Untitled.png)
    
- Aguarde o término da criação:
- Enquanto isso, duplique a guia atual e repita o processo de criação do modelo para criar o modelo Limited de seu lab.
- Após os 2 modelos estarem criados, com suas respectivas versões, execute o último bloco de código do jupter lab e finalize o laboratório.
    
    ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/500c6e14-721b-41b3-8b52-bbf2a01cc148/Untitled.png)