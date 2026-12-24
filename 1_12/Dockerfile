FROM ubuntu:latest
WORKDIR /usr/src/app
EXPOSE 5001
COPY . .
RUN <<EOF
apt-get update && apt-get install curl -y
curl -s https://deb.nodesource.com/setup_16.x | bash
apt install nodejs -y
npm install
npm run build
npm install -g serve
EOF
CMD ["serve", "-s", "-l", "5001", "build"]

