## Docker and Telegraf Commands

## used to create docker version to wsl

PS C:\Users\azuredevops> wsl --set-default-version 2

PS C:\Users\azuredevops>Enable-WindowsOptionalFeature -Online -FeatureName $("Microsoft-Hyper-V", "Containers") -All

## Docker build command:

PS C:\Users\azuredevops> Docker build -t telegraf .

PS C:\Users\azuredevops> docker container -it -d -name telegraf-conatainer --image telegraf:latest powershell

PS C:\Users\azuredevops> docker exec -it 7c58abc399b3 powershell

PS C:\Users\azuredevops> docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' a953754ae7cc

PS C:\Users\azuredevops> docker build -t redis-container .

PS C:\Users\azuredevops> docker run -it -d --name redis-conatiner redis-container:latest

PS C:\Users\azuredevops> tnc 40.90.230.228 -port 9273

PS C:\Users\azuredevops> Docker build -t redis-container1 .

PS C:\Users\azuredevops> docker container run -it -d --name redis-container1 redis-container

S C:\Users\azuredevops> docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' 84998e908c10






