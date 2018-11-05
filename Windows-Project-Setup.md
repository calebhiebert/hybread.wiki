# HYBREAD

# Setup -> Windows
### Step 1 -> Download
[Download GO](https://dl.google.com/go/go1.11.2.windows-amd64.msi)
[Download GOLANG DEP](https://github.com/golang/dep/releases/download/v0.5.0/dep-windows-386.exe)

### Step 2 -> Installing
1. Install GO
2. Copy Golang dep to `C:\bin` -> Add .\bin to envioment variables

### Step 3 -> Edit enviorment files
1. Update GOPATH -> C:\Users\{user}\Documents\Go
2. Check GOROOT -> It should be -> `C:\Go\`

### Step 4 Create folder structure
1. Go to -> C:\Users\{user}\Documents
2. Create the folder structure -> `Go\src\github.com\calebhiebert`
3. `C:\Users\{user}\Documents\Go\src\github.com\calebhiebert{CLONE_HERE}`

### Step 5 -> Starting the project
1. Start docker -> `docker-compose -f docker-compose.vendor.yml up -d`
2. Install all the Vscode plugins for GOLAG
3. `cd server`
4. Build Go Project `go build`
5. Start Go Server `./server.exe`
6. `cd ..`
7. `cd client`
8. `yarn`
9. `yarn dev`
10. Go to localhost:4200 to view the project