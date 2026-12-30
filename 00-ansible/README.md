### Документация
[Установка для Debian-подобных](https://docs.ansible.com/projects/ansible/latest/installation_guide/installation_distros.html?utm_source=chatgpt.com#installing-ansible-on-debian)

[Установка через pipx](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html?utm_source=chatgpt.com)

### Установка Ansible на Debian
```bash
sudo apt update
sudo apt install -y ansible
ansible --version
ansible-inventory --graph
```
### Настройка SSH-соединения с машинами:
Генерируем ключ:
```bash
ssh-keygen -t ed25519 -C "ansible-controller"
ssh-copy-id exintegra@192.168.0.133
ssh-copy-id rpi-5-1
ssh-copy-id rpi-4-1
ssh-copy-id rpi-4-2
```
Проверка подключения с кластером:
```bash
ansible k3s_cluster -m ping
```
Запуск playbooks:
```bash
ansible-playbook ping.yml
ansible-playbook prepare-hosts.yaml --syntax-check
ansible-playbook prepare-hosts.yaml --check --diff -K
ansible-playbook prepare-hosts.yaml -K
```

