Очищаем ресурсы с предыдущей лабораторной

Удаляем старое приложение
![alt text](image.png)
![alt text](image-1.png)

Останавливаем тунель

![alt text](image-2.png)

Очищаем Docker Compose
![alt text](image-3.png)

Остались только системные поды

Устанавливаем Helm
```
cd ~
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```
![alt text](image-4.png)

Устанавливаем Kompose
![alt text](image-5.png)

Делаем Helm chart из проекта мониторинга.
![alt text](image-6.png)

Переименовываем compose в promgra
![alt text](image-7.png)

Устанавливаем чарт
```
cd ~/devops9compose/monitoring
helm install promgra ./promgra
```
![alt text](image-8.png)

Настраиваем внешний доступ. Нужно подправить эти два файла
![alt text](image-9.png)

![alt text](image-10.png)

Применяем изменения
![alt text](image-11.png)

Запускаем тунель в отдельном терминале

![alt text](image-12.png)

Теперь появился внешний доступ
![alt text](image-13.png)

Подгатавливаем структуру
![alt text](image-14.png)

Делаем базовую кастомизацию
![alt text](image-15.png)

Создаем overlay для dev и prod

![alt text](image-16.png)

![alt text](image-17.png)

dev окружение развернулось
![alt text](image-18.png)

Есть проблема. Flask ищет Redis по имени host='redis', а в dev окружении Redis называется dev-redis. Нужно вынести имя Redis в переменную окружения. 

Исправляем Flask-приложение

Начало файла

![alt text](image-25.png)

Конец файла
 
![alt text](image-19.png)

 Собираем новый образ

 ![alt text](image-21.png)

 Заменяем новый образ

 ![alt text](image-22.png)

Создаем patch для dev

![alt text](image-23.png)

Подключаем patch

![alt text](image-24.png)

Проверяем и видим, что все работает
![alt text](image-26.png)

Делаем prod окружения

![alt text](image-27.png)

Также понадобится этот файл

![alt text](image-28.png)

Собираем, проверяем

![alt text](image-29.png)