# Клієнт бази даних пекарні (MongoDB)

## Підключення до MongoDB Atlas

Рядок підключення **не зберігається в репозиторії** — його передають через змінну середовища `MONGO_URI`
(див. `src/main/resources/application.properties`). Значення береться в Atlas:
кластер → **Connect** → **Drivers** (Connecting with MongoDB Client Library).

PowerShell (Windows):

```powershell
$env:MONGO_URI = "mongodb+srv://<user>:<password>@<cluster>.mongodb.net/?retryWrites=true&w=majority&appName=<cluster>"
mvn compile exec:java "-Dexec.mainClass=com.bakery.BakeryApplication"
```

Bash (Linux / macOS / Codespaces):

```bash
export MONGO_URI="mongodb+srv://<user>:<password>@<cluster>.mongodb.net/?retryWrites=true&w=majority&appName=<cluster>"
mvn compile exec:java -Dexec.mainClass=com.bakery.BakeryApplication
```

Документи записуються в базу `bakery_db` (можна змінити змінною `MONGO_DATABASE`), колекція `bakery-bakings`.
Якщо `MONGO_URI` не задано, клієнт підключається до локальної MongoDB `mongodb://localhost:27017/bakery_db`.

## Результати виконання програми

Клієнт підключено до кластера MongoDB Atlas `bakery` (рядок підключення передано через змінну середовища `MONGO_URI`, пароль у лозі відсутній).

```text
Picked up JAVA_TOOL_OPTIONS: -Dfile.encoding=UTF-8 -Dstdout.encoding=UTF-8 -Dstderr.encoding=UTF-8
[INFO] Scanning for projects...
[INFO]
[INFO] ------------------------< com.bakery:bakery-db >------------------------
[INFO] Building bakery-app 1.0-SNAPSHOT
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO]
[INFO] --- resources:3.3.1:resources (default-resources) @ bakery-db ---
[INFO] Copying 2 resources from src\main\resources to target\classes
[INFO]
[INFO] --- compiler:3.13.0:compile (default-compile) @ bakery-db ---
[INFO] Nothing to compile - all classes are up to date.
[INFO]
[INFO] --- exec:3.8.0:java (default-cli) @ bakery-db ---

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::                (v2.5.4)

2026-12-07 14:09:19.836  INFO 18460 --- [lication.main()] com.bakery.BakeryApplication             : Starting BakeryApplication using Java 17.0.21 on Workspace_Yan with PID 18460 (C:\Users\yyanc\Projects\bakery_bd\target\classes started by yyanc in C:\Users\yyanc\Projects\bakery_bd)
2026-12-07 14:09:19.838  INFO 18460 --- [lication.main()] com.bakery.BakeryApplication             : No active profile set, falling back to default profiles: default
2026-12-07 14:09:20.162  INFO 18460 --- [lication.main()] .s.d.r.c.RepositoryConfigurationDelegate : Bootstrapping Spring Data MongoDB repositories in DEFAULT mode.
2026-12-07 14:09:20.200  INFO 18460 --- [lication.main()] .s.d.r.c.RepositoryConfigurationDelegate : Finished Spring Data repository scanning in 32 ms. Found 1 MongoDB repository interfaces.
2026-12-07 14:09:20.648  INFO 18460 --- [lication.main()] org.mongodb.driver.cluster               : Cluster created with settings {hosts=[127.0.0.1:27017], srvHost=bakery.okakoa2.mongodb.net, mode=MULTIPLE, requiredClusterType=REPLICA_SET, serverSelectionTimeout='30000 ms', requiredReplicaSetName='atlas-mo6ozf-shard-0'}
2026-12-07 14:09:20.753  INFO 18460 --- [oa2.mongodb.net] org.mongodb.driver.cluster               : Adding discovered server ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017 to client view of cluster
2026-12-07 14:09:20.780  INFO 18460 --- [oa2.mongodb.net] org.mongodb.driver.cluster               : Adding discovered server ac-up3r27f-shard-00-01.okakoa2.mongodb.net:27017 to client view of cluster
2026-12-07 14:09:20.781  INFO 18460 --- [oa2.mongodb.net] org.mongodb.driver.cluster               : Adding discovered server ac-up3r27f-shard-00-00.okakoa2.mongodb.net:27017 to client view of cluster
2026-12-07 14:09:20.970  INFO 18460 --- [lication.main()] com.bakery.BakeryApplication             : Started BakeryApplication in 1.452 seconds (JVM running for 5.002)
1. Додати випікання з CSV-файлу
2. Подивитись випікання
3. Видалити випікання
4. Вихід
Введіть номер команди (1-4): 2026-12-07 14:09:21.667  INFO 18460 --- [ngodb.net:27017] org.mongodb.driver.connection            : Opened connection [connectionId{localValue:2, serverValue:297156}] to ac-up3r27f-shard-00-01.okakoa2.mongodb.net:27017
2026-12-07 14:09:21.667  INFO 18460 --- [ngodb.net:27017] org.mongodb.driver.connection            : Opened connection [connectionId{localValue:5, serverValue:300223}] to ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017
2026-12-07 14:09:21.667  INFO 18460 --- [ngodb.net:27017] org.mongodb.driver.connection            : Opened connection [connectionId{localValue:3, serverValue:298184}] to ac-up3r27f-shard-00-00.okakoa2.mongodb.net:27017
2026-12-07 14:09:21.667  INFO 18460 --- [ngodb.net:27017] org.mongodb.driver.connection            : Opened connection [connectionId{localValue:6, serverValue:297233}] to ac-up3r27f-shard-00-01.okakoa2.mongodb.net:27017
2026-12-07 14:09:21.667  INFO 18460 --- [ngodb.net:27017] org.mongodb.driver.connection            : Opened connection [connectionId{localValue:4, serverValue:298184}] to ac-up3r27f-shard-00-00.okakoa2.mongodb.net:27017
2026-12-07 14:09:21.667  INFO 18460 --- [ngodb.net:27017] org.mongodb.driver.connection            : Opened connection [connectionId{localValue:1, serverValue:300223}] to ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017
2026-12-07 14:09:21.679  INFO 18460 --- [ngodb.net:27017] org.mongodb.driver.cluster               : Monitor thread successfully connected to server with description ServerDescription{address=ac-up3r27f-shard-00-00.okakoa2.mongodb.net:27017, type=REPLICA_SET_SECONDARY, state=CONNECTED, ok=true, minWireVersion=0, maxWireVersion=25, maxDocumentSize=16777216, logicalSessionTimeoutMinutes=30, roundTripTimeNanos=380256600, setName='atlas-mo6ozf-shard-0', canonicalAddress=ac-up3r27f-shard-00-00.okakoa2.mongodb.net:27017, hosts=[ac-up3r27f-shard-00-01.okakoa2.mongodb.net:27017, ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017, ac-up3r27f-shard-00-00.okakoa2.mongodb.net:27017], passives=[], arbiters=[], primary='ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017', tagSet=TagSet{[Tag{name='availabilityZone', value='eun1-az1'}, Tag{name='cacheState', value='READY'}, Tag{name='diskState', value='READY'}, Tag{name='nodeType', value='ELECTABLE'}, Tag{name='provider', value='AWS'}, Tag{name='region', value='EU_NORTH_1'}, Tag{name='workloadType', value='OPERATIONAL'}]}, electionId=null, setVersion=149, topologyVersion=TopologyVersion{processId=6b0469527f8dc24ca9133b1a, counter=4}, lastWriteDate=Mon Dec 07 14:09:25 EET 2026, lastUpdateTimeNanos=8685507750999}
2026-12-07 14:09:21.679  INFO 18460 --- [ngodb.net:27017] org.mongodb.driver.cluster               : Monitor thread successfully connected to server with description ServerDescription{address=ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017, type=REPLICA_SET_PRIMARY, state=CONNECTED, ok=true, minWireVersion=0, maxWireVersion=25, maxDocumentSize=16777216, logicalSessionTimeoutMinutes=30, roundTripTimeNanos=380018800, setName='atlas-mo6ozf-shard-0', canonicalAddress=ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017, hosts=[ac-up3r27f-shard-00-01.okakoa2.mongodb.net:27017, ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017, ac-up3r27f-shard-00-00.okakoa2.mongodb.net:27017], passives=[], arbiters=[], primary='ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017', tagSet=TagSet{[Tag{name='availabilityZone', value='eun1-az3'}, Tag{name='cacheState', value='READY'}, Tag{name='diskState', value='READY'}, Tag{name='nodeType', value='ELECTABLE'}, Tag{name='provider', value='AWS'}, Tag{name='region', value='EU_NORTH_1'}, Tag{name='workloadType', value='OPERATIONAL'}]}, electionId=7fffffff00000000000000fd, setVersion=149, topologyVersion=TopologyVersion{processId=6b04698ac69f43410c57f18d, counter=6}, lastWriteDate=Mon Dec 07 14:09:25 EET 2026, lastUpdateTimeNanos=8685507772700}
2026-12-07 14:09:21.679  INFO 18460 --- [ngodb.net:27017] org.mongodb.driver.cluster               : Monitor thread successfully connected to server with description ServerDescription{address=ac-up3r27f-shard-00-01.okakoa2.mongodb.net:27017, type=REPLICA_SET_SECONDARY, state=CONNECTED, ok=true, minWireVersion=0, maxWireVersion=25, maxDocumentSize=16777216, logicalSessionTimeoutMinutes=30, roundTripTimeNanos=381230600, setName='atlas-mo6ozf-shard-0', canonicalAddress=ac-up3r27f-shard-00-01.okakoa2.mongodb.net:27017, hosts=[ac-up3r27f-shard-00-01.okakoa2.mongodb.net:27017, ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017, ac-up3r27f-shard-00-00.okakoa2.mongodb.net:27017], passives=[], arbiters=[], primary='ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017', tagSet=TagSet{[Tag{name='availabilityZone', value='eun1-az2'}, Tag{name='cacheState', value='READY'}, Tag{name='diskState', value='READY'}, Tag{name='nodeType', value='ELECTABLE'}, Tag{name='provider', value='AWS'}, Tag{name='region', value='EU_NORTH_1'}, Tag{name='workloadType', value='OPERATIONAL'}]}, electionId=null, setVersion=149, topologyVersion=TopologyVersion{processId=6b0469c32f5196c7b48ac106, counter=3}, lastWriteDate=Mon Dec 07 14:09:25 EET 2026, lastUpdateTimeNanos=8685507758000}
2026-12-07 14:09:21.682  INFO 18460 --- [ngodb.net:27017] org.mongodb.driver.cluster               : Setting max election id to 7fffffff00000000000000fd from replica set primary ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017
2026-12-07 14:09:21.682  INFO 18460 --- [ngodb.net:27017] org.mongodb.driver.cluster               : Setting max set version to 149 from replica set primary ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017
2026-12-07 14:09:21.682  INFO 18460 --- [ngodb.net:27017] org.mongodb.driver.cluster               : Discovered replica set primary ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017
1
2026-12-07 14:09:59.571  INFO 18460 --- [lication.main()] org.mongodb.driver.connection            : Opened connection [connectionId{localValue:7, serverValue:300325}] to ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017
12 документів з рядками про випікання завантажено з CSV.
1. Додати випікання з CSV-файлу
2. Подивитись випікання
3. Видалити випікання
4. Вихід
Введіть номер команди (1-4): 2
Знайдено 24 документів випікання:
Baking { id="6b16a018b6c76667beaf73fd"
 bakingNumber="2501"
 bakingDate="2026-09-01"
 product="Житній хліб"
 oven="Подова"
 ovenCapacityKg="80"
 usedRawMaterials="Борошно житнє / кг / Сухе приміщення / 18
Дріжджі пресовані / кг / Холодильник / 1"
}
Baking { id="6b16a018b6c76667beaf73fe"
 bakingNumber="2502"
 bakingDate="2026-09-01"
 product="Багет"
 oven="Ротаційна"
 ovenCapacityKg="120"
 usedRawMaterials="Борошно пшеничне / кг / Сухе приміщення / 19
Дріжджі пресовані / кг / Холодильник / 1.15"
}
Baking { id="6b16a018b6c76667beaf73ff"
 bakingNumber="2503"
 bakingDate="2026-09-02"
 product="Здобна булочка"
 oven="Конвекційна"
 ovenCapacityKg="40"
 usedRawMaterials="Борошно пшеничне / кг / Сухе приміщення / 20
Масло вершкове / кг / Холодильник / 1.3"
}
Baking { id="6b16a018b6c76667beaf7400"
 bakingNumber="2504"
 bakingDate="2026-09-02"
 product="Вівсяне печиво"
 oven="Подова"
 ovenCapacityKg="80"
 usedRawMaterials="Пластівці вівсяні / кг / Сухе приміщення / 21
Цукор / кг / Сухе приміщення / 1.45"
}
Baking { id="6b16a018b6c76667beaf7401"
 bakingNumber="2505"
 bakingDate="2026-09-03"
 product="Житній хліб"
 oven="Ротаційна"
 ovenCapacityKg="120"
 usedRawMaterials="Борошно житнє / кг / Сухе приміщення / 22
Дріжджі пресовані / кг / Холодильник / 1.6"
}
Baking { id="6b16a018b6c76667beaf7402"
 bakingNumber="2506"
 bakingDate="2026-09-03"
 product="Багет"
 oven="Конвекційна"
 ovenCapacityKg="40"
 usedRawMaterials="Борошно пшеничне / кг / Сухе приміщення / 23
Дріжджі пресовані / кг / Холодильник / 1.75"
}
Baking { id="6b16a018b6c76667beaf7403"
 bakingNumber="2507"
 bakingDate="2026-09-04"
 product="Здобна булочка"
 oven="Подова"
 ovenCapacityKg="80"
 usedRawMaterials="Борошно пшеничне / кг / Сухе приміщення / 24
Масло вершкове / кг / Холодильник / 1.9"
}
Baking { id="6b16a018b6c76667beaf7404"
 bakingNumber="2508"
 bakingDate="2026-09-04"
 product="Вівсяне печиво"
 oven="Ротаційна"
 ovenCapacityKg="120"
 usedRawMaterials="Пластівці вівсяні / кг / Сухе приміщення / 25
Цукор / кг / Сухе приміщення / 2.05"
}
Baking { id="6b16a018b6c76667beaf7405"
 bakingNumber="2509"
 bakingDate="2026-09-05"
 product="Житній хліб"
 oven="Конвекційна"
 ovenCapacityKg="40"
 usedRawMaterials="Борошно житнє / кг / Сухе приміщення / 26
Дріжджі пресовані / кг / Холодильник / 2.2"
}
Baking { id="6b16a018b6c76667beaf7406"
 bakingNumber="2510"
 bakingDate="2026-09-05"
 product="Багет"
 oven="Подова"
 ovenCapacityKg="80"
 usedRawMaterials="Борошно пшеничне / кг / Сухе приміщення / 27
Дріжджі пресовані / кг / Холодильник / 2.35"
}
Baking { id="6b16a018b6c76667beaf7407"
 bakingNumber="2511"
 bakingDate="2026-09-06"
 product="Здобна булочка"
 oven="Ротаційна"
 ovenCapacityKg="120"
 usedRawMaterials="Борошно пшеничне / кг / Сухе приміщення / 28
Масло вершкове / кг / Холодильник / 2.5"
}
Baking { id="6b16a018b6c76667beaf7408"
 bakingNumber="2512"
 bakingDate="2026-09-06"
 product="Вівсяне печиво"
 oven="Конвекційна"
 ovenCapacityKg="40"
 usedRawMaterials="Пластівці вівсяні / кг / Сухе приміщення / 29
Цукор / кг / Сухе приміщення / 2.65"
}
Baking { id="6b16a21607389e6600b7ada2"
 bakingNumber="2501"
 bakingDate="2026-09-01"
 product="Житній хліб"
 oven="Подова"
 ovenCapacityKg="80"
 usedRawMaterials="Борошно житнє / кг / Сухе приміщення / 18
Дріжджі пресовані / кг / Холодильник / 1"
}
Baking { id="6b16a21607389e6600b7ada3"
 bakingNumber="2502"
 bakingDate="2026-09-01"
 product="Багет"
 oven="Ротаційна"
 ovenCapacityKg="120"
 usedRawMaterials="Борошно пшеничне / кг / Сухе приміщення / 19
Дріжджі пресовані / кг / Холодильник / 1.15"
}
Baking { id="6b16a21607389e6600b7ada4"
 bakingNumber="2503"
 bakingDate="2026-09-02"
 product="Здобна булочка"
 oven="Конвекційна"
 ovenCapacityKg="40"
 usedRawMaterials="Борошно пшеничне / кг / Сухе приміщення / 20
Масло вершкове / кг / Холодильник / 1.3"
}
Baking { id="6b16a21607389e6600b7ada5"
 bakingNumber="2504"
 bakingDate="2026-09-02"
 product="Вівсяне печиво"
 oven="Подова"
 ovenCapacityKg="80"
 usedRawMaterials="Пластівці вівсяні / кг / Сухе приміщення / 21
Цукор / кг / Сухе приміщення / 1.45"
}
Baking { id="6b16a21607389e6600b7ada6"
 bakingNumber="2505"
 bakingDate="2026-09-03"
 product="Житній хліб"
 oven="Ротаційна"
 ovenCapacityKg="120"
 usedRawMaterials="Борошно житнє / кг / Сухе приміщення / 22
Дріжджі пресовані / кг / Холодильник / 1.6"
}
Baking { id="6b16a21607389e6600b7ada7"
 bakingNumber="2506"
 bakingDate="2026-09-03"
 product="Багет"
 oven="Конвекційна"
 ovenCapacityKg="40"
 usedRawMaterials="Борошно пшеничне / кг / Сухе приміщення / 23
Дріжджі пресовані / кг / Холодильник / 1.75"
}
Baking { id="6b16a21607389e6600b7ada8"
 bakingNumber="2507"
 bakingDate="2026-09-04"
 product="Здобна булочка"
 oven="Подова"
 ovenCapacityKg="80"
 usedRawMaterials="Борошно пшеничне / кг / Сухе приміщення / 24
Масло вершкове / кг / Холодильник / 1.9"
}
Baking { id="6b16a21607389e6600b7ada9"
 bakingNumber="2508"
 bakingDate="2026-09-04"
 product="Вівсяне печиво"
 oven="Ротаційна"
 ovenCapacityKg="120"
 usedRawMaterials="Пластівці вівсяні / кг / Сухе приміщення / 25
Цукор / кг / Сухе приміщення / 2.05"
}
Baking { id="6b16a21607389e6600b7adaa"
 bakingNumber="2509"
 bakingDate="2026-09-05"
 product="Житній хліб"
 oven="Конвекційна"
 ovenCapacityKg="40"
 usedRawMaterials="Борошно житнє / кг / Сухе приміщення / 26
Дріжджі пресовані / кг / Холодильник / 2.2"
}
Baking { id="6b16a21607389e6600b7adab"
 bakingNumber="2510"
 bakingDate="2026-09-05"
 product="Багет"
 oven="Подова"
 ovenCapacityKg="80"
 usedRawMaterials="Борошно пшеничне / кг / Сухе приміщення / 27
Дріжджі пресовані / кг / Холодильник / 2.35"
}
Baking { id="6b16a21607389e6600b7adac"
 bakingNumber="2511"
 bakingDate="2026-09-06"
 product="Здобна булочка"
 oven="Ротаційна"
 ovenCapacityKg="120"
 usedRawMaterials="Борошно пшеничне / кг / Сухе приміщення / 28
Масло вершкове / кг / Холодильник / 2.5"
}
Baking { id="6b16a21607389e6600b7adad"
 bakingNumber="2512"
 bakingDate="2026-09-06"
 product="Вівсяне печиво"
 oven="Конвекційна"
 ovenCapacityKg="40"
 usedRawMaterials="Пластівці вівсяні / кг / Сухе приміщення / 29
Цукор / кг / Сухе приміщення / 2.65"
}
1. Додати випікання з CSV-файлу
2. Подивитись випікання
3. Видалити випікання
4. Вихід
Введіть номер команди (1-4): 3
Дані про випікання видалено.
1. Додати випікання з CSV-файлу
2. Подивитись випікання
3. Видалити випікання
4. Вихід
Введіть номер команди (1-4): 1
12 документів з рядками про випікання завантажено з CSV.
1. Додати випікання з CSV-файлу
2. Подивитись випікання
3. Видалити випікання
4. Вихід
Введіть номер команди (1-4): 4
2026-12-07 14:10:12.310  INFO 18460 --- [ionShutdownHook] org.mongodb.driver.connection            : Closed connection [connectionId{localValue:7, serverValue:300325}] to ac-up3r27f-shard-00-02.okakoa2.mongodb.net:27017 because the pool has been closed.
```
