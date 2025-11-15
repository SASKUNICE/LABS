# LABS - Big Data Framework | Copilot Instructions

**Repository Owner:** SASKUNICE  
**Project Name:** LABS (Large-Scale Analytics & Data Systems)  
**GitHub:** https://github.com/SASKUNICE/LABS

---

## 🎯 Project Overview

This is a comprehensive **Hadoop Big Data ecosystem** laboratory featuring distributed computing frameworks:
- **Hadoop HDFS** - Distributed file storage and MapReduce jobs
- **Apache Hive** - SQL-like queries on Hadoop data
- **Apache Kafka** - Real-time event streaming & processing
- **Apache Pig** - Data transformation & analysis scripts

All services run in **Docker containers** with shared volume support for Windows/Mac/Linux.

---

## 🏗️ Architecture & Key Patterns

### Multi-Module Maven Structure
- Each lab component (demo/, LAB MAP_REDUCE/, LAB KAFKA/, etc.) has its own `pom.xml`
- Java 1.8 / Hadoop 3.2.0 baseline
- JAR artifacts deployed to Docker `/root/` or shared volumes

### Docker Service Layout
```yaml
hadoop-master:  Runs NameNode, ResourceManager, Kafka broker
hadoop-slave1/2: DataNode + NodeManager workers
hiveserver2:    Beeline JDBC (port 10000), Web UI (10002)
```

### Data Flow Patterns
- **HDFS**: `/user/root/input/` → process → results in HDFS or local output
- **Hive**: Tables partitioned by date; warehouse at `/opt/hive/data/warehouse/`
- **Kafka**: Producer → Topic → Consumer/Streams; state stores for windowed aggregates
- **Pig**: Load from HDFS → Transform (LOAD/GROUP/JOIN/FOREACH) → Output to HDFS

---

## 🚀 Essential Build & Deploy Commands

### Compile & Package (Any Maven Module)
```bash
cd "<module-path>"
mvn clean compile package
```
→ Produces JAR in `target/` (often with `-jar-with-dependencies`)

### Copy to Docker (Before Running)
```bash
docker cp target/*.jar hadoop-master:/root/
# OR copy to shared volume for persistent access
copy target\*.jar "C:\Users\saskunice\projects\hadoop_labs\"
```

### Start Services
```bash
cd "c:\Users\saskunice\projects\LABS"
docker-compose up -d
```

### Access Containers
```bash
docker exec -it hadoop-master bash        # Main cluster
docker exec -it hiveserver2-standalone bash  # Hive
```

---

## 📋 Subproject Entry Points

### HDFS / MapReduce (`demo/`, `LAB MAP_REDUCE/demo/`)
- **Main Classes:** `HDFSWrite.java`, `HadoopFileStatus.java`, `WordCount.java`
- **Typical Flow:** Create input in HDFS → Run MapReduce job → Check results with `hdfs dfs -cat`
- **Key Command:** `hadoop jar /path/to/jar.jar <args>`

### Hive (`HIVE/`)
- **Scripts:** `Creation.hql` (DDL) → `Loading.hql` (data load) → `Queries.hql` (analysis)
- **Typical Flow:** Beeline connect → Run `.hql` files → Verify partitions in warehouse
- **Key Command:** `beeline -u jdbc:hive2://localhost:10000 scott tiger -f script.hql`

### Kafka (`LAB KAFKA/`)
- **5 Apps:** EventProducer, EventConsumer, WordCountApp, WordProducer, WordCountConsumer
- **Typical Flow:** Create topic → Start producer (Terminal 1) → Start consumer (Terminal 2)
- **Key Commands:**
  - `kafka-topics.sh --create --bootstrap-server localhost:9092 --topic <name>`
  - `java -jar kafka-producer-app-jar-with-dependencies.jar <topic>`

### Pig (`PIG/`)
- **Scripts:** `employee_analysis.pig` (main) + `q01_*.pig` to `q10_*.pig` (individual queries)
- **Typical Flow:** Load data to HDFS (`input/`) → Run pig script → Results in `pigout/`
- **Key Command:** `pig -x mapreduce /tmp/scripts/employee_analysis.pig`

---

## 🔑 Project-Specific Conventions

1. **Shared Volume Path** (Windows host): `C:\Users\saskunice\projects\hadoop_labs`
   - Data files, JARs, and scripts placed here are accessible inside containers at `/shared_volume`

2. **Maven Naming:** JAR finals names match main class or module (e.g., `WordCount.jar`, `kafka-producer-app-jar-with-dependencies.jar`)

3. **HDFS Workspace:** Standard paths are `/user/root/input/` for input, `pigout/` or `/user/root/output/` for results

4. **Hive Warehouse:** Partitioned tables auto-create subdirs; use `SHOW PARTITIONS table;` to verify

5. **Kafka Topics:** Conventions: `input-topic`, `output-topic`, `WordCount-Topic`, `Hello-Kafka`

---

## 🛠️ Common Troubleshooting Steps

- **"File not found"** → Check HDFS paths with `hdfs dfs -ls /user/root/input/`
- **"JAR not found"** → Copy to `/root/` or `/shared_volume` and reference full path
- **Hive "table not found"** → Ensure `USE <database>;` before query
- **Kafka topic errors** → Verify topic exists with `kafka-topics.sh --list --bootstrap-server localhost:9092`
- **Permission denied** → Inside container: `chmod -R 777 /shared_volume`

---

## 📌 Key Files & Directories

| Path | Purpose |
|------|---------|
| `docker-compose.yml` | Service definitions (Hadoop, Hive, Kafka) |
| `demo/src/main/java/...` | HDFS/MapReduce Java apps |
| `LAB KAFKA/src/main/java/...` | Kafka producer/consumer/streams apps |
| `HIVE/scripts/*.hql` | SQL DDL/DML/queries for Hive |
| `PIG/scripts/*.pig` | Pig Latin transformation scripts |
| `LAB MAP_REDUCE/demo/src/...` | MapReduce WordCount implementation |

---

## ✅ Quick Start Checklist

- [ ] Clone repo from SASKUNICE/LABS
- [ ] Adjust shared volume path in `docker-compose.yml` if needed
- [ ] Run `docker-compose up -d`
- [ ] Copy data files to shared volume
- [ ] Compile Maven modules: `mvn clean package`
- [ ] Copy JARs to `/root/` in containers
- [ ] Create HDFS directories: `hdfs dfs -mkdir -p /user/root/input`
- [ ] Run first job (e.g., HDFS example or Kafka producer)
- [ ] Verify results (HDFS, Hive, Kafka UI at http://localhost:8081)

---

**Maintained by:** SASKUNICE  
**Last Updated:** November 2025
