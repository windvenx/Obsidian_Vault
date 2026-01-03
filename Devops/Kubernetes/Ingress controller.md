обьект, сущность кубернетеса,как и сервис деплойпент и тд


https://docs.google.com/spreadsheets/d/191WWNpjJ2za6-nbG4ZoUMXMpUK8KlCIosvQB0f-oq3k/edit?pli=1&gid=907731238#gid=907731238 - полезная ссылка


kubectl create deployment smain   --image=temson13/k8php
  945  kubectl create deployment sweb1   --image=nginx
  946  kubectl create deployment sweb2   --image=httpd
  947  kubectl create deployment swebx   --image=temson13/k8php
  948  kubectl create deployment stomcat --image=tomcat:8.5.38
  949  kubectl scale deployment smain  --replicas 2
  950  kubectl scale deployment sweb1  --replicas 2
  951  kubectl scale deployment sweb2  --replicas 2
  952  kubectl scale deployment swebx  --replicas 2
  953  kubectl expose deployment smain   --port 80
  954  kubectl expose deployment sweb1   --port 80
  955  kubectl expose deployment sweb2   --port 80
  956  kubectl expose deployment swebx   --port 80
  957  kubectl expose deployment stomcat --port 8080