Kubernetes - это платформа для автоматизации развёртывания, масштабирования и управления контейнерованными приложениями. Она позволяет управлять контейнерами (например, Docker) в кластере серверов, обеспечивая высокую доступность и удобное масштабирование.


минимальная единица - pod
в одном pod можно сколько угодно контейнеров создать,но лучшая практика это 1 под = 1 контейнер
после того как поставили кластер ,в домашней директории появляется .kube там есть config

node это узлы,
когда создаем на aws он нам не показывает master ноду ,но когда делаем локально ,там будет

воркер ноды выполняют поды,а мастер ноды выполняют  воркер поды


kubectl get nodes
kubectl get pods - посмотреть запущенные поды
kubectl run hello --image=temson13/k8php:latest --port=80 - запустить под с образа с 80 портом
kubectl describe pods hello - инфа о поде,что то типа inspect в докере
kubectl delete pods hello - удалить под

каждому поду даётся своя апишка в сети ноды в которой она находится


kubectl exec -it hello -- bash -  заходим в поду с помошью bash(можно и с bash)
kubectl port-forward hello 4000:80 - проброс порта

манифест файл 
aviVersion:v1 
kind: Pod
metadata:
	name: myweb
spec:
	containers:
	 - name : my-first-container
	 - image: temson13/k8php:latest
	 - ports:
		 - containerPort: 80 

kubectl apply -f myweb.yaml

kubectl get nodes  -o wide - подробная информация об ноде



kubectl get ns - все namespace,

любой под который в создаём по умолчанию идёт в namespace default

kubectl get pods -n kube-system - поды неймспейса kube-system

deployment_rostyan.yaml

		apiVersion: apps/v1
		kind: Deployment
		metadata:
			name: rostyan-app-deployment
				labels:
					app:rostyan-app
		spec:
			replicas: 3
			selector:
				matchLabels:
					app: rostyan-app
			 template:
					 metadata:
					 labels:
						 app: rostyan-app
				 spec:
					 containers:
					 - name: rostyan-app-container
					   image: temson13/k8php:latest
					   ports:
				       - containerPort: 80

kubectl get deploy - деплойменты

kubectl get rs - реплики 

deployment используется в кластере стейтлест

состояния кластера


kubectl get svc - сервисы
дефолтный service есть kubernetes

kubectl get all -n projectcontour - показывает все сущности неймспейса

kubectl get  - показывает с неймспейса default

kubectl expose - создает сервис

kubectl scale - создает replica