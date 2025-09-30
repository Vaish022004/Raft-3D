# Raft3D

A distributed 3D printing management system built using Raft consensus for replication and high availability.  
This project manages printers, filaments, and print jobs across multiple nodes in a cluster.  

---

## 🚀 Features
- Distributed cluster using Raft consensus
- REST API for managing:
  - Printers
  - Filaments
  - Print Jobs
- Print job lifecycle management (Queued → Running → Completed)
- Cluster status monitoring

---

## 📦 Requirements
- [Go](https://go.dev/) (1.20+ recommended)  
- [cURL](https://curl.se/)  
- [jq](https://stedolan.github.io/jq/) (optional, for pretty-printing JSON)  
- Linux/macOS or WSL (for Windows users)  

---

## 🛠️ Build & Run

### 1. Clean previous data and logs
```bash
rm -rf ./data ./logs
```

### 2. Start Nodes

#### Node 1 (Bootstrap)
```bash
go run main.go -id node1 -http :8080 -raft 127.0.0.1:7000 -data ./data -bootstrap -console-level info -file-level debug -logs ./logs
```

#### Node 2 (Join Cluster)
```bash
go run main.go -id node2 -http :8081 -raft 127.0.0.1:7001 -data ./data -join 127.0.0.1:8080 -console-level info -file-level debug -logs ./logs
```

#### Node 3 (Join Cluster)
```bash
go run main.go -id node3 -http :8082 -raft 127.0.0.1:7002 -data ./data -join 127.0.0.1:8080 -console-level info -file-level debug -logs ./logs
```

---

## 🌐 API Usage

### 1. Add a Printer
```bash
curl -X POST -H "Content-Type: application/json" -d '{"id":"printer1","company":"Prusa","model":"MK3S+"}' http://localhost:8080/api/v1/printers
```

### 2. Add a Filament
```bash
curl -X POST -H "Content-Type: application/json" -d '{"id":"filament1","type":"PLA","color":"Red","total_weight_in_grams":1000,"remaining_weight_in_grams":1000}' http://localhost:8080/api/v1/filaments
```

### 3. Add a Print Job
```bash
curl -X POST -H "Content-Type: application/json" -d '{"id":"job1","printer_id":"printer1","filament_id":"filament1","filepath":"/models/benchy.gcode","print_weight_in_grams":15}' http://localhost:8080/api/v1/print_jobs
```

### 4. Update Print Job Status
```bash
curl -X POST "http://localhost:8080/api/v1/print_jobs/job1/status?status=Running"
```

---

## 📊 Query Resources

### List Printers
```bash
curl http://localhost:8080/api/v1/printers | jq
```

### List Filaments
```bash
curl http://localhost:8080/api/v1/filaments | jq
```

### List Print Jobs
```bash
curl http://localhost:8080/api/v1/print_jobs | jq
```

### Cluster Status
```bash
curl http://localhost:8080/cluster/status | jq
```

---

## 📝 Notes
- Always bootstrap **only one node** (Node1). Other nodes must use `-join`.
- If you’re on **Windows cmd.exe**, escape JSON quotes:
  ```cmd
  curl -X POST -H "Content-Type: application/json" -d "{\"id\":\"printer1\",\"company\":\"Prusa\",\"model\":\"MK3S+\"}" http://localhost:8080/api/v1/printers
  ```
- If you’re on **PowerShell/Linux/macOS**, you can use normal JSON without escaping.
