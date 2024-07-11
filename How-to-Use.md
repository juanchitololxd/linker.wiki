## Pre-Requisites
1. Install Golang (*1.19* or above)
2. Install Git (*latest* version)

## Execution
First, you need to download the source code. To do this, run the following command.
```bash
git clone https://github.com/co-eiv-devsecops/linker-1-app.git
```

Once the source code is downloaded, you need to ensure that all dependencies and the installed version of Golang are functioning correctly. To do this, run the command `go mod tidy`. After this validation, execute the following command to run the project locally.
```bash
go run ./cmd/api/main.go
```

If everything is working correctly, after executing the command, you can use a web browser to navigate to `http://localhost:8080/` to access the webpage and use the services of this application.