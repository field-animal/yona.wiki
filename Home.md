Welcome to the yona wiki!

docker로 활용

maria DB
sudo docker run --name=db_maria -p 13300:3306 -e MYSQL_ROOT_PASSWORD=3399 -e MYSQL_DATABASE=yona -e MYSQL_USER=yona -e MYSQL_PASSWORD=3399 -v ./:/var/lib/mysql -v ./conf.d:/etc/mysql/conf.d -d mariadb:latest