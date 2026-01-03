создаём пользователя и когда даём права ,выбираем третий ,приаттачить нужно

dnf install python3 python3-pip -y

pip3 install awscli --upgrade

curl --silent --location "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz"   -o /tmp/eksctl.tar.gz

tar -xzf /tmp/eksctl.tar.gz -C /tmp

sudo mv /tmp/eksctl /usr/local/bin
echo 'export PATH=$PATH:/usr/local/bin' >> /root/.bashrc
source /root/.bashrc

eksctl version


если не пашет то в PATH  добавьте
eksctl version

экспортим креды: регион, секретный ключ, id


eksctl create cluster —name artem

команды нужно выполнить на хосте от куда будем подключаться




нужно сразу записать ключи,получить их потом после закрытия того нельзя будет
