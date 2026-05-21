# 1. Usar a imagem mais recente disponível para acompanhar seu Windows
FROM golang:alpine

# 2. Instalar git (necessário se o tidy puxar algo do github)
RUN apk add --no-cache git

WORKDIR /app

# 3. Copiar os arquivos de módulo
COPY go.mod go.sum ./

# 4. DOWNLOAD (Aqui ele não vai mais reclamar da versão 1.25)
RUN go mod download

COPY . .

RUN go build -o main .

EXPOSE 9000

CMD ["./main"]