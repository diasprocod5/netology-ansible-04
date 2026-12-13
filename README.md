### Зависимости описаны в `requirements.yml`
#### Используемые роли:
- clickhouse
- [vector](https://github.com/diasprocod5/vector-role)
- [lighthose](https://github.com/diasprocod5/lighthouse-role)

### Скачать роли: `ansible-galaxy install -r requirements.yml -p roles`
### Запустить плейбук: `ansible-playbook -i inventory/prod.yml site.yml`



