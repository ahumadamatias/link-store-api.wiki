docker-compose of php api

`version: "3.7"
services:

  #PHP Service
  app:
    build:
      context: ./
      dockerfile: Dockerfile
    image: php-image
    container_name: laundry_app
    restart: unless-stopped
    environment:
      SERVICE_NAME: app
    working_dir: /var/www
    links:
      - db
    volumes:
      - ./:/var/www
    networks:
      - app-network

  #Nginx Service
  webserver:
    image: nginx:alpine
    container_name: laundry_webserver
    restart: unless-stopped
    tty: true
    ports:
      - "3000:3000"
      - "443:443"
    volumes:
      - ./:/var/www
      - ./nginx/conf.d/:/etc/nginx/conf.d/
    networks:
      - app-network

  #MySQL Service
  db:
    image: mysql:8
    container_name: laundry_db
    restart: unless-stopped
    tty: true
    ports:
      - "3306:3306"
    environment:
      MYSQL_DATABASE: laundry_db
      MYSQL_ROOT_PASSWORD: laundry1234
      SERVICE_TAG: dev
      SERVICE_NAME: mysql
    volumes:
      - dbdata:/var/lib/mysql
      - ./mysql/my.cnf:/etc/mysql/my.cnf
      - ./mysql-files:/var/lib/mysql-files
    networks:
      - app-network

#Docker Networks
networks:
  app-network:
    driver: bridge

#Volumes
volumes:
  dbdata:
    driver: local
`
