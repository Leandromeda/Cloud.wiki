# 1 - Create and Manage Cloud Resources (6 créditos)

Link da Quest:

[https://www.cloudskillsboost.google/quests/120](https://www.cloudskillsboost.google/quests/120)

**IMPORTANTE: Trocar os nomes que estão entre (*) para os que forem exigidos no seu laboratório**

## Desafio

### Tarefa 1: crie uma instância para o projeto jumphost

Criar uma VM:

- Em **Compute Engenie**, crie uma nova VM;
- Dê o nome **`*nucleus-jumphost-137*`** à instância;
- Certifique-se de que a zona da VM é a mesma informada na tarefa 2 do seu lab.;
- Use o tipo de máquina *f1-micro* (série **N1**);
- Use o a imagem padrão (Debian Linux) - já estará com essa imagem.

## ****Tarefa 2: crie um cluster de serviço do Kubernetes****

- Primeiro crie um cluster zonal pelo console (**Kubernetes Engine -> Clusters**) na **zona especificada pelo seu laboratório** para hospedar o serviço com o nome **cluster-1** (não há exigência de um nome específico);

- Nos comandos a seguir, você criará o contêiner do app "hello-app". Substitua a zona do comando pela do seu laboratório:

``` shell
gcloud config set compute/zone *us-east1-b*
```
``` shell
gcloud container clusters create cluster-1
```

- Usar o "hello-app" do Docker (`gcr.io/google-samples/hello-app:2.0`) como aplicação, implantando-a:

``` shell
gcloud container clusters get-credentials cluster-1
``` 

``` shell
kubectl create deployment hello-server --image=gcr.io/google-samples/hello-app:2.0
```

- Expor o app na porta **XXXX**.

``` shell
kubectl expose deployment hello-server --type=LoadBalancer --port *8083*
```
## ****Tarefa 3: configure um balanceador de carga HTTP****

- Execute o **script** do começo dessa etapa presente no laboratório, disponível também a seguir:

``` shell
cat << EOF > startup.sh
#! /bin/bash
apt-get update
apt-get install -y nginx
service nginx start
sed -i -- 's/nginx/Google Cloud Platform - '"\$HOSTNAME"'/' /var/www/html/index.nginx-debian.html
EOF
```
      
- Crie um modelo de instância com a linha de comando:
    
    ```jsx
    gcloud compute instance-templates create web-server-template \
              --metadata-from-file startup-script=startup.sh \
              --network default \
              --machine-type g1-small \
              --region us-east1
    ```
    
- Crie um pool de destino com a linha de comando:
    
    ```jsx
    gcloud compute instance-groups managed create web-server-group \
              --base-instance-name web-server \
              --size 2 \
              --template web-server-template \
              --region us-east1
    ```
    
- Defina uma regra de firewall com o **nome especificado no seu lab.** para permitir o tráfego (80/tcp):
    
    ```jsx
    gcloud compute firewall-rules create *accept-tcp-rule-980* \
              --allow tcp:80 \
              --network default
    
    ```
    
- Crie uma verificação de integridade:
    
    ```jsx
    gcloud compute http-health-checks create http-basic-check
    ```
    
- Crie um grupo de instâncias gerenciadas:
    
    ```jsx
    gcloud compute instance-groups managed \
              set-named-ports web-server-group \
              --named-ports http:80 \
              --region us-east1
    ```
    

- Crie um serviço de back-end e anexe o grupo gerenciado de instâncias à porta chamada (http:80).
    
    ```jsx
    gcloud compute backend-services create web-server-backend \
              --protocol HTTP \
              --http-health-checks http-basic-check \
              --global
    ```
    
    ```jsx
    gcloud compute backend-services add-backend web-server-backend \
              --instance-group web-server-group \
              --instance-group-region us-east1 \
              --global
    ```
    

- Crie um mapa de URL e direcione para ele o encaminhamento de solicitações do proxy HTTP:
    
    ```jsx
    gcloud compute url-maps create web-server-map \
              --default-service web-server-backend
    ```
    
- Crie uma regra de encaminhamento:
    
    ```jsx
    gcloud compute target-http-proxies create http-lb-proxy \
              --url-map web-server-map
    ```
    
    ```jsx
    gcloud compute forwarding-rules create fw-rule \
         --global \
         --target-http-proxy http-lb-proxy \
         --ports 80
    ```
    
    ```jsx
    gcloud compute forwarding-rules list
    ```
    
    **IMPORTANTE**: Aguarde a criação do balanceamento por volta de 7 min antes de verificar a etapa 3.