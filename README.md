# golang-fundamentals

Repositório de estudos dos fundamentos do Go.

---

## Comandos básicos

```bash
# Verificar instalação
go version

# Iniciar um módulo novo
go mod init github.com/seu-usuario/seu-projeto

# Baixar dependências declaradas no go.mod
go mod tidy

# Adicionar uma dependência
go get github.com/pacote/nome

# Rodar um arquivo
go run main.go

# Compilar e gerar binário
go build -o app

# Executar testes
go test ./...

# Formatar o código
go fmt ./...

# Verificar problemas no código
go vet ./...

# Ver documentação de um pacote
go doc fmt.Println
```

---

## Variáveis de ambiente

```bash
# Definir variável antes de rodar
MY_VAR=valor go run main.go

# Cross-compile para Linux
GOOS=linux GOARCH=amd64 go build -o app
```