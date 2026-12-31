### Документация
---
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
ssh-keygen -t ed25519 -C "ansible-controller" -f ~/.ssh/id_ed25519_ansible
ssh-copy-id -i ~/.ssh/id_ed25519_ansible.pub exintegra@rpi-5-1
ssh-copy-id -i ~/.ssh/id_ed25519_ansible.pub user@rpi-4-1
ssh-copy-id -i ~/.ssh/id_ed25519_ansible.pub user@rpi-4-2
```
Проверка подключения с кластером:
```bash
ansible k3s_cluster -m ping
```
Запуск playbooks:
```bash
ansible-playbook ping.yaml
ansible-playbook prepare-hosts.yaml --syntax-check
ansible-playbook prepare-hosts.yaml --check --diff -K
ansible-playbook prepare-hosts.yaml -K
```

