Welcome to the wekan wiki!
docker run -d --restart=always --name wekan-db mongo:3.2.20

docker run -d --restart=always --name wekan --link "wekan-db:db" -e "MONGO_URL=mongodb://db" -e "ROOT_URL=http://119.3.6.221:8080" -p 8080:8080 quay.io/wekan/wekan